<p align="center">
  <img src="assets/banner.png" alt="KocoMotion Studio Pro — GPU-Accelerated Still-Image Animation" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/miguelperezvanegas/KocoMotion-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/miguelperezvanegas/KocoMotion-releases?display_name=tag&style=for-the-badge&color=ea580c&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/miguelperezvanegas/KocoMotion-releases/releases">
    <img src="https://img.shields.io/github/downloads/miguelperezvanegas/KocoMotion-releases/total?style=for-the-badge&color=f59e0b&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Engine-Rust%20%2B%20DirectX%2012-18181b?style=for-the-badge&logo=rust&logoColor=f59e0b" alt="Rust + DirectX 12" />
  <a href="https://kocomotion-studio.web.app">
    <img src="https://img.shields.io/badge/Website-kocomotion--studio.web.app-e11d48?style=for-the-badge" alt="Official Website" />
  </a>
</p>

<p align="center">
  <strong>Bring still images to life with real-time DirectX 12 GPU motion, organic physics, layered timeline keyframes, and lossless video export.</strong>
</p>

<p align="center">
  <a href="https://github.com/miguelperezvanegas/KocoMotion-releases/releases/latest"><strong>⬇ Download Latest for Windows (x64)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://kocomotion-studio.web.app"><strong>🌐 Official Website</strong></a>
  &nbsp;·&nbsp;
  <a href="#español"><strong>🇪🇸 Leer en Español</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/miguelperezvanegas/KocoMotion-releases/issues/new/choose"><strong>💬 Report Bug / Suggest Feature</strong></a>
</p>

---

## What is KocoMotion Studio Pro?

**KocoMotion Studio Pro** is a native Windows desktop animation suite written in **Rust** and powered by **DirectX 12 (`wgpu`)**. Turn photographs, digital illustrations, and 3D renders (PNG, JPEG, WebP) into living scenes with directional water streams, wind-driven trees and foliage, volumetric fire and rays, animated text materials, Z-plane layer extraction, and a layered keyframe timeline — then export crisp loops ready for video editors or social media.

> **Language note:** The initial `v0.1.0` desktop interface is in **Spanish**. Full **English** and **Portuguese** UI support is planned for **`v0.2.0`**.

---

## Core Capabilities

| Area | What's Included |
| :--- | :--- |
| **DirectX 12 GPU Engine** | Real-time ping-pong GPU composition with adaptive preview modes (*Normal* and *Ligera al reproducir*) so high-resolution artwork stays fluid while editing. |
| **50 Effects in 13 Categories** | **Water** (ripples, cascades, linear flow, caustics, bubbles), **Vegetation** (anchored pine/broadleaf trees, swaying grass, foliage wind), **Deformations** (bend, stretch, rotate, circular/radial flow, swirl, cloth waves), **Fire & Heat** (fireplace flames, heat distortion, embers), **Weather & Atmosphere** (rain, snow, drifting fog, soft clouds, surface steam, falling leaves/petals), **Lighting** (volumetric god rays, shine, directional 2D rim light), **Night Sky** (twinkling stars, shooting stars, moon & clouds), **Fantasy** (aurora borealis, light portal), **Surfaces** (raindrops on glass, cobweb), **Animated Objects** (flying birds & butterflies), **Depth of Field** & **3D Parallax Camera**. |
| **Layered Timeline & Keyframes** | Dedicated **Composición** and **Animación** modes, clip interval moving & trimming with speed preservation, draggable opacity/blend keyframes, frame-snapped editing, and full Undo/Redo history. |
| **Layer Extraction & Studio Assets** | Separate foreground subjects onto independent Z-planes, paint precision visibility masks, place custom animated sprite emitters, and style animated text materials (**Fire, Water, Electric, Sand, Smoke, Snow**). |
| **Pro FFmpeg Export Pipeline** | Export seamless loops in **MP4 (H.264)**, two-pass high-palette **GIF**, lightweight animated **WebP**, or **MOV ProRes 4444** with soft alpha transparency, plus editable `.kocomotion` project files. |

---

## Quick Installation (Windows 10 / 11, 64-bit)

