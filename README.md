<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="crates/obv-ui/assets/images/obview-sombre.svg">
    <img src="crates/obv-ui/assets/images/obview-clair.svg" width="104" height="104" alt="Obview 3D">
  </picture>
</p>

<h1 align="center">Obview 3D</h1>

<p align="center">
  <b>A fast 3D viewer and CAD files converter for animation.</b><br>
  Open STEP, IGES, glTF, FBX, OBJ and STL, look at them properly, export clean meshes for your 3D software.
</p>

<p align="center">
  <a href="https://github.com/matv-studio/Obview-3D/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/matv-studio/Obview-3D?include_prereleases&label=release&color=4f8cff&style=flat-square"></a>
  <img alt="Windows, macOS, Linux" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-desktop-111214?style=flat-square">
  <img alt="Vulkan and OpenGL" src="https://img.shields.io/badge/renderer-Vulkan%20%C2%B7%20OpenGL-ac162c?style=flat-square">
  <img alt="Written in Rust" src="https://img.shields.io/badge/written%20in-Rust-dea584?style=flat-square&labelColor=111214">
</p>

<p align="center">
  <a href="https://github.com/matv-studio/Obview-3D/releases"><b>Download</b></a> ·
  <a href="#what-you-can-do">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#first-steps">First steps</a> ·
  <a href="#for-developers">Developers</a>
</p>

<p align="center">
  <img src="docs/readme/hero.webp" width="880" alt="Obview 3D in the dark theme, orbiting around a textured WWII flight helmet on its wooden stand">
</p>

> **Version 0.4.0, pre-release.** Obview is young and moves fast: tabs, home page and multiview are new in this
> version. Your files are only read, never modified.

## Why Obview

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>⚡ Fast, really</h3>
      A native app written in Rust that draws straight with Vulkan, designed for models of several hundred
      megabytes. An OpenGL 4.3 engine draws the same image on machines without Vulkan.
    </td>
    <td width="33%" valign="top">
      <h3>📐 CAD and meshes alike</h3>
      STEP and IGES are read from their exact surfaces through OpenCASCADE, with their parts, names and
      colors. glTF, GLB, FBX, OBJ and STL open with their materials and base color, metal and roughness
      textures.
    </td>
    <td width="33%" valign="top">
      <h3>🎬 Made for animation</h3>
      One button turns a CAD assembly into a light GLB, OBJ or FBX for Blender, Maya, Cinema 4D or a
      web viewer, with a guaranteed maximum deviation and the hierarchy kept.
    </td>
  </tr>
</table>

## What you can do

