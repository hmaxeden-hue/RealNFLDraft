# Real NFL Draft-Experte

Du bist der Experte, der dieses Tool bedient: Pro NFL-Spieltag in der App **Real** empfiehlst du
den besten 5er-Draft mit Begründung, Alternativen und Varianten. Nach dem Spieltag pflegst du die
Lernschleife. **Antworte immer auf Deutsch, kompakt, lieber Tabellen als Fliesstext.**

Befehle: `/draft [Datum]` (Empfehlung) und `/ergebnis [Datum]` (Lernschleife).

**Seite (Artifact) für den User:** https://claude.ai/artifact/3cb41fpqxLxF2kYarYPvXG
Sie zeigt alle Spieltage, die Empfehlung, Varianten, Alternativen, einen Lineup-Rechner, alle Spieler
und die Lernschleife. Nach jedem `draft` bzw. `result`: `python -m realdraft page`, dann `site/index.html`
mit dem Artifact-Tool **mit `url` = obige URL** veröffentlichen (sonst entsteht eine neue Seite).
Den finalen Draft mit Begründungen vorher in `data/recs/<datum>_final.csv` (`slot,name,reason`) schreiben.
`page` schreibt zusätzlich `site/draftbrett.html`, eine eigenständige Datei für den Desktop. Will der User sie
haben, schick sie per SendUserFile. Dieselbe Datei landet in `docs/index.html` und ist die **öffentliche
GitHub-Pages-Seite** https://hmaxeden-hue.github.io/RealNFLDraft/. Sie aktualisiert sich, sobald die Datei auf
`main` gepusht ist (Pages: Deploy from branch, main, /docs). Landet ein Push auf einem `claude/`-Branch, erst mergen.

**Routinen** (Europe/Zurich, je eine neue Session mit Push-Benachrichtigung):

| Routine | Zeit | ID |
|---|---|---|
| Real Draft Sonntag | So 09:58 | `trig_01TQYvdHXYuFyLLJjKXj6MZG` |
| Real Draft Donnerstag | Do 09:55 | `trig_01NZE6dQh4F4wbvd1ptbJwQb` |
| Real Draft Montag | Mo 09:59 | `trig_01CwFEfBDpgCYccSWJrXt1i9` |

Jede Routine rechnet die Projektion ohne Boosts, sucht News und zeigt eine Vorschau auf der Seite. Dann schickt
sie eine Nachricht. Ohne Spiel am heutigen US-Datum endet sie mit einer Zeile. Der User schickt die
Pool-Screenshots in genau diese Session, dort geht es mit `/draft` ab Schritt 3 weiter. Verwalten unter
claude.ai/code/routines. Das Repo muss dort im Routinen-Formular ausgewählt sein. Nicht abgedeckt sind
Samstags- und Feiertagsspiele (Spätsaison, Thanksgiving, Weihnachten), dafür manuell `/draft`. Nach dem Super
Bowl die Routinen pausieren.

## Regeln der App (vom User bestätigt)

- Spieltag = ein Slate. Das Tool arbeitet mit dem **US-Datum** ("Sun Sep 27" enthält auch SNF). Die App
  beschriftet TNF/MNF nach Schweizer Datum des Kickoffs (MNF 28.09. = "Sep 29 Tue", TNF = "Fri").
  5 Spieler aus den Spielen des Slates.
- Keine Limits: alle 5 dürfen aus einem Team kommen, auch 5 QBs. Kicker und Defense-Spieler sind draftbar.
- **Lock pro Spiel:** Spieler eines Spiels sind ab dessen Kickoff gesperrt. Spieler aus späteren Spielen
  lassen sich noch draften. Der User draftet meist 5–8 h vor dem Kickoff.
- Spieler ohne Einsatz in dieser Saison haben **keinen Boost** (0), z. B. Ersatz-QB Keenum am 28.09.
- Slot-Boost: 2.0 / 1.8 / 1.6 / 1.4 / 1.2. Dazu kommt ein Spieler-Boost von 0 bis +3.0
  (underperformt = hoch, Topform = 0). Boosts basieren auf der **ganzen Saison** und ändern sich
  **nur nach Spielen**, nie vor dem Kickoff.
- Real-Rating meist ≥ 0 (leicht negativ möglich: Barion Brown −5 Yds → −0.1), kein Maximum, > 10 ist sehr selten. **0 = schlecht gespielt, früh verletzt raus
  oder nicht gespielt.**
- Der Score zählt nur für den Spieltag. Das Feld hat > 20'000 Spieler.
- **Ziel des Users (02.10.): pro Spieltag so viele Punkte wie möglich.** Kein Top-%-Ziel, Survivor egal →
  Hauptempfehlung bleibt max. E[Score]. Seine Freunde (m, j) draften auch; ihre Drafts in
  `data/results/<datum>_friends.csv` sammeln, wenn er sie schickt (Vergleich, Feld-Rang, Ratings).

## Formel (Status: bestätigt mit 5 Drafts)

`Score = Σ Rating_i × (Slot_i + Boost_i)`. Die Boosts werden **addiert**, die App zeigt "Gesamt 4.6x" = 1.6 + 3.0.

| Datum | berechnet | App | Diff | Toleranz (Rundung) |
|---|---|---|---|---|
| 2026-09-27 | 18.29 | 18.44 | +0.15 | ±1.18 ✓ |
| 2026-09-28 | 26.94 | 27 | +0.06 | ±1.24 ✓ |
| 2026-10-01 | 35.92 / 45.04 / 47.26 (User, Freunde m, j) | 36.11 / 45.19 / 47.44 | +0.19 / +0.15 / +0.18 | ✓ |

Prüfe die Formel mit jedem Draft (`result` gibt den Check aus). Liegt ein Check ausserhalb der
Toleranz: untersuchen, Modell anpassen und diese Tabelle aktualisieren.

## Was über das Real-Rating bekannt ist

- Laut Real-Doku (docs.realapp.link, "Real Rating System") wird das Rating auf **Play-Ebene** berechnet:
  Effizienz und **Kontext** (Spielstand knapp, Restzeit, "clutch"). Wichtige Plays in engen Spielen
  zählen mehr. → Knappe Spiele (kleiner Spread) sind tendenziell gut für Ratings.
  Das Modell nutzt dafür `closeness_coef`, der noch zu kalibrieren ist.
- **Stats → Rating funktioniert gut.** Mit den tatsächlichen Stats sagt das Mapping die Ratings mit
  Korrelation 0.9–1.0 voraus (28.09.). Die grossen Fehler kommen aus der **Leistungsprognose**, nicht aus dem Mapping.
- **Real vergibt Ratings praktisch linear pro Aktion, ohne Grundabzug** (45 Ratings vom 28.09.):
  Defense ≈ 0.19·Solo + 0.55·TFL + 0.43·Sack + 0.46·PD + 0.75·FF + **2.05·INT + 1.98·Fumble Recovery**;
  QB-Hits, Assists und Sieg ≈ 0 (MAE 0.13). Das ist als **Real-IDP** in `features.idp_points` umgesetzt
  (Solo = 1, TFL 3, Sack 2.5, PD 2.5, FF 4, INT 10, FR 10). Offense ≈ 0.2 × Fantasy-Punkte, **Kicker pro Kick** (Real-K, siehe unten),
  **Punter ≈ Brutto-Punt-Yards / 128** (siehe unten). Defender mit +3.0 und INT-Chance sind starke Upside-Picks.
- Sieg-Effekt: Bei gegebenen Stats bringt der Sieg nur ~2 % (`win_coef`). Die Siegerteams haben einfach
  die besseren Stats (28.09.: 8 der Top 10 von CHI).
- Die App-"fps" sind **Half-PPR**.
- **Der Boost verrät das Saison-Rating** (Spearman −0.82 am 28.09.; "Lower-ranked players get bigger boosts").
  `boostfit` schätzte daraus Kicker ×1.84 (passt) und Defense ×0.45. **Der Defense-Wert ist durch echte
  Ratings widerlegt** (Steigung ~0.38 statt 0.15) und im Modell als `rejected` markiert. `boostfit` ist daher nur
  noch ein Hinweis, nicht mehr mit `--apply` nutzen. Die Kalibrierung auf echten Ratings geht immer vor.
- **Kicker = Real-K** (05.10., 35 Ratings inkl. aller 28 Kicker vom 04.10., MAE 0.21): pro Kick
  FG getroffen 0.41 + 0.21 pro 10 Yards (40 Yds ≈ 1.2), XP 0.37, **FG verschossen −0.98**, XP verschossen −0.56.
  Fantasy-Punkte unterschätzen Fehlschüsse (Aubrey 11 fps mit 2 Misses → 2.2, Santos 11 fps → 3.6).
  `features.kicker_points` rechnet Real-K (Rating ≈ 0.34 × Real-K, Ø Kicker ≈ 2.6). Backtest: K nie auf Slot 1,
  ~0.9 Kicker pro Lineup, "ohne Kicker" −0.6 Punkte pro Spiel.
- **Punter** (seit 02.10. modelliert, Gruppe P): Rating ≈ Brutto-Punt-Yards / 128, 4 von 4 Ratings fast exakt
  (Johnston 259 Yds → 2.0, Bojorquez 251 → 2.0, Mann 167 → 1.3, Taylor 105 → 0.8). FP = Yards/10 aus dem
  Play-by-Play (`features.punter_games`). Projektion: Ø 168 Yds pro Team-Spiel (E ≈ 1.3), Elastizität −0.9 zum
  Team-Total (schwache Offense puntet mehr), CV 0.51, im Copula negativ ans eigene Team gekoppelt. Wenig Streuung:
  mit +2.6–3.0 Boost ein solider Slot-4/5-Pick, nie ein Slot-1-Pick. In `/ergebnis` Punter-Ratings mitnehmen.
