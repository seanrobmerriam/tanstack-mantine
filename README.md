# Readme

Preconfigured With `tailwind`.
Use `biome` instead of `eslint` and `prettier` for linting and formatting. (please install `biome` extension in your editor)

Optional: Run `npm run setup` to setup the commit hook

Dev: `npm run dev`  
Build: `npm run build`  
Start: `npm start` (Note: If you are not using Cloudflare, please change the Start command to `npm run build && vinxi start` in package.json and read the comment in `app.config.ts`)

hint: to type check, just run `npx tsc`, works everywhere

Ready to deploy on Cloudflare Workers:

1. Sign in to Cloudflare
2. Navigate to `Workers & Pages`
3. Click `Create`, then import this repository
4. Give the Worker a name, and set `name` in `wrangler.toml` to the same name
5. Build command: `npm run build`
6. Deploy command: `npx wrangler deploy`
7. Finally `Save and Deploy`

To deploy from your own machine instead, run `npm run deploy`.