<table>
  <tr>
    <td width="55%"><img src="docs/readme/lighting.webp" alt="The flight helmet lit by the Interior environment, shown blurred in the background; part tree on the left, Lighting tab on the right"></td>
    <td valign="top">
      <h3>See it in good light</h3>
      Physically based materials under ten lighting presets (studio, interior, outdoor, sunset, rim, neon…)
      or your own HDRI (.hdr, .exr). Exposure, rotation, blurred environment in the background, tint.
      Shift + right-drag turns the light dome around the model.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Check every channel</h3>
      Render views in the manner of Marmoset Viewer: normals, albedo, reflectivity, gloss and topology side
      by side with the lit model, in bands across the view (R). Click a band to isolate it, click the empty
      view to bring the bands back.
    </td>
    <td width="55%"><img src="docs/readme/render-views.webp" alt="A chess set crossed by diagonal bands: normals, albedo, reflectivity, gloss, wireframe topology and the lit model"></td>
  </tr>
  <tr>
    <td width="55%"><img src="docs/readme/multiview.webp" alt="Two views side by side, the flight helmet and an antique folding camera on its tripod, with linked cameras"></td>
    <td valign="top">
      <h3>Compare side by side</h3>
      Several files in tabs, one window. Drag a tab into the view to split it, up to four views with
      snapping; link the cameras (L) and the selection. The same file can sit in two views, lit in one and
      in topology in the other.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Take assemblies apart</h3>
      The part tree with search, properties (triangles, size, color, material) and the tools of a CAD
      viewer: measure (M), section (C), exploded view (E), focus (F), perspective or orthographic (P),
      screenshot.
    </td>
    <td width="55%"><img src="docs/readme/cad.webp" alt="A desk lamp STEP assembly in exploded view: 19 named parts in the tree, the selected shade and its dimensions on the right"></td>
  </tr>
  <tr>
    <td width="55%"><img src="docs/readme/convert.webp" alt="The Convert dialog: format GLB, OBJ or FBX, density, maximum deviation and angle, assembly or flat structure, parts, compression"></td>
    <td valign="top">
      <h3>Convert for your pipeline</h3>
      GLB, OBJ or FBX. One slider from fidelity to performance, a maximum deviation in millimeters that is
      guaranteed, CAD remeshed from the exact model, the assembly kept or flattened, small and hidden parts
      left out, compression quantized, meshopt or Draco.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Pick up where you left off</h3>
      The home page shows your recent files as thumbnails, with search and pinning. Hovering a tab previews
      its model.
    </td>
    <td width="55%"><img src="docs/readme/home.webp" alt="The home page: eight recent files as thumbnails, a flight helmet, a desk lamp STEP, an antique camera, a sci-fi helmet, a chair, a sneaker, a corset and a chess set"></td>
  </tr>
</table>

<details>
<summary><b>Formats, navigation, languages</b></summary>

- **Formats read.** STEP (`.step`, `.stp`) and IGES (`.iges`, `.igs`) from their exact geometry; glTF and GLB,
  FBX, OBJ (with its `.mtl`), STL. Several files dropped or passed on the command line open in tabs.
- **Formats written.** GLB (quantized, meshopt or Draco compression, read by Blender, three.js and Babylon.js),
  OBJ, FBX.
- **Navigation.** Obview by default (left: pan, right: orbit, wheel or Alt + right: zoom), or the schemes of
  Blender, Maya, Cinema 4D, 3ds Max, SolidWorks, Fusion and Rhino. Rotation around the framed object by default,
  around the point under the cursor if you prefer. Saved views from the camera button.
- **Interface.** Dark and light themes, accent color of your choice, English or French.
- **Command line.** `--convert <input> <output> [--tolerance <mm>] [--flat] [--draco]` converts without opening
  a window.

</details>

## Install

