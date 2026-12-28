# Mitarbeiten bei Delfi

![Ablauf: Branch, Pull Request, Review, Merge](https://raw.githubusercontent.com/delfi-systems/.github/main/assets/ablauf.svg)

Ein Anliegen, ein Branch, ein Pull Request. Evo prüft jeden Pull Request und mergt ihn selbst, wenn das Urteil `pass` ist und alle Gates erfüllt sind; sonst mergt ein Mensch auf GitHub. Jeder Text zeigt zuerst ein Bild.

<details>
<summary>Für Agents</summary>

## Ablauf

1. `main` holen, dann Branch `<typ>/<thema>` oder `<typ>/<ticket>-<thema>` ab dem Stand auf GitHub. Typen: `feat`, `fix`, `refactor`, `docs`, `chore`. Thema englisch, klein, mit Bindestrich.
2. Commits nach Conventional Commits: `<typ>(<bereich>): <was sich ändert>`, englisch, Befehlsform.
3. Pull Request als Entwurf öffnen, mit der Vorlage. Fertig: „Ready for review“.
4. Review durch die KI (Evo als Action, oder lokal Jean-Pierre) und durch Menschen. Das KI-Review gibt nie frei; Evo schreibt ein Urteil `pass` oder `block`.
5. Merge (Squash), danach ist der Branch weg. Bei Urteil `pass` und erfüllten Gates mergt Evo (siehe README dieses Repositorys). Sonst mergt ein Mensch auf GitHub und löscht den Branch; Änderungen unter `.github/` und an Agent-Konfiguration (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.mcp.json`) mergt immer ein Mensch. Anhalten: Label `evo: hold`.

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
