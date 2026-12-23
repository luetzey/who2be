# Backlog-Aufbereitungslauf 118 — 2026-12-23

Gemessen gegen `main` @ **`8c044ec1`** (unverändert seit 2026-11-24, 29 Tage).
Der Who2Be-MCP war zum 48. Lauf in Folge abgelehnt; die Norm-Resource
`73a86231` ist nicht ladbar. Geprüft wurde gegen `.github/PROJECT.md:150-153`.

## Auftrag

1. Jedes offene Issue gegen die Norm „Agent-ready Arbeitspaket" prüfen.
2. Warteschlange (`backlog-queue`) neu ordnen; zusätzlich in Wellen gruppieren.
3. Bericht in drei Blöcken.

## Schritte

- [x] 1. Norm-Prüfung über alle 13 offenen Issues, case-insensitiv, deutsche
      UND englische Überschriften (Pflege-Regel 10/111/113).
- [x] 2. PR-Bestand neu erhoben: 30 → **33**, Zugang 4, Abgang 1.
- [x] 3. **#1183 ist geschlossen** (2026-12-22T23:34:38Z, `merged=false`) —
      die stehende Empfehlung zeigte an ~20 Stellen auf einen toten PR.
      Ersatz **#1186** (`vite` 8.4.5) selbst nachgemessen.
- [x] 4. Advisory-Lage am bitgleichen Baum neu gemessen: `main` **27 → 30**.
      Kombinierter Baum **#1180+#1186+#1187+#1188** test-gemergt, alle vier
      konfliktfrei, `npm audit --package-lock-only` je neben `package.json`
      und der `.npmrc` des Repos (Pflege-Regel 108).
- [x] 5. **`http-cache-semantics <4.3.0` trägt seit heute ein `high`**
      (GHSA-f27v-pv5m-c5g6) — ein anderes Advisory als das zurückgezogene
      GHSA-ch52-4w7c-c8xp. Das widerlegt #989s eigene Überschrift
      „Sicherheitswert dieses Pakets ist 0". Körperkorrektur an #989.
- [x] 6. **#1187 liefert #989s AK1 vollständig** (+3/−3, nur
      `package-lock.json`). Weiche als Kommentar mit drei Optionen.
- [x] 7. `uv`-Updater: von „stumm" zurück auf „rot" — zwei Läufe am
      2026-12-22 (21:26Z, 23:33Z), **beide `failure`**, aber #1185 ist
      daraus entstanden. Lauf 117s Befund ist überholt.
- [x] 8. Body von #442 gepflegt, Protokoll als Kommentar angehängt.

## Messungen (alle heute selbst gefahren)

| Baum | gesamt | critical | high | moderate |
|---|---|---|---|---|
| `main` @ `8c044ec1` | 30 | 2 (`cross-spawn`, `vite`) | 8 | 20 |
| #1180 + #1186 | 4 | 0 | 2 (`http-cache-semantics`, `parse5`) | 2 |
| **#1180 + #1186 + #1187 + #1188** | **2** | **0** | **1** (`parse5`) | 1 (`semver`) |
| `main`, `--omit=dev` | **0** | 0 | 0 | 0 |

Aufgelöste Versionen am kombinierten Lock gelesen: `vite` **8.4.5**,
`cross-spawn` **7.1.2**, `tar` **8.1.4**, `http-cache-semantics` **4.3.0**.
`parse5` und `http-cache-semantics` sind beide `dev: true` — das ausgelieferte
Bundle ist auf `main` schon heute **0/0/0**.

## Norm-Prüfung — Ergebnis

Vier Warteschlangen-Pakete erneut **4/4** (#1001 31.381 · #632 44.673 ·
#633 46.886 · #989 35.101 Codepunkte), Summe über alle 13 Bodies
**404.113**. Unter der Norm bleiben nur **#542** (3/4) und **#338** (2/4) —
beide `human-only`, sie brauchen kein `agent-ready` und werden von keinem
Agenten gestartet. **Kein Label vergeben oder entzogen.**

## Reihenfolge

**#1001 → #632 → #633 → #989** — 31. Lauf ohne Positionsänderung.
Kriterien in dieser Folge: harte Abhängigkeit (genau eine: #633 nach #632) ·
Owner-Vorgabe (keine neue) · Fundament vor Fläche · Inventar vor Zuschnitt
(greift nicht) · bei Gleichstand das kleinere (alle vier `size/S`).
Die vier neuen PRs drehen sie nicht — ein PR tritt nicht in die
Warteschlange ein.
