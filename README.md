# Fidelity Card

<p align="center">
  <img src="public/banner.svg" alt="Fidelity Card — PWA Vue 3 open-source per le tue tessere fedeltà" width="100%" />
</p>

[![CI](https://github.com/savez/fidelity-card/actions/workflows/ci.yml/badge.svg)](https://github.com/savez/fidelity-card/actions/workflows/ci.yml)
[![Live demo](https://img.shields.io/website?url=https%3A%2F%2Ffidelity-card.onrender.com&label=demo&up_message=online&down_message=offline&up_color=46E3B7)](https://fidelity-card.onrender.com)
[![Website](https://img.shields.io/badge/website-savez.github.io-46E3B7)](https://savez.github.io/fidality-card/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/github/package-json/v/savez/fidelity-card)](package.json)
[![Vue 3](https://img.shields.io/badge/Vue-3-42b883)](https://vuejs.org/)
[![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8)](https://web.dev/progressive-web-apps/)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/savez)
[![Offrimi una birra](https://img.shields.io/badge/Offrimi%20una%20birra-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/goeokwihgz)

PWA Vue 3 per salvare, organizzare e condividere fidelity card senza backend custom.

🌐 **Pagina progetto**: <https://savez.github.io/fidality-card/>

🚀 **Live demo**: <https://fidelity-card.onrender.com>

## In breve

- 📷 Scansione barcode / QR dalla fotocamera
- ✍️ Inserimento manuale del codice
- 🏪 Brand italiani pronti all’uso
- 📍 Apertura della carta in base al negozio dove sei (opzionale, tutto on-device)
- ⭐ Card pinnabili e ordinate automaticamente
- 🔗 Condivisione via QR, link e Web Share API
- 📥 Import da QR / link condiviso
- 💾 Backup JSON completo
- 🌙 Tema salvato tra le sessioni
- 📱 Installabile come PWA, anche offline
- 🔒 Dati sempre locali in IndexedDB

## Quick start

1. `nvm use` (Node 20)
2. `npm install`
3. `npm run dev`

Apri poi <http://localhost:5173/>.

## Comandi utili

| Comando                | Cosa fa                |
| ---------------------- | ---------------------- |
| `npm run dev`          | Avvia il server locale |
| `npm run build`        | Build di produzione    |
| `npm run preview`      | Anteprima della build  |
| `npm test`             | Esegue la suite Vitest |
| `npm run lint`         | Controllo ESLint       |
| `npm run format:check` | Verifica formattazione |

## Deploy su Render

Il deploy della demo passa da Render:

1. Crea un account su Render
2. New → **Blueprint**
3. Collega il repo `savez/fidelity-card`
4. Conferma il servizio e avvia il deploy

Ogni push su `main` aggiorna la demo automaticamente.

## Installazione come app

- **Android / Chrome**: menu ⋮ → Installa app
- **iOS / Safari**: Condividi → Aggiungi a Home
- **Desktop**: icona di installazione nel browser

## Apertura in base al posto

Funzione opzionale (Impostazioni → Utilizzo card), spenta di default: all'avvio
dell'app, se sei in un negozio di cui hai la carta, l'app te la propone; nei posti
che hai già confermato la apre da sola.

Il riconoscimento avviene **interamente sul dispositivo**. Le coordinate non
lasciano mai il telefono: non c'è nessuna chiamata a servizi di geocodifica o di
ricerca POI. L'unica API usata è `navigator.geolocation`, e solo se il permesso è
già stato concesso — l'app non lo chiede all'avvio.

Le posizioni dei punti vendita viaggiano dentro l'app, in `public/pois/`, un file
per brand. Si rigenerano a mano quando serve:

```bash
node scripts/build-pois.mjs              # tutti i brand
node scripts/build-pois.mjs --dry-run    # conta senza scrivere
node scripts/build-pois.mjs esselunga    # un brand solo
```

Lo script non fa parte della build: interroga l'Overpass API di OpenStreetMap e
il risultato viene committato. I file in `public/pois/` sono un **database
derivato da OpenStreetMap**, distribuito sotto
[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) —
© OpenStreetMap contributors.

## Privacy

- Nessun login
- Nessun server custom
- Nessun dato card inviato fuori dal device
- Nessuna posizione inviata fuori dal device
- Ogni installazione ha il suo IndexedDB isolato

## Troubleshooting rapido

- **Scanner non parte**: serve HTTPS o `localhost`
- **Database locale non disponibile**: prova fuori dall’incognito o libera spazio
- **Demo non aggiornata**: verifica lo stato del deploy su Render

## Contributing

Leggi [CONTRIBUTING.md](CONTRIBUTING.md) per ambiente di sviluppo, commit convention e PR.

## Support

- Bug o feature request → [Issue](https://github.com/savez/fidelity-card/issues/new)
- Domande o discussioni → [Discussions](https://github.com/savez/fidelity-card/discussions)
- Ti piace il progetto → [Sponsor](https://github.com/sponsors/savez) o [offrimi una birra](https://buymeacoffee.com/goeokwihgz)

## License

MIT — vedi [LICENSE](LICENSE).
