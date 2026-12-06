# Church at Witch Wells

A custom Astro website for Church at Witch Wells in Witch Wells, Arizona.

## Development

```sh
npm install
npm run dev
```

Build and preview:

```sh
npm run build
npm run preview
```

## Deployment

The production site is hosted on the church's existing server. The deployment command follows the same SSH + rsync pattern as the Scarlett Gately Moore blog, using port 333.

Set these environment variables locally before deploying:

- `CHURCH_DEPLOY_HOST`: SSH host name
- `CHURCH_DEPLOY_USER`: SSH user
- `CHURCH_DEPLOY_PATH`: absolute destination directory on the server

Then run `npm run deploy`. Do not commit private keys, credentials, or server-specific secrets.

## Site details

- Public website: https://churchatwitchwells.org/
- YouTube: https://www.youtube.com/@churchatwitchwell
