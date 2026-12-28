# Delfi: Vorlagen für alle Repositories

Dieses Repository gilt für die ganze Organisation `delfi-systems`. GitHub setzt seine Dateien in jedem Repository ein, das keine eigene Datei dieser Art hat.

| Datei | Wirkung |
|---|---|
| `.github/PULL_REQUEST_TEMPLATE.md` | Vorlage für jeden neuen Pull Request |
| `.github/ISSUE_TEMPLATE/` | Vorlagen für Fehler und Wünsche, Text in zwei Teilen |
| `CONTRIBUTING.md` | Leitfaden: Branch, Pull Request, Review, Kommentar |
| `workflow-templates/` | Startvorlagen: Evo Review, dazu `ai-review.yml` (nur Review, ohne Merge) |
| `.github/workflows/evo-*.yml` | wiederverwendbare Workflows für Evo Review und Evo Merge |
| `docs/evo-merge-sweep.yml` | Aufruf von Evo Merge, nur für das eine Admin-Repository |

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
  R -- "pass" --> G{"Gates<br/>alle 30 Minuten"}
  G -- "alle erfüllt" --> M["Evo Merge<br/>Squash"]
  G -- "eines fehlt" --> H["Kommentar: warum nicht<br/>Mensch mergt"]
```

Jeder Pull Request bekommt ein agentisches Review mit Urteil. Ist das Urteil `pass` und sind alle Gates erfüllt, mergt Evo selbst (Squash), spätestens beim nächsten Durchlauf alle 30 Minuten. Sonst sagt ein kurzer Kommentar, warum nicht, und ein Mensch mergt.

<details>
<summary>Für Agents</summary>

| Teil | Datei | Wer |
|---|---|---|
| Review, Urteil | `.github/workflows/evo-review.yml` (wiederverwendbar) | Claude liest nur; die Review-App postet |
| Merge | `.github/workflows/evo-merge.yml` (wiederverwendbar) | kein LLM; ein Durchlauf über alle Repositories, die Merge-App mergt und kommentiert |
| Aufruf je Repository | `workflow-templates/evo.yml` | nach `.github/workflows/evo.yml` kopieren |
| Aufruf des Merge | `docs/evo-merge-sweep.yml` | nur in das eine Admin-Repository kopieren |

**Urteil**: `block`, sobald ein offener Befund der Stufe blocker oder major besteht; fehlt das Urteil oder ist es ungültig, gilt ebenfalls `block`. Der Workflow, nicht Claude, schreibt das Artefakt `evo-verdict` mit Commit, Pull Request, Ziel-Branch, Lauf und Versuch. Offene Befunde der Stufe blocker oder major bleiben offen, bis ein späteres Review sie mit Begründung als durch neue Commits behoben nennt; der Workflow übernimmt sie sonst ins nächste Urteil. Einen Thread aufzulösen („Resolve conversation“) hebt keine Sperre auf. Agent-Konfiguration aus dem Pull Request (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.mcp.json` und Verwandte) entfernt der Workflow, bevor Claude startet; `AGENTS.md` kommt aus dem Ziel-Branch.

**Gates** (alle nötig, jeder Pull Request steht in der Zusammenfassung des Durchlaufs):

| | Gate |
|---|---|
| a | jeder Review-Lauf dieses Pull Requests auf diesem Commit ist vertrauenswürdig (aus `.github/workflows/evo.yml`, genau ein Job, ruft `evo-review.yml` auf `main` auf), grün im ersten Versuch und sagt `pass`; das neueste Urteil gilt dem heutigen Ziel-Branch. Ein einziges `block`, ein roter oder neu gestarteter Lauf oder ein fehlendes Urteil heißt: kein Merge auf diesem Commit. Schließen und Wiederöffnen oder ein Re-run ersetzt kein `block`, nur ein neuer Commit |
| b | Pull Request offen, kein Entwurf, kein Fork, kein neuer Commit seit dem Review |
| c | alle anderen Workflow-Läufe, Checks und Status fertig und grün; läuft noch etwas, prüft der nächste Durchlauf |
| d | kein Label `evo: hold` (Groß- und Kleinschreibung egal) |
| e | keine Datei unter `.github/` und keine Agent-Konfiguration geändert |
| f | Repository ohne Topic `evo-no-automerge` |
| g | Ziel ist der Standard-Branch |

