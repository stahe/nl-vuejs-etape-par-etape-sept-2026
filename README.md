# Stapsgewijze inleiding tot het Vue.js-framework

📖 **Lees de tutorial: [https://stahe.github.io/nl-vuejs-etape-par-etape-sept-2026/](https://stahe.github.io/nl-vuejs-etape-par-etape-sept-2026/)**

Deze cursus leert u hoe u met het framework [Vue.js](https://vuejs.org) 3 een webapplicatie bouwt: een **single-page-applicatie** (SPA), waarvan de pagina's **in de browser** worden gerenderd op basis van JSON-gegevens van een server.

Hij sluit aan op de cursus [Stapsgewijze inleiding tot het webframework NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/) en biedt een ander perspectief:

| NestJS-cursus | Vue.js-cursus |
|---|---|
| de server rendert HTML-pagina's (Handlebars) | de browser rendert pagina's (Vue.js) |
| de browser toont wat hij ontvangt | de server levert alleen JSON |
| controllers, views, `res.render` | `.vue`-componenten, router, stores |
| woordenboeken gelezen door de server | woordenboeken aan de clientzijde (vue-i18n); de server levert alleen sleutels |
| flashbericht in een cookie | flashbericht in een Pinia-store |

De pagina's zelf blijven echter ongewijzigd: het zijn dezelfde als die van de applicatie **RdvMedecins**, die al met de andere frameworks is gepresenteerd.

## De aanpak: veel korte voorbeelden, daarna een casus

De cursus is opgebouwd rond **20 korte voorbeelden**, elk gericht op één enkel concept. Ze delen één enkele opdracht `npm install` en één enkele ontwikkelserver (Vite), die hun inhoudsopgave toont.

| Hoofdstuk | Inhoud | Voorbeelden |
|---|---|---|
| Aan de slag | een Vite-project, `ref` / `reactive` / `computed` / `watch`, directives, gebeurtenissen, formulieren, validatie | 01–06 |
| Componenten | props, gebeurtenissen, `v-model` op een component, slots, levenscyclus, composables, `provide` / `inject`, bevestigingsvenster | 07–12 |
| Routing | vue-router, parameters, query, navigatie-guards, lazy loading | 13–14 |
| Gedeelde toestand | Pinia-stores, `localStorage` | 15 |
| Internationalisering | vue-i18n: instellingen, meervouden, datums, getallen | 16 |
| De server: een blackbox | installatie van de JSON-server, zijn API, 48 voorbeelden met `curl` | – |
| Communiceren met de server | `fetch`, Vite-proxy, `httpOnly`-cookie, API-toegangslaag, serverfouten | 17–20 |

Elk voorbeeld wordt gepresenteerd met zijn volledige code, regel voor regel toegelicht, en een schermafbeelding van de uitvoering.

## De server: een blackbox

De server is de NestJS-server uit de vorige les, waarvan de controllers nu **JSON** teruggeven. Deze les behandelt hem als een **blackbox**: we installeren hem, bestuderen zijn API en bevragen hem met `curl` – maar we hoeven zijn code niet te lezen (die is meegeleverd en toegelicht voor wie nieuwsgierig is).

- Alle fouten hebben hetzelfde formaat: `{ "statusCode": 409, "cle": "ERRORS.LOGIN_TAKEN", "params": {...}, "champs": {...} }` — **sleutels** voor de vertaling, nooit gewone tekst;
- Authenticatie via een JWT-token in een `httpOnly` / `sameSite=strict`-cookie: het JavaScript aan de clientzijde ziet het token nooit;
- CSRF-bescherming: `sameSite`-cookie, en alle POST-verzoeken moeten in JSON zijn;
- Een „testmodus" voor de CAPTCHA, zodat u de API met `curl` kunt bevragen.

## De casus: de Vue.js-client van RdvMedecins

Een complete applicatie voor het **maken van afspraken bij een medische praktijk**, met **alle** bestanden (ongeveer veertig) opgesomd en toegelicht.

- **Drie rollen**: `ADMIN` (beheert artsen en cliënten), `DOCTOR` (plant afspraken in en annuleert ze), `USER` (de patiënt: maakt afspraken voor zichzelf, beheert zijn account).
- **Privacy**: een patiënt ontvangt nooit de namen van andere patiënten – de server stuurt ze niet mee.
- **De volledige paginatoestand in de URL**: `/agenda?idMedecin=1&jour=2026-10-05&reserver=7` opent het boekingsvenster opnieuw na F5; de knoppen Vorige/Volgende werken.
- **Validatie aan de serverzijde**: formulieren tonen de door de API teruggegeven fouten onder elk veld; optimistische vergrendeling, dubbele namen, reeds gebruikte login, enz.
- **Sessie**: hersteld na F5 (`GET /api/auth/moi`), verlopen wordt op één plaats afgehandeld (antwoord 401).
- **Frans / Engels**, met het toetsenbord bedienbaar bevestigingsvenster, Bootstrap 5.
- **Uitrol**: de gecompileerde client wordt door de JSON-server zelf geserveerd (dezelfde origin, geen CORS).

## Technologieën

Vue.js 3.5 (Composition API, `<script setup>`) · TypeScript 5.9 · Vite 7 · vue-router 4 · Pinia 3 · vue-i18n 11 · Bootstrap 5 · aan de serverzijde: NestJS 10 · TypeORM · MySQL 8 / MariaDB · Passport JWT · svg-captcha

## Vereisten

- Basiskennis van JavaScript (of TypeScript), HTML en het HTTP-protocol.
- Node.js 22 (of minstens 20.19), Visual Studio Code met de extensie Vue (Official) en een MySQL-server (bijv. Laragon onder Windows) voor de JSON-server. Installatie-instructies staan in de bijlagen van de cursus.

## Auteur

Deze cursus, de voorbeelden, de JSON-server en de casus zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (september 2026), in opdracht van **Serge Tahé**
