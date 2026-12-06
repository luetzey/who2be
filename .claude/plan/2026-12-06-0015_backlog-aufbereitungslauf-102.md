# Backlog-Aufbereitungslauf 102 — 2026-12-06, 00:15 UTC

Gemessen gegen `main` @ `8c044ec15bdc864bda21a17b2f8c43cff7ea1705`.
**Fenster seit Lauf 101: 0 Commits** — der Baum ist zum **sechsten** Lauf in
Folge bitgleich. Alle Zahlen selbst gefahren; wo etwas uebernommen ist, steht
es als uebernommen da.

> **Dieser Plan wird bewusst NICHT als PR geoeffnet.** Owner-Entscheidung vom
> 2026-11-22: das Protokoll eines Aufbereitungslaufs haengt als Kommentar an
> #442. Weiche 71 zaehlt heute **sechs** offene Protokoll-PRs — ein siebter
> kommt nicht dazu. Die dauerhafte Fassung ist der Protokoll-Kommentar.

## Auftrag

1. Jedes offene Issue gegen die Norm „Agent-ready Arbeitspaket"
   (`.github/PROJECT.md:150-153`) pruefen.
2. Belegbares selbst entscheiden und **mit Beleg** ins Issue schreiben.
3. Urteilsfragen als Kommentar mit **drei Optionen + Empfehlung**,
   Issue bekommt `needs-decision`.
