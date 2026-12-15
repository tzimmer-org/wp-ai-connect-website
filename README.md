# WP-AI Connect – Produktseite

Produktseite für WP-AI Connect, ein WordPress-Plugin, das KI-Funktionen zur Text- und Bildgenerierung ins WordPress-Backend bringt.

## Funktionsumfang

Die Website ist eine Single-Page-Anwendung; alle Seiten teilen sich ein gemeinsames Layout mit Navigation und Fußbereich.

| Route | Inhalt |
| --- | --- |
| `/` | Startseite (`Home`) |
| `/features` | Funktionsübersicht |
| `/pricing` | Preise |
| `/about` | Über das Projekt |
| `/contact` | Kontakt |
| `*` | Fehlerseite für unbekannte Adressen |

Hinweise zum Stand:

- `src/pages/Index.tsx` ist die unveränderte Platzhalterseite der Vorlage und in keiner Route eingebunden
- Das Vorschaubild für soziale Netzwerke in `index.html` verweist noch auf das Standardbild der Vorlage

## Technik

- Vite, React 18 und TypeScript
- React Router für die Seitennavigation
- Tailwind CSS mit shadcn/ui (Radix-UI-Komponenten), Icons aus lucide-react
- Kein Backend: keine Datenbank, keine Edge Functions, keine Migrationen

## Lokale Entwicklung

Voraussetzung ist Node.js mit npm.

```sh
npm install        # Abhängigkeiten installieren
npm run dev        # Entwicklungsserver starten
npm run build      # Produktions-Build erzeugen
npm run build:dev  # Build im Entwicklungsmodus
npm run lint       # ESLint ausführen
npm run preview    # erzeugten Build lokal ansehen
```

Umgebungsvariablen werden nicht benötigt.

## Deployment

Im Repository ist kein Deployment definiert.

Vorhanden ist eine Woodpecker-Pipeline (`.woodpecker/ci.yml`), die bei Push, Pull Request und manuellem Start läuft. Sie installiert die Abhängigkeiten, führt Lint aus (Fehler dort brechen die Pipeline nicht ab), startet Tests, sofern ein Test-Skript existiert, und erzeugt den Build. Eine Auslieferung findet dabei nicht statt.

## Herkunft

Das Projekt ist mit Lovable entstanden (Vorlage Vite/React/shadcn) und wurde als Repository exportiert.
