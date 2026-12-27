![CruxLab Logo](docs/assets/appicon.png)

# CruxLab

**Native Linux Planetary, Lunar, and Solar Image Processing Suite in Pure Rust**

[English](#english) | [Portugues (Brasil)](#portugues-brasil)

[Official Website](https://matheuswolfpaula-pixel.github.io/CruxLab/) | [Releases (.deb)](https://github.com/matheuswolfpaula-pixel/CruxLab/releases) | [CruxCap (Capture)](https://github.com/matheuswolfpaula-pixel/CruxCap) | [Discord](https://discord.gg/DjFygE5utY) | [Instagram (@ob.asdg)](https://www.instagram.com/ob.asdg/)

---

## English

**CruxLab** is an open-source, native Linux Solar System image processing suite written in pure Rust (`eframe`/`egui` + `wgpu`). Built as the companion processing suite to [CruxCap](https://github.com/matheuswolfpaula-pixel/CruxCap), it unifies pre-processing, multi-point alignment stacking, deconvolution, wavelet sharpening, mosaics, animations, WinJUPOS video splitting, and planetary derotation in a single fast Linux application.

### Screenshots

| 1. Prepare (Pre-Processing) | 2. Stack (Alignment & Stacking) |
| :---: | :---: |
| ![CruxLab Prepare](docs/assets/shot_prepare.png) | ![CruxLab Stack](docs/assets/shot_stack.png) |

| 3. Enhance (Deconvolution & Wavelets) | Night Vision / Advanced Suites |
| :---: | :---: |
| ![CruxLab Enhance](docs/assets/shot_enhance.png) | ![CruxLab Night Vision](docs/assets/shot_night_vision.png) |

### Core Pipeline (Single-Pass Linear Workflow)

Frames move in memory from **Prepare -> Stack -> Enhance** in linear 32-bit float precision without writing giant intermediate files or double-blurring fine detail.

1. **Prepare (Pre-Processing & Calibration)**
   - Native memory-mapped `.SER` and uncompressed RIFF/OpenDML `.AVI` reader plus image sequences (optional `ffmpeg` pipe for compressed video).
   - Linear Dark, Flat, and Dark-Flat calibration and debayering (Bilinear preview, MHC/PPG final).
   - Planet/Terminator centering, crop/offset, overexposed/cloud rejection, quality pre-sorting, and compliant `.SER` (`LUCAM-RECORDER`) export.

2. **Stack (Alignment & Stacking)**
   - `Planet` (COG) and `Surface` (FFT Anchor Box) stabilization.
   - `Laplace` and `Gradient` quality estimators with `Noise Robust` smoothing and interactive quality graph.
   - `Global Only` and `MAP` (auto/manual alignment point grid with feathered blending), multi-percentage stacks, `Normalize Stack`, `Drizzle` (1.5x / 3x), and `Stack Diagnostics`.

3. **Enhance (Sharpening, Tone & Solar H-Alpha)**
   - Non-destructive linear pipeline: RGB Align -> RGB Balance -> Richardson-Lucy Deconvolution (Gaussian/Airy PSF + Deringing) -> 6-Layer Wavelets (Dyadic/Linear/Linked) -> Multiscale Unsharp Mask -> Luminance CLAHE -> Bilateral/Fast NLM Denoise -> Tone/Histogram/RGB Curves -> Shadow Chroma Suppression.
   - Limb Anti-Ringing, Solar H-alpha disc/prominence masks (`Invert Disc Only` and false-color LUTs), Highlight Clipping overlay, Undo/Redo, Snapshots A-D, Before/After split, JSON presets, and 16-bit TIFF export.

### Advanced Suites

- **Projects & Batch Pipeline:** Versioned `.cruxlab` projects with autosave recovery, missing-media relink, Pipeline Profiles, and end-to-end `Auto-Process Night` batch queue.
- **Mosaic Studio:** Multi-panel lunar and solar stitching via windowed FFT phase correlation, loop-closure graph optimization, `Gain + Offset` photometric equalization, and mask-aware Laplacian Pyramid blending.
- **Animation & Technical Cards:** Chronological WinJUPOS sorting, COG/FFT alignment, anti-flicker equalization, pure-Rust APNG/GIF export (plus optional `ffmpeg` WebP/MP4), and customizable technical cards.
- **WinJUPOS Video Splitter & Planetary Derotation:** Lossless `.SER` time-window splitting with exact midpoint UTC filenames and analytical oblate-sphere planetary derotation (Jupiter Sys I/II/III, Mars, Saturn, Custom).
- **Observatory Ergonomics:** Dark Observatory theme, Red Night Vision mode (`N`), English / Brazilian Portuguese / Japanese UI, WinJUPOS timestamp preservation, and built-in GitHub `.deb` auto-updater.

### Pure-Rust Architecture

- GPU acceleration via `wgpu` (WGSL compute shaders) with automatic multi-core `rayon` CPU fallback.
- Pure-Rust TLS (`rustls`), FFT (`rustfft`), memory mapping (`memmap2`), and image/FITS/APNG/GIF codecs.
- **Zero C camera/imaging system dependencies** (`libusb`, `indi-bin`, `libgphoto2`, `cfitsio`, `openssl-sys`, and OpenCV are not required).
- `ffmpeg` is strictly optional and auto-detected on `PATH` for compressed video input and MP4/WebP animation export.

### Installation (Ubuntu / Debian / Pop!_OS)

Download the latest `.deb` package from [Releases](https://github.com/matheuswolfpaula-pixel/CruxLab/releases) and install it:

```bash
sudo apt install ./cruxlab_1.0.0_amd64.deb
```

Optional (`ffmpeg` for compressed video import and MP4/WebP animations):

```bash
sudo apt install ffmpeg
```

### Building from Source

```bash
git clone [https://github.com/matheuswolfpaula-pixel/CruxLab.git](https://github.com/matheuswolfpaula-pixel/CruxLab.git)
cd CruxLab
cargo build --release
cargo test
```

### CLI Handoff

```bash
cruxlab /path/to/jupiter.ser
cruxlab /path/to/stacked_moon.tif
cruxlab /path/to/session.cruxlab
```

### Support & Community

Maintained by **Matheus de Paula Wolf** and **Observatorio Astronomico Sao Domingos de Gusmao (@ob.asdg)**.

- **PayPal Support:** https://www.paypal.com/qrcodes/p2pqrc/JADQELPZWRH9G
- **Discord:** https://discord.gg/DjFygE5utY
- **Instagram:** https://www.instagram.com/ob.asdg/

---

## Portugues (Brasil)

O **CruxLab** e uma suite open-source nativa para Linux dedicada ao processamento de imagens planetarias, lunares e solares, escrita em Rust puro (`eframe`/`egui` + `wgpu`). Criado como parceiro de processamento do [CruxCap](https://github.com/matheuswolfpaula-pixel/CruxCap), ele reune pre-processamento, empilhamento multiponto, deconvolucao, wavelets, mosaicos, animacoes, divisor de video WinJUPOS e derrotacao planetaria em um unico aplicativo rapido e sem dependencias pesadas.

### Capturas de Tela

| 1. Prepare (Pre-Processamento) | 2. Stack (Alinhamento e Empilhamento) |
| :---: | :---: |
| ![CruxLab Prepare](docs/assets/shot_prepare.png) | ![CruxLab Stack](docs/assets/shot_stack.png) |

| 3. Enhance (Deconvolucao e Wavelets) | Visao Noturna / Suites Avancadas |
| :---: | :---: |
| ![CruxLab Enhance](docs/assets/shot_enhance.png) | ![CruxLab Visao Noturna](docs/assets/shot_night_vision.png) |

### Fluxo Principal (Pipeline Linear em Passagem Unica)

Os quadros passam em memoria de **Prepare -> Stack -> Enhance** em ponto flutuante linear de 32 bits, sem gerar arquivos intermediarios gigantes e sem perder microdetalhes por dupla interpolacao.

1. **Prepare (Pre-Processamento e Calibracao)**
   - Leitura nativa em memoria de `.SER`, `.AVI` sem compressao (RIFF/OpenDML) e sequencias de imagens (com pipe opcional do `ffmpeg` para videos comprimidos).
   - Calibracao linear Dark, Flat e Dark-Flat e debayer (Bilinear na previa, MHC/PPG na saida final).
   - Centralizacao de Planeta/Terminador, recorte/offset, rejeicao de nuvens/superexposicao, pre-ordenacao por qualidade e exportacao `.SER` padrao (`LUCAM-RECORDER`).

2. **Stack (Alinhamento e Empilhamento)**
   - Estabilizacao `Planet` (centro de gravidade) e `Surface` (ancora FFT).
   - Estimadores de qualidade `Laplace` e `Gradient` com suavizacao `Noise Robust` e grafico interativo.
   - Modos `Global Only` e `MAP` (grade automatica ou manual de pontos de alinhamento com mesclagem suavizada), multiplos percentuais de empilhamento, `Normalize Stack`, `Drizzle` (1.5x / 3x) e painel `Stack Diagnostics`.

3. **Enhance (Nitidez, Tom e Solar H-Alfa)**
   - Pipeline linear nao destrutivo: Alinhamento RGB -> Balanco RGB -> Deconvolucao Richardson-Lucy (PSF Gaussiana/Airy + Deringing) -> Wavelets de 6 camadas (Diadico/Linear/Vinculado) -> Mascara de Nitidez Multiescala -> CLAHE de Luminancia -> Denoise Bilateral/Fast NLM -> Histograma e Curvas RGB -> Supressao de Croma em Sombras.
   - Anti-Ringing de limbo, modo Solar H-alfa com mascaras de disco/proeminencias (`Invert Disc Only` e paletas falsas), alerta de estourado, Desfazer/Refazer, Snapshots A-D, comparacao Antes/Depois, presets JSON e exportacao TIFF 16 bits.

### Suites Avancadas

- **Projetos e Pipeline em Lote:** Projetos `.cruxlab` versionados com recuperacao automatica, relink de midia movida, Perfis de Pipeline e fila `Auto-Process Night`.
- **Estudio de Mosaico:** Montagem de mosaicos lunares e solares por correlacao de fase FFT, otimizacao em grafo, equalizacao fotometrica `Gain + Offset` e mesclagem por Piramide Laplaciana.
- **Animacoes e Cartoes Tecnicos:** Ordenacao cronologica WinJUPOS, alinhamento COG/FFT, equalizacao anti-flicker, exportacao APNG/GIF em Rust puro (mais MP4/WebP via `ffmpeg` opcional) e cartoes tecnicos com perfil salvo de equipamento.
- **Divisor de Video WinJUPOS e Derrotacao Planetaria:** Divisao sem perdas de `.SER` com nomes WinJUPOS no ponto medio UTC exato e derrotacao planetaria analitica (Jupiter Sys I/II/III, Marte, Saturno e Custom).
- **Ergonomia de Observatorio:** Tema escuro alinhado ao CruxCap, modo Visao Noturna Vermelha (`N`), traducao completa em Ingles, Portugues (BR) e Japones, preservacao de timestamps WinJUPOS e atualizador automatico via GitHub Releases.

### Arquitetura 100% Rust

- Aceleracao por GPU via `wgpu` (compute shaders WGSL) com fallback automatico multi-core em CPU via `rayon`.
- TLS puro em Rust (`rustls`), FFT (`rustfft`), mapeamento em memoria (`memmap2`) e codecs nativos.
- **Zero dependencias C de hardware ou imagem** (nao exige `libusb`, `indi-bin`, `libgphoto2`, `cfitsio`, `openssl-sys` ou OpenCV).
- `ffmpeg` e estritamente opcional e detectado no `PATH` apenas para videos comprimidos e animacoes MP4/WebP.

### Instalacao (Ubuntu / Debian / Pop!_OS)

Baixe o pacote `.deb` mais recente em [Releases](https://github.com/matheuswolfpaula-pixel/CruxLab/releases) e instale com:

```bash
sudo apt install ./cruxlab_1.0.0_amd64.deb
```

Opcional (`ffmpeg` para importar videos comprimidos e exportar animacoes MP4/WebP):

```bash
sudo apt install ffmpeg
```

### Compilando do Codigo-Fonte

```bash
git clone [https://github.com/matheuswolfpaula-pixel/CruxLab.git](https://github.com/matheuswolfpaula-pixel/CruxLab.git)
cd CruxLab
cargo build --release
cargo test
```

### Abertura via Terminal (CLI)

```bash
cruxlab /caminho/para/jupiter.ser
cruxlab /caminho/para/lua_empilhada.tif
cruxlab /caminho/para/sessao.cruxlab
```

### Apoio e Comunidade

Desenvolvido e mantido por **Matheus de Paula Wolf** e **Observatorio Astronomico Sao Domingos de Gusmao (@ob.asdg)**.

- **Apoiar via PayPal:** https://www.paypal.com/qrcodes/p2pqrc/JADQELPZWRH9G
- **Discord:** https://discord.gg/DjFygE5utY
- **Instagram:** https://www.instagram.com/ob.asdg/
