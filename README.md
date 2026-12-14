<h1 align="center">Autodesk Arnold Renderer - Ray-Traced Production Rendering for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Autodesk Arnold Renderer - ray tracing, scene rendering, animation output, render settings</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Arnold Renderer on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup Assistant</h2>

<p align="center">
  <a href="https://ushakaya3051.github.io/autodesk-arnold-renderer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Arnold is a ray-traced renderer that outputs production-grade images from scene files.
* On day one you open a scene, pick a camera, and start a render.
* Once you press Render, frames write to your output path with progress in the render view.

## First 3 clicks

1. Click **File > Open** and select a scene file such as an `.ass` or `.ma` file.
2. Click **Render > Render** (or press F5) to start rendering the active camera.
3. Click **File > Save Image** in the render view to export the finished frame.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| F5 | Start render |
| Esc | Abort current render |
| Ctrl+N | New scene |
| Ctrl+O | Open scene |
| Ctrl+S | Save scene |
| Ctrl+Shift+S | Save scene as |
| Ctrl+R | Open render settings |
| Ctrl+Shift+R | Reload scene |
| Ctrl+Tab | Switch render view tab |
| F11 | Toggle fullscreen render view |

## Next steps
​
* **Output paths** - Set the frame output directory and file format in render settings before a batch run.
* **Sampling controls** - Tune camera and light samples to balance noise against render time.
* **Batch rendering** - Queue multiple frames or cameras to render unattended overnight.

## FAQ
​
### Can Arnold render animations as a frame sequence?
Yes. Point the output at a folder, set the start and end frames, and Arnold writes a numbered sequence ready for compositing.

### Which scene file formats can Arnold open on Windows?
Arnold reads native `.ass` scenes plus exported files from common DCC tools, so you render without the host application open.

### How do I reduce noise in a noisy render?
Raise the camera AA samples and light samples in render settings, then re-render; higher sample counts trade time for cleaner images.

## Notes

Autodesk Arnold Renderer is a product of Autodesk, Inc. All trademarks belong to their respective owners. This page is an independent quick-start guide and is not affiliated with or endorsed by Autodesk.

<!-- m:0eb4e5f02e -->

