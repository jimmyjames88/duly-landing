# Duly landing page

A standalone, static Astro site for Duly. It does not host or build the Duly app.

## Develop

Requires Node.js 22.23.4 or newer.

```powershell
npm install
npm run dev
npm run check
```

## Set the Demo and Download links

Copy `.env.example` to `.env`, or set these variables in the hosting provider's build environment:

| Variable | Destination |
| --- | --- |
| `PUBLIC_DEMO_URL` | The deployed browser version of Duly |
| `PUBLIC_WINDOWS_DOWNLOAD_URL` | A direct link to the Windows `.exe` installer |

Use an `https://` URL (or `http://` for local testing) or a root-relative path such as `/demo/` or `/downloads/duly-setup.exe`. If the installer will be served by this Astro site, place it in `public/downloads/` before building. Otherwise, link to the externally hosted installer.

Unset links display as “Coming soon” independently, without navigating to a placeholder. Restart the dev server after editing `.env`, or rebuild for production.

## Deploy

Run `npm run build` and publish `dist` to a static host. Use `npm run preview` to check the production build locally.
