# Análise profunda — cymatics-studio-master

**Repositório:** `marcos9vinci-hash/cymatics-studio-master` (público, branch `main`)
**Head analisado:** `3b365fb4b0eb8e8c3ecc4d14603ccc95d63d1624` — *"feat: Agua fluida sem craquelado no beat, painel compacto de geometrias corrigidas, D-Pad de luzes e mesa dupla"*
**Data da análise:** 10 dez 2026
**Método:** leitura integral dos arquivos (não só do README) — `index.html` (2.990 linhas), `cymatics_studio_master.html` (2.757 linhas), `inicializador.html`, os 4 scripts `.py`/`.cjs`, `assets/` e os 4 documentos `.md`. Comparado com o guia da mesa (`~/workspace/ts-spaces/mesa-cimatica/index.html`, 1.228 linhas) e com o framework da Música Transmórfica (seções TM·1–TM·5 do guia).
**Escopo:** somente leitura — nenhum push, commit ou escrita no GitHub.

---

## 0. Veredito em 10 linhas

O projeto é um **simulador visual maduro e impressionante na tela** — três mesas, motor de áudio completo (microfone, áudio do PC, playlist, oscilador), estúdio de luzes com D-Pad, 13 presets, matrizes de geometria sagrada e um solver de água estável — mas **vive com a documentação muito à frente do código**: os docs prometem shaders GLSL customizados, modelos GLB carregados, solver GPU com EDP de 4ª ordem, detecção de pitch por autocorrelação, 25 presets e 25.000 grãos, e **nada disso está no `index.html`**. O código real é mais simples e mais honesto: equação de onda 2D em CPU, pico de FFT, 13 presets e 14.000 grãos — e funciona bem assim.

O problema estrutural mais grave não é de física, é de **processo**: existem **duas cópias do app** (`index.html` × `cymatics_studio_master.html`, 877 linhas diferentes) e um **gerador Python desatualizado** (`build_full_master.py`) que, se rodado, **sobrescreve o `index.html` atual com uma versão ~45 KB mais antiga**. Tudo está amarrado a caminhos `C:\Users\Pc\...` — o projeto só "existe" de verdade num PC com Windows.

E o ponto que mais importa para o projeto do Markinhos: **o simulador não implementa nada da Música Transmórfica** — nenhum `f = 340/λ`, nenhum Transferidor Harmônico, nenhuma Estrela de Bach. Mas a arquitetura já tem os ganchos prontos para isso (o sistema de matrizes de excitação aceita qualquer conjunto de pontos, e o Observatório 2D já desenha geometria) — a integração é um projeto médio, não uma reescrita.

---

## 1. Inventário do repositório

| Arquivo | Tamanho | Papel real |
|---|---|---|
| `index.html` | 2.990 linhas / 138 KB | **O app atual.** Simulador completo (o único que importa). |
| `cymatics_studio_master.html` | 2.757 linhas / 128 KB | Cópia antiga do mesmo app (modal do estúdio anterior, sem D-Pad/mesa dupla). 877 linhas diferem. |
| `inicializador.html` | 295 linhas | Launcher com links para 6 "apps históricos" em `localhost:8080/apps_historicos/` — **arquivos que não existem no repo** (links quebrados fora do PC local) + link de Drive. |
| `build_full_master.py` | 2.099 linhas | Gerador: contém o HTML inteiro como string Python e escreve em `C:\Users\Pc\Downloads\Cimatic\index.html` e `...\cymatics_studio_master.html`. **Desatualizado**: o HTML embutido tem 93.453 bytes contra 138.216 do `index.html` atual. |
| `fix_visual_feedback.py` | 154 linhas | Patch por busca-e-substituição de strings sobre `C:/Users/Pc/Downloads/Cimatic/index.html` — corrige um arquivo local, fora do versionamento. |
| `generate_blender_assets.py` | 124 linhas | Script Blender (`import bpy`) que gera os GLBs da bacia/Merkabah/icosaedro. Escreve em `C:\Users\Pc\Downloads\Cimatic\assets`. |
| `generate_sacred_vibration_matrix.py` | 204 linhas | Script Blender que gera `assets/sacred_vibration_nodes.json` + `sacred_seed_hologram.glb`. Mesmo destino hardcoded. |
| `verify_new_master.cjs` | 194 linhas | Smoke test: abre o app em Chrome headless via CDP, clica em preset 528 Hz, troca matriz, abre modal, troca de mesa, tira 7 screenshots e conta erros de console. Caminhos Windows hardcoded; não é CI. |
| `assets/` | ~455 KB | 4 GLBs (`cymascope_basin` 36 KB, `merkabah_hologram` 229 KB, `platonic_icosahedron` 3 KB, `sacred_seed_hologram` 177 KB) + `sacred_vibration_nodes.json` (10 KB, 9 matrizes). **Nenhum deles é carregado por nenhum HTML** (grep por `.glb`, `GLTFLoader`, `assets/` nos HTMLs: zero ocorrências). |
| `README.md`, `RESUMO_EXECUTIVO_*.md`, `plano_mestre.md`, `dossie_tecnico.md` | — | Documentação extensa. O dossiê é o documento mais honesto do repo (ver §3.5). |
| `.gitignore` | — | Existe. Não há `package.json`, `LICENSE`, `.github/` (CI) nem testes automatizados no repo. |

**Dependências externas (todas via CDN, sem fallback):** Three.js **r128** (cdnjs, versão de 2021), Tailwind Play CDN (`cdn.tailwindcss.com` — o próprio Tailwind desaconselha em produção), Google Fonts (Inter + JetBrains Mono). Sem internet, o app não abre — e se o `THREE` não carregar, `init()` quebra sem mensagem amigável.

---

## 2. Arquitetura — como o simulador funciona de verdade

Tudo vive num **único `index.html`**, JavaScript global (sem módulos, sem build, sem bundler). O fluxo é:

```
Áudio (mic / áudio do PC / playlist / oscilador senoidal)
  → AnalyserNode (FFT 2048) → pico de frequência + energia de graves
  → currentHz + smoothedVolume + beatPulse
  → 3 mesas: água (solver 2D em CPU) | areia (grãos guiados por Chladni) | fusão (água + injeção nodal)
  → Three.js r128 renderiza placa 16×16 (malha 113×113), luzes, raios, partículas, holograma
  → HUD (Hz, modo (m,n), nome do padrão, estado da água) com throttle de DOM
```

### 2.1 Motor de áudio — o subsistema mais sólido do projeto

`index.html`, seção "MOTOR DE ÁUDIO" (~linhas 1718–2040). É o código mais bem cuidado do repo:

- **4 fontes**: microfone (`getUserMedia`, com seletor de dispositivo e fallback de constraints), áudio interno do PC (`getDisplayMedia` com `systemAudio: 'include'` e `selfBrowserSurface: 'exclude'`), playlist de arquivos locais (`URL.createObjectURL`) e **oscilador senoidal interno** (174 Hz inicial, segue a frequência efetiva via `setTargetAtTime`).
- **Truque correto de Chrome**: o `AnalyserNode` é ligado a um `silentSink` (ganho 0) conectado ao `destination`, para obrigar o Chromium a puxar frames do microfone continuamente.
- **VU meter** com ganho/sensibilidade ajustável (0,5×–8×), **filtro low-pass** opcional (450 Hz), botão de silêncio absoluto (`stopEverything`, que zera os campos de água na hora).
- **Detecção de pitch por pico de FFT** (45–3.500 Hz) com **interpolação parabólica** no pico. Bin de ~23,4 Hz (48 kHz / 2048). O dossiê e o README falam em "autocorrelação" — **não é o que o código faz** (ver §3.5).
- **Beat**: envelope de graves (45–220 Hz) com ataque rápido e decaimento lento + `beatPulse` por subida de energia.

### 2.2 As 3 mesas

| Mesa | O que acontece no código | Onde |
|---|---|---|
| **1. Água Pura** | Solver de onda 2D em CPU sobre grade 113×113 (`res = 112`); excitação gaussiana no centro ou nos nós da matriz sagrada ativa; deslocamento da malha com `tanh` (soft-clip); normais recalculadas por frame (`computeGridNormals`). | `animate()`, ~linhas 2770–2900 |
| **2. Chladni Sand** | 14.000 grãos (`THREE.Points`) que migram por **descida de gradiente de \|u\|** — cada grão avalia o campo de Chladni e anda na direção em que \|u\| diminui, com jitter aleatório; a placa vibra como `u · sin(time·25)`. | `updateSandPhysics()`, ~linhas 1202–1245 |
| **3. Fusão Híbrida** | Água + injeção de excitação nas linhas nodais de Chladni (a cada 2 células, onde \|u\| < 0,14) + termo nodal no deslocamento final. É uma **sobreposição**, não um modelo acoplado. | `animate()`, ~linhas 2830–2900 |

### 2.3 Geometria sagrada — excitação multi-ponto (o recurso mais original)

`SACRED_MATRICES` (~linhas 822–1011): 9 matrizes (ponto central, Vesica Piscis, Triquetra, Cruz Harmônica, Pentagrama, Semente da Vida, Octograma de Saraceni, Metatron, Flor da Vida), cada uma com pontos `{x, z, weight, phase}` normalizados. Cada ponto vira um **injetor de onda** no solver de água (kernel gaussiano em `vField`) e um nó dourado no holograma 3D. O modo `auto_atlas` resolve a matriz a partir do preset ativo (`CHLADNI_ATLAS[i].sacred`). Há ainda um **Observatório 2D** (canvas) que desenha cada geometria com os nós pulsando com o volume — só redesenhado quando o modal está aberto (bom cuidado de performance).

### 2.4 Luzes, raios e "AI DJ"

- **Estúdio de luzes**: 3 `SpotLight`s iniciais (azul, vermelho, dourado), arrastáveis com o mouse (raycast num plano), com altura, ângulo, cor e intensidade — mais **D-Pad** (cima/baixo = frente/trás + altura; esquerda/direita = giro de 18°) e seletor de luminária.
- **Raios**: até **33 `PointLight`s** (slider `modal-input-rays`, max 33) com **12 modos** em `PARAMS` (`rayPulse`, `rayRotate`, `rayCycle`, `ray8`, `rayVortex`, `rayJump`, `rayRainbow`, `rayHzColor`, `rayKaleido`, `rayStraight`, `rayHypno`, `rayInvert`) — confere com os "12 coreografias" do README.
- **"AI DJ"**: não é IA — é uma randomização dos modos de raio a cada ≥ 6 s (ou em pico de volume). O nome superestima o recurso; "DJ automático" seria honesto.
- **Partículas**: 3.500 pontos em `AdditiveBlending` (não 4.000 como diz o README).
- **Mesa dupla**: `plateMesh2` compartilha a **mesma geometria e material** da mesa 1 — as duas mesas mostram deslocamento **idêntico**; `sandPoints2` compartilha o mesmo `BufferGeometry` dos grãos. É um clone visual, não duas mesas independentes.
- **Modo Sessão**: overlay fullscreen com timer (imersão).

### 2.5 Performance — decisões conscientes (e um hotspot)

Pontos bons: `renderer.setPixelRatio(1)`; throttle de frame em 18 ms (~55 fps); HUD atualizado a cada 3–4 frames com cache de elementos e comparação de texto (evita reflow); canvas do Observatório só quando visível; em silêncio a água colapsa para espelho plano **uma única vez** e o solver para (0% de CPU de física); `time += 0.015` fixo.

