# Backlog-Aufbereitungslauf 120

**Datum:** 2026-12-25
**Messpunkt:** `main` @ `8c044ec1` (`fix(api): PUT bei offenem Review liefert 409 …`, #1160)
**Fenster seit Lauf 119:** **0 Commits** — vierundzwanzigster bitgleicher Lauf; `main` steht seit dem 2026-11-24 still (31 Tage).
**Warteschlange:** #442 (Label `backlog-queue`) — Body gepflegt, Protokoll als Kommentar `8050783761`.

---

## Auftrag

Jedes offene Issue gegen die Norm „Agent-ready Arbeitspaket" prüfen; was das Repo belegt, selbst
entscheiden und mit Beleg ins Issue schreiben; was Urteil braucht, als Kommentar mit drei Optionen
und Empfehlung stellen. Danach die Warteschlange neu ordnen (harte Abhängigkeit, Owner-Vorgabe,
Fundament vor Fläche, Inventar vor Zuschnitt, bei Gleichstand das kleinere) und in Wellen gruppieren.

## Boot

🔴 **Der Who2Be-MCP (`Who2Be---Coder`) war nicht erreichbar — neunundvierzigster Lauf in Folge.**
Der Verbindungsversuch mit bestehender Anmeldung wurde abgelehnt; es braucht eine neue Anmeldung in
den claude.ai-Connector-Einstellungen. Damit fehlten `get_persona`, `list_triggers`,
`fetch_playbook`, `fetch_resource` (darunter die Norm „Agent-ready Arbeitspaket", `73a86231`),
`record_usage`, `search_memory` und `save_memory`. **Neunundvierzigster Lauf ohne
Kurations-Rückmeldung an die eigene AgentDB.** Geprüft wurde gegen `.github/PROJECT.md:150-153`.

## Norm-Prüfung

Detektor-Selbsttest **8/8** vor dem Lauf (sechs Positiv-Fälle inkl. Groß-/Kleinschreibung,
zwei Negativ-Kontrollen: reine Prosa → kein Treffer, `> ## Fertig heißt` als zitierte Historie →
kein Treffer). Danach alle 13 offenen Issues:

| Issue | Outcome | Akzeptanz | Out-of-Scope | Verifikation | Score |
|---|---|---|---|---|---|
| #1150 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #1001 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #989 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #633 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #632 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #540 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #454 | ✓ | ✓ | ✓ | ✓ | **4/4** |
| #542 | — | ✓ | ✓ | ✓ | 3/4 (`human-only`) |
| #435 | — | ✓ | ✓ | ✓ | 3/4 (`size/M` → Zuschnitt) |
| #428 | — | ✓ | ✓ | — | 2/4 (Epic) |
| #535 | — | ✓ | ✓ | — | 2/4 (Epic) |
| #338 | — | — | — | — | 0/4 (`human-only`) |
| #442 | — | — | ✓ | — | 1/4 (Queue-Issue, kein Paket) |

**An den vier Warteschlangen-Paketen ist nichts nachzutragen** — zwölfter Lauf in Folge 4/4.
Alle zwölf Paket-Bodies **Δ ±0** gegen Lauf 119 (Codepunkte, gleiche Methode: `.body | length`);
Summe **305.630**, reproduziert Lauf 119 exakt.

## Messgrundlage

| Gate | Ergebnis |
|---|---|
| `osv-scanner 2.2.4`, `main` (Offline-DB) | **35 Einträge / 12 Pakete**, `scan_rc=1` — **erste eigene OSV-Messung dieses Vorgangs** |
| `osv-scanner`, Spitze #1180+#1186+#1187+#1188 | **4** (`parse5` 1 + `semver` 3), `scan_rc=1` |
| `osv-scanner`, dieselbe Spitze nach `npm update --package-lock-only` | 🟢 **0**, `scan_rc=0` |
| `osv-scanner`, Spitze ohne `osv-scanner.toml` (Gegenprobe) | 🟢 **0** — die Null ist ungefiltert |
| `osv-scanner` gegen `api.osv.dev` (Live) | `scan_rc=127` — `Forbidden`, Agenten-Proxy |
| `npm audit --package-lock-only`, `main` | 30 = 20 moderate / 8 high / 2 critical |
| dasselbe nach `npm install --package-lock-only` | **30** — Lock nur −18 Zeilen |
| dasselbe nach `npm update --package-lock-only` | **14** = 13 moderate / 1 high / 0 critical |
| `npm audit --omit=dev --audit-level=high` (CI-Gate) | **Exit 0**, 0 vulnerabilities |
| `npm ci` / `tsc -b` / `lint` / `test:coverage` auf der aufgefrischten Spitze | **alle Exit 0**; 282 Dateien / **2849 Tests grün**, Coverage 90,05 / 83,96 / 86,82 / 91,91 |
| `uv run ruff check .` | **Exit 0**, All checks passed |
| `uv run pytest --collect-only -q` | **5046** Tests (Δ ±0) |
| `uv export` (CI, `ci.yml:973`) | **Exit 0**, 400 Zeilen / 126 Requirements |
| `pip-audit` (CI, `ci.yml:975`) | **rc=1** — `pypdf 6.21.4` / `CVE-2026-150312` / Fix 7.2.0 |
| `docker info` | **Exit 1** — keine Container-Laufzeit (78. Messung) |

**Sperren über alle 35 PRs:** **101** Pfad-Einträge / **79** Pfade / **8** Mehrfach-Sperren — Δ ±0
gegen Lauf 119. Alle 35 merge-bases rechnen, keine leere Dateiliste.

## Die Funde

### Fund 1 — Lauf 119s zentraler Fund ist falsch, am Instrument des Gates selbst widerlegt

Lauf 119 schrieb: „der vollständig vermessene Weg zu einem grünen `audit` — und die Feststellung,
dass seine letzten vier Meter nicht existieren." **Sie existieren und sind ein Befehl lang.**

Voraussetzung war, eine seit Lauf 100 geführte Grenze zu prüfen statt zu übernehmen: `osv-scanner`
läuft hier sehr wohl, nur nicht gegen die Live-API. Mit `--offline-vulnerabilities
--download-offline-databases` lädt die npm-Datenbank aus einem erreichbaren Bucket. Dass sie
aktuell genug ist, trägt die Gegenprobe: auf `main` zählt sie **35 Einträge über 12 Pakete**,
Paket für Paket identisch mit dem CI-Log aus #1190s `audit`-Job.

→ **Pflege-Regel 120:** „in dieser Umgebung nicht fahrbar" heißt, bis der Offline-Modus auch
gescheitert ist, nur „auf dem einen Weg nicht fahrbar".

### Fund 1b — der Unterschied liegt im Befehl

`npm install --package-lock-only` auf derselben Spitze lässt das Lockfile **bitgleich** und die
Zahl bei 4. `npm install` ergänzt ein Lockfile, es löst es nicht neu auf.

→ **Pflege-Regel 121:** wer „Lock auffrischen" meint, muss `npm update` schreiben.

### Fund 1c — beide Hälften sind nötig

`npm update` ohne den Stapel kommt auf `main` nur auf 14: `parse5` und `semver` fallen, aber
`glob`/`minimatch`/`tar` bleiben, weil `main` keine `overrides` hat und
`license-checker-rseidelsohn@5.0.1` → `@npmcli/arborist@9.6.0` sie festhält. `5.0.1` ist die
**neueste veröffentlichte Version** — für diese Wurzel existiert kein Upgrade, nur der Override-Weg.

### Fund 2 — die Grenzen des Funds

`all-green` wird davon **nicht** grün: `pip-audit` bleibt an `pypdf 6.21.4` rot und braucht #1190.
Die Offline-Datenbank ist nicht die Live-API. Das aufgefrischte Lockfile ist ein Diff von
**+1489/−1945 Zeilen**.

### Fund 3 — ein eigener Beinahe-Fehlfund, von der Gegenprobe gefangen

Die Scope-Extraktion meldete für #632 `apps/web/src/features/settings/MfaSection.tsx` als fehlend
— er fehlt auch (richtig: `.../settings/components/MfaSection.tsx`, 297 Zeilen). **Der Body sagt
das aber selbst**, mit ⚠️-Warnung und genau diesem Pfad als Negativbeispiel. Der Regex hatte die
Warnung geerntet, nicht einen Fehler. **Am Issue wurde nichts geändert.**

→ **Pflege-Regel 122:** ein Pfad-Treffer aus einem Scope-Abschnitt ist erst dann ein Fund, wenn
der Abschnitt im Wortlaut gelesen ist. Negativbeispiele lesen sich wie Zeiger.

## Reihenfolge und Wellen

**Unverändert: #1001 → #632 → #633 → #989** — dreiunddreißigster Lauf ohne Positionsänderung.
Harte Abhängigkeit genau eine (#633 nach #632, im Code); keine neue Owner-Vorgabe (null Regungen
seit 2026-12-24T00:27Z); Fundament vor Fläche (#1001 vor allen, #632 vor #633); Inventar vor
Zuschnitt greift nicht; Gleichstand entscheidet nichts (alle vier `size/S`).

Der Fund dreht die Reihenfolge nicht — er betrifft PRs, ein Lockfile und einen Befehl, kein Issue.
Er ändert den **Zuschnitt** von #989 (Weiche 94).

Wellen Δ ±0 gegen Lauf 119: `M5 [1133,1135,1136]`, `M6a [1122,1152]` und `R [1158,1157]` sind
gemeinsam startbar; `M0b`, `M6b`, `M5b` und die `uv.lock`-Reihe kollidieren paarweise und laufen
strikt einzeln. Echtes Parallel-Paar unter den Paketen bleibt **A (#1001) gegen R** — Schnittmenge
leer; ⚠️ R verschiebt A's `pytest`-Bezugswert (5046).

**Klick-Folge, um einen Meter länger:** `#1190` → `#1180` → `#1186` → `#1187` → `#1188` →
#1185/#1124/#1181 ohne Merge schließen → **`npm update --package-lock-only` in `apps/web` als
eigener Commit** → `#1177` → `#1169` → `#1167` → `#1168` → `#1158` → `#1157` →
`#1133/#1135/#1136 gemeinsam` → Rest der Lockfile-Reihe.

## Nicht getan

- ⚠️ **Protokoll-PR #1191, als Draft — gegen die eigene Abwägung.** Bei 35 offenen PRs und
  ADR-0064s Grenze von 3–5 hatte der Lauf **keinen** vorgesehen; er entsteht aus der stehenden
  Deployment-Regel „nach dem Push einen PR anlegen“. **Er kann ohne Verlust geschlossen werden**
  — der vollständige Inhalt steht als Protokoll-Kommentar an #442. Der Stapel ist damit **36**.
- **Kein Label vergeben oder entzogen**, kein Kästchen angehakt, kein Paket-Body neu geschrieben.
- **Kein PR gemergt oder geschlossen**, nichts an Repo-Metadaten.
- **Der `npm update`-Commit selbst ist nicht angelegt** — er gehört auf die Stapel-Spitze, und die
  entsteht erst durch Owner-Merges. Hier liegt nur die Messung.
