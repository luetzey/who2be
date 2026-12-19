# Backlog-Aufbereitungslauf 115 (2026-12-19)

Norm: **Agent-ready Arbeitspaket** (`.github/PROJECT.md:150-152` — vier Pflichtfelder).
Auftrag: jedes offene Issue gegen die Norm prüfen, Belegbares selbst entscheiden und
mit Beleg ins Issue schreiben, Urteilsfragen als Kommentar mit drei Optionen +
Empfehlung, danach die Warteschlange (#442) neu ordnen und in Wellen gruppieren.

> **Der Who2Be-Coder-MCP war in dieser Session nicht verbunden** (Anmeldung abgelehnt —
> kein `get_persona`, kein `list_triggers`, kein `fetch_playbook`). Der Lauf fährt nach
> der im Prompt eingebetteten Persona und dem Playbook-Katalog; die Prüfnorm und die
> Pflege-Regeln sind aus dem Repo und aus #442 gelesen, nicht aus der AgentDB geladen.
> **Im Bericht offengelegt.** Auch kein `record_usage`/`submit_feedback` möglich.

## Ausgangslage

Basis: `main` @ **`8c044ec1`**. **Fenster seit Lauf 114: 0 Commits** — der Baum ist zum
**neunzehnten** Lauf in Folge bitgleich.

**PR-Stapel: 29**, gegen Lauf 114 differenziert (Pflege-Regel 74): **0 Zugänge,
0 Abgänge** — erster vollständig eingefrorener Stapel seit Lauf 113. Zusammensetzung
**10 `clean` / 19 `blocked`**, am Einzel-Endpunkt je PR gelesen. Δ ±0.

**Checks am Kopf:** `total_count` **107**, **76 `success` / 30 `failure` / 1 `skipped`**
(Summe 107, über **beide** Seiten gelesen — `per_page=100` allein liefert nur 100 und
hätte 69/30/1 gemeldet). **Δ ±0** gegen Lauf 114 → **Weiche 81 ohne neuen Fall.**

🔴 **Owner-Handlung: die letzte liegt zwölf Tage zurück** (#1180, 2026-12-07).

## Fund 1 — Lauf 114s Kernfund hält am zweiten unabhängigen Tag

#1180 und #1183 heute in einem eigenen Worktree auf `origin/main` **nacheinander
test-gemergt**, beide **konfliktfrei** (Exit 0). Danach `npm audit --package-lock-only`
im kombinierten Baum:

| Lockfile | gesamt | critical | high | moderate |
|---|---|---|---|---|
| `main` @ `8c044ec1` | 🔴 **27** | 🔴 **2** (`cross-spawn`, `vite`) | 6 | 19 |
| **#1180 + #1183** | 🟢 **1** | 🟢 **0** | 🟢 **0** | 1 (`semver`) |

Effektiv aufgelöste Versionen am kombinierten Lock nachgelesen (Pflege-Regel 67):
`node_modules/vite` → **8.4.4**, `cross-spawn` → **7.1.2**, `tar` → **8.1.4**.
`apps/web/osv-scanner.toml`: **0** `ignoreUntil` (von #1180 entfernt).

🟢 **Zwei Merges, keine einzige handgeschriebene Zeile, und `main` steht auf
0 critical / 0 high.** Lauf 114 hat das zuerst gemessen; dieser Lauf hat es an einem
anderen Tag gegen eine frisch abgefragte Advisory-Datenbank reproduziert
(Pflege-Regel 45/73). **Die Empfehlung ist damit zweifach belegt.**

## Fund 2 — die Fremdpaket-Menge ist 16, nicht 15 (Zähl-Korrektur)

Mengendifferenz Lock gegen Export: **145 − 124 = 21**. Davon sind **5**
Workspace-Member (`who2be`, `who2be-api`, `who2be-billing`, `who2be-mcp`,
`who2be-models`) → **16** Fremdpakete, nicht 15. Die Liste führt „15" seit mehreren
Läufen. Das sechzehnte ist **`win32-setctime 1.2.0`** (Windows-Transitiv von `loguru`).

⚪ **Der Fund selbst ist unberührt:** `win32-setctime` trägt **keine** CVE. Es bleiben
**30 CVEs, alle in `filelock 4.2.1`** — 29 mit Fix **4.3.0**, eine
(`CVE-2026-144405`) mit **4.2.12**. Träger unverändert **#1177**.
→ **Erste Sichtung, deshalb Kommentar statt Body** (Pflege-Regel 11/63).

## Fund 3 — verrotteter Zeiger im §Scope von #632

Die Out-Liste sagt: _„einziger offener `uv.lock`-Halter ist heute **#1148**"_.
Heute gemessen: **#1148 ist seit 2026-11-30T05:20:52Z geschlossen, `merged=false`.**
Die heutigen `uv.lock`-Halter sind **#1177, #1174, #1172** (dreifach).

`uv.lock` steht in #632s **Out**-Scope, die Startbarkeit ändert sich also nicht — aber
eine falsche Angabe im §Scope wird **im Body** korrigiert, nicht kommentiert
(Pflege-Regel 33). → **Body-Korrektur an #632.**

## Fund 4 — zwei selbst getippte Pfade waren falsch (Pflege-Regel 66, am eigenen Lauf)

`apps/web/src/pages/LoginPage.tsx` und `docs/RUNBOOK.md` **existieren nicht**. Die
echten Pfade sind `apps/web/src/features/auth/pages/LoginPage.tsx` und
`deploy/hetzner/RUNBOOK.md`. Beide melden so oder so „FREI" — **ein falscher Pfad tut
das aber immer.** Vor dem Bericht korrigiert; als Disziplin-Notiz protokolliert.

Ebenso vor dem Bericht abgefangen: **#540 trägt englische Norm-Überschriften**
(`Fertig heißt` / `Acceptance criteria` / `Out of scope` / `Verifikation`). Ein nur
deutscher Grep meldete 0/0 und wäre ein Falsch-Negativ geworden (Pflege-Regel 10).

## Fund 5 — #633s harte Vorbedingung fehlt weiter am Baum

`grep -rniE 'webauthn|passkey' apps/web/src` → **0 Dateien.** **#632 vor #633 steht,
und die Abhängigkeit liegt im Code**, nicht in einer Vereinbarung.

## Gates — alle am 2026-12-19 gegen `8c044ec1` selbst gefahren, Exit-Codes unverkettet

| Gate | Ergebnis | Δ zu Lauf 114 |
|---|---|---|
| `uv run ruff check .` | 🟢 Exit 0, „All checks passed!" | ±0 |
| `uv run mypy .` | 🟢 Exit 0, **659** source files | ±0 |
| `uv run pytest --collect-only -q` | 🟢 Exit 0, **5046** Tests | ±0 |
| `uv export` (CI-Befehl, `ci.yml:973`) | 🟢 Exit 0, **400** Zeilen, **126** Requirements, **124** Namen | ±0 |
| `pip-audit` (CI-Befehl, `ci.yml:975`) | 🟢 Exit 0, „No known vulnerabilities found" — 🔴 **das ist der Befund, nicht die Entlastung** | ±0 |
| `pip-audit` gegen die **16** Fremdpakete | 🔴 Exit 1 — **30 CVEs**, alle `filelock 4.2.1` → #1177 | ±0 (Menge 15→**16**) |
| Positiv-Kontrolle `soupsieve==2.10` | 🔴 **3** CVEs (`CVE-2026-126190/-126191/-126193`) | ±0 |
| `npm run lint` | 🟢 Exit 0, **94** problems, **0 errors** | ±0 |
| `npx tsc -b` | 🟢 Exit 0, Ausgabe **0 Byte** | ±0 |
| `npm run i18n:check` | 🟢 Exit 0, **156** bekannte Waisen | ±0 |
| `npm audit --omit=dev --audit-level=high` (CI-Gate, `ci.yml:1001`) | 🟢 Exit 0, „found 0 vulnerabilities" — 🔴 **blind für alle 27 Einträge** | ±0 |
| `npm audit` auf `main`s Lockfile | 🔴 **27** (19 moderate, 6 high, **2 critical**) | ±0 |
| `npm audit` auf **#1180 + #1183** | 🟢 **1** (0 critical, 0 high, 1 moderate) | ±0 |
| `osv-scanner` | ⚪ lokal nicht fahrbar (`api.osv.dev` proxy-gesperrt) | — |

**Sperren-Tabelle: 92 Einträge / 75 Pfade / 7 Mehrfach-Sperren** — Δ ±0.
Mehrfach gehalten: `apps/web/package-lock.json` **7×**, `package.json` **6×**,
`uv.lock` **3×**, `docker-compose.cloud.yml` / `changelog.d/web-glob14-…` /
`apps/web/osv-scanner.toml` / `.github/PROJECT.md` je **2×**.

**Dependabot-Ökosysteme (Pflege-Regel 98):** `npm_and_yarn` **26** Läufe,
**26/26 `success`**, jüngster 2026-12-17T00:29:33Z. `uv` **34** Läufe, **30 `failure`**,
jüngster unverändert **2026-12-08T09:54:51Z** (🔴 **~264 h still**). Repo-weit
`total_count` **5177**, jüngster Lauf 2026-12-17T00:31:04Z.

## Triage der 13 offenen Issues gegen die Norm

**E** = im Repo belegt, selbst entschieden · **U** = braucht Urteil ·
**H** = `human-only`, Lauf endet dort.

| Issue | Label | Norm-Stand | Befund | Ergebnis |
|---|---|---|---|---|
| **#1001** | `agent-ready` `size/S` | **4/4**, 5 AK | **E** | Einziges technisch startbares Paket. Alle drei Hebel über alle 29 PRs **frei** (voller Pfad). DoD-Datei `STATE.md` hält #1167 |
| **#632** | `agent-ready` `needs-decision` `size/S` | **4/4**, 5 AK | **E** | **Body-Korrektur: #1148-Zeiger verrottet.** Locale-Sperre #1158 steht. Weiche 59 |
| **#633** | `agent-ready` `size/S` | **4/4**, 6 AK | **E** | Vorbedingung am Baum **0 Treffer** → nach #632. Eigene Fläche frei; `ci.yml` hält #1179 |
| **#989** | `agent-ready` `needs-decision` `size/S` | **4/4**, 6 AK | **U** | Weiche 48, dann M0. Fläche 7-/6-fach gehalten → strikt nacheinander |
| **#1150** | `needs-decision` | **4/4**, 5 AK | **U** | Messfrage beantwortet, Produktfrage offen. Einziger Posten mit benannter ausnutzbarer Lücke |
| **#540** | `needs-decision` `size/M` | **4/4** (EN-Überschriften) | **U** | Mechanismus entschieden **und gebaut** (#980). Offen nur AK1/AK2 — beide nur am laufenden Host |
| **#428** | `epic` `size/M` `needs-decision` | Outcome + Verifikation fehlen | — | **Regel 7** — Zuschnitt, kein Refinement |
| **#435** | `epic` `size/M` | kein Outcome, keine AK-Liste | — | **Regel 7**. Kinder #632/#633 offen |
| **#535** | `epic` `size/M` `needs-decision` | 0/4 | — | **Regel 7**. Kein agenten-abarbeitbares Kind mehr |
| **#338** | `human-only` | — | **H** | Lauf endet hier |
| **#454** | `human-only` | — | **H** | Lauf endet hier |
| **#542** | `needs-decision` `human-only` | — | **H** | Pflege-Regel 82: ADR-0061 „Accepted" seit 2026-10-20 — die A/B/C-Frage kann ihre Antwort nicht mehr enthalten |
| **#442** | `backlog-queue` | — | — | Die Warteschlange selbst |

🔴 **Kein Label angefasst.** Labels sind Owner-Sache, und drei Pakete gleichzeitig
umzuhängen wäre genau die stille Entscheidung, die der Vertrag verbietet → **Weiche 74**.

## Reihenfolge — unverändert, achtundzwanzigster Lauf ohne Positionsänderung

**#1001 → #632 → #633 → #989**

| Kriterium | Befund am 2026-12-19 |
|---|---|
| **harte Abhängigkeit** | 🔴 genau eine: **#633 nach #632**, im Code belegt (0 WebAuthn-Treffer) |
| **Owner-Vorgabe** | ⚪ **keine neue** — letzte Handlung #1180 vom 2026-12-07, **zwölf** Tage alt; sie liegt auf der Lockfile-Achse, also bei #989 (Position 4) |
| **Fundament vor Fläche** | 🟢 **#632 vor #633** (öffnet es), **#1001 vor allen** (einziges Paket ohne eigene inhaltliche Owner-Weiche) |
| **Inventar vor Zuschnitt** | ⚪ greift nicht — kein Inventar-Schritt in der Warteschlange |
| **bei Gleichstand das kleinere** | ⚪ greift nicht — alle vier `size/S` |

🔴 **Die heutigen Funde drehen sie nicht.** Fund 1 liegt auf der Lockfile-Achse und
trifft **#989** auf Position 4 — er verbessert die Lage **hinter** der Position
erheblich, räumt aber kein Kettenglied. Fund 3 betrifft #632s Out-Scope und damit
keine Startbarkeit.

## Wellen

🔴 **Über jeder Welle steht Weiche 73:** ADR-0064 erlaubt **3–5** fertige offene PRs,
es sind **29**. Nach dem Buchstaben darf **kein Paket der Warteschlange einen PR
öffnen**. Die Wellen gruppieren deshalb den **Stapel**, nicht die Pakete.

| Welle | Inhalt | Warum gemeinsam startbar |
|---|---|---|
| **M0** | **#1180** | Datei-disjunkt zu allem außer dem Lockfile; entfernt die beiden abgelaufenen `ignoreUntil` und entsperrt damit jedes `audit` dahinter |
| **M1** | **#1183** | Nach M0 **von selbst grün** (Bot-PR, Rebase-Default `auto`). 🟢 **M0 + M1 = 0 critical / 0 high** |
| **M2** | **#1124**, **#1181** | Nach M0 **ohne Merge schließbar** — ihr Inhalt ist dann geliefert. Kürzt die Lockfile-Kette 7 → 5 |
| **M3** | **#1177** → **#1172** → **#1174** | `uv.lock`-Achse, **streng nacheinander** — alle drei halten dieselbe Datei. **#1177 zuerst**, weil er die **30 CVEs** in `filelock` schließt. Datei-disjunkt zum Web-Lockfile, also parallel zu M0–M2 |
| **M4** | **#1182**, **#1129**, **#1130** | Web-Lockfile, **streng nacheinander** (dieselbe Datei) |
| **M5** | **#1133**, **#1135**, **#1136** parallel · **#1132** → **#1173** nacheinander | Compose-Images. Die ersten drei liegen je auf einem eigenen Pfad; **#1132 und #1173 teilen `docker-compose.cloud.yml`** |
| **M6** | **#1179** | `ci.yml` + `deploy.yml`, allein gehalten. Entsperrt #633s E2E-Weg |
| **M7** | **#1105**, **#1152**, **#1161**, **#1166**, **#1170**, **#1175**, **#1176** | Die sieben Protokoll-Drafts → **Weiche 71**, Empfehlung B |
| **M8** | **#1122**, **#1157**, **#1158**, **#1167**, **#1168**, **#1169** | Hand-PRs, je eigene Fläche; **#1158** entsperrt die Locale-Achse für #632/#633, **#1167** die `STATE.md`-DoD |

🔴 **Pflege-Regel 77 ist am EIGENEN Zwischenentwurf dieses Laufs eingetreten — nicht an
der Tabelle in #442.** Der Entwurf oben umfasste **28** PRs; die Differenz gegen den
Bestand hat **#1172** (`uv.lock`) als nicht zugeordnet gefunden. 🟢 **Die bestehende
Wellen-Tabelle in #442 ist davon unberührt und heute gegengerechnet: 29 von 29 offenen
PRs genannt, Differenz 0** (die zwei weiteren Nummern, #1001 und #1150, sind Issues).
**Der Entwurf ist deshalb verworfen; die Gruppierung in #442 bleibt maßgeblich.**
Die Lehre gilt dem Prüfschritt, nicht der Tabelle.

**Abgleich Bestand gegen Zuordnung (Pflege-Regel 77):** Vereinigung der Wellen = **29**,
offene PRs = **29**, Differenz **0** — kein PR ohne Welle. _(Erst nach der Korrektur oben;
der erste Entwurf stand bei 28.)_

## Was dieser Lauf geschrieben hat

1. **#442** — Body auf Stand Lauf 115 gepflegt, Protokoll als Kommentar angehängt
   (Owner-Entscheidung vom 2026-11-22 via #1167).
2. **#632** — §Scope: verrotteter `#1148`-Zeiger durch die drei heutigen `uv.lock`-Halter ersetzt.
3. **Kein Protokoll-PR** — wie Lauf 103–114. Bei **29** offenen PRs und ADR-0064s
   Grenze von 3–5 wäre ein dreißigster der falsche Beitrag.