**Hotspot real**: `updateSandPhysics()` avalia `evalChladni` **3× por grão por frame** (valor + gradiente por diferenças finitas) → 14.000 × 3 = **~42 mil chamadas/frame**, cada uma com 4 `cos()` → **~168 mil cossenos por frame** (~9 milhões/s a 55 fps). É o maior custo de CPU do app e o primeiro lugar a otimizar (ver melhoria M-07).

---

## 3. Física implementada — o que é real, o que é heurística, o que é só documento

### 3.1 Chladni — a matemática está certa na forma

```js
// index.html, evalChladni (~linhas 808–814)
function evalChladni(nx, nz, m, n, sign) {
  return 0.5 * (
    Math.cos(n * Math.PI * nx) * Math.cos(m * Math.PI * nz) +
    sign * Math.cos(m * Math.PI * nx) * Math.cos(n * Math.PI * nz)
  );
}
```

É a superposição degenerada clássica de modos de placa quadrada — **a mesma fórmula do simulador do guia da mesa** (que usa `cos(nπu)·cos(mπv) − cos(mπu)·cos(nπv)`, ou seja, `sign = −1`). Os dois códigos concordam; bom sinal de consistência interna do projeto.

**O atlas, porém, é curto e arbitrário fora dele.** `CHLADNI_ATLAS` tem **13 presets** (110–1200 Hz) com `(m, n)` tabelados. Fora da janela de ±18 Hz de um preset, `getChladniModeForHz` (~linhas 797–806) inventa o modo por fórmula:

```js
const m = Math.max(1, Math.floor(Math.sqrt(norm / 45)));
const n = Math.max(m + 1, Math.floor(Math.sqrt(norm / 18)));
```

Essa fórmula **não segue a lei de Chladni** que o próprio dossiê documenta (`f ∝ (m + 2n)²` — ex.: 963 Hz ↔ `m + 2n = 9`). Na prática, qualquer frequência fora dos 13 presets mostra um modo plausível-visualmente, mas sem vínculo físico com a lei citada nos docs.

### 3.2 Água — equação de onda 2D em CPU, não o modelo dos docs

O solver real (~linhas 2860–2890) é a equação de onda discreta clássica, 2 sub-passos por frame:

```js
vField[i] = (vField[i] + (avg - hField[i]) * ws) * edgeDamp;   // avg = laplaciano de 4 pontos
hField[i] = (hField[i] + vField[i]) * 0.96 + avg * 0.04;
```

Com `ds = 0.985` (amortecimento) e `pmlField` (tabela radial pré-computada, mínimo 0,72). Isso **não** é o que o dossiê descreve: **não há** EDP de 4ª ordem, stencil de 9 pontos, Velocity-Verlet, FBO ping-pong em GPU com `RGBA32F`, dispersão capilar-gravitacional (`ω² = gk + σk³/ρ`), nem PML com `γ_max = 100 s⁻¹`. A "viscosidade" é um multiplicador de amortecimento por frame (0,985), não viscosidade física. O resultado visual é bom e estável — o commit do head ("sem craquelado no beat") é justamente sobre isso — mas o modelo é fenomenológico, não o modelo físico calibrado dos documentos.

### 3.3 Areia — heurística visual, não física de grão

A migração por gradiente de |u| + jitter reproduz bem o efeito (grãos se acumulam nas linhas nodais), mas não há colisão entre grãos, atrito, salto balístico, nem acoplamento com a vibração real da placa — a placa é uma visualização (`u · sin(time·25)`), não a fonte do movimento dos grãos. Para o objetivo do projeto (ver a figura se formar) isso basta; para alegação de "simulação física de grãos", não.

### 3.4 O que os docs prometem e o código não tem (tabela da divergência)

| Afirmação nos docs | Realidade no código | Fonte da divergência |
|---|---|---|
| Shaders GLSL customizados (Water Ripples, Fresnel, Glow) | **Nenhum** `ShaderMaterial` / `onBeforeCompile` em nenhum HTML. O "Espelho Negro" é `MeshStandardMaterial` (metalness 0,94, roughness 0,10) + luzes. | README / plano_mestre §2.1 |
| 4 modelos GLB carregados (bacia, Merkabah, icosaedro, semente) | GLBs existem em `assets/` mas **nunca são carregados**; o "holograma" são esferas douradas (`SphereGeometry`) + canvas 2D. | README / dossiê |
| Solver GPU, FBO ping-pong `RGBA32F`, EDP 4ª ordem, Velocity-Verlet | Solver **CPU** 113×113, equação de onda 2ª ordem, laplaciano de 4 pontos. | dossiê §2 |
| Pitch por **autocorrelação** | Pico de **FFT** com interpolação parabólica. | README / dossiê |
| **25 presets** (20–2000 Hz) | **13 presets** no código (110–1200 Hz); **24** no dossiê (`CYMATICS_PRESETS`, com campos ricos — `coefA/coefB`, `simetriaAgua`, `tensaoSuperficial` — que o código ignora). Três números diferentes. | README × dossiê × `CHLADNI_ATLAS` |
| **25.000** microgrãos (README) / **28.000** (comentários no código) | **`SAND_COUNT = 14000`** | README × `index.html` (~linhas 1048, 1154) |
| **4.000** partículas do AI DJ | **`PARTICLE_COUNT = 3500`** | README × `index.html` |
| Malha **160×160** | **`res = 112`** (malha 113×113) | comentário em `init()` × código |
| Faixa 20–2000 Hz | Slider manual vai até **1500 Hz**; presets até 1200 Hz; detecção de pitch começa em 45 Hz. | README × UI |

### 3.5 Um elogio necessário ao dossiê

O `dossie_tecnico.md` é o documento mais honesto do repo: ele registra explicitamente (§ "verificação crítica") que **apenas 174 Hz aparece diretamente medido em experimento** (Val Baker et al., 2024, placas hexagonais) e que as demais frequências Solfeggio são **calibração analítica, não empírica**. Essa honestidade deveria subir para o README — hoje o README vende os 25 presets como "científicos" sem essa ressalva.

---

