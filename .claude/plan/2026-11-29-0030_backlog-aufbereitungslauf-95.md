# Backlog-Aufbereitungslauf 95 — 2026-11-29

**Messpunkt:** `main` @ `8c044ec1`. **Fenster seit Lauf 94: 0 Commits**
(`git rev-list --count 8c044ec1..origin/main` = 0). Klon shallow (50) →
**1679** Commits nach `--unshallow`. Node v22.23.5, npm 10.9.9, uv 0.11.32,
CPython 3.11.18. Uhrzeit des Laufs: **2026-11-29 00:11 UTC**.

## Ziel (Completion-Condition)

1. Jedes der 13 offenen Issues gegen die Norm „Agent-ready Arbeitspaket"
   (`.github/PROJECT.md:148-158`) geprueft — die acht, die Lauf 94 ausdruecklich
   **nicht** selbst gelesen hat, woertlich nachgelesen.
2. Warteschlange nach harter Abhaengigkeit / Owner-Vorgabe / Fundament vor
   Flaeche / Inventar vor Zuschnitt / bei Gleichstand das kleinere neu geordnet.
3. Wellen gebildet: datei-disjunkt und sich nicht blockierend.
4. Protokoll als Kommentar an #442 (Owner-Entscheidung vom 2026-11-22).

## Arbeitspakete (orchestriert, 2 Sub-Agents parallel)

| WP | Inhalt | Modell | Begruendung der Modellwahl |
|---|---|---|---|
| **A** | PR-Bestand: alle offenen PRs, Checks am Head, Rueckstand, Konfliktfreiheit, Datei-Sperren | Sonnet | mechanische Erhebung an einer festen Werkzeugkette, kein Urteil |
| **B** | Norm-Pruefung der acht von Lauf 94 nicht gelesenen Issues (#1150, #540, #454, #542, #435, #535, #428, #338) | Sonnet | Lesen + Nachmessen gegen den Baum, Urteil bleibt beim Orchestrator |
| **C** | Gates, Messgegenstand von #1001, Verifikation der Sub-Agent-Funde | selbst | Konsolidierung und Beweislast |

## Ergebnis

**Reihenfolge unveraendert: #1001 → #632 → #633 → #989.** Achter Lauf ohne
Positionsaenderung — der Baum ist bitgleich, es gibt keine neue Tatsache, die
eine Position bewegt.

**Gates:** ruff 0 · mypy 0 (659 Dateien) · pytest collect 0 (5046) ·
changelog 0 (407 Eigenzahl / 408 Dateien) · payload_report 0 (103 Werkzeuge /
109.404 Bytes) · pip-audit 0 (126 Requirements, 400 Zeilen) ·
Positiv-Kontrolle `soupsieve==2.10` **Exit 1, 3 CVEs** · npm lint 0
(94 Probleme, 0 Fehler) · tsc 0 (0 Byte) · i18n 0 · npm audit 0.

**PR-Bestand:** 22 offen, unveraendert. 13 ohne Rot, 9 rot, alle 22
konfliktfrei. **Sechzehnter Lauf, in dem der Stapel nicht kleiner wird.**

**Die OSV-Frist laeuft in unter 24 Stunden ab** (`apps/web/osv-scanner.toml:11`
und `:19`, je `ignoreUntil = 2026-11-30T00:00:00Z`). #1124 entfernt beide
Bloecke, ist 18/18 gruen, 0 hinter `main`, `clean`, konfliktfrei —
**vierter Lauf in Folge in diesem Zustand.**

## Funde dieses Laufs

1. **#442s Body behauptet, #633 trage `agent-ready` ohne `needs-decision`.
   Falsch** — #633 traegt beide (zweifach gemessen: `list_issues` und
   `get_labels`, 5 Labels). Damit traegt auch Weiche 74 eine falsche
   Begruendung fuer eines ihrer drei Beispiele.