**Anhalten**: Label `evo: hold` am Pull Request, oder für ein ganzes Repository das Topic `evo-no-automerge`. Nach dem Entfernen des Labels prüft der nächste Durchlauf von selbst.

**Immer ein Mensch**: Änderungen unter `.github/` und an Agent-Konfiguration. Der Aufruf des Reviews kommt aus dem Pull Request selbst, und die Agent-Konfiguration steuert jedes spätere Review; wer sie ändert, könnte sonst sein eigenes Urteil schreiben.

**Einrichten**, in dieser Reihenfolge:

1. Review-App mit Contents: read und Pull requests: write, installiert nur auf den Repositories mit Evo. Dazu die Secrets `EVO_REVIEW_APP_ID`, `EVO_REVIEW_APP_KEY` und `CLAUDE_CODE_OAUTH_TOKEN`: im Plan GitHub Free erreichen Secrets der Organisation keine privaten Repositories, dort sind es **Repository-Secrets in jedem privaten Repository** (oder die Organisation wechselt in einen bezahlten Plan; dann reichen Secrets der Organisation). Dann `workflow-templates/evo.yml` je Repository; es reicht die Secrets unverändert weiter und braucht Actions: read, um das letzte Urteil zu lesen. Fehlen die Secrets, schlägt der Review-Lauf fehl, und es wird nichts gemergt. Ab hier gibt es Reviews mit Urteil, aber noch keinen Merge.
2. Merge-App mit Contents: write, Pull requests: write, Actions: read, Checks: read, Commit statuses: read; ohne Workflows und ohne Administration. Installiert auf den Repositories mit Evo.
3. Ein Admin-Repository, in das nur Admins pushen. Nur dort die Repository-Secrets `EVO_MERGE_APP_ID` und `EVO_MERGE_APP_KEY`, nie als Secret der Organisation für andere Repositories: wer in ein Repository pushen kann, das den Schlüssel sieht, kann ihn mit einem eigenen Workflow lesen. Dort `docs/evo-merge-sweep.yml` als `.github/workflows/evo-merge.yml`. Fehlen die Secrets, endet der Durchlauf grün mit einem Hinweis.

Kosten: in einem privaten Admin-Repository braucht der Durchlauf alle 30 Minuten rund 1.500 Actions-Minuten im Monat; in einem öffentlichen keine.

**Grenze**:

- Ohne Branch-Schutz (GitHub Free, private Repositories) gelten die Gates nur für Evo. Wer Schreibrecht hat, kann weiterhin selbst mergen.
- Der Durchlauf ruft `evo-merge.yml` aus diesem Repository auf `main` auf; wer hier auf `main` schreibt, steuert, was mit dem Merge-Schlüssel läuft. `main` dieses öffentlichen Repositorys braucht deshalb Branch-Schutz.
- `EVO_REVIEW_APP_KEY` ist lesbar für jeden, der einen Branch pushen kann, als Secret der Organisation wie als Repository-Secret: er kann damit als Review-App Reviews und Kommentare schreiben (nicht mergen) und lesen, was die App lesen darf; darum ist die Review-App nur auf den Repositories mit Evo installiert. Gemergt wird nur, was die Prüfung der Review-Läufe in Gate a besteht.
- Wer Schreibrecht hat, kann Workflow-Läufe und Artefakte löschen und so frühere Urteile entfernen. Ohne Branch-Schutz kann er ohnehin selbst mergen; die Gates schützen vor versehentlichem Umgehen, nicht vor Absicht.
- Ein Urteil bleibt eine Einschätzung eines Modells über den Code des Pull Requests; Code kann versuchen, das Modell zu täuschen. Darum entscheidet für Workflows und Agent-Konfiguration immer ein Mensch.

</details>

## Ändern

Wie überall: Branch `<typ>/<thema>`, Pull Request, Review, Merge auf GitHub. Eigene Vorlagen in einem Repository gehen vor.

Hinweis: Dieses Repository ist öffentlich, sonst wendet GitHub die Vorlagen nicht an. Hier gehört nichts Vertrauliches hinein.
