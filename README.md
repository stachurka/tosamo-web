# tosamo.eu – stránka „Připravujeme“

Čistě statický web: jedno HTML s vloženým CSS, žádný JavaScript, písmo Urbanist hostované u nás (bez Google Fonts, takže bez cookie lišty kvůli fontům). Celá stránka má asi 60 kB.

## Co je uvnitř

| Soubor | K čemu |
| --- | --- |
| `public/index.html` | stránka; title, description, canonical, Open Graph, strukturovaná data (Organization + WebSite) |
| `public/404.html` | chybová stránka v brandu (`noindex`) |
| `robots.txt`, `sitemap.xml` | pro vyhledávače |
| `og-image.png` | náhled při sdílení na Facebooku, LinkedInu a WhatsAppu (1200 × 630) |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | ikony |
| `logo.png` | logo pro Google (strukturovaná data) |
| `public/fonts/` | Urbanist (variabilní, latin + latin-ext pro češtinu), licence OFL |
| `public/_headers` | cache pro Cloudflare |

## Nasazení: Cloudflare Workers

Web běží na Cloudflare (Workers se statickými soubory) napojeném na tenhle repozitář. Každý `git push` do větve `main` ho sám aktualizuje.

- Soubory webu jsou ve složce `public/`, nastavení v `wrangler.jsonc`.
- V Cloudflare: Build command prázdný, Deploy command `npx wrangler deploy`.
- Doména tosamo.eu má nameservery u Cloudflare; www.tosamo.eu se přesměrovává na tosamo.eu.
- `public/_headers` nastavuje cache pro fonty a obrázky, `public/404.html` je chybová stránka.

Až přijde kompletní web v Astru: Build command `npm run build` a v `wrangler.jsonc` změnit `directory` na `./dist`.

## Po spuštění (SEO)

1. **Google Search Console**: přidej doménu tosamo.eu, ověř přes DNS a odešli `https://tosamo.eu/sitemap.xml`.
2. **Bing Webmaster Tools**: import ze Search Console jedním klikem (Bing pohání i ChatGPT a Copilot vyhledávání).
3. **Seznam Webmaster** (webmaster.seznam.cz): v Česku pořád důležitý, přidej web a sitemapu.
4. **Cloudflare Web Analytics**: zapni v projektu (bez cookies, nic do kódu).
5. **Firemní profil na Googlu**: jakmile budete mít kontakt, kvůli „Praha“ a „Kladno“.
6. Otestuj: pagespeed.web.dev, search.google.com/test/rich-results a náhled sdílení (developers.facebook.com/tools/debug).

## Až se něco změní

- Při každé úpravě obsahu přepiš `<lastmod>` v `sitemap.xml`.
- Kontakt (e-mail, telefon) zatím na stránce není. Až bude, přidej ho do patičky a do strukturovaných dat (`"email"`, `"telephone"`).
