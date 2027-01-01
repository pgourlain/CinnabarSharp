# CinnabarSharp

A cross-platform image editor inspired by [Paint.NET](https://www.getpaint.net/), written in C# with .NET 10 and [Avalonia](https://avaloniaui.net/). It runs on Windows, macOS and Linux with the same rendering on all three.

> **Status: early development.** Documents, layers, file formats, undo/redo, selections, clipboard, painting and text tools, the Image menu, adjustments, effects, photo tools, the SVG editor and the MCP server for AI agents work; the UI review is in progress. See the [roadmap](tasks.md).

![CinnabarSharp main window](docs/screenshot.png)

The SVG editor, with one of every kind of object (rectangle, rounded rectangle with a gradient, ellipse with a radial gradient, clipped picture, line, polygon, star, Bézier curve, blob, group with text):

![CinnabarSharp SVG editor](docs/screenshot-svg.png)

## Features

- **SVG drawings**: open and edit `.svg` files and save them back as SVG, keeping the file's own XML where you did not touch it. Select, node (edits any point of any shape), pen, pencil, rectangle, ellipse, line, polygon/star, a library of 120+ ready-made shapes, text, gradient and eyedropper tools; Objects panel (reorder, group, hide, lock, rename) and Properties panel (position and size, fill and stroke with gradients, opacity, stroke options, text); align, distribute, flip, rotate; Path menu with union, difference, intersection, exclusion, division, stroke to path, combine, break apart, simplify; pictures in a drawing (embedded or linked, clip, edit the pixels in a raster tab); export to PNG, JPEG and more at any size. Unlimited undo, one step per gesture. Drawings with thousands of paths are drawn in the background.
- **Multiple images in tabs**, with unsaved-changes prompts on close and quit.
- **Layers**: add, delete, duplicate, reorder, merge down, flatten, import from file, flip; per-layer visibility, opacity and blend mode (Paint.NET's 14 modes plus Hard Light and Soft Light), with live preview in Layer Properties.
- **File formats**: PNG, JPEG, BMP, GIF, TIFF, WebP, and OpenRaster (`.ora`) to keep layers (Save suggests it for images with layers and never flattens them; File › Export As writes a flat copy); SVG files open as drawings (see above), or **Open as Image** rasterizes one, and Layers › Import From File places an SVG as a layer (a logo on a photo); HEIC/HEIF photos can be opened (not saved: no HEVC encoder is available). Files are recognised by content when the extension is missing or wrong, and photos with a color profile (e.g. iPhone Display P3) are converted to sRGB.
- **Undo/redo** with a History panel (click a step to jump to it).
- **Selections**: rectangle, ellipse, lasso and magic wand with Paint.NET's modes (replace, union, exclude, xor, intersect), marching ants, resize handles on rectangle and ellipse selections, Escape to deselect, move selection / selected pixels, crop to selection, erase, fill; cut/copy/paste with the system clipboard.
- **Painting**: paintbrush (hardness, pen pressure), pencil, eraser, clone stamp, recolor, paint bucket, color picker, line/curve with editable Bézier handles, rectangle/rounded rectangle/ellipse shapes and gradients (linear, radial, diamond, conical; color or transparency mode), with primary/secondary colors (hex and RGB shown in the Colors panel, HSV and alpha in a tooltip) and a color dialog.
- **Text**: system fonts, size, bold, italic, underline, alignment; the text stays editable (caret, selection, clipboard, style changes) until you finish it.
- **Adjustments**: auto-level, black and white, brightness/contrast, curves, hue/saturation, invert, levels (with histograms and per-channel mode), posterize, sepia — with live preview.
- **Effects**: Gaussian/motion/radial/zoom blur, glow, sharpen, vignette, add noise, median, bulge, frosted glass, pixelate, twist, edge detect, emboss, relief, cartoon (flat colors with black outlines), clouds, Mandelbrot — with live preview and Repeat Last Effect.
- **Photo menu** (iPhone-like): Auto-Enhance, Adjust Photo (exposure, brilliance, highlights, shadows, contrast, brightness, black point, saturation, vibrance, warmth, tint, sharpness, definition, noise reduction, vignette), filters with thumbnails (Vivid, Dramatic, Mono, Silvertone, Noir…), Straighten (Auto detects the tilt); hold to compare before/after.
- **Photos for the TV**: crop tool locked to 16:9 (or 4:3, 3:2, 1:1…), Prepare for TV at 2K, 4K or 8K (crop to fill with a 16:9 frame you place on the photo, fit with plain or blurred borders, two portraits side by side), JPEG export with quality and sRGB profile, and a whole folder at once.
- **Comic pages**: Photo › Comic Page assembles open images or files into a comic page (A4, square or 16:9, 16:9 4K by default; 11 layouts including a large centre photo and a centre photo overlapping the others; gutters, borders, white or black page, recently used layouts first); click a panel on the canvas and drag the photo to frame it, zoom it, or swap photos (with thumbnails), move a photo to a neighbouring panel with the arrows on the selected one (sideways, up, down or diagonally; the two photos trade places), drag the gutters to resize the panels, then apply.
- **Image menu**: resize image (resampling choice), canvas size with anchor, rotate, flip, crop to selection.
- **Grid, rulers and guides**: show a grid over an image or a drawing and snap the drawing tools to it (size in the options bar, View menu toggles); rulers along the top and left, guide lines dragged out of them that tools snap to.
- **Zoom and pan** like Paint.NET: zoom presets, best fit, Ctrl/⌘ + wheel and trackpad pinch around the mouse, pan with Space + drag, middle mouse or the Pan tool.
- **AI agents (MCP)**: Claude Code, Claude Desktop and other MCP clients can open, edit and save images and SVG drawings (`svg_` tools), headless (`CinnabarSharp --mcp`) or in the running app while you watch (`--mcp --attach`). File access is limited to allowed folders, and every edit can be undone. See [docs/mcp.md](docs/mcp.md).
- **Automation**: `CinnabarSharp --run script.txt --input ~/Photos/*.heic` runs a text script of image operations (the MCP tools: open, effects, resize, SVG drawing, save…) on one or many files without a window. See [docs/automation.md](docs/automation.md).
- **Updates**: after you agree once, the app looks for a newer release on GitHub when it starts (in the background, at most once a day), and shows a banner with a link to the download page; Help › Check for Updates does it on demand. It sends one request and nothing about you, and never installs anything.
- **Native feel on each OS**: macOS menu bar and ⌘ shortcuts, in-window menu and Ctrl shortcuts on Windows and Linux, native file dialogs, drag and drop, recent files.

## Download

Pre-built packages for Windows, macOS (Apple Silicon and Intel) and Linux are attached to each [release](https://github.com/pgourlain/CinnabarSharp/releases). They are self-contained (no .NET install needed) but not yet signed:

- **Windows**: unzip and run `CinnabarSharp.exe` (SmartScreen may warn: *More info → Run anyway*).
- **macOS**: open the `.dmg` and drag `CinnabarSharp.app` to Applications. The app is not notarized, so macOS blocks the first launch (the right-click → *Open* trick no longer works on macOS 15+): open *System Settings › Privacy & Security* and click **Open Anyway**, or run `xattr -dr com.apple.quarantine /Applications/CinnabarSharp.app`. The disk image also contains a *Read Me First* with these steps.
- **Linux**: extract the `.tar.gz` and run `./CinnabarSharp`.
- **Arch / Omarchy**: download the `.pkg.tar.zst` of the release and install it with `sudo pacman -U <file>` (menu entry and `cinnabarsharp` command included).

## Build and run

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project CinnabarSharp.Desktop            # start the app
dotnet run --project CinnabarSharp.Desktop -- a.png   # open files at startup
dotnet test CinnabarSharp.slnx                        # run all tests
packaging/package.sh osx-arm64 0.1.0                  # build a package (win-x64, linux-x64, osx-arm64, osx-x64)
```

Pushing a tag such as `v0.1.0` builds the packages for every OS and publishes a GitHub release.

## Project layout

| Project | Contents |
|---|---|
| `CinnabarSharp.Core` | Document model, layers, compositing, file formats. No UI code; builds and tests without any UI framework. |
| `CinnabarSharp.Mcp` | MCP server (tools, resources, allowed folders), built on Core only; hosted by the desktop executable with `--mcp`. |
| `CinnabarSharp.Desktop` | Avalonia desktop app (MVVM). |
| `CinnabarSharp.Core.Tests` | Unit tests, including a checksum test that keeps blend modes bit-identical on every OS. |
| `CinnabarSharp.Desktop.Tests` | Headless UI tests that drive the real window and save screenshots. |
| `CinnabarSharp.Mcp.Tests` | Integration tests that start `CinnabarSharp --mcp` and drive it over stdio like an agent. |

CI builds and tests on Windows, macOS and Linux, and publishes the UI screenshots of each OS as artifacts so they can be compared.

## Credits and license

MIT — see [LICENSE](LICENSE).

Parts of the code are ported from [Pinta](https://github.com/PintaProject/Pinta) (MIT), whose original copyright headers are kept in those files. Image decoding and encoding use [Magick.NET](https://github.com/dlemstra/Magick.NET).
