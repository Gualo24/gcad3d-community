# Changelog — gCAD3D

Todas las versiones siguen **Semantic Versioning 2.0.0 (`MAJOR.MINOR.PATCH`)**.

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
