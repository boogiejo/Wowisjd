YukiOS on Cloudflare Workers (Static Assets)
=============================================
Public URL: https://yukios.0c00kgt0.workers.dev/
Links: see yukios_links.txt (the ?id=&key=&v= part is ignored by the page,
so every link opens the same public YukiOS).

Deploy from a computer with Node (one time, ~2 min):
  cd yukios-cloudflare
  npx wrangler login
  npx wrangler deploy

Deploy from iPhone only: push this folder to a GitHub repo, then in Cloudflare
Workers & Pages > Create > Import a repository. Worker name must be: yukios
Build command: (leave empty)   Deploy command: npx wrangler deploy
