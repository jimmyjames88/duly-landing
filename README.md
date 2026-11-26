# Duly landing page

A standalone, static Astro site for Duly. It does not host or build the Duly app.

## Develop

Requires Node.js 22.23.4 or newer.

```powershell
npm install
npm run dev
npm run check
```

## Demo and download links

By default, the demo links to `https://dulydemo.vercel.app` and the Windows download serves `public/Duly_0.1.0_x64-setup.exe`. To override either link, copy `.env.example` to `.env`, or set these variables in the hosting provider's build environment:

| Variable | Destination |
| --- | --- |
| `PUBLIC_DEMO_URL` | The deployed browser version of Duly |
| `PUBLIC_WINDOWS_DOWNLOAD_URL` | A direct link to the Windows `.exe` installer |

Use an `https://` URL (or `http://` for local testing) or a root-relative path such as `/demo/` or `/downloads/duly-setup.exe`. For a locally hosted installer, place the file in `public/` before building. Otherwise, link to the externally hosted installer.

Blank or unset variables use the defaults. Restart the dev server after editing `.env`, or rebuild for production. When releasing a new version, update the displayed version and the default installer path in `src/pages/index.astro`.

## Deploy

Run `npm run build` and publish `dist` to a static host. Use `npm run preview` to check the production build locally.