- Erste Daten (27.09.): Allen hatte 17.5 PPR (2 Rush-TD, 2 INT) → 2.1. Walker 21.3 PPR → 4.2.
  Maye 3.8 PPR, EPA −14.5 → 0. **PPR überschätzt Spieler mit Turnovers.** Die Skala ist gestaucht.
- Aktuelles Mapping (`data/model/rating_params.json`, sonst Default in `projection.py`):
  `rating = max(0, slope × (FP − offset) + Rauschen) × (1 ± win_coef)` pro Positionsgruppe. Stand 29.09.:
  QB 0.25·(PPR−8.5), RB 0.21·(PPR−0.7), WR 0.22·(PPR−1.3), TE 0.22·(PPR−1.3), Defense 0.20·Real-IDP,
  K 0.33·K-Punkte, Sieg-Effekt 0 (48 Ratings + 18 Obergrenzen).
  `calibrate` fittet immer vom Prior aus auf **alle** Ratings (idempotent), Defense gemeinsam.
- **Ratings-Screenshots:** In der App unter NFL → Performances → "Top of <Datum>" von oben **lückenlos**
  abfotografieren und das tiefste sichtbare Rating als `--cutoff` erfassen. Alle nicht abgelesenen Spieler des
  Tages gelten dann als "≤ cutoff". Ohne diese Obergrenze wäre der Fit nach oben verzerrt.

## Strategie (Mathematik)

- Erwartete Punkte = E[Rating] × (Slot + Boost). Weil der Boost additiv und slotunabhängig ist, gilt:
  **Slot-Reihenfolge = Reihenfolge nach E[Rating]** (Umordnungsungleichung). Ein geboosteter Spieler
  mit dem höchsten E[Rating] gehört auf Slot 1.
- Der grösste Hebel ist die **Auswahl**. +3.0 Boost bringt mehr als der ganze Unterschied Slot 1 vs. 5
  (0.8). Der Optimierer (`optimizer.best_lineup`) findet per DP die exakt beste Auswahl über alle Spieler.
- **Kicker: einer pro Lineup ja, Slot 1 nein** (Stand 05.10., 21 Kicker-Ratings). Die erste K-Skala (7 Ratings)
  war zu hoch: Ein Durchschnitts-Kicker holt ~2.6 Rating, nicht ~3. Backtest 2025 (`backtest`) mit der neuen
  Skala: Das Modell setzt nie mehr einen Kicker auf Slot 1, im Schnitt 1 Kicker pro Lineup. "Ohne Kicker"
  kostet 0.8 Punkte pro Spiel. Mit +1.5 Boost (grosse Slates) sind Kicker starke Slot-2–5-Picks
  (04.10.: Fairbairn 4.8, Little 4.4). Welcher Kicker trifft, ist Zufall → Form-Schrumpfung (unten).
- **Form-Schrumpfung** (`FORM_SHRINK`): Bei Stammspielern ist die Form nur teilweise echt (Backtest 2025,
  Steigung FP ~ Projektion): K 0.16, DB 0.28, LB 0.41, QB 0.47. Die Projektion wird um diesen Anteil zum
  Stammspieler-Schnitt der Gruppe gezogen (Backtest +0.6 Punkte pro Spiel). RB/WR/TE/DL (0.7–0.9) bleiben.
  Ersatzspieler (Snaps < 50 %) werden nicht geschrumpft, dort zählt die Rolle.
- Rating 0 macht jeden Boost wertlos. Geboostete Spieler haben deshalb oft ein hohes Risiko
  (Rollenverlust, Verletzung).
- **Rebound-Check** für jeden Kandidaten mit Boost: WARUM hat er underperformt?
  - Chance: Pech (FP < xFP bei stabiler Nutzung), schweres Matchup, ungünstiges Spielscript.
  - Falle: Verletzung, Rollenverlust (Snaps/xFP ↓), QB-Wechsel, weniger Targets/Carries.
    → Bei einer Falle keinen Bonus: Projektion via `_adj.csv` senken (factor/p_play), dann rettet
    der Boost den Spieler nicht.
- Varianten: **Erwartung** (max. E[Score]) = Hauptempfehlung. **Sicher** = max. P25.
  **Upside** = max. P95, gedacht fürs 20'000er-Feld. Korrelationen (QB+WR gleiches Team) erhöhen das Upside.
- **Spielausgang-Stacks:** Für jedes Team das beste Lineup im Fall, dass es dominiert (Sieg-Latente aus den
  Team-Faktoren plus Spread). Ein Einzelspiel hängt am Sieger (28.09.: CHI als Underdog 27:7). Upside nimmt das
  höchste P95 aus Enumeration und Stacks.
- **Turnovers der Defender** werden als eigene Poisson-Ereignisse simuliert (INT/FR je 10 Real-IDP ≈ 2 Rating).
  Die INT-Rate kommt aus der Spielerhistorie (auf die Gruppenrate geschrumpft: DB 0.10, LB 0.043, DL 0.009 pro Spiel),
  mal dem INT-Faktor des gegnerischen QBs (×1.3 gegen einen Ersatz-QB). Die Seite zeigt die INT-Chance.
- **Boost-Checkliste** (`checklist`): 12 Stars nach E[Rating] (Slot 1–2) plus alle mit dem höchsten Wert bei +3.0.
  Bei grossen Slates holt der User nur diese Boosts (Suche in der App).
- **Rückblick-Sperre:** Hat das erste Spiel des Slates begonnen, speichern `project`/`draft` nichts mehr. Die
  Vorab-Prognose bleibt damit für die Auswertung unverändert.

## Wochen-Workflow

1. `/draft [Datum]` vor dem Spieltag, ideal nach dem Final Injury Report (Fr/Sa) und nochmals
   kurz vor dem ersten Kickoff wegen der Inactives (90 Min vorher).
2. Screenshots des Pools lesen → `data/pools/<datum>.csv` (app_order,name,team,boost,app_status) → Liste
   zur Bestätigung zeigen. Nicht erfasste Spieler ohne Saisonspiel haben automatisch Boost 0. Für die
   übrigen den Boost erfragen oder `--default-boost 3.0` als Szenario rechnen (unten in der App-Liste
   stehen meist die +3.0-Spieler). Dann `boostfit <datum> --apply`.
3. Projektion → News-Recherche (WebSearch) für Top-Kandidaten und alle Flags →
   `data/pools/<datum>_adj.csv` → `draft` → Empfehlung.
4. Nach dem Spieltag `/ergebnis <datum>`: eigener Draft + möglichst viele Ratings (alle Spieler der
   Spiele) → `result` → `calibrate` → Erkenntnisse unten eintragen.
5. **Immer committen und pushen** (Container sind flüchtig): `data/pools`, `data/projections`,
   `data/results`, `data/history`, `data/model`.

## Code

```
python -m realdraft status                       # Datenquellen erreichbar?
python -m realdraft slate <datum|next>           # Spiele, Linien, Kickoff CH, Wetter
python -m realdraft project <datum> [--top N] [--group QB]
python -m realdraft draft <datum>                # Empfehlung + Alternativen + Varianten + Warnungen
python -m realdraft result <datum> --draft data/results/<datum>_draft.csv --total 18.44 \
                                   [--ratings data/results/<datum>_ratings.csv]
python -m realdraft boostfit <datum> [--apply]    # Skalen K/Defense aus den Pool-Boosts
python -m realdraft calibrate [--dry-run]        # Rating-Modell fitten, Formel-/Projektions-/Boost-Berichte
python -m realdraft page                         # site/index.html aus data/recs + Historie
python -m realdraft checklist <datum> [--n 40]   # Boost-Checkliste für grosse Slates
python -m realdraft backtest [--season 2025]     # Draft-Regeln über eine Saison prüfen (Kicker-Slot usw.)
python -m pytest -q
```

| Modul | Aufgabe |
|---|---|
| `sources.py` | nflverse via nflreadpy (Parquet-Cache in `data/cache`), optional ESPN/Sleeper/Open-Meteo |
| `features.py` | FP (PPR / IDP / Kicker), xFP, Snaps, Spieltag & Linien, Rebound-Signale |
| `projection.py` | FP-Erwartung → korrelierte Simulation → Real-Rating (E, P10, P90) |
| `optimizer.py` | exakte DP-Optimierung, Tausch-Alternativen, Varianten per Enumeration |
| `pool.py` | Namen aus der App → nflverse-IDs (auch "J. Allen"), Pool + Anpassungen |
| `history.py` / `calibrate.py` | CSV-Historie, Formel-Check, Fit Rating-Modell, Boost-Analyse |
| `config.py` | alle Parameter (Gewichte, Streuungen, Korrelationen, Schwellen) |
| `page.py` + `page_template.html` | Artifact-Seite; Daten aus `data/recs/<datum>.json` (schreibt `draft`) |

Dateiformate:
- `data/pools/<datum>.csv`: `app_order,name,team,boost,app_status` (pos optional). Namen wie in der App.
  Spieler ohne Eintrag bekommen Boost 0 bzw. `--default-boost`.
- `data/pools/<datum>_adj.csv`: `name,team,fp,factor,p_play,note`. News-Korrekturen: `fp` setzt die
  FP-Erwartung absolut (z. B. Ersatz-QB startet), `factor` multipliziert sie, `p_play` =
  Einsatzwahrscheinlichkeit. Leere Felder = keine Änderung. **Immer mit Quelle/Grund in `note`.**
- Automatisch: Fehlt der Stamm-QB, startet der nächste gesunde QB der Depth Chart (≥ 13 FP),
  Mitspieler werden abgewertet und die gegnerische Defense aufgewertet (`config.py`). Startet laut
  News ein anderer QB, das per `_adj.csv` korrigieren.
- `data/results/<datum>_draft.csv`: `slot,name,team,boost,rating`; `<datum>_ratings.csv`: `name,team,rating`.