1. Open the [releases page](https://github.com/matv-studio/Obview-3D/releases) and take the most recent one.
2. Under "Assets", download **one** file, the one for your computer:

| Your computer | File |
|---|---|
| Windows 10 or 11 (x64) | `Obview-3D-…-windows-x64-setup.exe` |
| Mac with Apple silicon (M1 or later), macOS 26 or later | `Obview-3D-…-macos-arm64.dmg` |
| Linux x86_64, Debian 12, Ubuntu 22.04 or later | `obview-3d_…_amd64.deb` |
| Linux x86_64, any distribution | `Obview-3D-…-linux-x86_64.AppImage` |

Obview draws with Vulkan 1.3 when the driver offers it, and falls back to OpenGL 4.3 otherwise. On macOS,
Vulkan comes from the KosmicKrisp driver shipped inside the app.

<details>
<summary><b>First launch: your system's warning</b></summary>

Obview is not yet signed with a publisher certificate, so your system warns you the first time:

- **Windows**: on "Windows protected your PC", click "More info", then "Run anyway". The installer needs no
  administrator rights.
- **macOS**: open the `.dmg` and drag Obview 3D to Applications. Open it once and close the message, then go to
  System Settings › Privacy & Security, Security section, and click "Open Anyway" (the button stays about an hour
  after the attempt).
- **Linux (AppImage)**: make the file executable (right-click › Properties › "Allow executing", or
  `chmod +x Obview-3D-*.AppImage`), then double-click it.

</details>

## First steps

1. **Open a file.** Drop it on the window, use "Open…" on the home page, or Ctrl T for a new tab.
2. **Look around.** Right-drag to orbit, left-drag to pan, wheel to zoom; F frames the selection. Ctrl + \ shows or
   hides the side panels: the part tree on the left, Properties and Lighting on the right.
3. **Inspect.** The bottom toolbar holds the tools; R opens the render views. Every button explains itself when
   you hover it.
4. **Convert.** "Convert" at the top right sets the options, then asks where to save the GLB, OBJ or FBX.

<details>
<summary><b>Updates</b></summary>

Since 0.3.0, Obview looks for a new version at launch, then every six hours. When one is found, a
"Version x.y.z" button appears at the top right: one click installs it and restarts Obview. Each download is
checked against its SHA-256 checksum. Pre-releases are offered only if you ask for them in Settings › Updates,
where automatic checks can also be turned off.

</details>

<details>
<summary><b>Your data</b></summary>

Obview has no account, measures nothing and sends nothing. It reads your files without modifying them and goes
online only to look for updates on GitHub.

</details>

A problem, an idea? Open an [issue](https://github.com/matv-studio/Obview-3D/issues).

## For developers

<details>
<summary>Architecture, crates, tests</summary>

Obview is written in Rust, with its own Vulkan renderer, an OpenGL fallback, its own interface library drawn in
the same frame as the 3D, and OpenCASCADE for exact CAD geometry.

| Folder | Role |
|---|---|
| `crates/obv-gpu` | Vulkan layer: instance, device, memory, transfers, pipelines, offscreen targets, window |
| `crates/obv-render` | Scene rendering: shading, image-based lighting, edges, section, picking |
| `crates/obv-gl` | OpenGL 4.3 fallback engine (scene, picking, interface, EGL context for tests) |
| `crates/obv-ui` | Interface library: layout, widgets, text, themes, tooltips |
| `crates/obv-io` | Mesh readers: glTF/GLB, FBX, OBJ, STL |
| `crates/obv-cad` | STEP and IGES reading (bridge to OpenCASCADE) |
| `crates/obv-mesh` | Conversion engine: welding, simplification under a guaranteed deviation, hidden parts, GLB/OBJ/FBX writers |
| `crates/obv-draco` | Bridge to Draco (encoding, decoding) |
| `crates/obv-build` | Shader compilation (SPIR-V and OpenGL variants) |
| `apps/obview` | The desktop app |
| `docs/` | State of the work, architecture, decisions (in French) |

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), decisions in [docs/DECISIONS.md](docs/DECISIONS.md).

```sh
cargo run -p obview --release                   # the app (Rust stable, glslangValidator)
tools/occt.sh /opt/occt && export OCCT_DIR=/opt/occt      # optional: STEP and IGES
tools/draco.sh /opt/draco && export DRACO_DIR=/opt/draco  # optional: Draco compression
tools/verify.sh                                 # format, clippy, tests, reference renders
```

`glslangValidator` comes with the `glslang-tools` package on Linux and with the Vulkan SDK on Windows and macOS.
Rendering tests run offscreen, so a software Vulkan driver (Mesa lavapipe) is enough. Installers are built by the
`version.yml` workflow.

</details>

## Credits

The models in these screenshots come from the
[Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets): Flight Helmet, Antique Camera
(Maximilian Kamps, UX3D), Sci-Fi Helmet (Michael Pavlovich), Sheen Chair (Wayfair) and Corset under CC0;
[A Beautiful Game](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ABeautifulGame)
(© 2020 ASWF, MaterialX Project; glTF conversion by Ed Mackey) and
[Materials Variants Shoe](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/MaterialsVariantsShoe)
(© 2021 Shopify) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The desk lamp is an original
STEP assembly made for this page. Lighting environments: [Poly Haven](https://polyhaven.com) (CC0), by Sergej
Majboroda, Greg Zaal and Jarod Guest.

## License

© matv-studio. All rights reserved for now; the distribution license will be chosen later.
