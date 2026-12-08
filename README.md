# free$caler studio

A free image upscaler that runs entirely in your browser. Enlarge images 2×, 3×, 4×, 8× or 16× (or any custom size) with sharp, clean results. Your images are processed locally and never uploaded anywhere.

## Features

- Drag and drop, click to browse, or paste an image (PNG, JPG, WebP, including transparency)
- Scale presets: 2×, 3×, 4×, 8×, 16×, or any custom scale
- Set an exact output width and height in px or cm (with DPI)
- Four resampling methods: Lanczos 3 (sharpest), Bicubic, Bilinear, Nearest (pixel art)
- Adjustable sharpening (strength and radius)
- Before/after comparison slider with zoom and pan
- Export as PNG, JPG or WebP (huge outputs stream out as PNG)
- English and Indonesian interface (ID / EN)

## How it works

Upscaling creates new pixels between the original ones by weighting nearby pixels with a filter (the method you choose). Sharpening then restores edge contrast using an unsharp mask, which adds back the difference between the image and a blurred copy of itself.

This is classic resampling, not AI. The image becomes larger and crisper, but detail that was never captured in the original can't be invented.

## Size limits

The app puts no cap on the scale or the output size. Type any scale or any width and height.

- Outputs up to 64 MP (and 16384 px per side) are drawn on a canvas and can be exported as PNG, JPG or WebP.
- Anything bigger is streamed row by row straight into a PNG file, so memory use stays small. You get a downsized preview in the viewer and the full-size file as a PNG download.

The real limits are your device and your patience: very large outputs take a long time (a 40,000 × 40,000 px result is 1.6 billion pixels), and the source image still has to fit in memory. If an output is too big for your device, the app tells you instead of crashing. PNG itself supports up to about 2 billion pixels per side.

## Privacy

Everything happens in your browser. No image is sent to any server.

## Usage

Open the published page, add an image, choose a size and method, then press **Upscale** and **Download**.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE) for what is and isn't allowed.