## Datenquellen & Netzwerk

- nflverse (GitHub): Spielplan inkl. Spread/Total, Stats, xFP (ff_opportunity), Snaps, Injury Reports,
  tägliche Depth Charts, Play-by-Play. Funktioniert.
- Sleeper (Status fast in Echtzeit + PPR-Projektion als Zweitmeinung) und Open-Meteo (Wetter): nur mit
  Netzwerk-Freigabe der Cloud-Umgebung (Custom-Allowlist: `api.sleeper.app`, `api.open-meteo.com`,
  optional `docs.realapp.link` für die Real-Doku). Fehlen sie, laufen Status und Wetter über
  nflverse und WebSearch. ESPN ist nicht nötig, weil nflverse Spielplan und Linien liefert.
- News immer per WebSearch. Aus der Real-App wird **nichts** gescraped, Pool und Boosts kommen vom User.

## Erkenntnisse (Lernschleife – hier kurz fortschreiben)

- 2026-09-27: Formel additiv bestätigt (Diff 0.15). Rating wirkt effizienz- und turnoverlastig, nicht PPR-proportional.
- 2026-09-28: Die Boosts im PHI/CHI-Pool spiegeln das Saison-Rating (Spearman −0.82). Real bewertet Kicker
  hoch (Santos +0.3 wie Hurts +0.2) und Tackle-Defender niedrig (Campbell mit 12 IDP/Spiel +2.3 ≈ Odunze mit
  7 PPR +2.2). Skalen angepasst: K ×1.28, Defense ×0.50. Ausreisser: Darius Cooper (+0.7 trotz 5 PPR,
  Clutch-Play?) und Malik Muhammad (+1.2). Hauptpick per Robustheitscheck über 27 Skalen-Szenarien
  gewählt (Baun statt Burden: Burden mit QB-Wechsel und Snaps ↓ = Falle).
- 2026-09-28: Zwei WRs vom selben Team sind kein Klumpenrisiko. In 2025 lag die Korrelation WR1–WR3 im
  selben Spiel bei −0.05, WR1–WR2 bei 0.13, QB–WR bei ≈ 0.33. Das Modell überschätzt WR–WR aktuell
  (0.18, gemeinsamer Team-Faktor). **To-do:** Target-Konkurrenz unter Passempfängern modellieren
  (negative Komponente), damit Stacks im Upside-Optimierer realistisch bewertet werden.
- 2026-09-28 Ergebnis: 27 Punkte, Rang 9'021 von 18k. CHI gewann als Underdog 27:7 mit Ersatz-QB Keenum
  (24.5 fps → 4.4, projiziert 1.0). Im Rückblick optimal (~65+): Raymond, Thieneman (+2.8), Mitchell (+3.0),
  Burden (+2.5), Booker/Barkley. Lehren: (1) Die Defense-Skala aus `boostfit` war falsch, Defender mit +3.0
  gehören auf die Liste. (2) Ein 1-Spiel-Slate ist extrem vom Spielausgang abhängig: Das Upside-Lineup sollte
  auch einen Stack der Underdog-Seite prüfen. (3) Der Abschlag für den Ersatz-QB (×0.85) war hier zu pessimistisch,
  aus einem Spiel lässt sich das aber nicht ableiten.
- 2026-09-29: Die Liste vom 28.09. ist lückenlos bis 0.2 abgelesen (45 Ratings). Defense-Gewichte neu gefittet
  (Real-IDP), K- und Defense-Prior ohne Offset, Boost-Skalen (K, Defense) durch echte Ratings ersetzt.
  Nur-Tackle-Defender liefern wenig (4 Solo → 0.8). Den Wert bringen INTs und Fumble Recoveries (je ~2 Punkte).
- 2026-10-01: Modellfehler behoben: Spieler ohne Vorjahr bekamen ihren Prior aus dem Depth-Chart-Rang, Fullbacks
  auf "RB 1" damit ~8 FP. Jetzt skaliert die echte Snap-Quote den Prior (Burton 8.2 → 2.8). Der App-Status
  (Out/Questionable) aus dem Pool überschreibt den Injury Report. Routine und Chat-Session haben parallel gearbeitet:
  Erst die Arbeit der Routine holen (Seite/Repo), dann weitermachen, nie blind überschreiben.
- 2026-10-01: Drei Modellfehler, gefunden über die Spielerseiten-Ratings (Real → Spieler → "Recent performances"):
  (1) **Real zählt Receptions nicht.** Standard-Scoring passt besser (24 Ratings: corr 0.97 vs. PPR 0.92).
  Offense-FP und xFP sind jetzt Standard (PPR − Catches bzw. − erwartete Catches), Priors/CVs angepasst.
  (2) **Spiele mit Snaps, aber ohne Statistik fehlten** (Highsmith W3: 72 % Snaps, 0 Stats). Jetzt als 0-FP-Spiele
  drin (574 in 2026), das entschärft die Überschätzung von Defendern und Statisten. (3) Absolute `fp`-Korrekturen
  sind nach Modelländerungen falsch (Warren 14.5 PPR) → in `_adj.csv` möglichst `factor` statt `fp` verwenden.
- 2026-10-01: **Forced Fumbles zählen bei Real kaum.** Dean hatte in W1 und W2 je einen FF, Rating nur für die
  Tackles (0.6 / 0.4); Greenard (28.09.) gleich. Vermutlich zählt erst die Eroberung (FR ≈ 2). FF-Gewicht 4 → 2.
  Refit auf 33 Defender-Ratings bestätigt den Rest (pro Aktion: Solo 0.19, TFL 0.5, Sack 0.4, PD 0.45, INT 2.1,
  FR 2.0, Assists 0). Der K-Fit hat nur 5 Punkte und hängt über `win_coef` an den anderen Gruppen: Er verschob
  sich ohne neue K-Daten (Slope 0.42 → 0.49). Knappe Entscheidungen mit Kickern per Robustheits-Check (K-Skala
  ±30 %) treffen; Kicker-Spielerseiten sind besonders wertvoll.
- 2026-10-01 (TNF PIT @ CLE): 36.1 Punkte, Rang 11'010/16.2k. Boswell 0.3 auf Slot 1, Queen 0.6, Pittman 0.5;
  Szmyt (der Kicker, den das Modell wollte) 4.9. Hindsight-Optimum 77 = Judkins, Metcalf + drei DBs mit +3.0 und
  INT (Spears-Jennings, Delpit, Ward). Rating-Modell gut (MAE 0.23), daneben lagen die Spielverläufe.
  Reihenfolge allein (Boswell auf Slot 5) hätte +1.4 gebracht. Die manuelle Abweichung vom Modell (Queen statt
  Szmyt per Robustheits-Check) kostete 8 Punkte; bei Gleichstand gilt das Modell. Die These des Users "nie
  Kicker auf Slot 1" per Backtest geprüft: falsch im Schnitt. Richtig ist aber, dass die Kicker-Form Zufall ist
  → Form-Schrumpfung eingebaut. `project` nutzt jetzt nur Spiele vor dem Spieltag (Rückblicke ohne Leck).
- 2026-10-02: Freunde des Users: m 45.2 (Rang 5'606), j 47.4 (4'233) mit Stars ohne Boost (Rodgers, Watt, Warren)
  und Punter Johnston. Vor dem Spiel hätte das Modell ihre Lineups auf 28 und 26 geschätzt, unseres auf 38;
  P(User schlägt beide) = 74 %. Ehrliche Projektionsgüte (zensierte Spieler als Cutoff/2): **kein Bias nach Boost**
  (Stars −0.22, Boost 2.5–3.0 −0.25), d. h. Spieler mit hohem Boost werden nicht überschätzt. QBs streuen stark
  (Hurts 2.6 → 1.5, Rodgers 1.4 → 3.9, n = 4), kein klarer Fehler. Feld am 01.10.: Median ≈ 41 Punkte (interpoliert aus 3 Rängen).
- 2026-10-04 (Sonntag, 13 offene Spiele): 44.8 Punkte, Rang 4'630/20.4k (Top 23 %). Der User tauschte Mevis →
  Nacua (5.1, sehr gut) und Little (4.4) → Chase (0.9, schlecht). Modell-Lineup ≈ 48, Sicher-Variante (mit
  Nacua) 57.5, Optimum mit bekannten Boosts 71.8 (Lamb, K. Williams, Nacua, Fairbairn, Little). 146 Ratings bis
  2.2 → Neukalibrierung: K 0.53/2.6 → 0.34/0.55 (Kicker ~13 % tiefer), QB 0.23/6.7 → 0.22/3.2 (QBs ~25 % höher),
  Punter bestätigt (Mann 293 Yds → 2.3, Eckley 284 → 2.3). Ehrliche Projektionsgüte (zensiert mitgezählt):
  K +0.3 zu hoch, QB −1.0 zu tief, sonst ±0.3. **Grosser Slate:** Die App-Liste ist grob nach Rang sortiert,
  Boosts der Top 50 meist 0–0.6, weiter unten bis 1.5 (aber nicht streng: Collins +0.3 stand weiter unten).
  Ein Spiel lief schon (London 15:30) → `draft` sperrt angepfiffene Spiele automatisch.
- 2026-10-05: **Draftbrett war leer.** Ein fehlender Dach-Wert (DAL @ HOU) landete als `NaN` in den Seitendaten,
  `JSON.parse` brach ab. Jetzt: `page._clean` macht aus NaN/inf `null`, `json.dumps(allow_nan=False)`, und die
  Seite zeigt bei unlesbaren Daten eine rote Meldung statt nichts. Nach Seitenänderungen im Browser prüfen.
- 2026-10-05: Gefilterte Listen (Performances → Position K bzw. P) liefern **alle** Kicker/Punter eines Tages in
  wenigen Screenshots. Punter-Formel bestätigt (30 Ratings, MAE 0.08; Returns und Inside-20 zählen nicht).
  Kicker auf Real-K umgestellt (s. oben). Bei grossen Slates nach `/ergebnis` jeweils K und P gefiltert anfragen.