## 4. Comparação 1 — Simulador digital (repo) × mesa física (guia)

### 4.1 O que o simulador cobre do guia

| Item do guia | Coberto pelo simulador? | Como |
|---|---|---|
| Padrões de Chladni (areia nas linhas nodais) | **Sim, bem** | Mesma fórmula do simulador do guia; grãos migram para os nós; 13 presets com nome do padrão e modo (m, n) no HUD. |
| Gerador de tom senoidal | **Sim** | Oscilador interno (qualquer Hz via slider/preset) — o equivalente digital do "app/site de tom" que o guia recomenda. |
| Água rasa / ondas de Faraday (protótipo 30–60 Hz) | **Parcial** | Mesa 1 simula água vibrando, mas a física é onda genérica (sem dispersão capilar e sem a regra de Faraday de oscilar a metade da frequência de excitação); presets começam em 110 Hz, fora da faixa 30–60 Hz do protótipo. |
| Varredura de frequências | **Parcial** | Slider manual 0–1500 Hz + presets; o guia varre 100–3.000 Hz na placa — o simulador não alcança 1500–3000 Hz. |
| Escolha de geometria / simetria | **Vai além do guia** | 9 matrizes sagradas como excitadores multi-ponto; o guia não tem equivalente (a mesa física tem 1 transdutor central). |
| Iluminação e apresentação | **Vai muito além** | Estúdio de luzes 3D, D-Pad, 33 raios com 12 coreografias, partículas, modo sessão — o guia trata a mesa como instrumento; o simulador já é também palco/exposição. |
| Som como entrada (voz, música) | **Vai além** | Mic, áudio do PC (YouTube/Spotify) e playlist — a mesa física precisaria de microfone + análise externa para isso. |

### 4.2 O que o simulador NÃO cobre — e só a mesa física dá

- **Construção**: materiais, preços no Brasil, passo a passo, fixação central da chapa, espessura (~1 mm), subwoofer 8″, amplificador 20–50 W, transdutor tátil — nada disso existe no repo (nem deveria: são mídias diferentes).
- **Calibração por placa real**: cada placa tem suas próprias frequências de ressonância (o guia e o dossiê concordam nisso). O atlas do simulador é genérico; só 174 Hz tem lastro empírico. Na mesa física, o usuário descobre as frequências *da placa dele* varrendo devagar — o simulador não ensina esse gesto.
- **O tato e o erro**: sal que voa, placa que esquenta, amplificador que clipa, vizinho que reclama — o simulador é o laboratório sem risco; a mesa é o instrumento com atrito real.
- **Segurança**: o guia tem seção própria (eletricidade, volume, vibração); o simulador não precisa dela, mas também não a referencia.
- **Faixa completa**: 20–100 Hz (água) e 1500–3000 Hz (placa fina) estão fora do alcance útil do simulador hoje.

### 4.3 Onde um complementa o outro (o uso certo dos dois juntos)

O guia já aponta a junção (seção "Onde os dois se encontram"): **usar o método para escolher o que tocar, e a mesa para mostrar**. O fluxo ideal:

1. **Ensaio no simulador** — testar uma frequência, ver o padrão previsto, ensaiar luz e enquadramento, sem gastar areia nem incomodar ninguém.
2. **Execução na mesa** — varrer devagar em torno da frequência ensaiada até a placa real "travar" a ressonância; anotar a frequência real daquela placa.
3. **Registro** — fotografar a figura real e comparar com a prevista; o desvio entre as duas é informação (é a assinatura da placa).

O simulador é o **laboratório de ensaio e a vitrine**; a mesa é o **instrumento**. Nenhum substitui o outro — e o repo ganharia muito se o `index.html` (ou o `inicializador.html`) linkasse o guia da mesa como "manual de construção" e o guia linkasse o simulador como "laboratório de ensaio". Hoje os dois vivem desconectados.

---

## 5. Comparação 2 — Simulador × framework da Música Transmórfica

Framework de referência (guia, seções TM·1–TM·5; Thiago/Albery Albuquerque, `musicatransmorfica.com`):

| Elemento do framework | O que é | Existe no simulador? |
|---|---|---|
| **`f = 340/λ`** — comprimento vira frequência | Toda aresta medida em metros vira frequência (ex.: viga de 5,3125 m → 64 Hz = Dó), transposta por oitavas até a faixa audível | **Não.** Nenhuma menção a 340 (só como preset de 340 Hz), nenhuma calculadora, nenhuma transposição por oitavas. |
| **Transferidor Harmônico** — duração vira ângulo | Semibreve = 360°; mínima 180°; semínima 90°; tercina de colcheia **30°** | **Não.** Nenhum ângulo rítmico, nenhum transferidor. |
| **Estrela de Bach** — ritmo desenha geometria | "Jesus, Alegria dos Homens" é quase só tercina de colcheia → 30° por nota → 12 notas fecham uma **estrela de 12 pontas**; a nota longa final desenha a **cauda** | **Não.** Não há estrela de 12 pontas em nenhum lugar (as matrizes sagradas têm 5, 6, 8 pontas — nunca 12 — e nenhuma nasce de ritmo). |
| **Linha = frequência, ângulo = ritmo** | O desenho é a partitura; a partitura é o desenho | **Não.** O simulador associa frequência→geometria nodal (Chladni), não ritmo→ângulo. |
| **Música Viva da Floresta** — canto vira forma | Cada espécie desenha uma forma própria pelo Transferidor | **Não.** |

**Veredito da comparação 2: o simulador implementa zero do framework transmórfico.** O que há de vizinho — e é só vizinhança — é:

- As **matrizes sagradas** são geometria decorativa/excitação, não o método: um pentagrama no simulador é um conjunto de pontos que injetam onda; no método, uma figura é uma partitura com durações.
- O modo **`auto_atlas`** (preset → matriz) é o *germe* da ideia "frequência escolhe geometria", mas a associação é arbitrária (tabela manual), não derivada de comprimentos ou ritmos.

