<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/gcad3d-logo-horizontal.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/brand/gcad3d-logo-mono-dark.svg">
    <img alt="gCAD3D" src="./assets/brand/gcad3d-logo-horizontal.svg" height="56">
  </picture>
</p>

# gCAD3D — Community & Beta Releases

**[Español](#español) · [English](#english)**

---

<a id="español"></a>
## Español

> [!WARNING]
> **Fase Alpha / Beta temprana:** No usar aún para piezas críticas sin verificar tolerancias e integridad estructural.

Bienvenido al repositorio público de la comunidad de **gCAD3D**, una aplicación CAD 3D paramétrica y de modelado directo de alta precisión diseñada para escritorio y tablet con lápiz óptico (*stylus*), construida con OpenCascade (B-Rep WASM), Rust (`kurbo`), Three.js y Tauri v2.

### Enlaces rápidos
- **Portal Web, Manual y Tutoriales:** [gcad3d.com.do](https://gcad3d.com.do)
- **Guía IA / MCP (conectar agentes a gCAD3D):** [gcad3d.com.do/#/mcp](https://gcad3d.com.do/#/mcp)
- **Descargar instaladores (macOS `.dmg` · Windows `.exe` / `.msi` · Linux `.deb` / `.AppImage`):** [Releases de gCAD3D (`v1.5.0`)](https://github.com/Gualo24/gcad3d-community/releases/latest)
- **TestFlight (iPadOS):** *En revisión de Apple — el enlace público se activará aquí en cuanto sea aprobado*
- **Comunidad (Ideas, Soporte y Showcase):** [GitHub Discussions](https://github.com/Gualo24/gcad3d-community/discussions)
- **Reportar un fallo (Bug Report):** [Abrir Bug Report](https://github.com/Gualo24/gcad3d-community/issues/new?template=bug_report.yml)
- **Enviar Feedback rápido:** [Formulario de Feedback](https://github.com/Gualo24/gcad3d-community/issues/new?template=feedback.yml)
- **Registro de cambios:** [CHANGELOG.md](./CHANGELOG.md)

### Qué funciona hoy (`v1.5.0`)
- **Modo Visualización PBR (`⇧⌘\`):** biblioteca de **28+ materiales PBR** asignables por cuerpo o cara, 6 entornos de estudio HDRI con suelo de sombra en `minZ`, cámara con distancia focal y **DoF**, calcomanías (`Decals`), captura **PNG 2x** y exportación `.GLB` multi-material.
- **Planos Técnicos 2D Asociativos (`ISO` / `ANSI`):** espacio de trabajo 2D a 120 Hz con proyección **HLR exacta** en OpenCascade (aristas visibles y líneas ocultas discontinuas), vistas `Base`, `Projected` (1.º y 3.º ángulo), `Section View` (corte B-Rep con achurado 45° + *Flip* y etiquetas `A-A`), `Detail View` (recorte analítico 2D ampliado), cotas lineales/`R`/`Ø`/`°` con tolerancias (`±`, desviación, límites), *Center Marks*, *Centerlines*, notas con *leaders*, cajetín editable por doble clic y exportación **PDF vectorial 1:1**, **DXF multicapa** y **SVG**.
- **Servidor MCP Nativo para IA (`Model Context Protocol`):** embebido en Rust/Tauri para macOS, Windows, Linux, iPadOS y Android (sin Node.js), con 23 herramientas B-Rep/DAG/topología, **aprobación en 1 clic** y auto-lanzamiento (`gcad3d --mcp`), modo **Headless** (`--headless`) con entrega directa en chat (`export_model` en `.STEP`/`.STL`/`.gcad` + `capture_viewport` PNG) y modo manual/LAN con token Bearer de 256 bits.
- **Viewport 3D y Bocetado 2D a 120 Hz (Rust WASM + `kurbo`):** líneas, arcos, círculos, rectángulos, polígonos (con barra numérica y modo *Across Flats*), elipses, ranuras (*slot* con ancho decimal y barra numérica `X, Y, L, ∠°`), `BSpline`, `Text 2D`, snap espacial R-Tree, restricciones Azul/Verde, `Trim` analítico, `Extend`, `Offset`, `Fillet 2D`, `Pattern`, `Project as Sketch`, **Sketch on Face** con origen mundial proyectado y auto-ocultado de bocetos consumidos.
- **Modelado 3D B-Rep (OpenCascade en Web Worker):** `Extrude` (extrusión directa multi-perfil, modo **Simétrico** con lectura `Total (±mitad)`, corte **Pasante / Through All**, píldora de distancia siempre visible en vista `TOP`, Draft, Auto Boolean seguro ante cuerpos ocultos y **Affected Bodies**), `Revolve` (con roscas helicoidales `Subtract`), `Sweep`, `Loft`, `Fill` (`G0`/`G1`/`G2`), `Shell`, `Offset Face`, `Fillet` (con **Cadena tangente** y selección de aristas ocultas en modo **Through**), `Chamfer`, `Split Body`, `Replace Face`, `ISO Thread`, `Wrap/Emboss`, Booleanas (`Union`, `Subtract`, `Intersect`) y transformaciones por cuerpo (`Move/Rotate`, `Align (A)`, `Mirror`, `Translate 2-Point`, `Scale`, `Pattern`).
- **Historial Paramétrico (DAG), Carpetas y Variables:** árbol no destructivo con edición paramétrica de `Offset Plane` (`offsetMm`), carpetas con visibilidad y renombre inline en **Items**, variables globales con expresiones y proyectos locales `.gcad`.
- **Documentación, Análisis, Planos y Exportación:** **Manual de Usuario completo bilingüe** (`12` capítulos, `51` guías, `58` atajos) + **13 tutoriales paso a paso**, inspector `Measure` (con lectura `Ø / R` en aristas circulares cerradas), **Command Search** (`Space` / `⌘K` / `X`), modos `Zebra`, `Draft`, `Overhang`, `Section View`, `X-Ray`, planos técnicos 2D **ISO/ANSI (`PDF`/`DXF`/`SVG`)** y exportación/importación `STEP`, `STL`, `3MF`, `OBJ`, `GLB`, `DXF`, `SVG` y `PDF`.

### Rendimiento y Eficiencia (`v1.5.0`)
- **Huella ligera:** instaladores nativos de **9.6 MB en Windows (`.exe`)** / **12.0 MB en Linux (`.deb`)** / **11.8 MB en macOS (`.dmg`)** y núcleo 2D Rust WASM de **291 KB** (arranque en frío en **0.94 ms**).
- *Benchmarks reproducibles medidos en Apple M2 Pro (`darwin arm64`, Node `v22.16.0`, `npm run bench`):*

| Operación | Mediana | p95 | Ops/s |
| :--- | ---: | ---: | ---: |
| Ajuste de trazo 120 Hz (`128 pts → Arco`) | `0.034 ms` | `0.084 ms` | `29,520` |
| R-Tree Spatial Snap (`200 curvas`) | `0.013 ms` | `0.035 ms` | `77,166` |
| Detección de perfiles y *Planar Split* (`100 curvas`) | `0.428 ms` | `0.561 ms` | `2,337` |
| Solver de restricciones 2D (`LM`, 4 curvas / 7 restricciones) | `0.067 ms` | `0.079 ms` | `14,870` |

### Limitaciones de la Fase Alpha / Beta
- Pueden existir casos borde en operaciones B-Rep complejas (`Fillet` de radios grandes, `Shell` en superficies muy curvas o caras tangentes).
- Instaladores de macOS y Windows aún sin firma comercial (en macOS: clic derecho → *Abrir*; en Windows SmartScreen: *Más información → Ejecutar de todas formas*).
- 100 % local (`.gcad`); sin sincronización en la nube ni ensamblajes multi-archivo todavía.

---

<a id="english"></a>
## English

> [!WARNING]
> **Early Alpha / Beta Stage:** Do not use yet for critical production parts without verifying dimensional tolerances and structural integrity.

Welcome to the public community repository for **gCAD3D**, a precision parametric and direct 3D CAD application built for desktop and stylus-enabled tablets using OpenCascade (B-Rep WASM), Rust (`kurbo`), Three.js, and Tauri v2.

### Quick Links
- **Official Website, Manual & Tutorials:** [gcad3d.com.do](https://gcad3d.com.do)
- **AI / MCP Guide (connect AI agents to gCAD3D):** [gcad3d.com.do/#/mcp](https://gcad3d.com.do/#/mcp)
- **Download Installers (macOS `.dmg` · Windows `.exe` / `.msi` · Linux `.deb` / `.AppImage`):** [gCAD3D Releases (`v1.5.0`)](https://github.com/Gualo24/gcad3d-community/releases/latest)
- **TestFlight (iPadOS):** *In Apple Beta Review — public join link will be posted here once approved*
- **Community (Ideas, Support & Showcase):** [GitHub Discussions](https://github.com/Gualo24/gcad3d-community/discussions)
- **Report a Bug:** [Open Bug Report](https://github.com/Gualo24/gcad3d-community/issues/new?template=bug_report.yml)
- **Quick Feedback:** [Feedback Form](https://github.com/Gualo24/gcad3d-community/issues/new?template=feedback.yml)
- **Changelog:** [CHANGELOG.md](./CHANGELOG.md)

### What Works Today (`v1.5.0`)
- **PBR Visualization Workspace (`⇧⌘\`):** library of **28+ PBR materials** assignable per body or face, 6 HDRI studio environments with grounded shadow plane at `minZ`, focal length & **DoF** camera controls, `Decals`, **2x PNG** capture, and multi-material `.GLB` export.
- **Associative 2D Technical Drawings (`ISO` / `ANSI`):** 120 Hz 2D workspace backed by exact OpenCascade **HLR projection** (visible and dashed hidden lines), `Base`, `Projected` (First & Third Angle), `Section View` (B-Rep slicing with 45° hatch + *Flip* & `A-A` callouts), `Detail View` (analytical 2D circular clipping), linear/`R`/`Ø`/`°` dimensions with tolerances (`±`, deviation, limits), *Center Marks*, *Centerlines*, *Notes with Leaders*, inline-editable title block, and **1:1 vector PDF**, **multilayer DXF**, and **SVG** export.
- **Native Embedded AI MCP Server (`Model Context Protocol`):** built into Rust/Tauri for macOS, Windows, Linux, iPadOS, and Android (zero Node.js), featuring 23 B-Rep/DAG/topology tools, **1-click approval** & auto-launch (`gcad3d --mcp`), background **Headless** mode (`--headless`) with direct chat delivery (`export_model` for `.STEP`/`.STL`/`.gcad` + synchronous PNG `capture_viewport`), and manual/LAN mode with 256-bit Bearer tokens.
- **120 Hz 3D Viewport & 2D Sketching (Rust WASM + `kurbo`):** lines, arcs, circles, rectangles, polygons (with exact numeric placement and *Across Flats* mode), ellipses, slots (with decimal width & numeric `X, Y, L, ∠°` bar), `BSpline`, `Text 2D`, R-Tree spatial snapping, Blue/Green constraint solver, analytical `Trim`, `Extend`, `Offset`, `Fillet 2D`, `Pattern`, `Project as Sketch`, **Sketch on Face** with world-origin projection, and auto-hide of consumed sketches.
- **B-Rep 3D Modeling (OpenCascade in Web Worker):** `Extrude` (one-step multi-profile extrude, explicit `Total (±half)` **Symmetric** readout, **Through All** subtract cuts, always-accessible `TOP` view distance pill, Draft, hidden-body-safe Auto Boolean, and **Affected Bodies**), `Revolve` (with helical `Subtract` threads), `Sweep`, `Loft`, `Fill` (`G0`/`G1`/`G2`), `Shell`, `Offset Face`, `Fillet` (with **Tangent chain** and occluded edge picking in **Through** mode), `Chamfer`, `Split Body`, `Replace Face`, `ISO Thread`, `Wrap/Emboss`, Booleans (`Union`, `Subtract`, `Intersect`), and per-body transforms (`Move/Rotate`, `Align (A)`, `Mirror`, `Translate 2-Point`, `Scale`, `Pattern`).
- **Parametric History (DAG), Folders & Variables:** non-destructive feature tree with editable `Offset Plane` (`offsetMm`), folder visibility toggle & inline rename in **Items**, global variables with expressions, and local `.gcad` project files.
- **Docs, Analysis, Drawings & CAD I/O:** complete bilingual **User Manual** (`12` chapters, `51` guides, `58` shortcuts) + **13 step-by-step tutorials**, live `Measure` inspector (with closed-circle `Ø / R` readout), **Command Search** (`Space` / `⌘K` / `X`), `Zebra`, `Draft`, `Overhang`, `Section View`, `X-Ray`, **ISO/ANSI 2D technical drawings (`PDF`/`DXF`/`SVG`)**, and `STEP`, `STL`, `3MF`, `OBJ`, `GLB`, `DXF`, `SVG`, and `PDF` export.

### Performance & Footprint (`v1.5.0`)
- **Tiny footprint:** **9.6 MB Windows (`.exe`)** / **12.0 MB Linux (`.deb`)** / **11.8 MB macOS (`.dmg`)** native installers and a **291 KB** Rust 2D WASM kernel (**0.94 ms** cold init).
- *Reproducible benchmarks on Apple M2 Pro (`darwin arm64`, Node `v22.16.0`, `npm run bench`):*

| Operation | Median | p95 | Ops/s |
| :--- | ---: | ---: | ---: |
| 120 Hz Stylus Stroke Fit (`128 pts → Arc`) | `0.034 ms` | `0.084 ms` | `29,520` |
| R-Tree Spatial Snap (`200 curves`) | `0.013 ms` | `0.035 ms` | `77,166` |
| Closed Profile & Planar Split (`100 curves`) | `0.428 ms` | `0.561 ms` | `2,337` |
| 2D Constraint Solver (`LM`, 4 curves / 7 constraints) | `0.067 ms` | `0.079 ms` | `14,870` |
