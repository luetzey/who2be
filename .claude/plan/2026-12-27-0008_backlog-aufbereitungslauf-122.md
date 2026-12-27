# Backlog-Aufbereitungslauf 122 — luetzey/who2be

**Datum:** 2026-12-27 · **Baum:** `8c044ec1` (27. Lauf in Folge bitgleich) ·
**Fenster seit Lauf 121:** 0 Commits, 0 Regungen ausser #442s eigenem Schreibvorgang.

## Auftrag

1. Jedes offene Issue gegen die Norm „Agent-ready Arbeitspaket" pruefen.
2. Was das Repo belegt: selbst entscheiden und mit Beleg ins Issue.
3. Was Urteil braucht: Kommentar mit drei Optionen + Empfehlung, `needs-decision`.
4. Warteschlange (`backlog-queue`) neu ordnen, in Wellen gruppieren.

## Norm-Quelle

Who2Be-MCP zum 48. Lauf in Folge abgelehnt — `fetch_resource("73a86231")`
(Norm „Agent-ready Arbeitspaket") nicht ladbar. Geprueft gegen
`.github/PROJECT.md:150-153`: Outcome · pruefbare Akzeptanzkriterien ·
Out-of-Scope · exakte Verifikations-Kommandos.

## Schritte

1. Baum, PR-Stapel, Bewegungsfenster messen. — erledigt
2. Detektor-Selbsttest (Pflege-Regel 102/113), dann 12 Bodies. — 8/8, erledigt
3. Advisory-gefuetterte Gates selbst fahren (Pflege-Regel 45/106). — erledigt
4. Datei-Sperren ueber alle 36 PRs am vollen Pfad rechnen. — erledigt
5. Tragende Zahl der Klick-Folge gegenpruefen (Lauf 120s Null). — reproduziert
6. Funde in die Bodies schreiben, Optionen als Kommentar. — Schritt 6
7. #442: Body pflegen + Protokoll-Kommentar. — Schritt 7

## Funde

### Fund 1 — #1001s Wache steht auf 125, der Baum liefert 126

Der Body fuehrt als Wache gegen den Leer-Export **125** Requirements /
**124** Namen (gemessen 2026-11-19 am Baum `c751ed64`). Heute am Baum
`8c044ec1` selbst gefahren: `grep -c '=='` -> **126**, `sort -u` der
Paketnamen -> **124**. **Differenz 2, nicht 1.** Ursache: im Export stehen
heute **zwei** Marker-Doppelungen, nicht eine — `beartype` (vom Body
genannt) **und** `soupsieve` (Export-Zeilen 318/320). Die zweite ist genau
der Gegenstand von #1150.

### Fund 2 — #1001s Eskalations-Abschnitt nennt einen ueberholten Entsperrer

Der Body schreibt „Entsperrt wird es durch den Merge von **#1124**".
Am Commit-Graphen belegt: #1124s Head `cdc704fd` ist **Vorfahr** von #1180s
Head `68fb43e2` — #1180 enthaelt #1124 vollstaendig. #1124 ist `blocked`,
#1180 `clean`. Und fuer die Python-Haelfte des `audit`-Jobs braucht es
zusaetzlich **#1190**: `pip-audit` ist auf `main` heute **Exit 1** an
`pypdf 6.21.4` und endet **vor** dem OSV-Schritt.

### Fund 3 — Option A von #1150 schliesst die Luecke, nicht die Struktur

Option A heute im Worktree angewandt und gemessen: `uv lock` Exit 0, Lock
145/143, `soupsieve` faellt auf **ein** `4.1.3` **ohne Marker** zusammen,
Export 394 Zeilen / **123** Requirements, `pip-audit` **Exit 1 — 1 CVE**
(nur `pypdf`). **Aber `beartype` ueberlebt die Spaltung**
(`0.22.9 ; <3.15` / `0.23.1 ; >=3.15`) — Option A bewegt den Boden, nicht
die 3.15-Grenze. Heute folgenlos (beide Zweige Exit 0, gemessen), strukturell
derselbe blinde Fleck.

### Fund 4 — „Marker entfernen" ist kein Fix, es macht das Werkzeug stumm

Export mit entfernten Markern, nicht dedupliziert: `pip-audit` bricht ab
(`ERROR: package beartype has duplicate requirements`) — **kein Audit, Exit 1
ohne Befund**. Ein `sed 's/ ;.*//'` im CI-Schritt wuerde aus einem Gate mit
einem Fund einen kaputten Schritt machen.

### Fund 5 — Lauf 120s Null ist gegen den heutigen Datenstand reproduziert

Spitze #1180+#1186+#1187+#1188 (vier Test-Merges, je Exit 0), danach
`npm update --package-lock-only`: **OSV 0 Eintraege, scan_rc=0**,
`npm audit` **0**. `jsdom` bleibt **30.1.3**. Aufgeloest: `parse5` 8.1.1 ·
`semver` 6.3.2/7.8.6 · `tar` 8.2.1 · `glob` 14.0.9 · `minimatch` 11.0.27/3.1.5 ·
`vite` 8.4.6. Lock-Diff **3437** geaenderte Zeilen.

## Reihenfolge

Unveraendert **#1001 -> #632 -> #633 -> #989** (35. Lauf ohne Positionsaenderung),
Kriterium fuer Kriterium nachgerechnet. Wellen: s. #442 §Wellen.

## Nicht getan

Kein Protokoll-PR: bei **36** offenen PRs und ADR-0064s Grenze von 3-5 waere ein
siebenunddreissigster der falsche Beitrag zu genau dem Problem, das dieses Issue
berichtet (13. Lauf in Folge ohne, Ausnahme #1191 aus Lauf 120). Diese Datei ist
deshalb **nicht gepusht**; ihr Inhalt steht im Protokoll-Kommentar an #442.