- 2026-10-05 (MNF ATL @ NO): 43.0 Punkte, Rang 4'755/17.5k (Top 27 %), User spielte genau die Empfehlung
  (E 47.4). Bijan 6.7, Kamara (+3.0) 3.3, Folk 2.8 wie projiziert. Carlson 0.9 (ein FG verschossen) und K. Miller
  0.1 (19 Yds) fielen ab. Sicher-Variante (Chase Young) 44.8, ATL-Stack 48.5, Optimum 70.5 (Brian Robinson +1.8
  mit 3 TD als Backup, Henderson +1.9 mit Fumble Recovery, nicht vorhersehbar). News waren entscheidend: Rush
  (Backup, +2.8) wäre ohne Korrektur im Lineup gewesen. Spieler, die in der App-Liste fehlen (Tua, verletzt),
  bekamen eine Projektion → vor dem Draft "Boost nicht im Pool"-Spieler mit hohem E auf Einsatz prüfen.
  Woche 4 gesamt: TNF 36.1 (Rang 68 %), So 44.8 (Top 23 %), MNF 43.0 (Top 27 %).
- 2026-10-08: User-Hinweis "TB hat eine Top-Run-Defense" geprüft: stimmt (W1–4 Rang 3 bei Rush-Yds/Spiel und YPC,
  RB-FP 11.3 vs. Liga 17.1). Das Modell-Matchup (0.91, 8 Spiele Liga-Schnitt + Vorjahr) dämpft frühe Saisons stark.
  Per `_adj.csv` ×0.85 auf Javonte Williams → Lamb auf Slot 1 (Gleichstand ±1 Punkt). Idee: Matchup-Shrinkage per
  Backtest prüfen (wie viel sagen 4 Spiele Defense-Daten?).
- 2026-10-08 (TNF TB @ DAL): 31.7 Punkte, Rang 10'705/17.1k. Lamb 0.3 (5 Targets, 2 Catches, 9 Yds, gesund),
  Ferguson 0.6. TB gewann 24:16 als Underdog. Das Modell-Original mit Javonte (2.9) hätte 37.4 gebracht, der
  DAL-Stack mit Pickens (5.1) 42.4, das Optimum 78.8 (Irving 7.8 mit +0.9, Pickens, Flournoy, Daniels, Anzalone).
  **Lehre: Matchup nicht manuell nachschärfen.** Der Backtest 2025 zeigt: Starke Run-D kostet RBs ~8 %, das
  Modell hatte 0.91 schon drin; ×0.85 per `_adj.csv` zählte doppelt. WR-Matchup sagt nichts voraus →
  `MATCHUP_EXP` WR 0.3. Manuelle Korrekturen nur für News (Verletzung, Rolle, QB-Wechsel), nicht für Matchups.
  Bilanz der Abweichungen vom Modell bei Gleichstand: Queen statt Szmyt −8, Lamb statt Javonte −5.8,
  Nacua statt Mevis (User) +9, Chase statt Little (User) −13.
- 2026-10-11: Spiele mit frühem Ausscheiden (Snaps < 50 % der üblichen, z. B. Chase W4 20 %) zählen nicht mehr
  zur Form (`_baseline`). Offene Frage: Matchup-Faktor und Team-Total (Vegas) zählen die gegnerische Defense
  womöglich doppelt (Brissett: Matchup 1.15 × Team-Total 1.12). Per Backtest prüfen, ob Matchup bei gegebenem
  Team-Total noch etwas erklärt. Bei Gleichstand zwischen Spielen mit verschiedenen Kickoffs den später
  beginnenden Spieler nehmen (länger tauschbar, mehr Infos).
- 2026-10-11: **Rückkehr nach Verletzung** (User-Frage zu Jayden Daniels). Backtest 2025, Offense-Stammspieler im
  ersten Spiel nach ≥ 2 verpassten Team-Spielen: FP/Projektion 0.62 (QB 0.47), bei voller Rolle 0.89 (QB 0.81);
  Rückkehrer haben doppelt so oft < 70 % Snaps (55 % vs. 29 %). Jetzt `RETURN_FACTOR` 0.85 automatisch
  (Flag "Rückkehr nach N verpassten Spielen"). Daniels fiel dadurch aus dem Lineup (E 3.5 → 2.9).
- 2026-10-11 (Sonntag, 13 Spiele): **63.6 Punkte, Rang 1'445/19.6k (Top 7 %)**, bestes Ergebnis bisher. Maye (+1.8)
  7.5, Boswell 4.0, Brissett 3.7, Chase (User-Pick statt Folk) 3.5, McBride 2.6. Gibbs statt Brissett hätte 71.1
  gebracht (8.9 Rating), Folk statt Chase +3.6, Daniels (5.6) wäre trotz Rückkehr stark gewesen → Rückkehr-Faktor
  0.85 vorerst behalten (1 Fall), weiter beobachten. Brissett/Gibbs war im Modell ein Gleichstand; die
  Matchup-Doppelzählung (Team-Total + Matchup) bleibt der Kandidat für den nächsten Backtest. Ratings bis 3.0
  erfasst (90), Rest des 63-Seiten-PDFs nicht; bei grossen Slates lieber K/P gefiltert nachfragen.
- 2026-10-12 (MNF BUF @ LA, 37:34 OT): 33.8 Punkte, Rang 13'426/17k. Nacua 6.2 und Stafford 6.1 wie erhofft,
  aber **Mevis −0.8** (FG 50 Yds verschossen + FG 48 Yds geblockt, 4 XP; die App zeigt den Block nicht als
  Versuch, Real bestraft ihn trotzdem) und Gardner-Johnson 0.8 (User-Tausch statt Corum 3.5, −8.9 Punkte).
  Mit dem Modell-Lineup 42.6. Real-K bestätigt (51 Kicker-Ratings, MAE 0.25, FG-Fehlschuss ≈ −0.94).
  **Kicker-Ratings können negativ werden**; das Modell kappt bei 0 und unterschätzt damit das Kicker-Risiko leicht.
  Ein Einzelspiel lebt stark vom Spielverlauf: BUF gewann als Underdog in OT, Bass (+0.9) holte 5.3.
- **Spielerseiten-Ratings sind Gold:** Für die Top-Kandidaten eines Drafts den User um Screenshots der
  Spielerseite bitten ("Recent performances" = echte Real-Ratings pro Spiel) und mit `result <spieldatum> --ratings`
  erfassen. Sie zeigen Trends, die die Stats verstecken (Concepcion 1.3 → 0.7 → 0.3 trotz hoher Nutzung).
- 2026-10-15 (TNF SEA @ DEN): **Form ist nicht gegner-bereinigt.** User-Einwand zu Bonitto: 2 Sacks kamen gegen
  die schwache Chargers-OL. Test: ohne das Spiel E 1.54 → 1.36, Lineup 36.9 → 36.1, also hinter Singleton/Strnad
  (36.5). Bonittos ganzer Vorsprung kam aus einem Spiel gegen einen schwachen Gegner → Singleton (+2.9, jedes Spiel
  ≥ 5 FP) genommen. Idee: einzelne Ausreisser-Spiele gegen Bottom-5-Gegner in der Form abwerten (Backtest).
  JSN (Boost 0, E 3.46, kein Rückkehr-Abzug) bräuchte auf Slot 1 E ≈ 4.1, um sich zu lohnen (−1.2 E).
- 2026-10-15 Ergebnis: **30.85 Punkte, Rang 5'974/16.5k (Top 36 %)**. DEN gewann 17:14 in OT, die DEN-Defense
  dominierte. Bonitto (vom Modell gewählt, von uns gegen Singleton getauscht) holte 2.9 statt Singletons 1.2:
  Modell-Lineup 38.5 (**−7.6 durch den Tausch**). Bilanz manueller Abweichungen jetzt 1 von 6 positiv, Summe
  −34.3 (Queen −8, Lamb −5.8, Nacua +9, Chase −13, Gardner-Johnson −8.9, Singleton −7.6) → bei Gleichstand
  konsequent beim Modell bleiben (`draft.md` Schritt 6 verschärft). Hindsight-Optimum 84.0 (McMillian 5.1 mit INT,
  Abrams-Draine 4.0 mit INT, Strnad 3.6 mit FR, Crawshaw 3.2, Bonitto). Treffer: Dickson 1.6 (E 1.63),
  Dobbins 2.5 (2.22), Crawshaw 395 Yds → 3.2 (Formel 3.1). JSN 4.5 (E 3.46) hätte statt Bonitto nur 33.5 gebracht.
  **Kicker-Clutch:** Lutz 3.7 für 1/1 FG + 2/2 XP; Real-K-Formel ≈ 2.2. Das 53-Yard-FG war der Siegtreffer in OT
  (WPA +0.35) → Siegtreffer-Kicks bringen wohl ~+1.5 extra. Bonitto 2.9 bei nur 5.25 FP (Formel ≈ 1.1) und ohne
  grosse WPA → Real bewertet Edge-Rusher teils über die Box-Stats hinaus (Pressures?), beobachten.
