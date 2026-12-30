# Backlog-Aufbereitungslauf 125 — 2026-12-30

**Messpunkt:** `main` @ `8c044ec1`, Fenster seit Lauf 124 **0 Commits** (28. Lauf
bitgleich, `main` steht seit 2026-11-24 still — **36 Tage**). **PR-Stapel 37**
(Zugang 0, Abgang 0 gegenüber Lauf 124).

## Boot

Der Who2Be-MCP (`Who2Be---Coder`) ist erneut nicht erreichbar — der
Verbindungsversuch mit bestehender Anmeldung wurde abgelehnt. Damit fehlten
`get_persona`, `list_triggers`, `fetch_playbook`, `fetch_resource` (darunter die
Norm „Agent-ready Arbeitspaket") sowie `record_usage`/`search_memory`. Geprüft
wurde stattdessen gegen `.github/PROJECT.md:150-153` und
`docs/standards/engineering-method.md`. Kein passendes Playbook ladbar.

## Norm-Prüfung — eigener Detektor, Selbsttest 15/15

Neun Positiv-, sechs Negativ-Kontrollen. Ergebnis über alle 13 offenen Issues:

| Issue | Score | Bemerkung |
|---|---|---|
| #1001, #632, #633, #989 | **4/4** | Warteschlange — vollständig |
| #1150, #540, #454 | **4/4** | außerhalb der Warteschlange |
| #435 | 3/4 | Tracking, `size/M` |
| #542 | 3/4 | `human-only` |
| #428, #535 | 2/4 | Tracking, `size/M` |
| #338, #442 | 0/4 | Checkliste bzw. Queue-Issue, kein Arbeitspaket |

**Methodischer Fund (Pflege-Regel 125):** zwei frühere Detektor-Fassungen haben
#632 und #633 fälschlich als **3/4** gezählt, weil beide ihr Out-of-Scope als
`**Out:**` innerhalb von `### Scope` führen — nicht als eigene Überschrift und
nicht als `**Out of Scope:**`. Ein Detektor, der nur Überschriften prüft, meldet
hier eine Lücke, die nicht existiert. **Die Norm verlangt den Inhalt, nicht die
Überschriftenform** — wer sie maschinell prüft, muss alle drei Schreibweisen
fangen, sonst erzeugt das Werkzeug den Fund selbst.

**Die Norm-Prüfung bleibt als Arbeitsgegenstand erschöpft** — kein offenes Issue
braucht Refinement. Der Engpass ist der Merge-Stapel (Weiche 95).

## Sachfund des Laufs — zwei vermessene Wege zu einem grünen `audit`

`pip-audit` auf `main` heute mit dem CI-Befehl (`ci.yml:973`/`:975`) gefahren:
**Exit 1**, 400 Zeilen Export, genau ein Fund — `pypdf 6.21.4`,
CVE-2026-150312, Fix 7.2.0. Der Job endet **vor** dem OSV-Schritt.

### Pfad A — ein Klick: #1124

`mergeable: true` / **`clean`**, 6 Dateien, +447/−264, Head `e68a860c`,
**18/18 Check-Runs `success`** (`audit` 2026-12-28T07:53:46Z). Trägt **beide**
Hälften selbst: `uv.lock` hebt `pypdf` 6.21.4 → **7.4.2**, dazu die npm-Hälfte.

🔴 **Die OSV-Null ist gefiltert:** `apps/web/osv-scanner.toml` unterdrückt **19**
`tar@7.5.21`-Advisories bis **2027-01-31**. Begründung im Kopf der Datei: ein
Override auf tar 8 sei „NOT viable", weil `tar.c(...).on(...)` in pacotes
DirFetcher bricht.

### Pfad B — zwei Klicks und ein Zeichen: #1190 → #1180 (`tar: ^8.1.5`)

🔴 **Die Begründung von Pfad A hält für das Gate nicht, das tatsächlich läuft.**
Heute gemessen: `#1180` test-gemergt (tar **8.1.4** installiert), dann
`npm run license:check` — **Exit 0**, 1091 Zeilen, kein `TypeError`.
`license-checker-rseidelsohn --production` liest Lizenzen von der Platte und
erreicht pacotes Pack-Pfad nie. **Der einzige Konsument in `ci.yml:1029` läuft
mit tar 8.**

🔴 **Aber #1180 ist in seinem heutigen Stand nicht grün** — sein CI-Grün ist vom
2026-12-07 und **23 Tage alt**. `npm audit` auf dem test-gemergten Baum heute:
**6 Funde** (1 critical / 3 high / 2 moderate), darunter **`tar` selbst**:
GHSA-qxp6-2fh7-hvwj, Range `>=8.0.0 <=8.1.4`, **Fix 8.1.5**.

🟢 **Ein Zeichen schließt es.** `tar: "^8.1.4"` → `"^8.1.5"` in
`apps/web/package.json`, dann `npm update --package-lock-only`:

| Messung | Befehl | Ergebnis |
|---|---|---|
| Advisories | `npm audit` | 🟢 **0 vulnerabilities**, **ungefiltert** (keine `IgnoredVulns`) |
| Install | `npm ci` | 🟢 Exit 0, `tar` **8.2.3** |
| Typen | `npx tsc -b` | 🟢 Exit 0 |
| Lint | `npm run lint` | 🟢 Exit 0 — 94 Warnungen, **0 errors** |
| Tests | `npm run test:coverage` | 🟢 Exit 0 — **282 Dateien / 2849 Tests**, 157,63 s |
| Lizenzen | `npm run license:check` | 🟢 Exit 0 **mit tar 8.2.3** |

Aufgelöst: `tar` 8.2.3 · `vite` 8.4.6 · `parse5` 8.1.1 ·
`http-cache-semantics` **4.3.0** · `postcss-selector-parser` 7.2.1.

🟢 **Nebenwirkung, die drei PRs erübrigt:** derselbe Baum trägt vite, parse5,
`http-cache-semantics` und `postcss-selector-parser` bereits auf den gefixten
Ständen — **#1186, #1187 und #1188 werden dafür nicht gebraucht**, und
**AK1 von #989 ist damit erfüllt** (`http-cache-semantics` 4.3.0).

### Die beiden Pfade schließen einander aus

#1124 und #1180 überschneiden sich in **4** Dateien. Test-Merge in beiden
Richtungen gefahren (Pflege-Regel 32): wer zuerst landet, macht den anderen
schmutzig — Konflikt in `osv-scanner.toml`, `package-lock.json`,
`package.json`. **Es ist eine Entweder-oder-Entscheidung, kein Nacheinander.**

→ **Weiche 98 neu gefasst** (Optionssatz A/B/C mit Empfehlung im
Protokoll-Kommentar an #442).

## Reihenfolge und Wellen

**Unverändert: #1001 → #632 → #633 → #989** — 38. Lauf ohne Positionsänderung.
Kriterien nachgerechnet: harte Abhängigkeit nur #633 nach #632 · keine neue
Owner-Vorgabe · Fundament vor Fläche: #632 öffnet #633 · Inventar vor Zuschnitt
greift nicht · Gleichstand: alle vier `size/S`.

**Wellen:** `.claude/context/STATE.md` steht in Scope/DoD **aller vier** Pakete
(9/7/7/8 Treffer) — Pflicht aus `docs/standards/engineering-method.md:69,73`,
nicht aus #1167. Streng datei-disjunkt ist damit **kein** Paar, die Warteschlange
liefe seriell. Ob eine Anhänge-Datei als Wellen-Sperre zählt, ist
**Weiche 99** (Lauf 124, offen).

## Geschrieben

Diese Plandatei, der Body von #442, das Protokoll als Kommentar an #442, ein
Tatsachen-Kommentar an #989. **Kein Label vergeben oder entzogen, kein Kästchen
angehakt, kein PR angelegt, gemergt oder geschlossen, keine Repo-Metadaten
geändert.** Bei 37 offenen PRs — davon 10 eigene Protokoll-Drafts — wäre ein
achtunddreißigster der falsche Beitrag zu genau dem Problem, das dieser Lauf
berichtet (ADR-0064, noch im offenen #1169).
