<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/gcad3d-logo-horizontal.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/brand/gcad3d-logo-mono-dark.svg">
    <img alt="gCAD3D" src="./assets/brand/gcad3d-logo-horizontal.svg" height="56">
  </picture>
</p>

# gCAD3D — Comunidad & Beta Testers

> [!WARNING]
> **Fase Alpha / Beta temprana:** gCAD3D está en desarrollo activo. **No lo uses todavía para piezas críticas** ni fabricación de producción sin verificar previamente tolerancias e integridad estructural.

Bienvenido al repositorio público de la comunidad de **gCAD3D**, una aplicación CAD 3D paramétrica y de modelado directo de alta precisión diseñada para escritorio y tablet con lápiz óptico (*stylus*), construida con OpenCascade (B-Rep WASM), Rust (`kurbo`), Three.js y Tauri v2.

---

## Enlaces rápidos

- **Web Demo (sin instalar):** [https://gcad3d-production.up.railway.app](https://gcad3d-production.up.railway.app)
- **Descargar última versión (Releases):** [Releases de gCAD3D](https://github.com/Gualo24/gcad3d-community/releases/latest)
- **Enviar Feedback / Reportar un fallo:** [Abrir formulario de feedback](https://github.com/Gualo24/gcad3d-community/issues/new?template=feedback.yml)
- **Registro de cambios:** [CHANGELOG.md](./CHANGELOG.md)

---

## Qué funciona hoy (`v1.1.0`)

- **Bocetado 2D de precisión (Rust WASM + `kurbo`):**
  - Primitivas: Línea, Arco, Círculo, Rectángulo, Polígono, Elipse, Slot, Spline (`BSpline`) y Texto 2D.
  - Restricciones geométricas con feedback visual **Azul (libre) / Verde (definido)** y cotas editables.
  - Herramientas de edición 2D: `Trim`, `Extend`, `Offset`, `Fillet 2D`, `Pattern`, `Project as Sketch` y borrado individual de curvas (`⌫` / `Delete`).
- **Modelado 3D B-Rep (OpenCascade en Web Worker):**
  - `Extrude` (con Draft y Auto Boolean), `Revolve` (incluyendo helicoidal), `Sweep`, `Loft` con guías, `Fill` (`G0`/`G1`/`G2`), `Shell`, `Offset Face`, `Fillet`, `Chamfer`, `Split Body`, `Replace Face`, `ISO Thread`, `Wrap/Emboss`, `Bridge Curve` e `Intersection Curve`.
  - Booleanas explícitas (`Union`, `Subtract`, `Intersect`) y transformaciones (`Move/Rotate` con pivote magnético, `Mirror`, `Scale`, `Pattern`).
- **Historial Paramétrico (DAG) y Variables:**
  - Árbol de historial no destructivo, variables globales con expresiones y autoguardado local en formato `.gcad`.
- **Inspección, análisis y planos 2D:**
  - Inspector `Measure` en vivo, paleta global **Command Search** (`⌘F` / `Ctrl+F` / `X`), modos `Zebra`, `Draft`, `Overhang`, `Section View`, `X-Ray`, presets PBR y planos 2D **ISO A4 (SVG)**.
- **Importación y exportación CAD:**
  - `STEP`, `STL`, `3MF`, `OBJ`, `GLB`, `DXF` y `SVG`.
- **Multiplataforma y soporte táctil:**
  - Interfaz bilingüe (`ES` / `EN`), modo oscuro/claro y soporte para **iPadOS / Touch Mode** con stylus.

---

## Rendimiento y Eficiencia (`v1.1.0`)

gCAD3D está diseñado para sentirse instantáneo y ligero, sin depender de servidores en la nube:

- **Huella ligera:** instalador nativo de **9.2 MB en Windows (`.exe`)** / **11.1 MB en macOS (`.dmg`)** y núcleo 2D Rust WASM de **271.6 KB** (inicialización en frío en **~1.0 ms**).
- **Diseñado para 120 Hz:** cada operación crítica del motor 2D completa en menos de `0.5 ms`, muy por debajo del presupuesto de un frame a 120 Hz (`8.33 ms`).

### Benchmarks reproducibles (motor 2D Rust WASM)
*Medido en **Apple M2 Pro** (`darwin arm64`, Node `v22.16.0`, gCAD3D `v1.1.0`) ejecutando `npm run bench`:*

| Operación | Mediana | p95 | Ops/s |
| :--- | ---: | ---: | ---: |
| Ajuste de trazo 120 Hz (`128 pts → Arco`) | `0.034 ms` | `0.048 ms` | `29,376` |
| R-Tree Spatial Snap (`200 curvas`) | `0.013 ms` | `0.020 ms` | `78,174` |
| Detección de perfiles y *Planar Split* (`100 curvas`) | `0.422 ms` | `0.570 ms` | `2,372` |
| Solver de restricciones 2D (`LM`, 4 curvas / 7 restricciones) | `0.066 ms` | `0.080 ms` | `15,171` |

---

## Qué falta (Limitaciones de la Fase Alpha)

- **No apto aún para piezas críticas:** pueden existir casos borde geométricos en operaciones B-Rep complejas (`Fillet` de radios grandes, `Shell` en superficies muy curvas o booleanas con caras tangentes).
- **Instaladores y firma digital:**
  - Actualmente publicamos instaladores nativos para **macOS (`.dmg`)** y **Windows x64 (`.exe` / `.msi`)** en [Releases](https://github.com/Gualo24/gcad3d-community/releases/latest) sin firma comercial aún (en macOS puede requerir clic derecho → *Abrir*; en Windows SmartScreen: *Más información → Ejecutar de todas formas*).
  - Las builds **TestFlight (iPadOS)** e instaladores de **Linux** se irán sumando en los próximos pasos de esta beta.
- **Sin ensamblajes multi-archivo ni nube:** el enfoque actual es modelado local (`.gcad`) por proyecto; los ensamblajes vinculados y sincronización cloud llegarán más adelante.
- **Telemetría de errores en modo `beta`:** las builds de prueba envían únicamente trazas de errores anónimas (sin mallas binarias ni archivos del usuario) para ayudarnos a corregir fallos rápido.

---

## Cómo reportar feedback

Tu opinión directa es lo más valioso en esta etapa. Usa el botón **Enviar Feedback** dentro de gCAD3D o abre directamente un reporte aquí:

👉 **[Enviar Feedback (3 campos rápidos)](https://github.com/Gualo24/gcad3d-community/issues/new?template=feedback.yml)**

Solo te pediremos:
1. **¿Qué intentaste hacer?**
2. **¿Qué pasó?**
3. **Dispositivo** (ej. *iPad Air + Pencil*, *Mac M2*, *Windows 11*)