**Por outro lado, a integração é viável sem reescrever nada** — os ganchos já existem (detalhes na melhoria M-04, §8):

- `SACRED_MATRICES` aceita qualquer conjunto de pontos → cabe uma matriz `estrela_bach_12` (12 nós em estrela + cauda) como excitador.
- O **Observatório 2D** (`drawSacredGeometryCanvas`) já desenha geometria passo a passo → cabe o desenho da estrela nota a nota (30° por passo, fechando na 12ª + cauda).
- O **oscilador interno** já toca qualquer frequência → cabe tocar a sequência de tons derivada dos ângulos de uma figura (o "método ao contrário" que o guia sugere na seção 06).
- O **Atlas** já é uma tabela frequência→padrão → cabe uma calculadora `f = 340/λ` com transposição por oitavas ao lado.

Em uma frase: **o simulador hoje é cimática genérica com geometria sagrada decorativa; falta a camada transmórfica que é justamente o diferencial do projeto do Markinhos.**

---

## 6. Pontos fortes e fracos

### 6.1 Pontos fortes (com evidência)

1. **Motor de áudio completo e bem resolvido** — 4 fontes, VU, ganho, low-pass, silentSink para Chrome, desligamento limpo (`stopEverything`). É o subsistema mais profissional do repo (`index.html`, ~1718–2040).
2. **Solver de água estável e barato** — o head do repo ("sem craquelado no beat") é real: excitação em velocidade (não em altura), `tanh` como soft-clip, PML radial, colapso para espelho plano em silêncio. Roda liso em CPU modesta.
3. **Areia de Chladni convincente** — a heurística de gradiente + jitter produz a figura se formando de modo legível; a matemática (`evalChladni`) é a mesma do guia.
4. **Matriz sagrada como excitação multi-ponto** — ideia original e funcional: geometria vira fonte sonora distribuída, não só enfeite. O modo `auto_atlas` amarra frequência e geometria.
5. **Cuidado de performance** — pixelRatio 1, throttle de HUD com cache, canvas 2D só com modal aberto, física parada em silêncio.
6. **Documentação extensa e, no dossiê, honesta** — o dossiê admite o limite empírico (só 174 Hz medido) e documenta o modelo físico pretendido com fontes.
7. **Existe um teste de fumaça** (`verify_new_master.cjs`, 7 screenshots + checagem de erros de console) — raro em projeto solo; é a semente de um CI.

### 6.2 Pontos fracos (com evidência)

1. **Docs >> código** — a tabela do §3.4: GLSL, GLB, GPU, autocorrelação, 25 presets, 25.000 grãos. Quem lê o README espera um app que não existe.
2. **Duas cópias do app + gerador desatualizado** — `index.html` × `cymatics_studio_master.html` (877 linhas) + `build_full_master.py` com HTML de 93 KB contra 138 KB do atual. Rodar o "builder" destrói trabalho.
3. **Tudo amarrado a `C:\Users\Pc\...`** — 4 scripts com caminhos Windows hardcoded; `inicializador.html` aponta para `localhost:8080/apps_historicos/` inexistente no repo. O projeto não é reproduzível em outra máquina.
4. **Zero persistência** — nada é salvo (matriz, luzes, presets, playlist). Fechou a aba, perdeu a sessão.
5. **Dependência total de CDN** — Three r128 (2021) + Tailwind Play + Google Fonts; sem internet ou com CDN fora, nada abre; sem fallback.
6. **Sem mobile/responsivo** — sidebar fixa de 360 px, nav fixa, painéis absolutos; em tela pequena a UI quebra. Sem atalhos de teclado, sem `aria`.
7. **"AI DJ" não é IA** — randomização de modos de raio; o nome promete o que não entrega.
8. **Mesa dupla é clone** — mesma geometria/material; as duas mesas não podem ter frequências diferentes.
9. **Números inconsistentes em 3 fontes** — presets 13/24/25, grãos 14.000/25.000/28.000, partículas 3.500/4.000, malha 112/160.
10. **Nada de Transmórfica** — ver §5. O diferencial do projeto do Markinhos não está no repo.

---

## 7. Bugs, inconsistências e dívidas técnicas

Severidade: 🔴 alta (quebra algo ou destrói trabalho) · 🟡 média (comportamento errado ou confuso) · 🟢 baixa (polimento).

