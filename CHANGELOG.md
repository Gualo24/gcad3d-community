# Changelog — gCAD3D

Todas las versiones siguen **Semantic Versioning 2.0.0 (`MAJOR.MINOR.PATCH`)**.

---

## `v1.5.0` — 2026-12-28 (Beta Testers Release)

### Added
- **Modo Visualización PBR (`⇧⌘\`):** biblioteca de 28+ materiales PBR asignables por cuerpo o cara, edición en vivo de *Materiales utilizados* y materiales personalizados, 6 entornos de estudio HDRI con suelo de sombra en `minZ`, cámara con distancia focal y DoF, calcomanías (`Decals`), captura PNG 2x y exportación `.GLB` multi-material.
- **Planos Técnicos 2D Asociativos (`ISO` / `ANSI`):** espacio de trabajo 2D a 120 Hz con motor HLR exacto en OpenCascade (aristas visibles y líneas ocultas discontinuas), preferencias ISO (1.º ángulo) y ANSI (3.º ángulo), formatos A4–A0 / ANSI A–E, vistas `Base`, `Projected`, `Section View` (corte B-Rep con achurado 45° + *Flip*), `Detail View` (recorte analítico 2D ampliado), selector de cuerpos incluidos, cotas lineales/`R`/`Ø`/`°` con tolerancias (`±`, desviación, límites), *Center Marks*, *Centerlines*, notas con *leaders*, cajetín editable y sincronización asociativa con el historial 3D.
- **Exportación profesional de Planos 2D:** **PDF vectorial 1:1**, **DXF multicapa** (`VISIBLE`, `HIDDEN`, `HATCH`, `CENTERLINES`, `DIMENSIONS`, `ANNOTATIONS`, `TITLEBLOCK`) y **SVG 1:1 en mm** con guardado nativo Tauri/Web.
- **Documentación del Portal Web ampliada (`ES`/`EN`):** Manual de Usuario expandido a 12 capítulos en [gcad3d.com.do](https://gcad3d.com.do) cubriendo Visualización PBR y Planos Técnicos 2D, más tablas actualizadas de atajos y formatos (`.pdf`).

---

## `v1.4.1` — 2026-12-28 (Beta Testers Release)

### Added
- **2 nuevos tutoriales avanzados bilingües (`ES`/`EN`, 13 en total):** *Cuerpo de Válvula con Bridas (Flanged Valve Manifold)* y *Ensamblaje de Pinza Mecánica (Mechanical Gripper Assembly)* completo con sus 10 pernos pivote y 10 tuercas hexagonales en [gcad3d.com.do](https://gcad3d.com.do).

### Changed
- **Herramienta `Slot` con ancho decimal y colocación numérica:** nuevo campo editable de ancho (`W = 15 mm / R 7.5 mm`) con soporte de expresiones, barra numérica exacta (`X, Y, L, ∠°`), modo *Across Flats* en **Polygon**, atajo `A` para **Align**, acceso a **Command Search** con `Space` / `⌘K` y renombre inline de carpetas en **Items**.

### Fixed
- **Seguridad multi-cuerpo y visibilidad:** los cuerpos ocultos quedan excluidos de `Extrude (Auto)`, `Mirror 3D`, `Translate (2-Point)` y `Scale 3D`; preservación del orden de índices en `Union` / `Subtract` / `Fillet` / `Chamfer`; visibilidad de carpetas y nombres legibles de miembros en **Items**.
- **Boceto, Medición, Extrude y Chamfer:** `Trim 2D` analítico, planos en ángulo verticales, píldora de distancia de `Extrude` siempre accesible en vista estricta `TOP`, cálculo de `Ø / R` en aristas circulares cerradas dentro de **Measure** (sin solapar `Fillet`) y respaldo de holgura en `Chamfer`.
- **MCP móvil, Portal Web y build Windows:** guardas `cfg(desktop)` para builds iOS/Android, pestañas por sistema operativo (`macOS`/`Windows`/`Linux`) en [gcad3d.com.do/#/mcp](https://gcad3d.com.do/#/mcp) y flags `--enable-reference-types` / `--enable-bulk-memory` en `wasm-opt` para instaladores Windows.

---

## `v1.4.0` — 2026-12-26 (Beta Testers Release)

### Added
- **Servidor MCP nativo embebido para IA (`Model Context Protocol`):** gCAD3D integra un servidor MCP Streamable HTTP en Rust/Tauri para **macOS, Windows, Linux, iPadOS y Android** sin instalar Node.js ni servicios externos, con 23 herramientas B-Rep/DAG/topología y 3 recursos.
- **3 modos de conexión conviviendo:**
  1. **Aprobación en 1 clic y auto-lanzamiento (`gcad3d --mcp`):** si gCAD3D está cerrado, el agente lo abre automáticamente y muestra un diálogo en pantalla para aceptar sin copiar tokens.
  2. **Modo Headless (`gcad3d --mcp --headless`) + entrega directa en chat:** modela en segundo plano con la ventana oculta, exporta `.STEP`, `.STL` y `.gcad` a `~/Downloads/gCAD3D-Exports/`, captura previsualizaciones PNG síncronas (`capture_viewport`) y permite abrir la ventana bajo demanda (`show_window`).
  3. **Endpoint manual / LAN:** panel **Servidor MCP (IA)** en el Project Hub y barra superior con alcance `127.0.0.1` o `LAN` (para controlar iPad/Android en la misma Wi-Fi), token Bearer de 256 bits y copia rápida de configuración JSON.
- **Sección dedicada IA / MCP en el Portal Web (`ES`/`EN`):** guía interactiva paso a paso con snippets listos para copiar en [gcad3d.com.do/#/mcp](https://gcad3d.com.do/#/mcp).

---

## `v1.3.0` — 2026-12-25 (Beta Testers Release)

### Added
- **Extrusión directa multi-perfil:** al pulsar `E` o **Tools → Extrude** sobre un boceto con múltiples perfiles cerrados (p. ej. 4× M3 / M4), se pre-seleccionan automáticamente todos los perfiles de primer nivel, además de la acción rápida **Todos los perfiles** en el HUD y visibilidad/selección de perfiles a través de sólidos cuando `Extrude` o `Through` está activo.
- **Opción Pasante (`Through All`) y claridad en modo Simétrico:** el HUD muestra explícitamente `Total: X mm (±Y mm)` y `Simétrico (±½)`, y en modo `Subtract` calcula automáticamente la profundidad pasante según el bounding box del sólido objetivo.
- **Manual de Usuario completo bilingüe (`ES`/`EN`):** 10 capítulos, 44 guías prácticas, búsqueda global y tabla filtrable de 56 atajos de teclado en [gcad3d.com.do](https://gcad3d.com.do).
- **Workflow CI dedicado para Linux (`x64`):** generación repetible de instaladores `.deb` y `.AppImage` junto a macOS y Windows.

### Changed
- **Auto-ocultado de bocetos consumidos:** tras confirmar `Extrude`, `Revolve`, `Sweep` o `Loft`, el boceto consumido se oculta automáticamente en el viewport, manteniéndose accesible y reactivable desde **Items**.

### Fixed
- **Selección de aristas ocultas y seguridad al orbitar (`Fillet` / `Chamfer`):** en modo **Through**, las aristas tienen prioridad sobre caras solapadas (prefiriendo aristas no seleccionadas cuando se solapan), `Shift + clic` ya no es interceptado como órbita y orbitar nunca limpia la selección activa de aristas.

---

## `v1.2.0` — 2026-12-22 (Beta Testers Release)

### Added
- Instaladores nativos para **Linux (`x64`)**: `.deb` y `.AppImage` junto a macOS (`.dmg`), Windows (`.exe` / `.msi`) e iPadOS (TestFlight).
- Edición paramétrica de `Offset Plane` (`offsetMm`) directamente en **Historial** con recálculo sincronizado de bocetos y extrusiones derivadas.
- Selector **Affected Bodies** en **Extruir** para cortar o unir selectivamente sobre cuerpos específicos, y barra de colocación numérica exacta para **Polygon**.
- Cuatro nuevos tutoriales paso a paso bilingües (`ES`/`EN`, 11 en total): *Doble Junta Cardán*, *Soporte Articulado para Teléfono*, *Tornillo y Tuerca Hexagonal* y *Soporte de Enchufe para Teléfono*.

### Changed
- Rediseño compacto de la barra superior (isotipo cuadrado, botones solo-icono para autoguardado y Feedback, mayor holgura frente al **ViewCube** con **Historial** abierto).
- Reposicionamiento del inspector **Measure** por encima de la barra de filtros sin activar gizmos ni extrusión directa accidentalmente.

### Fixed
- Alineación exacta de `Offset Plane` desde `ZX` (normal y ejes locales sin rotación de 90°), proyección del origen mundial en **Sketch on Face**, prioridad de profundidad para bocetos coplanares y soporte de `Shift+click` multirregión/multiarista.
- Corrección de `Revolve` helicoidal con `Subtract` (6+ vueltas), visibilidad de `Move / Rotate`, propagación de **Cadena tangente** en arcos de fillet teselados y etiquetas dinámicas de ejes en bocetos.

---

## `v1.1.0` — 2026-12-19 (Beta Testers Release)

### Added
- Nuevo inspector `Measure` en vivo, paleta global **Command Search** (`⌘F` / `Ctrl+F` / `X`) bilingüe y borrado individual de curvas en Sketch (`⌫` / `Delete`).
- Nuevas capacidades de modelado y documentación: `Text 2D`, `ISO Thread`, `Bridge Curve`, `Wrap/Emboss`, `Intersection Curve`, `Replace Face`, codecs `OBJ`/`STL`/`GLB`, presets **PBR** y planos 2D **ISO A4 (SVG)**.
- Botón **Enviar Feedback** integrado en TopBar, Project Hub y modal de Licencias apuntando directamente al formulario de comunidad.
- Cuatro nuevos tutoriales paso a paso bilingües (`ES`/`EN`): *Carcasa Clamshell*, *Brazo Robótico*, *Control Remoto* y *Soporte Bracket Mount*.

### Changed
- Auditoría profunda de memoria y rendimiento a **120 Hz**: eliminación de fugas en OpenCascade, caché LRU en el replay DAG (8× más rápido) y poda espacial AABB en `planar_split` (33× más rápido).
- Telemetría GlitchTip/Sentry etiquetada automáticamente en entorno `beta` para builds de testers.

### Fixed
- Resolución de perfiles colineales solapados (XOR) en bocetos, `Sketch on Face`, `Auto Boolean` en extrusiones en voladizo, arcos circulares analíticos en `Project as Sketch`, detección de fallos en `Fillet` y fusión multi-cuerpo en `Union`.
- Curvas `BSpline` nativas, `Sweep` analítico, pivote magnético en `Move/Rotate`, validación numérica `is_finite()` en WASM y protección en `Scale`.

---

## `v1.0.0` — 2026-12-18

### Added
- Solver geométrico 2D en **Rust WASM** (`kurbo`) con feedback Azul/Verde, primitivas avanzadas y herramientas de edición 2D.
- Suite completa de modelado 3D B-Rep (`Extrude`, `Revolve`, `Sweep`, `Loft`, `Fill`, `Shell`, `Offset Face`, `Split Body`, Booleanas).
- Historial Paramétrico (DAG) no destructivo, Variables globales, Project Hub local (`.gcad`) y autoguardado.
- Importación/exportación CAD (`STEP`, `STL`, `3MF`, `DXF`, `SVG`), shaders de análisis (`Zebra`, `Draft`, `Overhang`, `Section View`, `X-Ray`) y soporte **iPadOS / Touch Mode**.