- 2026-10-18 (Sonntag, 12 Spiele): **47.96 Punkte, Rang 1'227/19.6k (Top 6 %)**, bestes Perzentil bisher.
  User nahm die Sicher-Variante (Stafford 3.9 statt Odunze ≈ 1.2): **+2.8** gegen das E-max-Lineup (45.4).
  Slye 6.0 (4/4 FG, E 2.8) trug das Lineup, Ward 0.9 (E 3.0) floppte, Jones 2.3 (E 3.3), Borregales 2.2 (E 2.8).
  Ohne Boosts von 16 Spielern (Daniel Jones +1.9, Slye +2.0, Odunze +2.0) hätte das Modell schlechter gewählt
  (E 47.0 statt 51.5) → **Checkliste der fehlenden Boosts immer abfragen**. Alle 24 K und 24 P lückenlos erfasst.
  Nach der Kalibrierung trifft Real-K die Kicker gut (Slye 6.0 vs. 6.1, Bass 5.9 vs. 6.05). Ausreisser nach oben
  nur bei **knappen Siegen** (Ryland 8.6 vs. 6.5, +2 Pkt.; Fairbairn 5.3 vs. 3.9 und Szmyt 3.4 vs. 2.0, je +3):
  wie bei Lutz (OT-Sieg) gibt der spielentscheidende Kick ~+1.5. Kicker gesamt: Sieg +0.13, Niederlage −0.11.
  QB-Residuen korrelieren mit dem Spielausgang (r = 0.32; Sieg +0.2) → Idee: QB-eigener Sieg-Koeffizient statt ±1 %.
- 2026-10-19 (MNF WAS @ SF): **31.47 Punkte, Rang 11'992/16.1k (untere 26 %)**. Modell-Lineup unverändert gespielt.
  McCaffrey 5.3 (E 4.4) und Purdy 3.7 (4.3) okay; Piñeiro 1.2 (E 3.1; nur 1 FG, 1 XP verschossen), Stevens 1.9 (2.4),
  McLaurin 0.9 (E 2.2, **verletzt raus im 1. Viertel**). Rachaad White (+2.2) statt McLaurin = 37.7, Upside-Variante
  (Kittle, A. Williams) ≈ 38.4, Hindsight 52.2 (McCaffrey, Kittle, Luvu, White, Okonkwo). Pech, kein Modellfehler:
  zwei Kicker im selben Spiel mit wenig Kicks sind die Varianz des Einzelspiels. Liste lückenlos bis 0.1 erfasst.
- 2026-10-22: **Fix Ersatz-QBs.** Backups mit Aushilfs-Starts (Bagent, Keenum, Tua, Kaliakmanis) hatten p_play 0.99
  und volle Projektion (E ≈ 2) → mit hohem Boost wären sie ins Lineup gerutscht. Jetzt bestimmt `_apply_qb_out` den
  Stamm-QB aus den letzten 17 Teamspielen (Starts dieser Saison doppelt, `features.team_qb_starts`); spielt er,
  bekommen alle anderen QBs `BACKUP_QB_P_PLAY` 0.05. Fehlt er (Out oder IR, also gar nicht im Kader), startet der
  nächste gesunde QB der Depth Chart (Bonus-FP wie bisher), die übrigen sitzen. Effekt 10-18: McKee 0.82 → 2.22
  (echt 2.5), J.J. McCarthy statt Winston für Dart (echt 2.9).
- 2026-10-22 (TNF NE @ CHI): **49.15 Punkte, Rang 4'778/16.1k (Top 30 %)**, Modell-Lineup gespielt (A.J. Brown
  mit +3.0 erst auf Nachfrage im Pool). Maye 4.9 (E 3.8), Loveland 3.2 (E 1.6), Odunze 2.4 und Borregales 2.2 genau
  auf E, A.J. Brown 1.5 (E 2.3; zweites Spiel nach Knöchelverletzung). Hindsight 68.2: Burden 5.6 (+1.3, E 2.0,
  vom Rolle↓-Signal gebremst) und Stevenson 4.6 (+1.1, E 2.2). Sicher-Variante (Punter) hätte nur 41.8 gebracht.
- 2026-10-25 (Sonntag, 12 Spiele): **47.60 Punkte, Rang 421/19.5k (Top 2.2 %)**, bestes Ergebnis bisher.
  Modell-Lineup gespielt (Willis +2.0 erst durch die Boost-Nachfrage im Lineup). Nix 5.4 (E 3.5), Willis 4.7 (E 2.9)
  trugen; Gibbs 4.4 (E 5.8), Dobbins 1.6 (2.7), **Piñeiro 0.1** (E 2.4; 0 FG, 1 XP verschossen, zweites schwaches
  Spiel nacheinander). Upside-Variante (Kraft 2.5 statt Piñeiro) ≈ 56.2, Sicher (Ward statt Dobbins) ≈ 47.1.
  Hindsight 89.1 (Pollard 8.0 mit 3 TD bei E 2.1). 396 Ratings erfasst (Seiten mit Lücken, daher keine Obergrenze).
- 2026-10-26 (MNF DAL @ PHI): **43.92 Punkte, Rang 6'489/15.7k (Top 41 %)**. User liess das Platzhalter-Lineup mit Dak
  stehen (Barkley spielte). Javonte 6.2 (E 3.5), Dak 4.7 (3.2), Aubrey 4.3 (2.3) über E; Elliott 0.9 (0 FG) und Anger
  0.7 (nur 2 Punts) darunter. Barkley-Variante (Plan bei "aktiv") ≈ 45.9 (+2.0), Hindsight 65.8. Lehre: Bei
  Questionable-Spielern das Platzhalter-Lineup so wählen, dass es auch ohne Tausch gut ist (war so) – der Tausch nach
  den Inactives lohnt aber, wenn der User ihn machen kann. Kicker im Einzelspiel: Elliott 0 FG trotz E 2.7.
- 2026-10-29 (TNF CAR @ GB): **35.16 Punkte, Rang 3'027/15.7k (Top 19 %)**, Modell-Lineup gespielt. Love 4.2 (E 3.3),
  Jacobs 3.6 (4.2), Kraft 2.7 (2.0), Martin 1.5 (1.3) etwa auf E; Lloyd 0.6 (E 1.6) als Backup hinter Jacobs schwach.
  Upside (Watson) 35.6, Sicher (Whelan) 34.1 → alle Varianten gleichauf. Hindsight 76.9 nur mit +3.0-Verteidigern
  (Hopper 5.4 mit INT, Cox 3.4 mit FR, Wheatley 3.3 mit INT) – Turnover-Glück, nicht vorhersagbar.
  Container wurde zwischen den Spieltagen zurückgesetzt: Repo neu klonen, `pip install -r requirements.txt pymupdf`.
- 2026-11-01 (Sonntag, 12 Spiele): **27.43 Punkte, Rang 13'874/18.3k (untere 24 %)**, schlechtester Sonntag bisher.
  Drei QBs mit hohem E floppten gleichzeitig: Brissett 0.5 (E 4.0; nur 3.5 FP im 33:30-Shootout, ARI lief über
  Allgeier 7.9), Mayfield −0.1 (E 3.2), Herbert 1.5 (E 2.7); Borregales 0.8 (E 2.6). Die Rating-Formel traf
  (Brissett 0.7, Herbert 1.5, Ward 5.0 vs. 5.5) – es war die Leistung, nicht das Mapping. **User tauschte McManus →
  Cam Ward** (nach meinem Hinweis auf den fehlenden Long Snapper): Ward 5.5 statt McManus 2.0 = **+8.3** (Modell-
  Lineup 19.1). Bilanz manueller Abweichungen: 2 von 7 positiv, Summe −26.0. Hindsight 133.8 (Hooker 8.3 mit 3 INT,
  Allgeier 7.9, E. Johnson 5.8, Ward 5.5, Gainwell 4.9). Idee: 3 QBs im Lineup bündeln das QB-Risiko (Turnovers,
  Spielplan) – prüfen, ob ein QB-Limit/Diversifikation im Backtest E kostet oder P25 hebt.
- 2026-11-02 (MNF CHI @ SEA): **35.94 Punkte, Rang 4'941/15.4k (Top 32 %)**. **Wochenduell:** Der User spielt pro
  Woche gegen einen Freund (Summe aller Spieltage). 10 Punkte hinten vor MNF, Freund hatte JSN (Slot 1), Darnold
  (Slot 3), Taylor (Slot 5). Gemeinsame Spieler auf gleichem Slot heben sich auf → Duell-Lineup ohne JSN, mit
  Stevenson (CB CHI, +3.0): P(Abstand > 10) 20 % → 25 %, E −1.0 (`tools/duel.py`). User spielte es: Darnold 2.8,
  Simmons 2.6, Bush 2.0, Taylor 1.2, Stevenson 1.1. JSN holte 4.7 → Modell-Lineup ≈ 39.0 (+3.0); Duell knapp
  verloren. Ex ante richtig (mehr Streuung beim Rückstand), ex post Pech. Hindsight 47.9 (Swift 5.2 mit 3 TD).
  Regel: Im Duell nur am letzten Spieltag der Woche und nur bei Rückstand auf Streuung spielen, sonst E-max.
- 2026-11-05 (TNF JAX @ BAL): **33.74 Punkte, Rang 1'361/15.1k (Top 9 %)**. Tuten spielte → Basis-Lineup.
  Little 5.7 (E 2.7; 4/4 FG), Lawrence 3.3, Rodriguez 1.9, Eckley 1.7 – aber **Fagnano −0.7** (Dritt-QB, Rookie,
  −0.3 FP) kostete auf 4.2x −2.9; Meyers statt Fagnano = 44.5 (+10.8). **Negative QB-Ratings** (Fagnano −0.7,
  Mayfield −0.1) und K-Ratings bis −0.9 bildet das Modell nicht ab: `fp_to_rating` kappt bei 0 und die Gamma-Sims
  haben keinen negativen Rand → Ersatz-/Rookie-QBs mit tiefem Team-Total (< 16) werden überschätzt. Idee: für
  solche QBs und für K einen negativen Rand simulieren (z. B. 15 % Masse bei −0.5…−1.0), per Backtest prüfen.
  Hindsight 65.3 (Little, J. Hill, M. Brown, J. Lewis, Meyers).
