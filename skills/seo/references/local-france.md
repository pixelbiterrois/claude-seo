# Local SEO in France: Directories, Legal Notices, Query Patterns

> Load when the business or the audited site is in France (`.fr`, `+33`, French postal code, French content). It adds to `local-seo-signals.md`; it does not replace it. The US directories there (Yelp, BBB, Data Axle) matter little in France, so swap them for the sources below. Labels follow that file's Source Key. Anything marked "verify" must be checked on the live source before it is stated as fact.

## Citation sources to check (replace the US Tier 1 list)

| Source | Why it matters | Check |
|--------|---------------|-------|
| Google Business Profile | Primary local pack factor | Category, hours, service area, photos |
| PagesJaunes (Solocal) | Main French business directory, also feeds other listings | `site:pagesjaunes.fr "Nom de l'entreprise"`; free listing exists, paid upsells are optional |
| Bing Places | Feeds Copilot and other assistants | Claim and mirror the GBP data |
| Apple Business (formerly Apple Business Connect) | Apple Maps and Siri | Claim; verify the current product name on Apple's site |
| Mappy | French maps and local search | Listing exists and matches |
| Facebook page, Instagram | Often the second thing a customer checks | Same name, address, phone, hours |
| Vertical sources | Restaurants: TripAdvisor, TheFork. Health: Doctolib. Trades: Houzz, Travaux.com. Hotels: Booking.com. | Pick only those that exist for the vertical |
| Legal and company data | Annuaire des Entreprises (data.gouv.fr), Pappers, Societe.com expose the SIREN, SIRET and address | The registered address must not contradict the NAP shown on the site (see NAP below) |

Local chambers (CCI, Chambre de Métiers et de l'Artisanat) and town business associations ("association de commerçants", "union commerciale") are the French equivalent of the Chamber and BBB authority signals in `seo-local`.

## NAP rules specific to France

- **Phone format**: display `04 67 00 00 00` or `+33 4 67 00 00 00` consistently; in schema and `tel:` links use E.164 (`+33467000000`), no spaces, no leading 0.
- **Address**: number, street, postal code, city, in that order. Use `addressCountry: "FR"` in schema.
- **Name**: the trade name (enseigne) customers know, as on GBP. A different legal name (raison sociale) belongs in the mentions légales, not in the title tag. If the GBP name adds keywords to the trade name, flag it as a guideline risk (GBP policy: use the real-world name), do not recommend it.
- **Sole traders and home offices**: many French micro-entrepreneurs work from a home or shared address. On GBP, a service-area business that does not receive customers at that address should hide it and list its service area. Confirm with the owner before suggesting it.

## Mandatory legal pages (a trust and E-E-A-T signal, check presence)

Primary sources to verify before quoting an article number: Légifrance (LCEN, loi n° 2004-575), CNIL.

- **Mentions légales**: identity of the publisher (name or company name, address, phone, e-mail), SIREN or SIRET and RCS or RM number where applicable, publication director for companies, host name and address. Sole traders have the same duty to identify themselves; the rules on a separate contact address differ by status (verify).
- **VAT status**: a business in franchise en base de TVA must say so on quotes and invoices ("TVA non applicable, art. 293 B du CGI"). Prices shown as HT with that mention are normal for B2B only; for B2C the displayed price is TTC.
- **Cookies and trackers**: CNIL requires consent before non-essential trackers, with refusal as easy as acceptance. Flag Google Analytics, Meta Pixel and embedded third-party widgets loaded before consent. Third-party fonts and embeds loaded from external servers can also set data flows before consent; self-hosting avoids the question.
- **Politique de confidentialité** (RGPD): who collects, why, how long, how to exercise rights; required if the site has a contact form or newsletter.
- **Online reviews**: the Code de la consommation (art. L111-7-2 and D111-17) requires platforms and businesses that publish consumer reviews to state whether reviews are checked and how. Do not recommend publishing selected reviews on the site without that statement. See also the `seo-local` rule against review gating.

## Query patterns and content (French market)

- Core pattern: **service + ville** ("plombier Béziers", "restaurant Béziers centre", "ostéopathe Béziers"). Also **service + département** or region for service-area businesses ("création de site Hérault", "Occitanie"). Neighbouring communes belong in a service-area list and in `areaServed`, not in copy-pasted pages: the swap test in `seo-local` applies in full.
- "Près de moi" is common, but French users also use "pas cher", "ouvert dimanche", "ouvert maintenant", "avec parking" and "devis gratuit". Cover opening hours and price signals in the page text, not only in GBP.
- Use accents and the exact town spelling. Spellings of a name with and without hyphen or "Saint" vs "St" are separate queries; use the official name in titles, and variants once in the body.
- Titles: about 60 characters. Pattern: `Service à Ville | Nom` or `Service Ville : promesse | Nom`. H1: one per page, service + ville in natural French.
- Language: `<html lang="fr">`; add `hreflang` only when another language version exists. For tourist-heavy areas, an English page is a content decision, not a ranking fix.
- Seasonal and local calendar content (marchés, fêtes locales, vacances scolaires by zone) is a legitimate local content source; keep it factual and dated.

## Schema choices for French businesses

- Use the specific `@type` from `local-schema-types.md` (e.g. `Restaurant`, `Dentist`, `HairSalon`, `Electrician`), with `address.addressCountry: "FR"`, `addressRegion` as the region name (e.g. Occitanie) and `addressLocality` as the commune.
- `areaServed`: list communes as `City` objects (or the département as `AdministrativeArea`) rather than a free-text string.
- `openingHoursSpecification`: include midday closures as two ranges per day. Do not publish `aggregateRating` for reviews the business controls (Google treats them as ineligible; see `seo-schema`).

## Static-site and small-business notes

Small French businesses are often on a static site (Cloudflare Pages or Workers, Netlify, GitHub Pages). Check that the following are served by the static build, since there is no CMS plugin to add them: `sitemap.xml` and `robots.txt` at the root, canonical tags, a custom 404 page that returns status 404, the www and non-www redirect, HTTPS redirect, and `Cache-Control` headers on assets. A contact form needs a form backend or a Worker; flag a form whose action points nowhere.

## Sources and assumptions

Directory names and legal pages reflect general knowledge of the French market and were not re-verified on each live source in this release. Statements marked "verify" must be checked against Légifrance, CNIL or the directory itself before being presented as fact in a client report. This is a risk flag, not legal advice.
