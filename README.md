# DreamBox Image Converter

Upload a ZIP of images and get back an Excel sheet listing every image with its hosted link. Images are converted and resized with `sharp` on the way through.

Built for a catalogue workflow where a supplier sends a folder of photos and the shop needs a spreadsheet of links instead.

## What it does

1. You upload a `.zip` of images from the web page.
2. The server extracts the archive, converts and resizes each image with `sharp`, and serves it from `assets/`.
3. It writes an `.xlsx` workbook with ExcelJS (sheet `Image Links`: image name + URL).
4. Progress is streamed to the page over Socket.IO, and you download the workbook at the end.

## Run it locally

Requires Node.js 18+.

```bash
git clone https://github.com/kareemkhaalil/DreamBoxImageConverter.git
cd DreamBoxImageConverter
npm install
npm start
```

Then open http://localhost:3000 and upload a ZIP of images. Set `PORT` to run it somewhere else.

## Project layout

| Path | What it is |
| --- | --- |
| `lib/index.js` | Express server: upload, conversion, Excel export, Socket.IO progress |
| `lib/upload.html` | Upload page |
| `assets/` | Static files and generated images |

## Notes

- Uploaded and converted files stay on disk under `assets/`. Clear that folder between runs.
- There is no authentication on the upload endpoint, so run it locally or behind a proxy you control.