2. **Die Restlaufzeit der OSV-Frist im Body ist falsch** („3 Tage") — gemessen
   sind **unter 24 Stunden**. Das ist die gefaehrlichste Zahl im Einstiegspunkt.
3. **Die Datums-Verteilung der acht geerbt-roten PRs haengt davon ab, welchen
   Lauf man datiert.** Gegen den `all-green`-Run gemessen (Lauf 94): 11-09 ×4,
   11-18 ×1, 11-22 ×3. Gegen den tatsaechlich roten `audit`-Job gemessen:
   11-09 ×6, 11-18 ×1, 11-22 ×1. **Beide Messungen stuetzen denselben Schluss**
   (alle vor dem Gruen von `main`), aber Body und Protokoll sagen nicht, welchen
   Run sie datieren.
4. **`:283` in `docs/mcp-payload-budget.md` selbst nachgemessen:** Absolutwert
   −15.867 haelt, die Prozentzahl nicht (Doku −14,4 %, gemessen **−14,3 %**).
   Bestaetigt Fund 4 aus Lauf 94 an der Datei.
5. **#542 zitiert ADR-0061 nirgends**, obwohl die ADR (Accepted, Owner
   2026-10-20) die Frage des Issues entscheidet (Mollie Invoicing) und die vom
   Issue empfohlene Option „Merchant of Record" ausdruecklich verwirft.
6. **#338: O2 ist fuer Merge-Strategie UND Topics offen**, nicht „allein die
   Merge-Strategie" wie #442 sagt.
7. **Eine Sub-Agent-Behauptung widerlegt:** `sub_issues` **3/1** an #435 ist
   nicht „3 geschlossen / 1 offen", sondern die Notation *gesamt/erledigt* —
   konsistent mit `6/5` (#535) und `8/7` (#428) und damit **richtig**. Selbst
   nachgezaehlt: #499 closed, #632 und #633 open.

## Nicht getan, mit Grund

- **Der Body von #442 ist nicht neu geschrieben.** `issue_write` kennt nur den
  Voll-Schrieb (107.285 Codepunkte); Lauf 93 hat an genau diesem Weg zwei
  Schriebe verloren, beide mit „erfolgreich" gemeldet (Weiche 75). Diese Session
  haelt den Volltext nur als gelesenes Werkzeug-Ergebnis — ein abgeschnittener
  Schrieb waere nicht wiederherstellbar. Was im Body ueberholt ist, steht
  namentlich im Protokoll-Kommentar.
- **Keine Kaestchen angehakt.** Ein Akzeptanzkriterium abzuhaken ist eine
  Abnahme-Entscheidung, keine Messung — auch da, wo der Baum die Substanz
  stuetzt (#540 AK3/AK5/AK7, #454 Voraussetzungen). Gemeldet, nicht entschieden.
- **Keine Labels vergeben oder entzogen.** Die widerspruechlichen Paare an
  #632/#633/#989 sind Weiche 74 — Owner-Entscheidung.
- **Kein PR geoeffnet.** Ein Aufbereitungslauf pflegt den Body des
  Queue-Issues und haengt sein Protokoll als Kommentar an (Owner-Entscheidung
  2026-11-22) — und ADR-0064 Arbeitsregel B (Weiche 73) stellt ohnehin infrage,
  ob ueberhaupt ein neuer PR geoeffnet werden darf.
- **`test:coverage` und `test:a11y` nicht gefahren:** Fenster 0 Commits, Baum
  bitgleich, Bezugswerte als uebernommen gekennzeichnet. Fuer die
  advisory-gefuetterten Gates gilt das nicht — pip-audit, Positiv-Kontrolle und
  npm audit sind heute selbst gefahren.
- **Der Who2Be-MCP war erneut nicht erreichbar — 27. Lauf in Folge.** Damit
  fehlten `get_persona`, `list_triggers`, `fetch_playbook`, `fetch_resource`
  (darunter die Norm „Agent-ready Arbeitspaket", `73a86231`), `record_usage`,
  `submit_feedback`, `search_memory`. Kein `record_usage`/`submit_feedback` an
  die eigene AgentDB moeglich.
