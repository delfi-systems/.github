# Delfi: Vorlagen für alle Repositories

Dieses Repository gilt für die ganze Organisation `delfi-systems`. GitHub setzt seine Dateien in jedem Repository ein, das keine eigene Datei dieser Art hat.

| Datei | Wirkung |
|---|---|
| `.github/PULL_REQUEST_TEMPLATE.md` | Vorlage für jeden neuen Pull Request |
| `.github/ISSUE_TEMPLATE/` | Vorlagen für Fehler und Wünsche, Text in zwei Teilen |
| `CONTRIBUTING.md` | Leitfaden: Branch, Pull Request, Review, Kommentar |
| `workflow-templates/` | Startvorlagen: Evo Review und Evo Merge, dazu `ai-review.yml` (nur Review, ohne Merge) |
| `.github/workflows/evo-*.yml` | wiederverwendbare Workflows, die die Vorlagen aufrufen |

## Visual first

Jeder Pull Request, jedes Review, jeder Kommentar und jedes Issue hat zwei Teile:

1. **Für Menschen**: zuerst ein Bild (Diagramm, markierter Screenshot der echten App, Bild der Code-Änderung), dann höchstens drei Sätze.
2. **Für Agents**: alle Einzelheiten, eingeklappt in `<details><summary>Für Agents</summary> … </details>`.

Bilder liegen im jeweiligen Branch unter `docs/pr-assets/`.

## Evo: Review und Merge

```mermaid
flowchart LR
  PR["Pull Request"] --> R["Evo Review<br/>Befunde + Urteil"]
  R -- "block" --> F["Befunde beheben,<br/>pushen"]
  F --> R
  R -- "pass" --> G{"Gates"}
  G -- "alle erfüllt" --> M["Evo Merge<br/>Squash"]
  G -- "eines fehlt" --> H["Kommentar: warum nicht<br/>Mensch mergt"]
```

Jeder Pull Request bekommt ein agentisches Review mit Urteil. Ist das Urteil `pass` und sind alle Gates erfüllt, mergt Evo selbst (Squash). Sonst sagt ein kurzer Kommentar, warum nicht, und ein Mensch mergt.

<details>
<summary>Für Agents</summary>

| Teil | Datei | Wer |
|---|---|---|
| Review, Urteil | `.github/workflows/evo-review.yml` (wiederverwendbar) | Claude liest nur; die Review-App postet |
| Merge | `.github/workflows/evo-merge.yml` (wiederverwendbar) | kein LLM; die Merge-App mergt, die Review-App kommentiert |
| Aufruf je Repository | `workflow-templates/evo.yml`, `workflow-templates/evo-merge-caller.yml` | nach `.github/workflows/` kopieren |

**Urteil**: `block`, sobald ein offener Befund der Stufe blocker oder major besteht; fehlt das Urteil oder ist es ungültig, gilt ebenfalls `block`. Der Workflow, nicht Claude, schreibt das Artefakt `evo-verdict`.

**Gates** (alle nötig, jedes steht in der Zusammenfassung des Laufs):

| | Gate |
|---|---|
| a | Review-Lauf erfolgreich, Artefakt `evo-verdict` vorhanden, Urteil `pass` |
| b | Pull Request offen, kein Entwurf, kein Fork, kein neuer Commit seit dem Review |
| c | alle anderen Checks und Status grün; Evo wartet höchstens 10 Minuten |
| d | kein Label `evo: hold` |
| e | keine Datei unter `.github/workflows/` geändert |
| f | Variable `EVO_AUTOMERGE` ist nicht `false` |
| g | Ziel ist der Standard-Branch |

**Anhalten**: Label `evo: hold` am Pull Request, oder für ein ganzes Repository die Variable `EVO_AUTOMERGE=false`. Nach dem Entfernen des Labels den Lauf „Evo Review“ neu starten oder pushen.

**Immer ein Mensch**: Änderungen an Workflow-Dateien. Der Aufruf des Reviews kommt aus dem Pull Request selbst; wer ihn ändert, könnte sonst sein eigenes Urteil schreiben.

**Einrichten**: Secrets der Organisation `EVO_REVIEW_APP_ID`, `EVO_REVIEW_APP_KEY`, `EVO_MERGE_APP_ID`, `EVO_MERGE_APP_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`. Review-App mit Contents: read und Pull requests: write, Merge-App mit Contents: write und Pull requests: write, beide nur auf den Repositories mit Evo. Der Merge-Aufruf wirkt erst, wenn er auf dem Standard-Branch liegt.

**Grenze**: Ohne Branch-Schutz (GitHub Free, private Repositories) gelten die Gates nur für Evo. Wer Schreibrecht hat, kann weiterhin selbst mergen.

</details>

## Ändern

Wie überall: Branch `<typ>/<thema>`, Pull Request, Review, Merge auf GitHub. Eigene Vorlagen in einem Repository gehen vor.

Hinweis: Dieses Repository ist öffentlich, sonst wendet GitHub die Vorlagen nicht an. Hier gehört nichts Vertrauliches hinein.
