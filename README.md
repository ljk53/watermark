# Watermark Tool

Add watermarks to photos and PDFs — directly in your browser.

**No uploads. No servers. 100% private.**

Your files never leave your device. All processing happens locally using the Canvas API and JavaScript. Nothing is sent over the network.

![Watermark Tool Screenshot](.github/screenshot.png)

## Features

- **Photos & PDFs** — drag-and-drop any image or PDF file
- **Text or image watermarks** — use custom text or upload a logo/image
- **Live preview** — see changes instantly as you adjust settings
- **Full control** — font, size, opacity, rotation, spacing, color, and layout
- **Multiple layouts** — tiled (full coverage), centered, or corner placement
- **PDF security modes** — rasterized (baked into pixels, tamper-proof) or overlay (preserves selectable text)
- **Multi-page PDF support** — watermark every page at once
- **Mobile-friendly** — responsive design works on any screen size

## Usage

Visit **[ljk53.github.io/watermark](https://ljk53.github.io/watermark)** — or open `index.html` locally. No build step, no dependencies to install.

1. Drop a photo or PDF onto the upload area
2. Choose text or image watermark mode
3. Adjust settings to your liking
4. Hit **Download** to save the watermarked file

## Privacy

This tool is a single HTML page with zero network requests. Your files are processed entirely in-browser using:

- **Canvas API** for image rendering
- **PDF.js** for reading PDFs
- **pdf-lib** / **jsPDF** for writing PDFs

All libraries are bundled locally — no CDN calls, no analytics, no tracking.

## License

MIT
