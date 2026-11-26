# tosamo.eu – stránka „Připravujeme“

Čistě statický web: jedno HTML s vloženým CSS, žádný JavaScript, písmo Urbanist hostované u nás (bez Google Fonts, takže bez cookie lišty kvůli fontům). Celá stránka má asi 60 kB.

## Co je uvnitř

| Soubor | K čemu |
| --- | --- |
| `index.html` | stránka; title, description, canonical, Open Graph, strukturovaná data (Organization + WebSite) |
| `404.html` | chybová stránka v brandu (`noindex`) |
| `robots.txt`, `sitemap.xml` | pro vyhledávače |
| `og-image.png` | náhled při sdílení na Facebooku, LinkedInu a WhatsAppu (1200 × 630) |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | ikony |
| `logo.png` | logo pro Google (strukturovaná data) |
| `fonts/` | Urbanist (variabilní, latin + latin-ext pro češtinu), licence OFL |
| `_headers` | cache pro Cloudflare Pages |

## Nasazení: Cloudflare Pages

Web běží na Cloudflare Pages napojeném na tenhle repozitář. Každý `git push` do větve `main` ho sám aktualizuje.

- Framework preset: **None**, build command prázdný, output directory `/`.
- Doména tosamo.eu má nameservery u Cloudflare; www.tosamo.eu se přesměrovává na tosamo.eu.
- `_headers` nastavuje cache pro fonty a obrázky.

Až přijde kompletní web v Astru, stačí v nastavení projektu změnit preset na **Astro** (build `npm run build`, output `dist`).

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