| # | Sever. | Achado | Onde | Detalhe |
|---|---|---|---|---|
| B-01 | 🔴 | **O builder desatualizado sobrescreve o app atual** | `build_full_master.py`, linhas 2088–2097 | O HTML embutido tem 93.453 bytes; o `index.html` do repo tem 138.216. Rodar o script apaga ~45 KB de evolução (modal compacto, D-Pad, mesa dupla, cache-control). |
| B-02 | 🔴 | **Dois apps divergentes no repo** | `index.html` × `cymatics_studio_master.html` | 877 linhas diferentes; não está documentado qual é o canônico. Quem clona não sabe qual abrir. |
| B-03 | 🔴 | **Links quebrados no inicializador** | `inicializador.html` | 6 cards apontam para `http://localhost:8080/apps_historicos/*.html` — pasta inexistente no repo. Só funcionam no PC original com servidor local. |
| B-04 | 🟡 | **`PARAMS.stability` usado mas nunca definido** | `index.html`, 3 usos em `animate()` | `PARAMS` não tem `stability` → `(PARAMS.stability \|\| 0)` é sempre 0. O parâmetro existiu na UI e foi removido sem limpar os usos — `ds` e `ws` ficam travados em 0,985 / 0,24. |
| B-05 | 🟡 | **Contagem de grãos errada nos comentários** | `index.html` (~1154 e ~2770) | Comentários dizem "28.000 microgrãos"; `SAND_COUNT = 14000`. O `verify_new_master.cjs` repete "28.000 grãos". |
| B-06 | 🟡 | **Presets divergentes (13 / 24 / 25)** | `CHLADNI_ATLAS` × dossiê §6 × README | O código tem 13; o dossiê calibrou 24 (com `coefA/coefB` etc.); o README anuncia 25. Nenhum dos três é o mesmo conjunto. |
| B-07 | 🟡 | **Fallback de modo Chladni arbitrário** | `getChladniModeForHz`, ~linhas 797–806 | `m = floor(sqrt(f/45))`, `n = max(m+1, floor(sqrt(f/18)))` não segue a lei `f ∝ (m+2n)²` do dossiê. Frequências fora dos presets mostram modos sem vínculo físico. |
| B-08 | 🟡 | **Pitch por pico de FFT, não autocorrelação** | `animate()`, ~linhas 2640–2700 | O pico do espectro pode ser um harmônico, não a fundamental (ex.: voz/música rica em harmônicos); resolução de ~23 Hz por bin é pobre abaixo de 100 Hz. Docs dizem "autocorrelação". |
| B-09 | 🟡 | **Risco de realimentação acústica** | `ensureInternalOscillator` + `startStream` | O oscilador interno segue `effectiveHz` e toca no alto-falante por padrão ("Som Tom: ON"); com o microfone ligado, o tom volta pelo mic e realimenta a detecção. Não há mute automático ao ligar mic/áudio do PC. |
| B-10 | 🟡 | **Tempo fixo por frame** | `animate()`: `time += 0.015` | Animações (raios, partículas, `sin(time·25)` da placa) andam no ritmo do FPS, não do relógio — em máquina lenta tudo fica mais lento; o throttle de 18 ms agrava (~55 fps → tempo a 0,83× do real). |
| B-11 | 🟡 | **Mesa dupla é clone, não segunda mesa** | `init()`: `plateMesh2` compartilha geometria/material; `sandPoints2` compartilha `BufferGeometry` | As duas mesas mostram o mesmo deslocamento e os mesmos grãos. O recurso promete "mesa dupla" e entrega espelho. |
| B-12 | 🟡 | **JSON × JS divergentes (fonte dupla das matrizes)** | `assets/sacred_vibration_nodes.json` × `SACRED_MATRICES` | O JSON não é carregado em runtime; o JS é uma cópia manual — e já divergiu (ex.: Triquetra com `z` de sinal trocado entre JSON e JS). |
| B-13 | 🟡 | **Assets mortos (~455 KB)** | `assets/*.glb` | 4 GLBs nunca carregados (zero referências nos HTMLs). Ou vira holograma 3D real, ou sai do repo. |
| B-14 | 🟢 | **`createObjectURL` sem `revokeObjectURL`** | `setupUI`, upload de áudio | Cada arquivo da playlist vaza uma URL de blob; irrelevante em sessão curta, mas é vazamento. |
| B-15 | 🟢 | **`innerHTML` com nome de arquivo** | `renderPlaylist()` | `track.name` (nome de arquivo local) vai para `innerHTML` sem sanitização — superfície pequena de XSS via nome de arquivo malicioso. |
| B-16 | 🟢 | **Slider manual limitado a 1500 Hz** | `#input-freq-manual` (`max="1500"`) | O guia varre 100–3.000 Hz na placa; o README promete 20–2000 Hz. A UI não deixa chegar lá. |
| B-17 | 🟢 | **Sem fallback se o CDN falhar** | `<head>` do `index.html` | Se `cdnjs`/`tailwind`/`fonts` estiver fora, a página abre quebrada (ou nem abre) sem mensagem. |
| B-18 | 🟢 | **Sem persistência de estado** | todo o app | Matriz, luzes, raios, volume, playlist — tudo se perde ao fechar. Não há `localStorage` em lugar nenhum. |
| B-19 | 🟢 | **Duplicação de conexão do analyser** | `playTrack()` | `analyser` já vai para o `silentSink`; `playTrack` conecta também `analyser → gainNode → destination` — funciona (ganho 1,0), mas o grafo fica com dois caminhos e o `gainNode` só existe para isso. |
| B-20 | 🟢 | **Sem LICENSE** | raiz do repo | Repo público sem licença = ninguém pode legalmente reutilizar. |

---

## 8. Melhorias priorizadas

### 8.1 Ganhos rápidos (horas, sem reescrever nada)

**M-01 — Congelar o builder e eleger um app canônico** 🔴
- *O quê:* renomear `build_full_master.py` para `build_full_master.py.LEGADO` (ou apagar, após salvar o conteúdo), apagar `cymatics_studio_master.html` do repo (manter cópia em backup local), e escrever no README: "o app é `index.html`".
- *Onde:* raiz do repo + `README.md`.
- *Por quê:* B-01/B-02 — hoje um comando destrói ~45 KB de trabalho e ninguém sabe qual arquivo abrir. É o risco nº 1 do projeto.

**M-02 — Unificar os números (uma fonte de verdade)**
- *O quê:* corrigir README, resumo e comentários para os valores reais do código (13 presets, 14.000 grãos, 3.500 partículas, malha 112) **ou** importar os 24 presets do dossiê para o `CHLADNI_ATLAS` (com `coefA/coefB`) e ajustar os textos para 24. Decidir um número e usá-lo em todos os lugares.
- *Onde:* `README.md`, `RESUMO_EXECUTIVO_*.md`, `index.html` (`CHLADNI_ATLAS`, comentários de areia), `verify_new_master.cjs`.
- *Por quê:* B-05/B-06 — três fontes com três números destroem a credibilidade da documentação, que é um dos ativos do projeto.

**M-03 — Tirar os caminhos `C:\Users\Pc` dos scripts**
- *O quê:* trocar os destinos hardcoded por caminhos relativos ao script (`os.path.join(os.path.dirname(__file__), ...)`) em `build_full_master.py`, `fix_visual_feedback.py`, `generate_blender_assets.py`, `generate_sacred_vibration_matrix.py` e `verify_new_master.cjs`; documentar como servir o app (`python -m http.server 8080` na raiz).
- *Onde:* os 5 scripts + `README.md`.
- *Por quê:* B-03 — hoje o projeto só roda no PC original; qualquer outra pessoa (ou o próprio Markinhos em outra máquina) não consegue reproduzir.