4. Warteschlange (`backlog-queue`, #442) neu ordnen: harte Abhaengigkeit ·
   Owner-Vorgabe · Fundament vor Flaeche · Inventar vor Zuschnitt ·
   bei Gleichstand das kleinere.
5. Wellen gruppieren: gemeinsam startbar ist, was **datei-disjunkt** ist und
   sich **nicht gegenseitig blockiert**.
6. Bericht in drei Bloecken.

## Schritte

- [x] 1. `main`-Kopf, Fenster, `all-green`/`audit` **namentlich**, Check-Run-Menge
- [x] 2. Gates unverkettet fahren; advisory-Gates heute selbst (Pflege-Regel 45)
- [x] 3. PR-Stapel: je PR `mergeable_state`, Head-SHA-Checks, Dateien am vollen Pfad
- [x] 4. Datei-Sperren als Mengenrechnung (nicht am Namensfragment)
- [x] 5. Norm-Pruefung aller 13 offenen Bodies, Codepunkte je Body
- [x] 6. Reihenfolge nach den fuenf Kriterien neu ableiten
- [x] 7. Wellen auf Disjunktheit pruefen, Lueckenpruefung ueber Mengendifferenz
- [ ] 8. Belegbare Korrekturen schreiben (#442-Body, #542-Kommentar)
- [ ] 9. Neue Weiche 83 als Optionssatz
- [ ] 10. Protokoll-Kommentar an #442, Bericht, Push-Notification

## Messwerte (Schritt 1-5)

### `main` @ `8c044ec1`

| Messung | Ergebnis |
|---|---|
| Fenster seit Lauf 101 | **0 Commits** — sechster bitgleicher Lauf |
| `all-green` (namentlich) | `completed` / `success`, `completed_at` **2026-11-24T05:58:48Z** |
| `audit` (namentlich) | `completed` / `success`, `completed_at` **2026-11-24T05:47:11Z** |
| `osv-scanner.toml` beide `ignoreUntil` | **2026-11-30T00:00:00Z** — seit **6 Tagen** abgelaufen |
| `grep -l 'schedule:' .github/workflows/*.yml` | **kein Treffer** (Exit 1) |
| `ls docs/adr/0064-*` | **nicht vorhanden** — ADR-0064 liegt in #1169 |

### Check-Run-Menge — die „24 aus dem CI-Lauf" ist nicht reproduzierbar

`…/check-runs?per_page=100` am Kopf: `total_count` **43**, alle App-Slug
`github-actions`, **25** verschiedene Namen, **42 `success` / 1 `skipped`**
(`deploy`). Nach `check_suite.id` gruppiert:

| `check_suite` | Laeufe | Inhalt |
|---|---|---|
| `122673510931` | **14** | **der `ci.yml`-Lauf** — `all-green`, `audit`, `python`, `web`, `e2e`, `e2e-mobile` x3, `e2e-billing-cloud`, `compose-smoke`, `secrets`, `changelog-guard`, `changes`, `backup-alarm` |
| `122673510901` | 7 | Build/Deploy — `build-and-push` x4, `debounce`, `deploy` (`skipped`), `deploy-not-configured` |
| 2 Suites | 3 + 3 | CodeQL `Analyze (actions/javascript-typescript/python)` |
| 16 Suites | 16 | `Dependabot`, je ein Lauf |

14 + 7 + 6 + 16 = 43. **Der Body von #442 sagt „24 aus dem CI-Lauf"** — am
Suite-Satz ist das **14**. Korrektur dieses Laufs; schaerft **Weiche 81**:
der belastbare Messweg ist `check_suite`-Filter, nicht Subtraktion.

### Gates — unverkettet, Exit-Codes je Gate

Node **v22.23.5**, uv-Python **CPython 3.13.18**. `npm`-Gates in `apps/web/`
mit `pwd`-Beleg.

| Gate | Ergebnis |
|---|---|
| `uv run ruff check .` | **Exit 0**, „All checks passed!" |
| `uv run mypy .` | **Exit 0**, 0 Funde in **659** Dateien |
| `uv run pytest --collect-only -q` | **Exit 0**, **5046** Tests |
| `scripts/changelog_fragments.py check` | **Exit 0** (`changelog.d/` **408** Dateien, `README.md` ist keines → **407** Fragmente) |
| `who2be_mcp.payload_report` | **Exit 0** — Builder **103 / 109.404**, Profil „Builder" **86 / 93.537**, editor **99 / 105.852**, `instructions` **1.834** |
| `uv export` (CI-Schritt 3) | **Exit 0**, **400** Zeilen, **126** Requirements (`grep -c '=='`) |
| `pip-audit` (CI-Schritt 4) | **Exit 0**, „No known vulnerabilities found" — **das ist der Befund, nicht die Entlastung** |
| Positiv-Kontrolle `soupsieve==2.10` | **Exit 1**, **3** CVEs — CVE-2026-126190 / 126191 / 126193 |
| `npm run lint` | **Exit 0**, **94** problems, **0 errors** |
| `npx tsc -b` | **Exit 0**, Ausgabe **0 Byte** |
| `npm run i18n:check` | **Exit 0**, **156** bekannte Waisen (aus der Datei selbst gezaehlt) |
| `npm audit --omit=dev --audit-level=high` | **Exit 0**, „found 0 vulnerabilities" |
| `osv-scanner` | **nicht fahrbar** — `api.osv.dev` proxy-gesperrt. Nicht messbar, **nicht gruen** |
| `docker info` | **Exit 1**, kein `podman` (**74.** Messung in Folge) |

Mit Grund nicht gefahren: `npm run test:coverage`, `npm run test:a11y` —
Fenster 0 Commits, Teilbaum identisch (Pflege-Regel 30).

### Der doppelte `soupsieve` steht unveraendert

`grep -c '^name = "soupsieve"$' uv.lock` → **2** (`:2812` **2.10**,
`:2825` **4.1.3**). Im CI-Export `:318` `soupsieve==2.10 ;
python_full_version < '3.11.5'`, `:320` `soupsieve==4.1.3`.
`requires-python` ueber **alle fuenf** `pyproject.toml` → **`>=3.11`**;
Interpreter-Pins ueber alle drei Workflows → **0 / 0 / 0**. → Weiche 77/78

### PR-Stapel — 24, davon 14 rot

Je PR am Einzel-Endpunkt und am Head-SHA gemessen.

- **Alle 24 `mergeable: true`**, keiner bewegt 0 Dateien (1 … 18).
- **0 Zugaenge, 0 Abgaenge** gegenueber Lauf 101 — dieselben 24 Nummern.
  **Dreiundzwanzigster Lauf, in dem der Stapel nicht kleiner wird.**
- **10 `clean`:** #1170, #1169, #1168, #1167, #1166, #1161, #1158, #1157,
  #1124, #1105. **14 `blocked`:** #1175, #1174, #1173, #1172, #1171, #1163,
  #1152, #1136, #1135, #1133, #1132, #1130, #1129, #1122. `behind` **0**.
- **Rot ist bei allen 14 genau zweifach:** `audit` **und** `all-green` —
  kein weiterer Check ist `failure`, `timed_out` oder `cancelled`.
- Nach `audit`-`completed_at`: **8 geerbt** (#1129/#1130/#1132/#1133/#1135/#1136
  je **2026-11-09**, #1152 **2026-11-18**, #1122 **2026-11-22**),
  **6 wegen der Frist** (#1163/#1171/#1172/#1173/#1174 je **2026-11-30**,
  #1175 **2026-12-01**).
- **Pfad-gefiltertes Gruen:** **fuenf** PRs tragen je **7 `skipped`** —
  #1175, #1170, #1166, #1161, #1152. **Der Body sagt drei.** Korrektur.
- **Das Gruen der zehn ist ein Zeitstempel:** `audit`-Laeufe vom
  **2026-10-30** (#1105) bis **2026-11-29** (#1170) — **keiner nach dem
  Fristablauf.**

### Datei-Sperren — 84 Eintraege, 75 verschiedene Pfade

Mehr als ein Traeger: **genau fuenf** Pfade.

| Pfad | Traeger |
|---|---|
| `apps/web/package.json` · `package-lock.json` | **#1124, #1129, #1130, #1171** — vierfach |
| `uv.lock` | **#1172, #1174** |
| `docker-compose.cloud.yml` _(Wurzel)_ | **#1132, #1173** |
| `.github/PROJECT.md` | **#1105, #1167** |

Alleinige Traeger, die Pakete sperren: `.claude/context/STATE.md` → **#1167**
(DoD **jedes** Pakets) · `.github/workflows/ci.yml` → **#1163** (sperrt #633) ·
`locales/{de,en}.json` → **#1158** (sperrt #632) · `osv-scanner.toml` →
**#1124** · `.github/dependabot.yml` → **#1168** · `CLAUDE.md` +
`ARCHITECTURE.md` → **#1152**.

**Die Flaechen der vier Pakete sind FREI** — gegen alle 24 PRs am vollen Pfad
gerechnet: #1001 (drei Hebel), #632 (`features/settings/**`,
`orphan-baseline.json`), #633 (`e2e/**`, `LoginPage.tsx`, `SessionProvider.tsx`),
#540 (`Caddyfile`, `RUNBOOK.md`, `fail2ban/**`, `.env.example`).
**#989 ist nicht frei** — seine Flaeche ist das vierfach gehaltene Lockfile-Paar.

### Norm-Pruefung „Agent-ready Arbeitspaket"

Norm `.github/PROJECT.md:150-152`: **Outcome · pruefbare Akzeptanzkriterien ·
Out-of-Scope · exakte Verifikations-Kommandos**. `:153`: ein `size/M`-Issue
wird **nie** durch Nachtragen von Feldern startbar.

**Messhinweis beachtet:** der Outcome-Pflichtabschnitt heisst in diesem Repo
**„Fertig heisst"**, der Out-of-Scope-Abschnitt heisst **„Scope"** mit einem
**`Out:`**-Block. Wer auf die Woerter „Outcome" und „Out of Scope" prueft,
zaehlt sechs Bodies falsch ab. Zitierte Historie (`> `) ausgenommen.
Kaestchen als **erledigt/gesamt**.

| Issue | formal | AK-Kaestchen | Codepunkte | fehlt |
|---|---|---|---|---|
| **#1001** | **4/4** | — | 31.380 | — |
| **#632** | **4/4** | 0/5 | 44.362 | — |
| **#633** | **4/4** | 0/6 | 46.885 | — |
| **#989** | **4/4** | — | 35.100 | — |
| **#1150** | **4/4** | — | 24.547 | — |
| **#540** | **4/4** | 0/7 | 20.499 | — |
| **#454** | **4/4** | 0/24 | 10.315 | — |
| **#435** | 3/4 | 2/10 | 43.590 | Outcome |
| **#542** | 3/4 | 0/5 | 8.131 | Outcome |
| **#428** | 2/4 | 8/12 | 21.055 | Outcome, Verifikation |
| **#535** | 2/4 | 6/9 | 13.133 | Outcome, Verifikation |
| **#442** | 2/4 | — | 31.404 | Outcome, AK _(Liste, kein Paket)_ |
| **#338** | **0/4** | 3/5 | 4.251 | alle vier — **keine** Ueberschrift im Body |

**Summe: 334.652 Codepunkte ueber 13 offene Bodies; ohne #442: 303.248.**
Der zweite Wert ist **zeichengleich** zu Lauf 101 — die Differenz von 47 zur
dort genannten Gesamtsumme liegt **vollstaendig in #442 selbst**: Lauf 101 hat
seinen eigenen Body **vor** dem Schreiben gezaehlt. → Weiche 79

**Alle vier Warteschlangen-Pakete sind formal 4/4.** Die 3/4- und 2/4-Bodies
sind Epics (`size/M` → Zuschnitt statt Refinement, `:153`) oder `human-only`.
**Kein Refinement noetig, keine Luecke zu schliessen.**

## Befunde dieses Laufs

1. **„24 aus dem CI-Lauf" ist am Suite-Satz 14.** → Korrektur im Body, Weiche 81.
2. **Fuenf statt drei PRs mit `7 skipped`.** → Korrektur im Body.
3. **Welle M6 war nicht disjunkt.** #1129 und #1130 halten **beide**
   `apps/web/package.json` + `package-lock.json` — sie koennen nicht gemeinsam
   starten, und sie liegen in derselben seriellen Kette wie #1124 und #1171.
   Eine Welle ist, was **gemeinsam** startbar ist. → M6 wird geteilt.
4. **`.github/PROJECT.md:90-93` ist in drei Tatsachen veraltet** und die Datei
   ist **doppelt gehalten** (#1105, #1167), also hier nicht reparierbar:
   | Aussage im Body | am Baum gemessen |
   |---|---|
   | `supabase/gotrue:v2.196.0` | **v2.197.0** (alle drei Pins) |
   | `deploy/hetzner/supabase/docker-compose.yml:63` | **:92** |
   | `deploy/dokploy/docker-compose.yml:81` | **:115** |
   **Die Norm-Quelle selbst driftet, und kein Lauf kann sie anfassen.**
   → neue **Weiche 83**
5. **#435 nennt `deploy/dokploy/docker-compose.yml:82`** — gemessen **:115**.
   Ohne Belang fuer die Startbarkeit (`size/M`), nicht angefasst (Weiche 79).
6. **ADR-0061 ist auf `main` und „Accepted"** (`docs/adr/0061-rechnungsstellung-mollie-invoicing.md`,
   „Status: **Accepted** (Owner, 2026-10-20)"). Die A/B/C-Frage im Body von
   **#542** kann ihre eigene Antwort nicht mehr enthalten (Pflege-Regel 82) —
   das steht bisher nur in #442, nicht in #542. → Kommentar an #542.
7. **#632/#633 Abhaengigkeit weiter im Code belegt:**
   `grep -rniE 'webauthn|passkey' apps/web/src` → **0**,
   dasselbe ueber `apps/web/e2e` → **0** (auch `e2e/helpers/auth.ts`).

## Reihenfolge — unveraendert

**#1001 → #632 → #633 → #989** — **fuenfzehnter** Lauf ohne
Positionsaenderung. Kriterien in dieser Folge angewandt:

1. **Harte Abhaengigkeit** — #633 nach #632, im Code belegt (grep → 0).
   #989 nach #1124 (Lockfile).
2. **Owner-Vorgabe** — keine; **vierunddreissigster** Lauf ohne Antwort.
3. **Fundament vor Flaeche** — #632 oeffnet #633. #1001 steht allein und ist
   das einzige Paket **ohne eigene inhaltliche Owner-Weiche**.
4. **Inventar vor Zuschnitt** — kein Zuschnitt offen.
5. **Bei Gleichstand das kleinere** — alle vier `size/S`, entscheidet nichts.

## Wellen — selbst auf Disjunktheit geprueft

| Welle | Inhalt | Bedingung |
|---|---|---|
| **M0** _(Owner, ueberfaellig)_ | **#1124** | Vorbedingung **aller** Wellen und des Gruens von `main`. `clean`, 4 Dateien, entfernt beide OSV-Ausnahmen. **Ein Klick** |
| **A** | **#1001 — allein** | Python/pytest; alle drei Hebel frei |
| **A2** | **#632** | nach **Weiche 59**, nach **#1158** (`locales`) |
| **B** | **#633** | nach **#632**, nach **#1163** (`ci.yml`); E2E-Nachweis nur ueber CI |
| **C** | **#989** | nach **Weiche 48**, nach **M0**, dann die Lockfile-Kette |
| **M1** | **#1169** | legt ADR-0064 auf `main`. `clean` |
| **M2** | **#1167** | raeumt die `STATE.md`-Sperre. **Seriell gegen #1105** (`PROJECT.md`) |
| **R** | **#1158, #1157 — gemeinsam** | Schnitt **leer** (selbst gerechnet), beide gruen und `clean`. **#1158 vor A2/B** |
| **M8** | **#1168** | `clean`, alleiniger `dependabot.yml`-Traeger. **Ein Klick** |
| **W78** | **#1174** | **nach Owner-Antwort auf Weiche 78.** Haelt `uv.lock` **und** alle fuenf `pyproject.toml`; loest #1150 |
| **M4** | **#1172** | gegen #1174 auf `uv.lock` seriell → **nach W78** |
| **M5** | **#1133, #1135, #1136 — gemeinsam** | **paarweise disjunkt** und disjunkt von #1173 (alle zehn Schnitte gerechnet). **Nach M0** |
| **M5b** | **#1173**, dann **#1132** | einzige echte Compose-Kollision: `docker-compose.cloud.yml`. **Nach M0** |
| **M9** | **#1163** | rot **erst seit der Frist** → wird nach M0 von allein gruen. Sperrt #633 |
| **M6a** | **#1122, #1152 — gemeinsam** | Schnitt **leer**, disjunkt von allem anderen. Geerbt rot → **nach M0** |
| **M6b** | **#1129**, dann **#1130** | **KORREKTUR:** beide halten das Lockfile-Paar — **nicht** gemeinsam startbar |
| **N** | #1175, #1170, #1166, #1161, #1152, #1105 | sechs Protokoll-PRs → Weiche 71 |

**Die serielle Lockfile-Kette ist vier PRs lang plus ein Paket:**
**M0 (#1124) → #1171 → #1129 → #1130 → #989** (Reihenfolge innerhalb der Mitte
frei, aber **strikt einzeln**). Weitere serielle Ketten: `uv.lock`
(#1174 → #1172), `docker-compose.cloud.yml` (#1173 → #1132),
`.github/PROJECT.md` (#1167 → #1105).

**Keine Welle:** alles gegen **M0** · A2/B gegen #1158 · B vor A2 ·
M4 gegen W78 · M5b untereinander · M6b untereinander · M2 gegen #1105 ·
#540 gegen alles.

**Das echte Parallel-Paar unter den Paketen ist A gegen R** — Python/pytest
(`apps/mcp` + `docs/`) gegen Web/Vitest (`locales` + `api/`), datei-disjunkt
und in getrennten Verifikations-Baeumen.

**Lueckenpruefung ueber die Mengendifferenz** (nicht die Summe der Laengen):

```
vereinigte Wellen (verschieden): 24
offene PRs                     : 24
ohne Welle                     : keine
in Welle, aber nicht offen     : keine
doppelt gefuehrt               : #1152 (M6a und N — gewollt)
Summe der Wellenlaengen        : 25   <- NICHT die Abdeckung
```

**Empfohlene Klick-Reihenfolge, wenn nur Zeit fuer wenige ist:**
**#1124** _(ueberfaellig, Vorbedingung — und das einzige, was `main` wieder
messbar gruen macht)_ → **#1169** → **#1167** → **#1168** → **#1158** →
**#1157**. Die ersten sechs sind gruen, `clean`, konfliktfrei und in dieser
Reihenfolge disjunkt. Danach **18** offene PRs; mit N **13**.

## Werkzeug-Lage

**Der Who2Be-MCP war erneut nicht erreichbar — vierunddreissigster Lauf in
Folge.** Der Verbindungsversuch mit bestehender Anmeldung wurde **abgelehnt**;
es braucht eine neue Anmeldung in den claude.ai-Connector-Einstellungen. Damit
fehlten `get_persona`, `list_triggers`, `fetch_playbook`, `fetch_resource`
(darunter die Norm „Agent-ready Arbeitspaket", `73a86231`), `record_usage`,
`search_memory` und `save_memory`. Geprueft wurde gegen
`.github/PROJECT.md:150-153`.