1. Download **`KocoMotion-Setup-*-x64-*.exe`** from the [**Latest Release**](https://github.com/miguelperezvanegas/KocoMotion-releases/releases/latest).
2. Run the installer with an active Internet connection. It installs cleanly for your user account (no administrator privileges required), automatically downloads **FFmpeg Essentials (~34 MB)** from GitHub / Gyan.dev, verifies its **SHA-256** hash, and places it alongside KocoMotion.
3. Launch **KocoMotion Studio Pro** from the Windows Start menu.

### Verify Download Integrity (SHA-256)

Every release ships with an official `SHA256.txt` file. You can verify the installer in PowerShell before running it:

```powershell
Get-FileHash .\KocoMotion-Setup-*.exe -Algorithm SHA256
```

Compare the output hash with the value published in `SHA256.txt` on the release page.

> **Windows SmartScreen note:** Early `v0.1.0` builds are not commercially code-signed yet, so Windows SmartScreen may show an *"Unknown publisher"* warning. After verifying the SHA-256 hash above, click **More info → Run anyway** to proceed.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **Graphics:** DirectX 12 capable GPU *(check your active adapter inside the app via **Ayuda → Especificaciones**)*
- **Storage:** ~180 MB free disk space (including FFmpeg export component)
- **Network:** Internet connection during first installation to download & verify FFmpeg *(offline installation is also supported if the verified FFmpeg archive is placed next to the installer)*

---

## Roadmap

- **`v0.1.x` (Current):** Desktop stability, app icon & Windows polish, starter demo scenes, and community bug fixes.
- **`v0.2.0`:** Full **English, Spanish, and Portuguese** desktop UI localization, easing curves & expanded keyframeable parameters in the native timeline engine.
- **Future:** Optional cloud project sync across Windows PCs/laptops and code-signed Windows distribution.

---

## Feedback, Bugs & Feature Requests

Your feedback directly shapes KocoMotion Studio Pro:
- 🐛 Found a bug? [**Open a Bug Report**](https://github.com/miguelperezvanegas/KocoMotion-releases/issues/new?template=bug_report.md)
- 💡 Have an idea or effect request? [**Submit a Feature Request**](https://github.com/miguelperezvanegas/KocoMotion-releases/issues/new?template=feature_request.md)

---

## Distribution & Third-Party Notices

This repository hosts the official public binary releases of **KocoMotion Studio Pro**. The `v0.1.0` desktop builds are provided free for evaluation and creative use; source code remains proprietary (All Rights Reserved). All open-source dependency and FFmpeg (GPLv3) notices are installed alongside the application in the `Licencias\` folder.

---

<a id="español"></a>

## 🇪🇸 Español — KocoMotion Studio Pro

**KocoMotion Studio Pro** es una suite nativa de animación para Windows creada en **Rust** y acelerada por **DirectX 12 (`wgpu`)**. Convierte fotografías, ilustraciones digitales y renders 3D (PNG, JPEG, WebP) en escenas vivas en tiempo real y expórtalas en video listo para edición o redes sociales.

### Capacidades Principales

- **Motor GPU DirectX 12 en tiempo real:** composición acelerada por hardware con modos de vista previa (*Normal* y *Ligera al reproducir*) para mantener fluidez incluso en imágenes de alta resolución.
- **50 efectos en 13 categorías:** agua y cascadas, árboles y hierba al viento, deformaciones orgánicas y telas, fuego y brasas, lluvia/nieve/niebla/nubes, rayos volumétricos y luz de contorno 2D, cielo nocturno, aurora boreal, gotas en cristal, aves/mariposas, profundidad de campo y cámara Parallax 3D.
- **Línea de tiempo por capas con fotogramas clave:** modos *Composición* y *Animación*, recorte y desplazamiento de intervalos, fotogramas clave arrastrables de opacidad/mezcla y deshacer/rehacer completo.
- **Extracción de capas y Studio:** separa elementos en planos Z independientes, pinta máscaras de visibilidad, añade emisores de partículas personalizadas y textos con materiales animados (fuego, agua, eléctrico, arena, humo y nieve).
- **Exportación profesional con FFmpeg:** genera bucles en **MP4 (H.264)**, **GIF** de doble pasada con alta paleta, **WebP** animado y **MOV ProRes 4444** con canal alfa suave.

### Instalación rápida en Windows (10 / 11, 64 bits)

1. Descarga el instalador más reciente (`KocoMotion-Setup-*-x64-*.exe`) en [**Último Release**](https://github.com/miguelperezvanegas/KocoMotion-releases/releases/latest).
2. Ejecútalo con conexión a Internet: se instala para tu cuenta de usuario (sin permisos de administrador) y descarga/verifica automáticamente **FFmpeg** mediante **SHA-256**.
3. Abre **KocoMotion Studio Pro** desde el menú Inicio.

> **Nota sobre Windows SmartScreen:** Esta compilación inicial `v0.1.0` aún no cuenta con certificado comercial de firma de código, por lo que Windows puede mostrar una advertencia. Puedes comprobar la integridad del archivo con `Get-FileHash .\KocoMotion-Setup-*.exe -Algorithm SHA256` frente al archivo `SHA256.txt` del release y luego pulsar **Más información → Ejecutar de todas formas**.

### 🇧🇷 Português

**KocoMotion Studio Pro** dá vida a imagens estáticas com aceleração GPU (**DirectX 12**), 50 efeitos em 13 categorias, linha do tempo por camadas com quadros-chave e exportação em **MP4, GIF, WebP e MOV com canal alfa**. A interface inicial da `v0.1.0` está em espanhol; o suporte completo em **português** e **inglês** está previsto para a **`v0.2.0`**. Baixe a versão mais recente em [**Latest Release**](https://github.com/miguelperezvanegas/KocoMotion-releases/releases/latest).
