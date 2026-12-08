# free$caler studio

A free image upscaler that runs entirely in your browser. Enlarge images 2×, 3×, 4×, 8×, 16× or any custom size. Your images are processed locally and never uploaded anywhere.

## Features

- Drag and drop, click to browse, or paste an image (PNG, JPG, WebP, including transparency)
- Scale presets: 2×, 3×, 4×, 8×, 16×, or any custom scale
- Set an exact output width and height in px or cm (with DPI)
- **AI upscaling** (Real-ESRGAN): a photo/general model and an anime/illustration model, for much sharper results
- Classic methods too: Lanczos 3, Bicubic, Bilinear, Nearest (pixel art)
- Adjustable sharpening (strength and radius)
- Before/after comparison slider with zoom and pan
- Export as PNG, JPG or WebP (huge outputs stream out as PNG)
- English and Indonesian interface (ID / EN)

## Repo layout

```
index.html                  the whole app
models/general.onnx         AI model: photos / general (about 5 MB)
models/anime.onnx           AI model: anime / illustration (about 2.5 MB)
LICENSE
THIRD-PARTY-NOTICES.md
README.md
```

Keep the `models` folder next to `index.html`. The AI methods load the models from there. The AI engine (onnxruntime-web) is loaded from the jsDelivr CDN the first time an AI method is used, so that first run needs internet. If the AI can't load, the app falls back to Lanczos and says so.

## How it works

**AI methods.** A small neural network (Real-ESRGAN, "compact" versions) trained on many images. It redraws edges and texture instead of only smoothing between pixels, so results are much sharper than classic resampling. It upscales 4× per pass. For other scales the result is resampled to your size (above 8× it runs a second pass). The extra detail is a plausible guess, not recovered truth. Use the anime model for flat colours and clean outlines, and the general model for photos. If your browser supports WebGPU it is used automatically and is much faster; otherwise it runs on the CPU.

**Classic methods.** New pixels are made between the original ones by weighting nearby pixels with a filter. Sharpening then restores edge contrast with an unsharp mask. This makes the image larger, but can't add detail, so big enlargements look soft.

The sharpening slider defaults to 0 for the AI methods (their output is already sharp) and 60% for the classic ones.

## Size limits

The app puts no cap on the scale or the output size. Type any scale or any width and height.

- Outputs up to 64 MP (and 16384 px per side) are drawn on a canvas and can be exported as PNG, JPG or WebP.
- Anything bigger is streamed row by row straight into a PNG file, so memory use stays small. You get a downsized preview in the viewer and the full-size file as a PNG download.

The real limits are your device and your patience. Very large outputs take a long time (a 40,000 × 40,000 px result is 1.6 billion pixels), and AI upscaling needs memory for the 4× intermediate image. If an output is too big for your device, the app tells you instead of crashing.

## Privacy

Everything happens in your browser. No image is sent to any server. The only downloads are the app files, the AI engine from the CDN, and the model files.

## Usage

Open the published page, add an image, choose a size and method, then press **Upscale** and **Download**.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE) for what is and isn't allowed. Third-party components keep their own licenses: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
