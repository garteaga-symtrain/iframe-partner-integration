# iframe-partner-integration

A static test page that loads a SymTrain deep link with a token inside an iframe, the way a partner site embeds it.

## Use

1. Generate a token with the public API (`POST /v3/access-api/user/token`), using the environment that matches the deep link.
2. Paste `<deepLink>?token=<token>` into the input and click **Load**.

Tokens are single-use, so generate a new one for each load.

## Requirements for the embed to work

- **Serve the page over HTTPS.** On a plain-http parent page, the app's session cookie is dropped inside the iframe, and the app falls back to the Keycloak login, which refuses to be framed ("refused to connect"). Vercel serves HTTPS by default.
- **The browser must allow third-party cookies for `*.symtrain.com`.** Safari, and Chrome incognito, block them by default.

## Deploy

This is a plain static site, with no build step. Import the repo in Vercel and leave the framework preset as "Other".

## Local run

Serve the page over HTTPS, for example:

```bash
mkcert localhost
npx http-server -S -C localhost.pem -K localhost-key.pem
```
