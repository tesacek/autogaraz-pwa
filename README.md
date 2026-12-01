# AutoGaráž

Mobilní PWA aplikace pro prohlížení specifikací prémiových aut (Mercedes-Benz, BMW, Audi). Oblíbená auta si můžeš uložit, poskládat si vlastní garáž a auta v ní porovnat. Aplikace se dá nainstalovat na plochu telefonu a katalog funguje i offline.

**Živá verze:** [autogaraz-pwa.web.app](https://autogaraz-pwa.web.app)

<p align="center">
  <img src="docs/screenshots/domu.jpg" width="200" alt="Domovská obrazovka s výběrem značky">
  <img src="docs/screenshots/modely.jpg" width="200" alt="Seznam modelů BMW s vyhledáváním">
  <img src="docs/screenshots/vybavy.jpg" width="200" alt="Výbavy Audi RS6 pro rok 2023">
  <img src="docs/screenshots/detail.jpg" width="200" alt="Detail BMW M3 Competition se specifikacemi">
</p>

## Co umí

- **Katalog** 50 modelů tří značek: značka → model → ročník → výbava → detail.
- **Detail auta**: výkon v PS i kW, točivý moment, zrychlení 0–100, maximální rychlost, spotřeba, převodovka, pohon a rozměry.
- **Oblíbená a garáž**: uložení aut do účtu (Firebase Firestore) a porovnání dvou aut vedle sebe.
- **Účet**: přihlášení přes Google nebo e-mail a heslo (Firebase Auth). Data má každý uživatel oddělená.
- **PWA**: instalace na plochu, offline katalog díky service workeru (Workbox), tmavý a světlý režim.

## Technologie

| Oblast | Použito |
|---|---|
| Frontend | React 18, TypeScript, React Router 6 |
| Styl | Tailwind CSS, Framer Motion, ikony Lucide |
| Build | Vite, vite-plugin-pwa (Workbox) |
| Backend | Firebase Auth, Cloud Firestore, Firebase Hosting |
| Mobil | Capacitor (Android / iOS obal) |

## Jak to funguje

Data o autech jsou ručně připravená sada specifikací v [`src/services/staticCarData.ts`](src/services/staticCarData.ts). Původně aplikace tahala data z veřejných API (CarQuery, NHTSA), jenže ta byla pomalá, neměla evropské specifikace a často padala. Statická data jsou rychlá, fungují offline a jsou v metrických jednotkách.

Uživatelská data se ukládají do Firestore pod `users/{uid}/favorites` a `users/{uid}/garage` a synchronizují se v reálném čase.

```
src/
├── components/      # BottomNav, sdílené UI komponenty
├── context/         # AppContext: přihlášení, oblíbená, garáž, téma, toasty
├── lib/firebase.ts  # inicializace Firebase
├── pages/           # Home, Models/Years, Trims, CarDetail, Favorites, Garage, Settings
└── services/        # data aut, Firestore CRUD, autentizace
```

## Spuštění

Potřebuješ Node.js 18 nebo novější.

```bash
npm install
npm run dev        # vývojový server na http://localhost:5173
npm run build      # produkční build do dist/
npm run preview    # náhled produkčního buildu
```

### Vlastní Firebase projekt

Aplikace je napojená na můj Firebase projekt. Pokud si ji chceš rozjet s vlastním:

1. Ve [Firebase Console](https://console.firebase.google.com) vytvoř projekt a přidej webovou aplikaci.
2. Zapni **Authentication** (Google a E-mail/heslo) a **Cloud Firestore**.
3. Konfiguraci vlož do [`src/lib/firebase.ts`](src/lib/firebase.ts). Webový `apiKey` Firebase není tajný, přístup k datům hlídají pravidla Firestore.
4. Nastav pravidla tak, aby každý viděl jen svoje data:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

5. Nasazení: `npm run build && npx firebase-tools deploy --only hosting`

## Design

| Token | Hodnota | Použití |
|---|---|---|
| `garage-bg` | `#0a0a0a` | pozadí |
| `garage-surface` | `#141414` | karty |
| `accent-gold` | `#c9a84c` | primární akcent |
| Bebas Neue | | nadpisy |
| DM Sans | | text |
| JetBrains Mono | | čísla a specifikace |

## Autor

Tomáš Kubíček · [GitHub](https://github.com/tesacek) · [LinkedIn](https://www.linkedin.com/in/tom%C3%A1%C5%A1-kub%C3%AD%C4%8Dek-bb9385278)

Aplikaci jsem stavěl s pomocí AI nástrojů. Návrh, rozhodnutí a testování jsou moje.

## Licence

[MIT](LICENSE)
