# Abstract Cooler

Hub de gaming, cinema și tech: știri, recenzii și meme-uri, zilnic.
Site live: https://www.abstractcooler.ro
Facebook: https://www.facebook.com/AbstractCooler · Instagram: https://www.instagram.com/abstract.cooler/

## Stack
- Astro 7 + Bulma, TypeScript strict
- Conținut editabil din panoul Sveltia CMS la /admin (articolele sunt fișiere Markdown în src/content/blog, textele paginilor în src/data/content/*.json)
- Deploy automat pe Vercel la fiecare push pe main; Vercel Analytics activ
- Node 24.x, pnpm (versiunea e fixată în package.json, câmpul packageManager)

## Dezvoltare locală
pnpm install
pnpm dev
pnpm check   # verificare de tipuri, înainte de commit
pnpm build   # build de producție

Folosește doar pnpm, nu npm/yarn (pnpm-lock.yaml e sursa de adevăr).

## Publicare articole
Din /admin → Articole Blog. Fiecare articol are titlu, dată, descriere (120-160 de caractere, apare în liste și pe Google), etichete, imagine principală și conținut. Imaginile încărcate ajung în public/images.

## Structură
- src/pages — rutele site-ului (/, /about, /services, /blog, /blog/[slug], /contact, /rss.xml)
- src/content/blog — articolele
- src/data/content — textele editabile din CMS
- src/components, src/layouts — componente și layout
- public/admin/config.yml — configurația panoului CMS
- vercel.json — headerele de securitate pentru producție

## Licență
Codul pornește de la template-ul MIT „astro-wellness” (vezi LICENSE); conținutul Abstract Cooler (articole, imagini, logo) aparține Abstract Cooler.
