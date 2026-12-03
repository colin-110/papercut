# Papercut

Convert photos to PDF and PDF pages to images, right in your browser. Files never leave your device: there is no server to upload them to.

**[Try it](https://colin-110-papercut.vercel.app)**: no account needed.

![Papercut](docs/screenshot.jpg)

## What it does

- Turns images into a PDF, and merges PDFs into one.
- Renders PDF pages to JPG, PNG or WEBP.
- Converts batches of images and downloads them as a ZIP.
- Reads PDF, JPG, PNG, WEBP, GIF and SVG, with quality controls, reordering and removal.
- Rejects unsupported files and files over 250 MB.

## Privacy

There is no upload API or processing backend. Files are read with browser APIs and processed locally with PDF.js, pdf-lib, Canvas and JSZip, and the results are downloaded straight from the browser.

## Run Locally

Requirements: Node.js 22 or newer and npm.

```bash
git clone https://github.com/colin-110/papercut.git
cd papercut
npm ci
npm run dev
```

Open the local URL printed by Vite.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Type-check and create the production bundle in `dist/`. |
| `npm run preview` | Serve the production bundle locally. |
| `npm run lint` | Run Oxlint. |
| `npm ci` | Install the exact lockfile dependencies. |

## Architecture

```text
Browser UI
  -> local File and Blob APIs
  -> Canvas / PDF.js / pdf-lib / JSZip
  -> browser download
```

There is no application server in the conversion path. `src/App.tsx` owns the workflow and conversion pipeline. `src/Papercut.css` owns the product styling. `.github/workflows/ci.yml` runs lint and production build checks on pushes and pull requests.

## Hosting

The live app is on Vercel. Papercut can be hosted on any static host. The production output is the `dist/` directory.

See [DEPLOYMENT.md](DEPLOYMENT.md) for security headers.

For Cloudflare Pages, Netlify, or Vercel use:

- Build command: `npm run build`
- Output directory: `dist`
- Node.js version: `22`

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. All changes must preserve the local-only processing model and pass lint and build checks.

## Security

Please report suspected vulnerabilities privately as described in [SECURITY.md](SECURITY.md). Do not open a public issue containing a private document, secret, or exploitable detail.

## License

Papercut is released under the MIT License. See [LICENSE](LICENSE).
