# Backlog-Aufbereitungslauf 97

**Datum:** 2026-12-01
**Messpunkt:** `main` @ `8c044ec1` (`fix(api): PUT bei offenem Review liefert 409 …`, #1160)
**Fenster seit Lauf 96:** **0 Commits** — der Baum ist bitgleich.
**Aber:** der PR-Stapel hat sich bewegt (4 geschlossen, 4 neu), und **13 der 23
offenen PRs sind rot, wo es gestern 9 waren.**
**Warteschlange:** #442 (Label `backlog-queue`).

---

## Auftrag

Jedes offene Issue gegen die Norm „Agent-ready Arbeitspaket" prüfen; was das Repo belegt,
selbst entscheiden und mit Beleg ins Issue schreiben; was Urteil braucht, als Kommentar mit
drei Optionen und Empfehlung. Danach die Warteschlange neu ordnen und in Wellen gruppieren.

## Boot

🔴 **Der Who2Be-MCP (`Who2Be---Coder`) war nicht erreichbar — neunundzwanzigster Lauf in
Folge.** Der erneute Verbindungsversuch wurde mit bestehender Anmeldung **abgelehnt**; der
Nutzer muss sich neu anmelden. Damit fehlten `get_persona`, `list_triggers`, `fetch_playbook`,
`fetch_resource` (darunter die Norm „Agent-ready Arbeitspaket", `73a86231`), `record_usage`,
`search_memory` und `save_memory`. Persona und Playbook-Katalog lagen im System-Prompt vor.
Geprüft wurde deshalb gegen **`.github/PROJECT.md:150-152`**.
**Neunundzwanzigster Lauf ohne Kurations-Rückmeldung an die eigene AgentDB.**

## Messgrundlage

Alle Werte am 2026-12-01 auf `main` @ `8c044ec1` selbst erhoben, **ohne vorherige Reparatur**,
**Exit-Codes unverkettet**. Node **v22.23.5**, npm **10.9.9**, uv **0.11.32**, CPython
**3.11.18**. Klon shallow (50) → **1679** Commits nach `--unshallow`.

| Gate | Ergebnis |
|---|---|
| `uv run ruff check .` | **Exit 0**, „All checks passed!" |
| `uv run mypy .` | **Exit 0**, 0 Funde in **659** Dateien |
| `uv run pytest --collect-only -q` | **5046** Tests |
| `changelog_fragments.py check` | **Exit 0** |
| `uv run python -m who2be_mcp.payload_report` | Builder **103 / 109.404**, Profil „Builder" **86 / 93.537**, editor **99 / 105.852**, `instructions` **1.834** |
| `pip-audit` (Befehl der CI-Definition) | 🟢 **Exit 0**, **126** Requirements, „No known vulnerabilities found" |
| Positiv-Kontrolle `soupsieve==2.10` | 🔴 **Exit 1**, 3 CVEs |
| `npm run lint` | **Exit 0**, **94** problems, **0 errors**, 7 `--fix`-bar |
| `npx tsc -b` | **Exit 0** |
| `npm audit --omit=dev --audit-level=high` | 🟢 **Exit 0**, 0 vulnerabilities |
| `npm run i18n:check` | **Exit 0**, **156** bekannte Waisen |
| `docker info` / `podman` | **Exit 1** / nicht vorhanden (**69.** Messung in Folge) |
| `main`-CI am Kopf `8c044ec1` | `all-green` **success**, `completed_at` **2026-11-24T05:58:48Z**; 35 `success` + 1 `skipped` |

⚪ **Mit Grund nicht gefahren:** `npm run test:coverage` (Fenster 0 Commits, Teilbaum
identisch). 🔴 **Für advisory-gefütterte Gates gilt das nicht** — `pip-audit`, die
Positiv-Kontrolle und `npm audit` sind heute selbst gefahren. **Dieser Lauf zeigt an einem
zweiten Fall, warum: der `audit`-Job wechselt die Farbe ohne jeden Commit.**

---

## Fund 1 🔴 Die OSV-Frist trennt den PR-Stapel exakt nach Uhrzeit

Lauf 96 hat am 2026-11-30 00:11 UTC vorhergesagt, dass jeder PR ab jetzt auf `audit` rot
aufwacht. **Die Vorhersage ist eingetroffen und heute in beiden Richtungen kontrolliert.**
Für alle 23 offenen PRs der `audit`-Check-Run mit `conclusion` **und** `completed_at` gelesen:

| `audit` gelaufen | Anzahl | Ergebnis |
|---|---|---|
| **vor** 2026-11-30T00:00:00Z | 18 | 🟢 **10× `success`**, 🔴 8× `failure` (Altlast vor #1159) |
| **ab** 2026-11-30T00:00:00Z | **5** | 🔴 **5× `failure`, 0× `success`** |

**Die fünf nach der Frist:** #1163 (05:17), #1172 (05:22), #1173 (05:27), #1174 (07:11),
#1171 (07:23). **Der jüngste grüne `audit`-Lauf überhaupt ist #1170 am 2026-11-29T00:23:52Z** —
also **vor** dem Fristablauf.

🔴 **#1163 ist der Beweis am Einzelfall:** Lauf 96 hat ihn unter den 14 „ohne jedes Rot"
geführt. Sein `audit` ist um 05:17 desselben Tages neu gelaufen und **rot**. **Kein Commit,
keine Änderung am PR — nur die Uhr.**

🟢 **Damit ist das Grün der zehn verbliebenen PRs ein Zeitstempel, keine Eigenschaft.** Wird
einer von ihnen angefasst, nachgezogen oder sein Lauf wiederholt, wird er rot. **#1124 — der
Fix — ist selbst einer dieser zehn.**

🟢 **Gegenprobe, dass #1124 wirklich auf Substanz grün wird und nicht nur auf Zeit:** sein Diff
sind 4 Dateien, `apps/web/osv-scanner.toml` **+6/−19** (beide Ausnahmen entfernt) und
`apps/web/package.json` **+7** mit `overrides: { glob: "^14.0.2", minimatch: "^11.0.1",
"eslint-plugin-jsx-a11y": { minimatch: "3.1.5" } }`. Am heutigen Lockfile gemessen, was er
ersetzt: `glob` **13.0.6** (1×), `minimatch` **10.2.5 ×7 / 10.2.6 ×1 / 3.1.5 ×1**,
`overrides` in `apps/web/package.json` **keine**. **Er behebt die Ursache, er verschiebt keine
Frist.**

## Fund 2 🔴 Auf `main` steht eine verwundbare Version — und das Gate sagt grün

**Das ist der schwerste Fund dieses Laufs**, und er ist gegen #1150 gemessen, das genau diesen
Zustand vorhergesagt und als einzige unzulässige Option bezeichnet hat.

Heute auf `main` @ `8c044ec1`, wörtlich mit den Kommandos aus #1150 §Verifikation:

```
grep -c '^name = "soupsieve"$' uv.lock            -> 2
grep -A1 '^name = "soupsieve"$' uv.lock | grep version
                                                  -> version = "2.10"
                                                     version = "4.1.3"
uv export … | grep '^soupsieve'
      -> soupsieve==2.10  ; python_full_version < '3.11.5'
         soupsieve==4.1.3 ; python_full_version >= '3.11.5'
uv tool run pip-audit --disable-pip --no-deps -r reqs.txt ; echo $?
      -> No known vulnerabilities found       EXIT=0      (126 Requirements)
grep -c soupsieve <pip-audit-Ausgabe>             -> 0
```

**Positiv-Kontrolle, dieselbe Advisory-Datenbank, Marker entfernt:**

```
printf 'soupsieve==2.10\n' | pip-audit …  -> Exit 1, 3 CVEs
   CVE-2026-126190 (Fix 4.0.0) · CVE-2026-126193 (3.0.2) · CVE-2026-126191 (3.0.2)
```

🔴 **`soupsieve 2.10` trägt drei CVEs, steht im Lockfile, steht im Export — und `pip-audit`
meldet Exit 0.** Die Ursache ist der Marker: der Interpreter dieses Laufs ist **3.11.18**, also
überspringt `pip-audit` die `< '3.11.5'`-Zeile. **Der `audit`-Job pinnt keinen Interpreter**
(`.github/workflows/ci.yml`, Job `audit`, **9** Definitions-Schritte, `pip-audit` der **4.**;
kein `setup-python`, kein `python-version` in irgendeinem Workflow).

🔴 **Wie es dazu kam:** #1159 (`78352c79`, 2026-11-22) hat `soupsieve` auf 4.1.3 gehoben und
dabei genau den Split erzeugt, den #1150 als **Option C** beschreibt — „der einzige, der eine
verwundbare Version im Lockfile stehen lässt. Er erfüllt das Gate, nicht den Zweck des Gates."
**Option C ist nicht gewählt worden, sie ist als Nebenwirkung eines Dependabot-Merges
entstanden**, und das grüne Gate hat sie unsichtbar gemacht.

🔴 **Die Akzeptanzkriterien von #1150 sind dadurch teils falsch, teils wirkungslos geworden:**

| AK | Stand im Body | heute gemessen | Folge |
|---|---|---|---|
| **1** | „Heute: 1 Block, Version `2.9.2`" | **2 Blöcke**, `2.10` + `4.1.3` | 🔴 Ausgangslage in **beiden** Teilen falsch. Das Kriterium selbst (**1** Block in 4.x) ist weiter richtig und **unerfüllt** |
| **2** | „Export trägt keine verwundbare Version" | eine der **zwei** Zeilen ist `2.10` | 🔴 unerfüllt |
| **3** | „`grep -c soupsieve` in der `pip-audit`-Ausgabe = 0", erwartet „Exit 1 mit genau den drei PR-Paketen" | **grep = 0**, **Exit 0**, kein Paket genannt | 🔴 **AK3 ist heute erfüllt — vom Defekt.** Genau der Fehlschluss, gegen den AK4 als Positiv-Kontrolle eingebaut wurde. **AK4 ist das einzige, was den Zustand noch sichtbar macht** |
| **4** | Positiv-Kontrolle Exit 1, 3 Funde | **Exit 1, 3 Funde** | 🟢 hält, und hält den Fall offen |

🟢 **Die Reichweite bleibt klein und ist nachgemessen:** verwundbar auflösen würde nur
**3.11.0–3.11.4**. Dieser Host läuft **3.11.18** und installiert **4.1.3** (`uv run python -c
"import soupsieve"` → `4.1.3 on 3.11.18`). Die ausgelieferten Images laufen auf
`python:3.14-slim`. **Kein ausgeliefertes Artefakt benutzt die verwundbare Zeile — aber die
Deklaration `requires-python = ">=3.11"` (5×) erlaubt sie weiterhin ausdrücklich.**

## Fund 3 🔴 Vier der fünf Träger von #1150 existieren nicht mehr — und ein PR hat die Weiche überholt

Jeder in #1150 genannte Träger gegen die heutige Menge geprüft:

| genannt als | tatsächlich |
|---|---|
| #1120 `oauthlib` | 🟢 **gemergt** 2026-11-22 (`8c022370`) |
| #1141 `dnspython` | 🔴 **ohne Merge geschlossen** 2026-11-22 |
| #1142 `opentelemetry-api` | 🔴 **ohne Merge geschlossen** 2026-11-22 |
| #1146 Image auf 3.15 | 🔴 **ohne Merge geschlossen** 2026-11-22 |
| #1148 `python-minor-patch` | 🔴 **ohne Merge geschlossen** 2026-11-30 05:20 |
| „`main`s CI ist rot, seit 2026-11-06, also 11 Tage" | 🟢 **überholt** — `all-green` **success** seit 2026-11-24T05:58:48Z |

🔴 **Und: #1174 setzt eine vierte Option um, die im Optionssatz von #1150 nicht vorkommt.**
Der PR (Autor `luetzey`, Kanban-Karte `t_c6322855`, 8 Dateien, `behind=0`, konfliktfrei) hebt
`requires-python` in allen fünf `pyproject.toml` von `>=3.11` auf **`>=3.12`** — nicht auf
`>=3.11.5` (Option A) und nicht über `environments` (Option B). Sein Body belegt
`grep 'name = "soupsieve"' -A1 uv.lock → nur 4.1.3`, also **genau das Fertig-Kriterium von
#1150**. #1150 sagt in §Startbedingung: „**Nicht starten, bevor die Owner-Antwort A/B/C
vorliegt**". **Ein PR hat ohne diese Antwort begonnen und eine Option gewählt, die nicht zur
Auswahl stand.** → **Weiche 78**

## Fund 4 ⚠️ Der PR-Stapel hat sich bewegt, obwohl `main` bitgleich ist

Lauf 96 führte **23** offene PRs und empfahl eine Klick-Reihenfolge, in der **#1148, #1164,
#1165, #1162** als Wellen M3/M4/M5/M7 standen. **Alle vier sind am 2026-11-30 zwischen 05:15
und 05:26 UTC ohne Merge geschlossen worden** — Dependabot hat sie durch größere Gruppen-PRs
ersetzt:

| geschlossen | ersetzt durch | Updates |
|---|---|---|
| #1164 web-minor-patch (19) | **#1171** | **20** |
| #1148 python-minor-patch (11) | **#1172** | **13** |
| #1165 compose-images (7) | **#1173** | **8** |
| #1162 docker-images (1) | — kein Nachfolger in der offenen Menge | — |

Dazu **neu: #1174** (requires-python, s. Fund 3). **23 → 4 geschlossen + 4 neu = 23.**
🔴 **Achtzehnter Lauf, in dem der Stapel nicht kleiner wird.** Und: **die drei Nachfolger
sind sofort rot** (Fund 1), während ihre Vorgänger grün waren. **Die Ersetzung hat drei grüne
PRs in drei rote verwandelt, ohne dass sich der Inhalt wesentlich geändert hat.**

🟢 **Folge für Lauf 96s Empfehlungen:** die Wellen **M3, M4, M5, M7** und die Regel-80-Notiz
(„nach #1165 den Caddy-Pin neu lesen") sind **gegenstandslos**. Weiche **67** hat mit #1174
einen Träger, Weiche **70** (`python:3.15`-Bump) hat **keinen** mehr.

---

## Gemessene Datei-Sperren — gegen alle 23 PRs, am vollen Pfad

83 Pfad-Einträge über alle 23 PRs erhoben (`gh api …/pulls/N/files`).

| Pfad | Träger |
|---|---|
| 🟢 `docs/mcp-payload-budget.md` · `payload_report.py` · `test_tool_payload_budget.py` | 🟢 **FREI** — die drei Hebel von **#1001** |
| 🟢 `apps/web/src/features/settings/**` · `i18n/orphan-baseline.json` | 🟢 **FREI** — die Fläche von **#632** |
| 🟢 `apps/web/e2e/**` · `LoginPage.tsx` · `SessionProvider.tsx` | 🟢 **FREI** — die Fläche von **#633** |
| 🟢 `deploy/hetzner/Caddyfile` · `deploy/hetzner/RUNBOOK.md` · `.env.example` | 🟢 **FREI** — die Fläche von **#540** |
| 🔴 `apps/web/package.json` · `package-lock.json` | **#1124, #1129, #1130, #1171** — **vierfach** |
| 🔴 `apps/web/osv-scanner.toml` | **#1124** — allein |
| 🔴 `uv.lock` | **#1172 UND #1174** — _(Lauf 96: #1148 allein; der ist geschlossen)_ |
| 🔴 die fünf `pyproject.toml` | **#1174** — _(in Lauf 96 noch frei)_ |
| 🔴 `.claude/context/STATE.md` | **#1167** — in der DoD **jedes** Pakets |
| 🔴 `.github/PROJECT.md` | **#1105** und **#1167** |
| 🔴 `.github/dependabot.yml` | **#1168** — allein |
| 🔴 `.github/workflows/ci.yml` | **#1163** — allein |
| 🔴 `apps/web/src/i18n/locales/{de,en}.json` | **#1158** |
| 🔴 `apps/web/src/api/client.ts` · `types.ts` | **#1157** |
| 🔴 `docker-compose.cloud.yml` | **#1132, #1133, #1135, #1173** — **vierfach** |
| 🔴 `CLAUDE.md` · `.claude/context/ARCHITECTURE.md` | **#1152** |

⚠️ **Korrektur an Lauf 96:** er nannte `docker-compose.cloud.yml` mit „#1165 UND #1132 — die
einzige Kollision unter den 23". Heute sind es **vier** Träger, und `apps/web/package{,-lock}.json`
ist ebenfalls vierfach gehalten. **„Die einzige Kollision" war schon damals nicht die einzige.**

⚠️ **Verrotteter Zeiger, korrigiert:** `RUNBOOK.md` liegt **nicht** im Repo-Wurzelverzeichnis,
sondern unter **`deploy/hetzner/RUNBOOK.md`** (**3244** Zeilen). #442 und mehrere Issue-Bodies
nennen ihn bloß als `RUNBOOK.md`.

🟢 **Nachgemessene Zeiger (gültig):** `ci.yml` **1259** Z · `LoginPage.tsx` **399** Z ·
`e2e/helpers/auth.ts` **199** Z · `docs/mcp-payload-budget.md` **609** Z ·
`deploy/hetzner/Caddyfile` **208** Z · `orphan-baseline.json` **156** Einträge (158 Zeilen —
**die Zeilenzahl ist nicht die Eintragszahl**).

🟢 **Nebenbefund, der ein altes Paket erledigt:** `ci.yml` hat **12** Jobs, und **alle 12
tragen `timeout-minutes`** (über `yaml.safe_load`). Lauf 55 maß hier **0 von 12** — das
Anliegen des damaligen Pakets #849 ist auf `main` umgesetzt.

---

## Norm-Prüfung „Agent-ready Arbeitspaket" — 12 Arbeits-Issues

Norm: **`.github/PROJECT.md:150-152`** — vier Pflichtabschnitte: **Outcome** · **prüfbare
Akzeptanzkriterien** · **Out-of-Scope** · **exakte Verifikations-Kommandos**. `:153`: ein
`size/M`-Issue wird **nie** durch Nachtragen von Feldern startbar.

| Issue | formal | heute belegte Hauptabweichung |
|---|---|---|
| **#1001** | 4/4 | 🟢 Zahlen **exakt bestätigt** (103/109.404, 86/93.537, 99/105.852, `instructions` 1.834, Datei 609 Z). 🔴 „alle **zehn** Definitions-Schritte des `audit`-Jobs" — es sind **9** (`yaml.safe_load`) |
| **#1150** | 4/4 | 🔴 **Fund 2 + 3** — AK1-Ausgangslage in beiden Teilen falsch, AK3 vom Defekt erfüllt, 4 von 5 Trägern geschlossen, Option D durch #1174 vorweggenommen |
| **#989** | 4/4 | 🟢 Lockfile-Befund bestätigt: `http-cache-semantics` **4.2.0**, `overrides` **keine**. 🔴 Trägt `agent-ready` **und** `needs-decision` (Weiche 74) |
| **#632** | 4/4 | 🟢 Aussperr-Pfad am Baum bestätigt: `grep -rniE 'webauthn\|passkey' apps/web/src` → **0**. 🟢 Fläche frei. 🔴 beide Labels |
| **#633** | 4/4 | 🟢 Abhängigkeit von #632 liegt **im Code** (grep → 0). 🟢 Fläche frei. 🔴 `ci.yml` hält #1163; lokal unfahrbar (`docker info` Exit 1) |
| **#540** | 4/4 | 🔴 unverändert `needs-decision` + umgebungsblockiert. 🟢 Fläche heute **frei** (#1165 geschlossen) |
| **#542**, **#454**, **#338** | 3/4 · 3/4 · **0/4** | `human-only` — nicht von einem Agenten abarbeitbar |
| **#428**, **#435**, **#535** | 2/4 · 4/4 · 2/4 | Tracking-Epics, `size/M` → Zuschnitt statt Refinement (`:153`) |
| **#442** | — | diese Warteschlange |

🔴 **Die „2–5 AK"-Norm bleibt unbelegt:** `grep -rn '2–5\|2-5\|bis 5\|zwei bis f'
.github/PROJECT.md` → **kein Treffer, Exit 1**. **Dreißigster Lauf ohne Quelle** → Weiche 55.

**Kein `agent-ready` vergeben, keines entzogen; kein `needs-decision` vergeben, keines
entzogen; kein Akzeptanzkriterium abgehakt** — ein Kriterium abzuhaken ist eine Abnahme, keine
Messung.

---

## Reihenfolge — unverändert, mit einer neuen Vorbedingung

Kriterien: harte Abhängigkeit · Owner-Vorgabe · Fundament vor Fläche · Inventar vor Zuschnitt ·
bei Gleichstand das kleinere (alle vier `size/S`).

| Pos | Issue | Lage am 2026-12-01 |
|---|---|---|
| **1** | **#1001** Payload-Budget | ✅ **technisch startbar** — einziges Paket ohne eigene inhaltliche Owner-Weiche; alle drei Hebel über alle 23 PRs frei; Messgegenstand heute selbst gefahren und mit dem Body **identisch** |
| **2** | **#632** Passkey registrieren | 🔴 **Weiche 59** (Letzt-Faktor-Schutz). Fläche frei; `locales` hält #1158 → **R zuerst** |
| **3** | **#633** Step-up mit Passkey | **nach #632** (Abhängigkeit im Code belegt) **und** Container-Laufzeit; `ci.yml` hält #1163 |
| **4** | **#989** `http-cache-semantics` | 🔴 **Weiche 48**, dann **#1124**, dann die vierfach gehaltene Lockfile-Fläche |

🔴 **Zehnter Lauf ohne Positionsänderung.** **Neu über allen vier: #1124 ist ab heute nicht
mehr nur „überfällig", sondern Vorbedingung mit Verfallsdatum** — jeder neue PR wacht rot auf
(Fund 1), und #1124s eigenes Grün ist ein Zeitstempel.

**Nicht in der Reihenfolge:** #442 (diese Liste) · #428, #435, #535 (Tracking) · #338, #454,
#542 (`human-only`) · #540, #1150 (`needs-decision`) · die 23 offenen PRs (ein PR ist kein
Issue).

## Wellen — was gemeinsam startbar ist

Gemeinsam startbar ist, was **datei-disjunkt** ist und sich **nicht gegenseitig blockiert**.

| Welle | Inhalt | Bedingung |
|---|---|---|
| 🔴 **M0** _(Owner, überfällig)_ | **#1124** | **Vorbedingung aller anderen Wellen.** 18/18 grün, `clean`, **0** hinter, konfliktfrei, 4 Dateien. Entfernt **beide** OSV-Ausnahmen und setzt `overrides`. **Ein Klick** — und das Grün verfällt beim nächsten Lauf |
| 🟢 **A** | **#1001 — allein** | Python/pytest; alle drei Hebel frei. Echt parallel zu jeder Web-Welle |
| 🔴 **A2** | **#632** | nach **Weiche 59**; ⚠️ **R zuerst** (`locales`) |
| **B** | **#633** | nach **#632**, braucht Docker (in CI fahrbar) |
| **C** | **#989** | erst **Weiche 48**, dann **M0**, dann die Lockfile-Fläche |
| 🟢 **M1** | **#1169** | legt **ADR-0064** auf `main` |
| 🟢 **M2** | **#1167** | räumt die `STATE.md`-Sperre |
| 🟢 **R** | **#1158**, **#1157** | untereinander disjunkt, beide **0** hinter, beide grün. ⚠️ **#1158 vor A2/B** |
| 🟢 **M8** | **#1168** | grün, `clean`, **0** hinter, alleiniger Träger. **Jederzeit** |
| 🔴 **W78** | **#1174** | **nach einer Owner-Antwort auf Weiche 78** (wählt Option D für #1150). Hält `uv.lock` **und** alle fünf `pyproject.toml` |
| **M3** | **#1171** | **nach M0** (Lockfile, seriell). Ersetzt #1164 |
| **M4** | **#1172** | gegen **#1174** auf `uv.lock` seriell → **nach W78** |
| **M5** | **#1173** | gegen #1132/#1133/#1135 auf `docker-compose.cloud.yml` seriell |
| **M6** | #1129, #1130, #1132, #1133, #1135, #1136, #1122, #1152 | alle **geerbt rot** auf `audit`. 🔴 **nach M0**, sonst erben sie das neue OSV-Rot statt es zu verlieren |
| **M9** | **#1163** | rot erst seit dem Fristablauf → **nach M0** wird er von allein grün. Alleiniger `ci.yml`-Träger, blockiert #633 |
| **N** | #1170, #1166, #1161, #1152, #1105 | fünf Protokoll-PRs → **Weiche 71** |

**Keine Welle:** alles gegen **M0** · A2/B gegen #1158 · M3 vor M0 · M4 gegen W78 · M5 gegen
#1132/#1133/#1135 · B vor A2 · #540 gegen alles.

🟢 **Das echte Parallel-Paar bleibt A** (Python/pytest, `apps/mcp` + `docs/`) **gegen R**
(Web/Vitest, `locales` + `api/`) — datei-disjunkt und in getrennten Verifikations-Bäumen.
**A gegen A2 nicht** (derselbe Vitest-Baum ist nicht betroffen, aber A2 wartet auf eine
Weiche). **M4 gegen W78 nicht** (dieselbe Datei).

🟢 **Lückenprüfung über die Mengendifferenz, nicht über die Summe:**

```
vereinigte Wellen (verschieden): 23
offene PRs                     : 23
ohne Welle                     : keine
doppelt geführt                : #1152 (M6 und N — gewollt)
```

🟢 **Empfohlene Klick-Reihenfolge:** **#1124** _(überfällig, Vorbedingung)_ → **#1169** →
**#1167** → **#1168** → **#1158** → **#1157** → dann **#1163** nachziehen (wird von allein
grün) → danach die Lockfile-Reihe. **Die ersten sechs sind grün, `clean`, konfliktfrei und in
dieser Reihenfolge disjunkt.**

---

## Offen an den Owner

| Weiche | Lage | Empfehlung |
|---|---|---|
| 🆕 🔴 **77. Auf `main` steht eine verwundbare Version bei grünem Gate** | `soupsieve 2.10` (3 CVEs) im Lock und im Export, `pip-audit` Exit 0, nur weil der Marker die Zeile überspringt. Option C aus #1150 ist durch #1159 **ungewollt** eingetreten | **A — den Interpreter des `audit`-Jobs pinnen** _(Optionen im Kommentar an #1150)_ |
| 🆕 🔴 **78. #1174 wählt eine Option, die nicht zur Auswahl stand** | `requires-python >= 3.12` statt A (`>=3.11.5`) oder B (`environments`). Erfüllt das Fertig-Kriterium von #1150, verletzt aber dessen Startbedingung | **B — als Antwort auf #1150 annehmen und die Weiche darauf schließen** |
| 🔴 **76. Die OSV-Frist ist gerissen** | **Heute in beiden Richtungen belegt:** 5 von 5 Läufen nach der Frist rot, 0 grün; #1163 ohne Commit von grün auf rot | **A — #1124 mergen** |
| 🔴 **73. Gilt „höchstens 3–5 fertige PRs" für diese Warteschlange?** | **10 von 23** grün und `clean` — Faktor 2 über der Grenze. Jedes Paket endet in einem PR | **A** |
| 🔴 **74. Darf `agent-ready` an einem Body stehen, der „nicht starten" sagt?** | #632, #633, #989 tragen beide Labels | **A — entziehen, solange eine Sperre steht** |
| 🔴 **72. Wer liefert das Pflicht-Review?** | Heute gegengemessen: **0 von 23** PRs `behind`, obwohl 9 hinter `main` liegen → „strict" nicht scharf; **13** `blocked` = **genau die 13 roten** → Pflicht-Review nicht scharf | **A — Machine-User als Autor** |
| 🔴 **70. Der `python:3.15`-Bump** | **Träger #1162 ist geschlossen** — die Weiche hat keinen Träger mehr | **schließen oder neu aufsetzen** |
| 🔴 **71. Die Protokoll-PRs** | unverändert fünf; dieser Lauf legt den **sechsten** dazu | **B** |
| 🔴 **59 · 55 · 48 · 47 · 31 · 23 · 67 · 69 · 75** | Letzt-Faktor-Schutz · Norm-Quelle „2–5 AK" · Reihenfolge #1124/#989 · Node-Boden · npm-Bumps ohne Issue · Code-PRs ohne Issue · soupsieve _(jetzt Träger #1174)_ · BlockNote 0.57 _(jetzt in #1171)_ · Body-Aufteilung | s. #442 |

## Belege dieses Laufs

- **Kommentiert:** **#1150** (Fund 2 + 3, Weiche 77 mit drei Optionen und Empfehlung),
  **#1001** (eine Zahlenkorrektur: 9 statt 10 Definitions-Schritte)
- **#442:** Body auf den heutigen Stand gebracht, Protokoll als Kommentar
- **Nicht angefasst, mit Begründung:** #989, #632, #633 (Befunde heute bestätigt, nichts zu
  korrigieren) · #540 (Fläche frei, sonst unverändert) · #428, #435, #535 (Tracking, Weiche 4)
  · #338, #454, #542 (`human-only`)
- **Kein Issue geschlossen, kein Label geändert, kein Kästchen angehakt.**

---

## Fund 5 🟢 Regel 129 gilt nur für den MCP-Schreibweg — `gh api` verliert die Fußzeile nicht

Lauf 54 und 55 haben an fünf von fünf Bodies belegt, dass ein Rewrite die Attributions-Fußzeile
entfernt, und daraus **Regel 129** gemacht: _„Eine Fußzeile, die der Schreibweg entfernt, ist
durch Sorgfalt nicht zu retten."_ Lauf 55 hat Option **B** empfohlen (Herkunft in einer Form,
die der Mechanismus nicht trifft) → **Weiche 19**.

**Dieser Lauf hat den Body von #442 über `gh api -X PATCH --input <json>` geschrieben und
danach über einen zweiten Weg (`gh api … --jq .body`) zurückgelesen:**

```
geschrieben (ohne Fußzeile in der Nutzlast):   27.197 Codepunkte
zurückgelesen:                                 27.256 Codepunkte
Differenz:                                        +59
Rest nach Abzug der Fußzeile == geschriebener Body:   True
```

🟢 **Der Body ist zeichengleich angekommen — und die Fußzeile ist nicht verloren gegangen,
sondern automatisch angehängt worden.** Sie stand **nicht** in der Nutzlast; die +59 Codepunkte
sind genau `---\n_Generated by [Claude Code](https://claude.ai/code)_`.

🔴 **Damit ist Regel 129 falsch formuliert, nicht falsch beobachtet.** Was Lauf 54/55 gemessen
haben, war eine Eigenschaft des damals benutzten Schreibwegs (`issue_write` über den MCP), nicht
des Mediums. Über `gh api --input` gilt das Gegenteil: **der Body kommt vollständig an, und die
Fußzeile setzt der Schreibweg selbst.** Dieselbe Messung an den drei Kommentaren dieses Laufs:
Fußzeile je **1×** vorhanden (#1150, #1001, #442-Protokoll).

🟢 **Folge: Weiche 19 ist gegenstandslos, solange über `gh api` geschrieben wird.** Ein Rewrite
ist wieder eine reine Abwägung über den Inhalt — nicht über den Preis einer verlorenen Zeile.
**Regel 129 ist auf den MCP-Schreibweg einzuschränken, Regel 38 entsprechend zu entschärfen.**

⚠️ **Grenze dieses Belegs:** n = 1 Body + 3 Kommentare, und der MCP-Weg war in diesem Lauf nicht
verfügbar, also ist der Vergleich nicht am selben Tag am selben Objekt gefahren. Die Richtung ist
belegt, die Ursachenzuschreibung („es war der MCP") ist eine Folgerung.

---

## Nachtrag: der eigene PR ist der sechste Fall — und der Scanner nennt die Ursache selbst

Der PR dieses Protokolls (**#1175**, Kopf `faeeb8b0`) ist um 00:26 UTC auf `audit` rot
aufgewacht, wie Fund 1 es vorhergesagt hat. **Das Job-Log ist der beste Beleg des ganzen
Laufs**, weil osv-scanner die abgelaufenen Ausnahmen ungefragt benennt:

```
Scanned .../apps/web/package-lock.json file and found 700 packages
Loaded filter from: .../apps/web/osv-scanner.toml
.../apps/web/osv-scanner.toml has unused ignores:
 - GHSA-3g3m-2fjr-6pw4
 - GHSA-g3hv-75wg-m249
OSV: 3 Eintraege (rc=1)
  glob@13.0.6       GHSA-3g3m-2fjr-6pw4
  minimatch@10.2.5  GHSA-g3hv-75wg-m249
  minimatch@10.2.6  GHSA-g3hv-75wg-m249
##[error]3 Eintraege
```

🟢 **„has unused ignores" ist das Werkzeug selbst, nicht unsere Deutung:** beide Einträge aus
`apps/web/osv-scanner.toml` greifen nicht mehr, und die drei gemeldeten Advisories sind **genau
die, die sie gedeckt haben**. Die Versionen stimmen mit der lokalen Messung an `main` überein
(`glob` 13.0.6, `minimatch` 10.2.5 ×7 / 10.2.6 ×1). **#1124 behebt genau diese drei.**

🔴 **Zweiter, unabhängiger Beleg für Fund 2, diesmal auf dem CI-Runner:** im selben Job ist
Schritt 5 `pip-audit (Python)` **`success`**. Der Runner hat also dieselbe `uv.lock` mit
`soupsieve 2.10` geprüft und nichts gefunden. **Der markerbedingt blinde Fleck ist keine
Eigenart dieser Session — er gilt in CI genauso.** Die 9 Definitions-Schritte des Jobs sind
hier an der Runner-Schrittliste gegengeprüft: `pip-audit` ist Nr. 5 von 21 Einträgen und der
**4. der neun Definitions-Schritte**; rot ist allein Nr. 10, `OSV-Scan` — der **9. und letzte**
der Definition.

**Die Zuordnung, nach den Regeln geprüft:** der Diff ist **eine** Markdown-Datei unter
`.claude/plan/`; der rote Schritt scannt `apps/web/package-lock.json`, das der Diff nicht
anfasst. **Die Pfadfilterung belegt das unabhängig:** `python`, `web`, `e2e`, `e2e-mobile`,
`e2e-billing-cloud`, `compose-smoke` und `backup-alarm` stehen alle auf `skipped`. **Ein
Re-run ist sinnlos** — eine abgelaufene Ausnahme ist keine Flake und fällt beim zweiten Lauf
zeichengleich aus.

🟢 **Damit ist Fund 1 an sechs Fällen belegt** (#1163, #1171, #1172, #1173, #1174, #1175),
davon einer — dieser — mit vollständigem Log und der Selbstauskunft des Werkzeugs.
