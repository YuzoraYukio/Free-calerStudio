# free$caler studio

A free image upscaler that runs entirely in your browser. Enlarge images 2×, 3×, 4×, 8× or 16× (or any custom size) with sharp, clean results. Your images are processed locally and never uploaded anywhere.

## Features

- Drag and drop, click to browse, or paste an image (PNG, JPG, WebP, including transparency)
- Scale presets: 2×, 3×, 4×, 8×, 16×, or a custom scale
- Set an exact output width and height in px or cm (with DPI)
- Four resampling methods: Lanczos 3 (sharpest), Bicubic, Bilinear, Nearest (pixel art)
- Adjustable sharpening (strength and radius)
- Before/after comparison slider with zoom and pan
- Export as PNG, JPG or WebP
- English and Indonesian interface (ID / EN)

## How it works

Upscaling creates new pixels between the original ones by weighting nearby pixels with a filter (the method you choose). Sharpening then restores edge contrast using an unsharp mask, which adds back the difference between the image and a blurred copy of itself.

This is classic resampling, not AI. The image becomes larger and crisper, but detail that was never captured in the original can't be invented.

## Limits

There is no limit built into the app. The real limit is your device: very large outputs (for example a big photo at 16×) need a lot of memory and may be slow, or fail if your browser runs out of memory or exceeds its maximum canvas size. If that happens, lower the scale.

## Privacy

Everything happens in your browser. No image is sent to any server.

## Usage

Open the published page, add an image, choose a size and method, then press **Upscale** and **Download**.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE) for what is and isn't allowed.