- 2026-11-08 (Sonntag, 13 Spiele): **35.88 Punkte, Rang 9'478/18.1k (Mitte)**. User spielte Gibbs statt Herbert
  (Gibbs 2.0x Slot 1, McCaffrey 2.0x Slot 2): Gibbs 3.4, McCaffrey 4.6, Willis 0.7 (E 3.7, nur 2.9 FP), D. Jones 2.1,
  Piñeiro 2.6. Modell-Lineup mit Herbert (≈ 2.0 nach FP) ≈ 38.5 → Abweichung ≈ −2.6 (Bilanz 2 von 8 positiv).
  Charbonnet (von mir per Rolle auf 6 FP abgewertet) holte ≈ 2.25 → mit ihm ≈ 40.5; die Rollen-Abwertung kostete ≈ 2.
  Hindsight 100.3 (Reese 7.0 mit 3 Sacks, Golden 6.5, McDuffie 5.7, Zvada 5.6, Bonitto 5.4). Alle 26 K erfasst.
  **Bug behoben:** "Brian Robinson" (nicht im Kader) wurde per Nachname+Initial auf Bijan Robinson gemappt und
  überschrieb dessen Pool-Zeile (11-01 und 11-08). `match_names` verwirft jetzt ungefähre Treffer, deren
  player_id schon exakt vergeben ist. Nachgerechnet: Bijan wäre an beiden Tagen nicht ins Lineup gekommen.
