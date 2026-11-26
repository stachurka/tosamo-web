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
| `CNAME` | doména pro GitHub Pages |
| `_headers` | cache pro Cloudflare Pages nebo Netlify (GitHub Pages ho ignoruje) |

## Nasazení (doporučeno: GitHub Pages)

1. Na GitHubu vytvoř repozitář (třeba `tosamo-web`) a nahraj do něj obsah téhle složky (ne složku samotnou).
2. Settings → Pages → Source: *Deploy from a branch*, větev `main`, složka `/ (root)`.
3. U registrátora domény tosamo.eu nastav DNS:
   - 4× záznam `A` pro `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` pro `www` → `<tvuj-github-login>.github.io`
4. Settings → Pages: zkontroluj Custom domain `tosamo.eu` a zapni **Enforce HTTPS**.

Alternativa: Cloudflare Pages (zdarma, rychlejší CDN v Česku, `_headers` funguje), stačí připojit stejný repozitář.

## Po spuštění (SEO)

1. **Google Search Console**: přidej doménu tosamo.eu, ověř přes DNS a odešli `https://tosamo.eu/sitemap.xml`.
2. **Bing Webmaster Tools**: import ze Search Console jedním klikem (Bing pohání i ChatGPT a Copilot vyhledávání).
3. **Seznam Webmaster** (webmaster.seznam.cz): v Česku pořád důležitý, přidej web a sitemapu.
4. **Firemní profil na Googlu**: jakmile budete mít kontakt, kvůli „Praha“ a „Kladno“.
5. Otestuj: pagespeed.web.dev, search.google.com/test/rich-results a náhled sdílení (developers.facebook.com/tools/debug).

## Až se něco změní

- Při každé úpravě obsahu přepiš `<lastmod>` v `sitemap.xml`.
- Kontakt (e-mail, telefon) zatím na stránce není. Až bude, přidej ho do patičky a do strukturovaných dat (`"email"`, `"telephone"`).
