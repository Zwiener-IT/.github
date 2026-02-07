# Contributing Guidelines

Vielen Dank für Ihr Interesse an unseren Projekten! Hier finden Sie die wichtigsten Richtlinien für Beiträge.

## Sprache

- **Dokumentation**: Deutsch
- **Code-Kommentare**: Deutsch oder Englisch
- **Commit-Messages**: Englisch (Konventionen siehe unten)

## Branch-Strategie

- `main` ist der Production-Branch -- hier wird **nie** direkt committet
- Feature-Branches werden von `main` abgezweigt
- Namenskonvention: `feat/kurze-beschreibung`, `fix/kurze-beschreibung`, `docs/kurze-beschreibung`

## Commit-Messages

Wir verwenden [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add CSV export for contacts
fix: resolve domain validation error
docs: update deployment instructions
refactor: extract LeadCard component
chore: update dependencies
```

## Pull Requests

1. Branch von `main` erstellen
2. Änderungen implementieren und lokal testen
3. `npm run build` muss fehlerfrei durchlaufen
4. Pull Request öffnen (das PR-Template wird automatisch eingefügt)
5. Review abwarten

## Lokale Entwicklung

Alle Projekte folgen der gleichen Grundstruktur:

```bash
# Repository klonen
git clone https://github.com/Zwiener-IT/<projekt>.git
cd <projekt>

# Dependencies installieren
npm run install:all

# Entwicklungsserver starten
npm run dev
```

Für projektspezifische Anweisungen siehe die jeweilige `README.md` im Repository.

## Fragen?

Bei Fragen oder Unklarheiten gerne ein Issue erstellen oder direkt an [joerg@zwiener.it](mailto:joerg@zwiener.it) schreiben.