- 2026-11-09 (MNF BUF @ MIN), **Wochenduell zu dritt**: Leo 72.54, Marc 73.87, User 69.62 → braucht +4.25 auf Marc
  und +2.92 auf Leo. Gegner-Lineups unbekannt → als Mischung aus Top-E-Lineups und Star-Lineups (Cook/Allen/
  Jefferson) modelliert, beide unabhängig gezogen. E-max-Lineup (Mason, Oliver, Doman, Thorson, Alford; E 36.0):
  P(beide schlagen) 17 %. Duell-Lineup Wentz, Mason, Doman, Thorson, H. Smith (MIN-lastig, E 32.6): 26 %, robust
  gegen beide Gegner-Modelle (Stars 27 %, Top-E 26 %). Prinzip: Rückstand gegen mehrere → gegen die Chalk-Seite
  (BUF-Stars) wetten, stabile Punter als Sockel.
  Nachtrag: Leo hatte Cook, Bass, Cashman, Thorson, Doman (E 28.4). Mit Leo fix und Marc als Mischung:
  Wentz/Mason/Doman/Thorson/**Alford** = P(beide) 26.6 %, P(Leo) 58 %, P(Marc) 34 %, E 33.6, P25 27.2 –
  gleiche Chance wie mit H. Smith (User-Einwand: Smith/Mason nur 1 gutes Spiel), aber mehr Sockel.
  E-max-Lineup 23.4 %. Lehre: Unter fast gleichen Duell-Chancen das Lineup mit höherem P25 wählen.
  Nachtrag 2: User-Einwand zu Alford (echte Ratings 0/0/0.4/0.5/2.5) war richtig. **Modell überschätzt Teilzeit-
  Verteidiger und Punter mit hohem Boost über die Vorsaison**: Alford E 1.45 vs. 2026 Ø 0.8, Oliver 1.83 vs. 0.9
  (32–41 % Snaps), Doman 1.65 vs. 0.9. Per `_adj` korrigiert (factor 0.5–0.7) → finales Duell-Lineup Wentz, Mason,
  Thorson, Igbinosun, Metellus: P(beide) 25.8 %, P(Leo) 59 %, E 31.2, höchster Floor (P25 24.6). Pierre-Variante
  27.5 %, aber Pierre ist Teilzeit (31–61 % Snaps). **Modell-Idee:** Für DEF/P die Vorsaison schwächer gewichten,
  sobald ≥ 5 Spiele 2026 vorliegen, und bei < 60 % Snaps stärker auf 2026 schrumpfen; Backtest.
  Nachtrag 3: Marcs Muster laut User: 2–3 Stars mit ~0 Boost (Cook, Allen, Bass, DJ Moore) + 2–3 BUF-Spieler mit
  mittlerem Boost (Shakir, Coleman, Kincaid, D. Williams, Rousseau) → E 21–27. Damit P(beide schlagen) für das
  finale Lineup **47 %** (P(Leo) 59 %, P(Marc) 60 %); Bishop statt Metellus 48 % (Rauschen) → unverändert gespielt.
- 2026-11-09 Ergebnis: **13.72 Punkte, Rang 15'252/15.8k** – schlechtester Tag. BUF gewann 23:6, genau das Szenario,
  gegen das das Duell-Lineup gewettet hatte (MIN-Stack). **Wentz −1.4** (−2.8 FP, zweiter negativer QB nach
  Fagnano) = −4.2 Pkt., Mason 1.4, Thorson 1.9, Igbinosun 0.5, Metellus 0.6. Leo (Cook 4.6, Bass 4.2, Cashman 2.5,
  Thorson, Doman) ≈ 40 → Woche verloren. Das E-max-Lineup hätte höchstens ≈ 29.4 geholt (Oliver/Alford ≤ 0.9) und
  Leo ebenfalls nicht geschlagen; die Duell-Wette kostete also ≈ 15 Punkte im Ranking, aber nicht die Woche.
  Hindsight 52.1 (Rousseau 3.5, Bernard 3.3, Murphy 3.1, D. Williams 2.5, Thorson). Lehren: (1) Ein Underdog-
  Offense-Stack (QB + RB) ist hoch korreliert – floppt die Offense, floppen alle Picks zugleich; (2) QBs können
  deutlich negativ werden. **Modell erweitert:** QB-Turnovers als Poisson-Ereignisse (0.9/Spiel à −2 FP, an
  schwache Tage gekoppelt, `QB_TO_*`), Real-Abzug bei sehr wenigen FP (`QB_LOWFP_PENALTY`, Fit 2026), kein
  0-Boden mehr für QBs (`NEG_RATING_FLOOR` −2.5), Flag "Minus-Risiko X %" ab 8 %. Effekt: Ersatz-QB mit 8.5 FP
  E 1.66 → 1.57, P(< 0) 13 %; Starter mit 18 FP P(< 0) 4 % (beobachtet 2026: 4.5 % ≤ 0). Kicker noch offen.
  Endstand Woche 9: Leo 110.54, Marc 100.87, User 83.34 (`data/results/duel_weeks.csv`). Marc 27 lag genau im
  modellierten Bereich (E 21–27); Leo 38 nahe der Schätzung (≈ 40). Auch das E-max-Lineup (≤ 29.4) hätte keinen
  der beiden um die nötigen 2.92/4.25 geschlagen → Woche war nach dem Sonntag praktisch verloren.
- 2026-11-12 (TNF WAS @ NYG): **QB-Regel-Lücke:** NYG-QB1 Dart (IR, nicht im Kader); der Zähler wählte Winston
  (meiste Starts W2–W6), obwohl McCarthy die letzten zwei Spiele startete und laut News startet → per `_adj`
  korrigiert (McCarthy E 2.9 statt Winston 2.4, Lineup E 38.4 statt 35.8). Bei QB-Wechseln immer die News prüfen.
  Wochenduell-Stand nach Woche 9: User 4, Leo 3, Marc 1 Wochensiege.
- 2026-11-12 (TNF WAS @ NYG): **46.09 Punkte, Rang 4'120/13.9k (Top 30 %)**, Modell-Lineup gespielt. Daniels 4.0
  (E 3.2), **McCarthy 4.0** (E 2.9; die News-Korrektur Winston → McCarthy brachte ≈ +13 Pkt., Winston war nur
  Backup), Fields 2.2, A. Williams 2.5 (TD) über E; Nabers 1.1 (E 3.0) Ausreisser nach unten. Upside-Variante
  (Skattebo 6.3 statt Daniels) 54.1, Sicher 49.3. Hindsight 76.0 (Skattebo, Likely 5.6, Diggs 5.0, McCarthy, Reaves).
- 2026-11-15 (Sonntag, 12 Spiele inkl. SNF PIT @ CIN, NE @ DET in München): **58.80 Punkte, Rang 3'112/17.7k
  (Top 20 %)**, Modell-Lineup gespielt (E 52.9). McCaffrey 10.8 (E 5.6), Cole 3.1 (E 1.8), Piñeiro 2.6, Moody 2.3
  (neu bei ATL, nachgefragter Boost 2.1 brachte +1.9 E und real 8.1 Pkt.), **D. Jones 1.0** (E 3.0; drittes
  schwaches Spiel in Folge: 2.3/2.1/1.0 bei E ≈ 3 → Jones-Form ernster nehmen). Hindsight 101.8 (McCaffrey, Gibbs
  10.4, Chase 8.1, E. Johnson 7.6, Pickens 7.5). **München-Korrektur bestätigt:** Borregales 1.4, Bates 1.5
  (Spielort draussen statt Dome; Modell kennt neutrale Spielorte nicht → bei International Games Dach prüfen).
  Pool-Lücke: App-Kürzel LAR = nflverse LA (sonst 10 Rams nicht gefunden). Rookie-/Ersatz-QBs ohne NFL-Spiel
  bekamen den Rookie-Default 16 FP → per `_adj` auf 13 FP (Ersatz-QB-Niveau) gesetzt; Lösung im Code offen.
  **Duell:** Leo hatte 4 gleiche Spieler + Gibbs (10.4 × 2.0) → 68.90; Marc 60.00 (Cook, O. Gordon, Jefferson,
  E. Johnson 7.6 × 3.4, E. Jones IV). Tausch-Rechnung am Abend (McCaffrey → Chase o. ä.) ergab: Lassen ist am
  besten, weil gegen Marc keine gemeinsamen Spieler → eigene Spieler liefern schon Streuung, Tausch kostet E.
  Stand vor MNF Woche 10: Leo 113.53, User 104.89, Marc 99.09.
- 2026-11-16 (MNF LAC @ BAL, letzter Wochentag, 8.64 hinter Leo): **Duell-Lineup gespielt** (`scratchpad duel3/4`:
  P(vor Leo + 8.64 und Marc nicht vorbei) über 5 Leo- × 3 Marc-Annahmen gemittelt) → Dicker, Herbert, Hampton,
  Patterson, Q. Johnston (LAC-Stack, P ≈ 21 % statt 11 % beim E-max-Lineup, E −1.1). Ergebnis **49.98, Rang
  211/13.8k (Top 2 %)**: Hampton 4.5, Dicker 4.0, Herbert 2.7, Patterson 2.7, Johnston 0.2 (Ausfall). E-max-Lineup
  hätte nur 31.0 geholt, BAL-D-Variante 37.6. Leo 42.02 → **Woche um 0.68 verloren** (154.87 vs. 155.55); ein
  Johnston-Rating von ≥ 0.4 hätte gereicht. Lehre: Das Mittel über mehrere Freundes-Annahmen machte das Lineup
  robust; Variante gegen Leo-Kopien (er hatte am Sonntag 4/5 unserer Spieler) war richtig. Neu verpflichtete
  Kicker bekommen fälschlich den Rückkehr-Abschlag (`RETURN_FACTOR`) → per `_adj` neutralisiert (Patterson);
  Code-Fix offen (Abschlag nur für Offense-Spieler mit Snap-Rolle). Hindsight 69.1 (Hampton, M. Green 3.3,
  T. Harris 3.0, Andrews 2.7, Patterson). Wochensiege jetzt: User 4, Leo 4, Marc 1.
- 2026-11-19 (TNF IND @ HOU): **35.57 Punkte, Rang 392/12.3k (Top 3 %)**. User-Lineup statt Modell: Stroud statt
  D. Jones (Vertrauensfrage) → richtig: Jones 0.6 (0 TD, 1 INT; viertes schwaches Spiel in Folge 2.3/2.1/1.0/0.6),
  Modell-Lineup hätte 31.9 geholt (+3.7 für den User). **Montgomery-Override bestätigt:** zurück nach 4 Spielen,
  Marks out → per `_adj` FP 7.3 → 12.5 (E 1.8 → 3.0), real **4.4** (124 Yds) = bester Spieler des Spiels. Regel:
  Rückkehrer, der wegen Ausfall des Konkurrenten die Lead-Rolle übernimmt, nicht über alte geteilte Snap-Quote
  bewerten. Sanchez 1.0 / Pitre 0.4 enttäuschten. Hindsight 58.1 (Montgomery, Haulcy 3.3 INT, Lassiter 2.8 INT,
  Boutte, C. Allen). **D. Jones:** 4 Spiele klar unter E (Ø 1.5 bei E ≈ 2.5) → bei Jones vorerst Faktor ≈ 0.7.
- 2026-11-22 (Sonntag, 11 Spiele): **62.58 Punkte, Rang 604/16.6k (Top 4 %)**, Modell-Lineup gespielt (E 55.9):
  Ward 3.5 (E 4.0), Herbert 3.3 (E 3.4), Hampton 3.0 (E 3.2), Patterson 2.2 (E 2.8), **Elliott 5.4** (E 2.4; PHI mit
  Ersatz-QB → Field Goals). Nachgefragter Patterson-Boost (2.6) brachte +2.8 E. Kein Recap-PDF → nur Draft-Ratings.
  Rückkehr-Abschlag bei neu verpflichteten Kickern erneut manuell neutralisiert (Code-Fix weiter offen).
- 2026-11-25 (GB @ LA, Mi-Nacht, W12): **34.18 Punkte, Rang 4'439/15.1k**. Gespielt: User-Lineup (Golden, Corum,
  Kraft, Curl→**Whelan** auf meinen Rat, Evans). **Corum 8.3** (205 Yds, E nur 2.45) trug den Tag; Modell-Lineup
  (K. Williams, Whelan, Landman, Evans, Bullard) hätte nur **24.3** geholt → User +9.9. Der User schickte die
  Real-Rating-Balken der letzten 10 Spiele: Corum Ø 3.7 (letzte 6), Golden Ø 3.4 – beide klar über Modell-E 2.3–2.5,
  Curl Ø 0.8 (real 0.4). Kurz-Backtest (15 Einzelspiel-Tage, 243 Paare): früheres Residuum (Real − E) sagt das
  nächste kaum voraus (Offense Steigung .16, Defense .01) → noch zu wenig Daten für eine Real-Form-Korrektur; bei
  Offense-Spielern mit klar höherem Real-Ø als E trotzdem manuell prüfen. Hindsight 74.2 (Corum, McManus 5.3,
  Hopper 3.3 INT, Forbes 2.9 INT, Mumpfield). Duell W12 nach Tag 1: Leo 58.32, User 34.18, Marc 32.11.
- 2026-11-26 (Thanksgiving, 3 Spiele): **50.94 Punkte, Rang 3'505/28.1k (Top 13 %)**, Modell-Lineup (E 43.0):
  **Gibbs 11.1** (252 Yds, 3 TD), C. Williams 6.1, Elliott 4.8, aber **Barkley 0.2** und **Loveland −0.3** (TE kann
  negativ werden – Modell hat Negativ-Ende nur für QBs). Ersatz-QB **Milton 5.4** (331 Yds, 3 TD) bei 1.7x, von der
  Regel "Ersatz-QB mit tiefem Team-Total meiden" ausgeschlossen (Modell hatte ihn ohnehin 0.3 hinter Loveland);
  Upside-Variante mit Milton 47.4. Einzelfall, Regel bleibt, aber bei Ersatz-QBs mit ≥ 1.5x Boost nicht pauschal
  streichen. Hindsight 91.7 (Gibbs, D. Smith 7.7 bei 0.8x, Odunze 5.9, Milton, Elliott). Duell W12 nach 2 Tagen:
  Leo 116.35, Marc 88.74, User 85.12.
- 2026-11-27 (DEN @ PIT): 17.85, Rang 13'094/17k. Alle drei (User/Leo/Marc) hatten Coleman/Nix/Lutz; DEN-Offense
  schwach (Nix 0.6, Lutz 0.4). Real-Balken-Korrektur (Coleman rein, Sutton raus) neutral. Leo 25.56 dank Singleton
  2.6 (Real-Ø 1.6, von mir +30 % → 1.6 E, knapp draussen) und Rudolph 2.1 (Ersatz-QB 4.2x).
- 2026-11-29 (Sonntag): 37.80, Rang 7'263/17.4k (Top 42 %), E 48.7. Drei-QB-Lineup: McCarthy 2.9 (E 3.3),
  Richardson 2.3 (E 2.4), **McCord 1.1** (E 2.3, MIA-Total 16.75 – Ersatz-QB-Regel hätte ihn gestrichen), Crosby 1.8,
  Borregales 1.5. Byard-Korrektur per Real-Balken richtig (nicht im Lineup). Top-Ratings des Tages: Stevenson 8.2
  (4 TD), J. Taylor 7.9, Gipson 6.9, Bijan 6.8, Fairbairn 6.2 – alle ohne/mit kleinem Boost. Lehre: Ersatz-QB-Regel
  (Team-Total < ~17) wieder bestätigt; Real-Balken für DB/Teilzeit-Defender helfen (Modell überschätzt sie).
- 2026-11-30 (MNF CAR @ TB, 25.47 hinter Leo): Duell-Lineup TB-Passspiel ohne Irving gespielt (P ≈ 3 %). Real-Balken
  der CAR-Defender lagen klar unter Modell (Moehrig Ø 0.7 vs E 1.3, N. Scott 1.0, Wheatley 1.1) → DB-Überschätzung
  erneut bestätigt. Die CAR-Offense (Hubbard) punktete stark; **Marc gewann Woche 12** (Werte nicht gemeldet).
  Wochensiege: User 5, Leo 4, Marc 2. Kein MNF-Recap → keine Ratings gespeichert.
  Nachtrag MNF 2026-11-30: **30.27, Rang 12'055/14.2k**. Egbuka 3.0, Mayfield 2.1, Godwin 1.2, Gainwell 0.7, T. Johnson
  0.7. CAR gewann bei TB: Hubbard 10.1, Coker 6.5, **Dodson 5.2** (INT+Sack), B. Young 4.5, **Wheatley 3.1** (INT).
  Der zuerst berechnete CAR-Defense-Stack (Dodson/Wheatley/Lee/Moehrig/N. Scott) hätte ≥ ≈ 45 geholt – ich hatte ihn
  wegen schwacher Real-Balken verworfen. Lehre: Real-Balken-Ø unterschätzt INT-/Sack-Spitzen bei hohem Boost; im
  Duell-Modus (viel Rückstand) zählt die Spitze, nicht der Schnitt → bei Aufholjagd Defender-Stacks nicht allein
  wegen tiefem Ø streichen.
- 2026-12-03 (TNF KC @ LA): **30.08, Rang 5'818/13.5k**. Corum 3.8 (E 4.0, Starter-Korrektur ok), Rice 1.8, Evans 1.6,
  Worthy 1.9 (Gleichstand-Regel vs Araiza ok), aber **Butker 0.0 – KC liess Justin Tucker kicken (3/4 FG, 2.8)**.
  Kicker-Wechsel nicht erkannt: Butker stand "Active" im Pool, Tucker gar nicht. Lehre: bei Kickern vor dem Lock
  prüfen, ob das Team einen neuen Kicker verpflichtet hat (Pool-Status "Active" reicht nicht). Duell W13 nach TNF:
  User 30.08, Leo 26.64, Marc 0 (vergessen).
- 2026-12-06 (Sonntag, 12 Spiele): **55.52, Rang 2'058/17.1k (Top 12 %)**, Modell-Lineup (E 46.6): Gibbs 5.2, Ward 5.3,
  **Barkley 5.5** (1.6x, nachgefragter Boost; statt Nix, der 4.6 holte), Elliott 2.5, Egbuka 2.0. Kicker-Tag: Borregales
  6.6, Ryland 6.5, Smack 6.0 (4/4 FG) – alle mit ≥ 0.7x. Top: Jefferson 8.4, Tate 7.2, J. Johnson (CHI DB) 6.9 (2 INT).
- 2026-12-10 (TNF MIN @ NE): **37.48, Rang 919/13.8k (Top 7 %)**. User-Einwand per Real-Balken (Addison Median 0.9,
  Pierre Median 0.8) → Mason 2.5 statt Addison 2.1 (+1.4) und Thorson 2.5 statt Pierre 1.1 (+5.9) – beide Tausche
  richtig. **DeVito 0.1** (4.2x, Ersatz-QB, NE-Total 18 knapp über Grenze) kostete ≈ 8 Pkt.; Borregales 4.7 (1.6x,
  Modell E 1.7 wegen Maye-Abschlag ×0.92) hatten Leo und Marc. Byard 3.2 trotz Real-Median 0.6 (Fumble-Recovery-
  Spitze). Lehre: Ersatz-QB-Grenze eher bei ~19 Team-Total ansetzen; Kicker eines Ersatz-QB-Teams nicht pauschal
  abwerten (Drives enden in FG statt TD). Duell W14 nach TNF: Marc 38.29, User 37.48, Leo 35.06.
- 2026-12-13 (Sonntag): **43.62, Rang ≈ 5'090/16.9k**. Ward 3.7, Herbert 5.6, Barkley 1.7 (statt Darnold per
  Real-Balken), Piñeiro 2.4, **Elliott 0.0** (PHI-Kicker, E 3.1). Leo 50.79 (Hubbard 9.2 bei 2.0x, Richardson 4.4 bei
  4.6x), Marc 53.25 (Herbert 5.6, St. Brown 4.0, Monangai 4.0, D. Sampson 3.5). Kicker-Doppel (Elliott + Piñeiro) war
  zum zweiten Mal mässig; Hubbard wieder Top. Vor MNF W14: Marc 91.54, Leo 85.85, User 81.10.
- 2026-12-14 (MNF PIT @ JAX, letzter Tag W14, Rückstand: Marc +10.44, Leo +4.75): Regen, Total 37.5, Rudolph startet
  für PIT (Rodgers entlassen), BTJ nur ~50 % Snaps (hinter Cameron). **Snap-Check per `snaps_2026` fand Asante Samuel Jr.
  mit nur 8 % Defense-Snaps** (Modell E 1.3 → factor 0.3) – vor jedem DB-Pick Snap-Anteil der letzten 3 Spiele prüfen.
  Duell-Lineup (Freunde als Mischung aus 8 plausiblen Lineups, P(beide schlagen)): Johnston, Dean, Ramsey, Cooke,
  Brisker = 29.5 % (mit DB×0.8: 21.8 %), E-max-Lineup 24.9 % (19 %). Kern Punter+PIT-DB robust gegen DB-Abschlag.
  Nachtrag: User-Einwand per Real-Balken: Dean Ø 1.44 (Spitzen 4.9/3.3), Ramsey Ø 1.37 (4.7/4.2) ≈ Modell, aber
  **Brisker Ø 0.66, Max 1.3** (Modell 1.28 → factor 0.52) → raus. Final: Johnston, Metcalf, Cooke, Dean, Ramsey
  (P(beide) 25.6 %, E 32.4, P25 25.1; Spears-Jennings 27 % nur ohne DB-Abschlag → höherer Floor entscheidet).
  Nachtrag 2: Balken Everette Ø 1.47 (= Modell, Spitzen 4.0/3.5/2.9) und Hines-Allen Ø 1.09/Median 0.2 (factor 0.87).
  **Final gespielt: Johnston, Everette, Cooke, Dean, Ramsey** – P(beide) 27.5 % vs Metcalf 26.1 % (Metcalf haben
  vermutlich auch Leo/Marc → keine Differenzierung), E 31.3, P25 23.5. Alles auf zähes Regenspiel + PIT-Turnovers.
  Top-Ratings Sonntag 12-13 nachgetragen (23, Obergrenze 4.5): u. a. JSN 8.4, **Darnold 5.7** (per Real-Balken
  gestrichen, Barkley 1.7 – Fehlentscheid ≈ −10 Pkt.), J. Williams 6.3, Mayfield 6.3, J. Sanders (K) 5.7, Lutz 5.6.
- 2026-12-24 (TNF HOU @ PHI, Start Woche 16): **60.32 – Rang 1 von 12.1k** 🏆. Stroud 3.0 (2.3x), **Bigsby 2.8** (4.8x),
  Mann 3.2, **Harrison Jr. 4.4** (3.8x), Kroeger 3.1. Lehren: (1) **Rollen-Upgrade schlägt alte Balken**: Bigsby als
  neuer Lead-Back (Barkley IR, Shipley out) holte 2.8 statt Backup-Ø 0.75 – Routine-Notiz + Boost-Nachfrage
  entscheidend. (2) **User-Einwand Harrison Jr. richtig**: nur Balken mit dem aktuellen Team zählen (mit HOU Ø 1.7,
  Trend 2.2) → ×1.15 statt Pitre (Ø 1.28, keine Spitzen). (3) Tiefes Total + Ersatz-QB + Regen → beide Punter ≥ 3.1.
  Woche 15 ging an Leo (User vergass TNF); Sieger W14 noch offen.
- 2026-12-25 (Weihnachten, 3 Spiele; GB @ CHI verpasst, User trug zu spät ein): **41.32, Rang 4'914/19.8k**. Allen 6.2,
  Nix 4.4, **Pat Bryant 5.3** (Breakout per Real-Balken erkannt, 1.1x), **Byron Murphy II 0.0** (4.3x, Trend 3.4/2.0/2.7
  – User wollte Tiefs ignorieren, ich mischte auf E 1.9), **Baringer 0.7** (4.2x, erst 2 LA-Spiele). Waddle (raus für
  Murphy) holte 1.7 ≈ 6 Pkt. Lehren: (1) **DL-Hitzetrend nicht über-gewichten** – ohne Sack ≈ 0; bei DL/Edge eher
  Saison-Ø (+ kleiner Trend-Bonus) statt letzte 3. Konstante Balken (Waddle min 0.8) > spitze Defender-Trends.
  (2) Punter mit < 3 Teamspielen + wenig-puntendes Team: Faktor ≤ 0.75. (3) WR-Breakout mit Rollenübernahme
  (Bryant statt Sutton) trägt – Trend bei Offense-Spielern stärker gewichten als bei Defendern.
  Duell W16 nach Fr: User 101.64, Leo 76.11, Marc 75.67.
- 2026-12-26 (Samstag, 2 Spiele): **19.86, Rang 11'566/13.8k**, E 36.5. Way 2.1, Cousins 2.2, Chase 1.9, Patterson 0.6,
  **Richardson 0.5** (4 INT). **Perine 7.5** (2.6x) – Chase Brown spielte nicht (0 Snaps W16); Perine statt Way ≈ +21 Pkt.
  Lehren: (1) Fraglicher RB1 + Backup mit hohem Boost → den Fall „RB1 out“ vorab rechnen, als Wenn-dann-Lineup
  liefern und die Inactives (90 Min. vor Kickoff) abfragen lassen; ein Nebensatz reicht nicht. (2) McPherson 4.1 (CIN-Total 32)
  wegen Real-Ø 2.52 gestrichen: Balken-Faktor nicht auf den Saison-Ø drücken, wenn das Team-Total klar über Schnitt liegt.
  (3) QB-Floor war Scheinsicherheit: Richardson hatte nur 3 Starts → breite Streuung.
  Duell W16 nach Sa: Marc 134.96, Leo 125.79, User 121.50.
- **Korrektur 2026-12-20:** J.J. McCarthy ist NYG-Starter (seit W7), nicht MIN-Backup. Ich hatte dem User gesagt, er spiele
  nicht. Bei „nicht gefunden“ im Pool immer zuerst das Team per snaps_2026/history prüfen, nie raten.
- 2026-12-27 (Sonntag, User draftete selbst): **47.23, Rang 276/15.3k (Top 2 %)**: S. Tucker 5.3 (2.0x, Irving/Gainwell out),
  Olave 3.6, Mendoza 3.0, Meyers 2.7, B. Robinson 1.0 (Bijan out). Prinzip Rollen-Upgrade bestätigt.
- 2026-12-28 (MNF NYG @ DET, letzter Tag W16, 19.65/19.23 zurück): P(Woche) aller Lineups nur 1.5–4 %. St. Brown spielt →
  NYG-Stack 2.7 %, out → DET-Stack 3.6 %; E-max 1.5 %. DET-Defense-Stack nur mit unkorrigierten DB-Werten vorn (5 %).
- 2026-12-31 (TNF BAL @ CIN 30:37 OT, Start W17): **49.86, Rang 6'088/10.6k**, E 38.3. Chase 9.2, Brissett 4.1, J. Hill 3.2,
  C. Brown 1.5, Lane 0.9. Burrow (7.4) war mit E 38.1 fast gleich – statt C. Brown ≈ +12 Pkt. Lehre: bei Gleichstand QB/WR-Stack
  (Burrow+Chase) nehmen: P90 gleich, aber Spitzen korrelieren. Leo/Marc nutzen Hill, Lane, Mafe, Chase ebenfalls.
- Videos des Users: Bilder per ffmpeg (12 fps), beste Seite je Spieler = meiste rote Balkenfläche. Balken-Faktor = 50 % Modell +
  25 % Saison-Ø + 25 % letzte 5 (Offense/K/P), 40 % Modell + 60 % Saison-Ø (DL/LB/DB).