**M-04 — Integrar a Música Transmórfica (o diferencial)** ⭐
- *O quê (em 3 passos, do menor ao maior):*
  1. **Calculadora `f = 340/λ` no Atlas** — campo "comprimento (m)" → frequência + nota + transposição por oitavas até 100–3.000 Hz, com botão "testar no oscilador". É a calculadora que já existe no guia (seção TM·2), transplantada para o simulador.
  2. **Matriz `estrela_bach_12`** em `SACRED_MATRICES` — 12 nós em estrela + cauda, como excitador da água; preset "Bach 12 pontas" no Atlas.
  3. **Modo Estrela de Bach no Observatório 2D** — tocar uma sequência de 12 tercinas (30° por passo) desenhando a estrela nota a nota e fechando com a cauda; e o inverso (guia §06): desenhar uma figura → ler ângulos → converter em durações pelo Transferidor → tocar a sequência na placa.
- *Onde:* `index.html` — `CHLADNI_ATLAS`, `SACRED_MATRICES`, `drawSacredGeometryCanvas()`, gaveta 3 (Atlas).
- *Por quê:* §5 — é o que falta para o simulador deixar de ser "cimática genérica" e virar o instrumento do projeto do Markinhos. Todos os ganchos já existem; nenhum exige reescrever o solver.

**M-05 — Corrigir `PARAMS.stability` (definir ou remover)**
- *O quê:* ou recolocar o slider de estabilidade na gaveta 4 (Física da Mesa) com `stability: 0` no `PARAMS`, ou apagar os 3 usos de `PARAMS.stability` em `animate()` e fixar `ds = 0.985`, `ws = 0.24`.
- *Onde:* `index.html`, `PARAMS` + `animate()`.
- *Por quê:* B-04 — parâmetro morto que sugere um controle que não existe.

**M-06 — Mutar o oscilador ao ligar mic/áudio do PC**
- *O quê:* em `startStream()`, chamar `fadeInternalSound(0)` e marcar o botão "Som Tom" como OFF (ou pausar o seguimento de `effectiveHz` enquanto houver stream ativo).
- *Onde:* `index.html`, `startStream()` / `animate()`.
- *Por quê:* B-09 — evita a realimentação acústica oscilador → alto-falante → microfone, que hoje é o comportamento padrão.

**M-07 — Tirar o hotspot dos grãos (pré-calcular o campo)**
- *O quê:* em vez de 3 `evalChladni` por grão por frame, pré-calcular o campo `|u|` e seu gradiente numa grade (ex.: 128×128) sempre que `(m, n, sign)` mudar, e interpolar bilinearmente em `updateSandPhysics()`. Alternativa menor: usar o gradiente analítico (derivadas de cosseno) em vez de diferenças finitas — corta 1/3 das chamadas.
- *Onde:* `index.html`, `updateSandPhysics()` + `getChladniModeForHz()`.
- *Por quê:* §2.5 — ~168 mil cossenos/frame é o maior custo de CPU do app; com o campo pré-calculado, 14.000 grãos viram leitura de tabela.

**M-08 — Slider de frequência até 3000 Hz + presets até 2000 Hz**
- *O quê:* `max="3000"` no `#input-freq-manual`; incluir os presets do dossiê até 2000 Hz (ver M-02); ajustar `getChladniModeForHz` para cobrir a faixa.
- *Onde:* `index.html`, gaveta 3 + `CHLADNI_ATLAS`.
- *Por quê:* B-16 — alinha a UI com a faixa do guia (100–3.000 Hz) e com a promessa do README (20–2000 Hz).

**M-09 — Salvar o estado (localStorage) + corrigir os pequenos vazamentos**
- *O quê:* persistir matriz ativa, escala sagrada, luzes (cor/posição/intensidade), `rayCount`/modos, ganho e volume; restaurar em `init()`. Aproveitar e dar `revokeObjectURL` ao trocar de faixa e sanitizar `track.name` (usar `textContent`).
- *Onde:* `index.html`, `init()`, `setupUI()`, `renderPlaylist()`, `playTrack()`.
- *Por quê:* B-14/B-15/B-18 — sessão que sobrevive ao fechar a aba; higiene básica.

**M-10 — Honestidade nos textos (docs e UI)**
- *O quê:* no README, trocar "25 presets científicos" por "13 presets (24 calibrados no dossiê — ver M-02)"; anotar que só 174 Hz tem medida empírica (dossiê); renomear "AI DJ" para "DJ automático"; corrigir "28.000 grãos" para 14.000; remover "shaders GLSL customizados" e "modelos GLB" até que existam de fato (ou implementar — ver M-13/M-14).
- *Onde:* `README.md`, `RESUMO_EXECUTIVO_*.md`, `index.html` (botão AI DJ, comentários).
- *Por quê:* §3.4 — a documentação é um ativo; hoje ela promete o que o código não entrega.

### 8.2 Projetos maiores (dias–semanas)

**M-11 — Vendorizar dependências e tirar o Tailwind Play do caminho**
- *O quê:* baixar `three r128` (ou subir para uma versão com módulos + `importmap`) para `vendor/` e servir localmente; trocar o Tailwind Play CDN por CSS compilado (ou por CSS próprio — o app usa poucas classes utilitárias de layout). Adicionar mensagem de erro amigável se o `THREE` não carregar.
- *Por quê:* B-17 — o app passa a abrir offline e sem depender de 3 CDNs; é pré-requisito para qualquer uso em exposição/estúdio sem internet.

