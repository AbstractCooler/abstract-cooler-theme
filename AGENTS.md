# AGENTS.md
- Abstract Cooler: site Astro 7 + Bulma, TypeScript strict. Node 24.x, doar pnpm (versiune fixată în package.json). Nu folosi npm/yarn.
- Comenzi: pnpm dev, pnpm check (înainte de commit), pnpm build. Ordinea: check, apoi build.
- Articole: src/content/blog (Markdown), schema în src/content.config.ts. Texte pagini: src/data/content/*.json, editabile din Sveltia CMS (/admin, configurație în public/admin/config.yml).
- Domeniul canonic e https://www.abstractcooler.ro (astro.config.mjs site + src/data/content/site.json url, ține-le sincronizate).
- Deploy: Vercel, automat la push pe main. Headerele de securitate sunt în vercel.json (public/_headers e format Netlify și NU se aplică pe Vercel).
- typescript rămâne pe ^6 (astro check nu merge cu TS 7). Nu-l actualiza.
- Nu comite secrete; variabilele de mediu stau în Vercel.
