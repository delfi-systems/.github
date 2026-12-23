# Delfi: Vorlagen für alle Repositories

Dieses Repository gilt für die ganze Organisation `delfi-systems`. GitHub setzt seine Dateien in jedem Repository ein, das keine eigene Datei dieser Art hat.

| Datei | Wirkung |
|---|---|
| `.github/PULL_REQUEST_TEMPLATE.md` | Vorlage für jeden neuen Pull Request |
| `.github/ISSUE_TEMPLATE/` | Vorlagen für Fehler und Wünsche, Text in zwei Teilen |
| `CONTRIBUTING.md` | Leitfaden: Branch, Pull Request, Review, Kommentar |
| `workflow-templates/` | Startvorlage für das KI-Review als GitHub Action |

## Visual first

Jeder Pull Request, jedes Review, jeder Kommentar und jedes Issue hat zwei Teile:

1. **Für Menschen**: zuerst ein Bild (Diagramm, markierter Screenshot der echten App, Bild der Code-Änderung), dann höchstens drei Sätze.
2. **Für Agents**: alle Einzelheiten, eingeklappt in `<details><summary>Für Agents</summary> … </details>`.

Bilder liegen im jeweiligen Branch unter `docs/pr-assets/`.

## Ändern

Wie überall: Branch `<typ>/<thema>`, Pull Request, Review, Merge auf GitHub. Eigene Vorlagen in einem Repository gehen vor.

Hinweis: Dieses Repository ist öffentlich, sonst wendet GitHub die Vorlagen nicht an. Hier gehört nichts Vertrauliches hinein.