**M-12 — Fonte única das matrizes sagradas (JSON carregado em runtime)**
- *O quê:* apagar o `SACRED_MATRICES` hardcoded e carregar `assets/sacred_vibration_nodes.json` via `fetch` em `init()` (com fallback embutido se o fetch falhar). O gerador Blender passa a ser a única fonte.
- *Onde:* `index.html` (`SACRED_MATRICES`, `init()`), `generate_sacred_vibration_matrix.py`.
- *Por quê:* B-12 — elimina a divergência JSON × JS (a Triquetra já divergiu) e faz o pipeline Blender → app funcionar de verdade.

**M-13 — Ligar os GLBs (holograma 3D real) ou remover os assets**
- *O quê:* carregar `merkabah_hologram.glb` / `sacred_seed_hologram.glb` com `GLTFLoader` no lugar das esferas douradas do holograma, e a bacia `cymascope_basin.glb` como aro opcional da mesa; ou apagar `assets/*.glb` do repo.
- *Onde:* `index.html` (`updateSacredHologram()`), `assets/`.
- *Por quê:* B-13 — hoje são 455 KB mortos; o dossiê e o README vendem esses modelos como parte do app.

**M-14 — Solver em GPU de verdade (cumprir o que o dossiê promete)**
- *O quê:* reescrever a água como FBO ping-pong em `RGBA32F` com a dispersão capilar-gravitacional real (`ω² = gk + σk³/ρ`), PML com `γ` físico e Velocity-Verlet — exatamente o modelo do dossiê §2 — mantendo o solver CPU como fallback. Isso destrava malha maior (256×256) e acoplamento com os presets calibrados (`coefA/coefB`, `tensaoSuperficial`, `amortecimentoIdeal`).
- *Onde:* `index.html` (novo módulo de solver; exige shaders GLSL — o que também resolve a promessa de "shaders customizados").
- *Por quê:* é o maior salto de fidelidade física do projeto; mas só vale depois de M-01/M-02/M-11, senão o código novo nasce sobre a bagunça atual.

**M-15 — Duas mesas independentes**
- *O quê:* dar a `plateMesh2` sua própria geometria e seus próprios `hField/vField` (ou um segundo solver com frequência própria), para a "mesa dupla" comparar duas frequências lado a lado.
- *Onde:* `index.html`, `init()`, `animate()`, `applyDualMesaLayout()`.
- *Por quê:* B-11 — hoje a mesa dupla é um espelho; duas frequências lado a lado seriam um recurso real de comparação (ex.: 174 Hz vs 528 Hz).

**M-16 — CI com o teste que já existe + responsivo**
- *O quê:* GitHub Actions rodando `verify_new_master.cjs` (adaptado para caminhos relativos e Chrome do runner) a cada push; e uma passada de responsividade (sidebar colapsável, nav adaptativa) + atalhos de teclado (espaço = play/pause, 1/2/3 = mesas).
- *Onde:* `.github/workflows/`, `verify_new_master.cjs`, CSS do `index.html`.
- *Por quê:* o teste já existe e é bom — falta só rodá-lo automaticamente; e o app hoje não cabe numa tela de notebook pequeno, quanto mais num celular.

### 8.3 Ordem sugerida de execução

1. **Semana 1 (estabilizar):** M-01 → M-03 → M-02 → M-10 — o repo fica seguro, reproduzível e honesto.
2. **Semana 2 (o diferencial):** M-04 — a camada transmórfica, que é o motivo do projeto existir.
3. **Semana 3 (qualidade):** M-05 → M-09 — estabilidade, performance dos grãos, persistência.
4. **Depois (fidelidade):** M-11 → M-12 → M-13 → M-15 → M-14 → M-16.

---

## 9. Apêndice — mapa de leitura (para quem for mexer no código)

| Para entender… | Ler |
|---|---|
| O que o usuário vê | `index.html` linhas ~1–400 (HTML: nav, HUD, sidebar com 6 gavetas, modais) |
| Presets e matemática de Chladni | `CHLADNI_ATLAS`, `getChladniModeForHz`, `evalChladni` (~782–814) |
| Geometria sagrada | `SACRED_MATRICES` (~822–1011) |
| Estado global e Three.js | `init()` (~1118–1160), `PARAMS` (~1090–1115) |
| Areia | `initSandParticles()` + `updateSandPhysics()` (~1166–1245) |
| Luzes e D-Pad | `addLight()`, `syncActiveLightUI()`, `moveActiveLightDpad()` (~1305–1345, ~2400–2430) |
| Observatório 2D e holograma | `drawSacredGeometryCanvas()`, `updateSacredHologram()` (~1348–1560) |
| Raios | `updateRayLights()`, `updateRayPositions()` (~1560–1690) |
| Áudio | `initAudio()`, `startStream()`, `playTrack()`, `stopEverything()` (~1718–2040) |
| UI (toda a fiação) | `setupUI()` (~2057–2540) |
| Loop principal, pitch, solver de água, fusão | `animate()` (~2590–2985) |
| O app antigo (para diff) | `cymatics_studio_master.html` — difere sobretudo no modal do estúdio |
| O gerador (legado, desatualizado) | `build_full_master.py` — HTML embutido de 93 KB |
| O teste de fumaça | `verify_new_master.cjs` — 7 screenshots, checa erros de console |

**Verificações feitas nesta análise (reproduzíveis):** `grep` por `ShaderMaterial|GLSL|GLTFLoader|.glb|localStorage` nos dois HTMLs = zero ocorrências; `grep assets/` nos HTMLs = zero; contagem de presets no código = 13 (`{ hz:`); `SAND_COUNT = 14000`, `PARTICLE_COUNT = 3500`, `res = 112`; `PARAMS` não contém `stability` (3 usos); comparação do HTML embutido no builder (93.453 bytes) com `index.html` (138.216 bytes) = diferentes; diff `index.html` × `cymatics_studio_master.html` = 877 linhas; fórmula `evalChladni` idêntica em espírito à do guia da mesa (sinal ±1).
