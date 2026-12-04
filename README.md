# Cubeta

**A RAW photo developer that runs entirely in your browser.** No install, no account, and your photo never leaves your device.

**Try it:** https://www.lluisridao.com/herramientas/revelar-raw-online/

*(Interface in Spanish for now. [Leer en español ↓](#español))*

## What it does

- Opens camera RAW files (CR2, CR3, NEF, ARW, RAF, ORF, RW2, PEF, SRW, DNG and everything LibRaw reads) plus JPG, PNG and WebP.
- Develops them on the GPU at 16 bits per channel (half-float textures):
  - white balance (with a neutral eyedropper), exposure, contrast, highlights, shadows, whites, blacks, film-like highlight roll-off;
  - texture, clarity, dehaze, vibrance, saturation;
  - RGB and per-channel curves;
  - HSL mixer (8 bands) and spot colour with an eyedropper;
  - colour grading wheels (shadows / midtones / highlights / global);
  - sharpening, luminance and chroma noise reduction;
  - vignette, grain, glow and halation;
  - `.cube` 3D LUTs;
  - crop, straighten, rotate and flip.
- Before/after, split view, 100 % zoom and a clipping warning.
- Recipes (street, concert, portrait, self-portrait, B&W, selenium…) with 0–200 % strength, and your own presets.
- Full-resolution tiled export to JPG, PNG or WebP (sRGB), and a shareable "development card" with your settings.
- Settings can be saved and loaded as `.json`.

It does not catalogue or batch-process photos; darktable, RawTherapee and digiKam are better for that.

## How it works

- **RAW decoding:** [LibRaw](https://www.libraw.org/) compiled to WebAssembly ([libraw-wasm](https://github.com/ybouane/LibRaw-Wasm) 1.1.0, the single-threaded build, so it works without cross-origin isolation). It runs in a Web Worker loaded once from jsDelivr (~1 MB).
- **Processing:** a single WebGL2 fragment shader does the whole pipeline in linear light, with a downsampled blur pyramid for local contrast, clarity, dehaze, glow and noise reduction.
- **Everything is in one file:** `index.html`. No build step, no framework, no dependencies besides libraw-wasm.

If a RAW cannot be decoded, Cubeta falls back to the JPEG preview embedded in the file.

## Run it locally

Serve the folder with any static server and open it in a browser with WebGL2:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Printing

Cubeta exports in sRGB. If you print with an external lab, ask them for the ICC profile of their printer and paper so you can soft-proof and edit with that exact profile; otherwise the print may not match what you see.

## Feedback

Issues and pull requests are welcome, especially RAW files from cameras that fail to open.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
LibRaw is used under its own licence (LGPL-2.1 / CDDL-1.0); libraw-wasm is ISC.

Made by [Lluís Ridao](https://www.lluisridao.com), photographer and sysadmin in Barcelona, with the help of AI.

---

## Español

**Cubeta es un revelador RAW que funciona entero en el navegador.** Sin instalar nada, sin cuenta y sin que la foto salga de tu equipo.

**Pruébala:** https://www.lluisridao.com/herramientas/revelar-raw-online/

Abre los RAW de tu cámara (CR2, CR3, NEF, ARW, RAF, DNG…) y los revela a 16 bits con la tarjeta gráfica: balance de blancos, luz, curvas, mezcla de color, color puntual, ruedas de gradación, nitidez, reducción de ruido, viñeta, grano, halación y LUT `.cube`. Trae recetas, exporta a tamaño completo y genera una «ficha de revelado» para compartir los ajustes.

El motor RAW es LibRaw compilado a WebAssembly y el revelado es un único shader de WebGL2. Todo está en `index.html`.

Si vas a imprimir en un laboratorio externo, pídeles el perfil ICC de su impresora y papel para hacer la prueba en pantalla y editar con ese perfil exacto; si no, la copia puede salir distinta.

Licencia GPL-3.0 o posterior.
