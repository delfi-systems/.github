# Mitarbeiten bei Delfi

![Ablauf: Branch, Pull Request, Review, Merge](https://raw.githubusercontent.com/delfi-systems/.github/main/assets/ablauf.svg)

Ein Anliegen, ein Branch, ein Pull Request. Ein KI-Review und Menschen prüfen, ein Mensch mergt auf GitHub. Jeder Text zeigt zuerst ein Bild.

<details>
<summary>Für Agents</summary>

## Ablauf

1. `main` holen, dann Branch `<typ>/<thema>` oder `<typ>/<ticket>-<thema>` ab dem Stand auf GitHub. Typen: `feat`, `fix`, `refactor`, `docs`, `chore`. Thema englisch, klein, mit Bindestrich.
2. Commits nach Conventional Commits: `<typ>(<bereich>): <was sich ändert>`, englisch, Befehlsform.
3. Pull Request als Entwurf öffnen, mit der Vorlage. Fertig: „Ready for review“.
4. Review durch die KI (Jean-Pierre, lokal, oder die Action) und durch Menschen. Die KI gibt nie frei und mergt nie.
5. Ein Mensch mergt auf GitHub (Squash). Danach den Branch löschen.

Mit Claude Code: das Plugin `gitops` aus `delfi-systems/skills` führt diese Schritte aus und prüft den Pull-Request-Text.

## Visual first: zwei Teile

Gilt für Pull Request, Review, Kommentar und Issue.

| Teil | Inhalt |
|---|---|
| `## Für Menschen` | zuerst ein Bild, dann höchstens drei Sätze: was, warum, wo im Ganzen |
| `<details><summary>Für Agents</summary> … </details>` | alle Einzelheiten und Zusammenhang, gegliedert, Tabellen statt Fließtext |

Nach `</summary>` eine Leerzeile lassen, sonst zeigt GitHub darin kein Markdown an.

## Welches Bild

| Inhalt | Bild |
|---|---|
| Ablauf, Aufbau, Zustände | Diagramm als SVG oder Mermaid |
| Oberfläche | Screenshot der echten App, das Wichtige mit Rahmen oder Pfeil markiert; neue Oberfläche als erzeugtes Bild |
| Code | Bild der Änderung: Datei, Stelle, vorher und nachher |
| Firmware | Build-Ausgabe, Speicherübersicht, Messung als Bild |

Bilder im Branch unter `docs/pr-assets/` ablegen und mit der Adresse des Commits einbinden:
`https://github.com/delfi-systems/<repo>/blob/<commit>/docs/pr-assets/<name>.svg?raw=true`

Die Bilder kommen mit dem Squash nach `main` und bleiben dort; das ist gewollt, sie belegen den Pull Request. Die Adresse mit dem Commit gilt auch nach dem Merge.

## Review-Kommentar

```markdown
## Für Menschen
![Stelle](…)   ← Screenshot oder Codebild, Stelle markiert
Länge wird vor der Prüfung benutzt, Pufferüberlauf möglich.

<details>
<summary>Für Agents</summary>

- Ort: `src/frame.c:88`
- Problem: `len` wird vor dem Vergleich mit `MAX_FRAME` an `memcpy` gegeben.
- Vorschlag: `if (len > MAX_FRAME) return ERR_FRAME;` vor dem `memcpy`.
- Schweregrad: blocker | major | minor | nit

</details>
```

Am Ende eines Reviews genau eine Zusammenfassung, ebenfalls in zwei Teilen: was geprüft wurde, was offen ist, Empfehlung.

## Nie

- Zugangsdaten, Kundendaten oder interne Rechnernamen in Text oder Bild
- eigenen Pull Request freigeben oder ohne Review mergen
- direkt auf `main` pushen

</details>
