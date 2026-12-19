# Essenlog – Projektwissen für Claude

## Arbeitsregeln (Philipp, der Nutzer)
- Immer auf **Deutsch**, locker/informell antworten, kurz halten.
- **Vor jeder Änderung (Code schreiben) erst nachfragen** und auf „go" warten.
- Bei Unklarheit **nachfragen statt raten**.
- GitHub ist verknüpft: Claude pusht nach Freigabe selbst auf main (GitHub Pages).
- Bei jedem Release: `CACHE` in `sw.js` hochzählen (aktuell `essenlog-v60`), Syntaxcheck, mit Playwright (file://, Netz blockiert) testen, dann pushen. Nutzer muss die App danach zweimal öffnen.

## Was ist das
Kostenlose Essens-/Kalorien-PWA für Österreich. Hosting: GitHub Pages (https://swerlajwev.github.io/Essenlog/), Repo public.
Dateien: `index.html` (alles inline: HTML/CSS/JS), `sw.js`, manifest, Icons, `bls.json` (BLS 4.0 Nährwerte), `html5-qrcode.min.js`, `supermarkt.json`. Die BLS-CSV muss nicht im Repo liegen.

## Daten (localStorage)
`essenlog_meals_YYYY-MM-DD` (Einträge pro Tag), `essenlog_profile`, `essenlog_custom_foods`, `essenlog_lastgrams`, `essenlog_recent`, `essenlog_pieces`, `essenlog_recipes`, `essenlog_stepslog`, `essenlog_weights`, `essenlog_diet`, `essenlog_migr_supp1` u. a.
Eintrag: `{id, name, grams, n:{Nährwerte pro 100 g}, meal, ts, portion}`.
Backup-JSON: `{app:'essenlog', appVersion:2, exportedAt, meals{datum:[…]}, customFoods, lastGrams, recent, pieces, profile, …}`.
Sync: Firebase Auth (Google + E-Mail) + Firestore unter `users/{uid}` (Regel `request.auth.uid == uid`). Google-API-Key steht auf „Keine" Einschränkung.

## Berechnung
- Nährstoffmodell: `MACRO_KEYS`, `NUT` (Vitamine/Mineralstoffe mit D-A-CH-Referenz m/w/all, Obergrenze `ul`), `EXTENDED`; `refValue`, `microState(totals, scale)`, `dayTotals`, `getTargets(steps)`.
- Gewichtsziel: Defizit = kg·7700/Tage, keine Untergrenze mehr (v59, nur nicht unter 0 kcal; „nicht möglich" = unter 0 kcal, Warnung wenn Ziel < Grundumsatz). Planer zeigt die automatische Anpassung (±kcal) an. Zonen: grün ≤0,5 %KG/Woche, orange ≤1 %, rot darüber, grau unmöglich.
- Schritte: Profil-Option „Schritte tracken" (Standard aus); wenn an, zählt ein Tag ohne Eintrag 0 Schritte.
- Wochenansicht: Übersicht Tag|Woche (Mo–heute, Limit = Tagesziel × 7 fix, Referenzen × Anzahl Tage), Verlauf Tag|Woche mit Rückblick (Ø/Tag, Top 5 kcal/Protein, bester/schlechtester Tag, Protein-Tage, Lücken, Wochen-Navigation).

## Features
- Aktivitäten (Vorlagen + Dauer, kcal geschätzt, Schalter „zählt zum Limit"), jeder vergangene Tag behält sein damaliges Kalorienziel (`dayTargets`).
- Leere vergangene Tage ab dem ersten Eintrag zählen überall (Übersicht Woche, Verlauf Woche/gesamt, Bilanz) mit dem Median der letzten 28 eingetragenen Tage (`fillBase`/`isFillDay`, zwischengespeichert über `mealsRev`). Bester/schlechtester Tag und Protein-Tage nur echte Tage. Training zählt im Wochenziel nur an vergangenen Tagen.
- Kalorien-Bilanz im Verlauf (Woche und gesamt): Summe kcal über/unter Tagesziel, nur abgeschlossene Tage, in kg (7700 kcal/kg).
- Gewichtsziel-/Zieldatum-Regler (v60): gesperrt, bis man „✎ BEARBEITEN" drückt (`planEdit` = Stand davor), dann ◀ ▶ (0,5 kg bzw. 1 Tag, `twStep`/`tdStep`), „FERTIG" speichert, „ABBRECHEN" setzt zurück; „ZIEL LÖSCHEN" nur im Bearbeiten-Modus.
- Bilanz-Diagramm (`balanceChart`): Balken pro Tag rot/grün, aufgefüllte Tage blass; gesamt nur letzte 30 Tage.
- Gewichtsgrafik: Zeitachse nach Datum, Trend = geglätteter Schnitt (Halbwertszeit 5 Tage), grün gestrichelte Linie vom Trend zum Zielgewicht/Zieldatum.
- Einträge vs. Waage (`renderScaleCheck`, Verlauf): erwartete kg/Woche laut Einträgen vs. Gewichtstrend, Lücke in kcal/Tag; nutzt `computeAdapt` (ADAPT.intake/model/real/kgWeek).
- Übersicht: Wiege-Erinnerung mit Eingabefeld (`renderQuickWeigh`/`quickWeigh`), solange heute keine Messung da ist.
- „Von gestern übernehmen": Mahlzeit-Chip klappt die Einträge von gestern auf, jeder einzeln per „+" (mit Rückgängig) oder „Alle" (mit Nachfrage); schon übernommene (gleiche id + Menge in derselben Mahlzeit) werden ausgeblendet (`copyLeft`).
- Favoriten in der Suche (leeres Suchfeld): Top 8 der letzten 60 Tage (mind. 3×), Menge = lastGrams sonst Median; „+" trägt sofort ein (`favorites`/`favAdd`).
- Verlauf TAG (v45, Entwurf V1 + Insgesamt-Kasten): „Insgesamt" (v54, Entwurf D: „Start → jetzt kg" laut Waage seit erstem Eintrag, Balken bis Zielgewicht mit % geschafft, darunter „Laut Einträgen | Laut Waage" nebeneinander (`.tot-cmp`), Kacheln Ø kcal/Ø Eiweiß/Tage/Ø Schritte in einer Reihe), Bilanz der letzten 30 Tage, Gewicht, Einträge vs. Waage, kompakte Tagesliste (`renderDayList`: eine Zeile pro Tag mit kcal-Balken, leere Tage „leer · Median", zuerst 14, „Ältere Tage" +30, antippen = `toggleDayEdit`; „+ NACHTRAGEN" öffnet Datumswahl `pickAddDate`). Kalender-Entwurf V2 wurde wieder verworfen.
- Verlauf hat TAG | WOCHE | MONAT; beide nutzen `renderWeekRecap` (Monat mit `periodData(monthDates(off))`). Seit v57 nach Entwurf W1: Zusammenfassung (Bilanz in kg, Behälter pro Tag – Monat als Kalender-Raster – antippen = `openDayFromRecap` → Tag in der Übersicht, „x von y Tagen im Ziel · z Tage Eiweiß"), Ø pro Tag als Balken (`.rbar`), Highlights (`.hl-row`: nächster am Ziel, meiste kcal, Eiweißziel, Gewicht), Bilanz-Diagramm, Top 3 kcal/Eiweiß nebeneinander (`.top-grid`), Lücken.
- Design „E" (Übersicht, v40): Knopfreihe Aktivität/Schritte/Scan links, + HINZUFÜGEN rechts (v56); Streifen „Letzte 7 Tage" (`renderWeekStrip`, Klassen ok/over/empty/now; Behälter sind Buttons → `openStripDay`/`setViewDay`: der Tag wird in der Übersicht angezeigt wie heute, mit hervorgehobenem Datum und „Zurück zu heute"); Ringkarte: Ring 140 px links mit „kcal offen" darunter (`.ringcol`), 4 Makro-Balken untereinander rechts (`mq-*`/`mb-*`); restliche Tageswerte in zuklappbarem `details#foldValues` (standardmäßig offen, Zustand in `el_ui_values_open` gemerkt, v58); Mahlzeiten mit dünnem Farbstrich; Prognose-Rahmen getönt (`.frame.tint`); Taskleiste nur Text, aktiver Tab mit Lime-Glow (`#bottomNav button.active::before`). Entwürfe liegen im Design-Canvas „Essenlog Design-Entwürfe".
- Animationen (v41): `animLater` verzögert beim ersten Anzeigen (bis `elAnimReady`), Ring und Makro-Balken füllen sich mit Nachfedern; 7-Tage-Behälter füllen sich wie Wasser, nur heute mit Welle (`WAVE_SVG`), steigt der Pegel → Klasse `slosh`; `renderWeekStrip` baut nur einmal pro Tag auf und ändert dann nur die Pegel. `prefers-reduced-motion` schaltet alles ab.
- Scanner: Taschenlampe über html5-qrcode `torchFeature()` (`toggleTorch`), Knopf nur sichtbar, wenn die Kamera eine hat.
- Welle im heutigen Behälter schwappt umso stärker, je mehr kcal dazukommen (`--slosh-h`/`--slosh-t`, bis 900 kcal).
- Bilanz-Diagramm (v43): nur Balken, Mittellinie = ZIEL, Achse ±kcal, Legende und Erklärung, keine Summenlinie mehr.
- PC: `html{zoom:1.3}` ab 900 px Breite, 1.55 ab 1500 px.
- Tempo (v44): `loadMeals` speichert eingelesene Tage zwischen (`_mealCache`, ungültig bei `mealsRev`-Änderung, gibt Kopie des Arrays zurück). Wer direkt `localStorage` für Mahlzeiten schreibt, muss `mealsRev++` machen.
- Übersicht kann einen anderen Tag zeigen (v47): `viewDay` (null = heute), `curDay()`; `todayMeals` hält dann diesen Tag, `saveMeals` schreibt dorthin, `mealsOf` beachtet das. Ziel/Schritte/Aktivitäten/Eintragen gelten für den angezeigten Tag; „Von gestern" und Wiege-Erinnerung nur bei heute. Für die Übersicht nie fest `today` verwenden.
- `.dr-line` Namensspalte 108 px.
- Anderer Tag in der Übersicht (v51): kein Banner mehr, das Datum über „Übersicht" wird schwarz hinterlegt, im Dark Mode weiß (`#todayDate.past`, v52) und daneben steht „← HEUTE" (`#backToday`, kurz gehalten, damit Datum + Ashwagandha-Haken in eine Zeile passen, v56), beides in der mitlaufenden `.topbar`. Taskleiste (v50): `padding-bottom:max(var(--sab),6px)`, Buttons 13/9 px, damit sie am Handy tiefer sitzt; `#app` unten 84 px + sab.
- Vorlagen (v55): `essenlog_templates` (in Sync/Backup), „☆ VORLAGE" im Mahlzeit-Kopf speichert die Einträge der Mahlzeit (`saveTemplate`), im Hinzufügen-Fenster ganz oben „VORLAGEN" mit + (trägt alle Teile ein, mit Rückgängig) und × (`addTemplate`/`deleteTemplate`).
- Schnelleintrag (v55): `openQuickEntry` im Hinzufügen-Fenster, Eintrag mit `quick:true`, grams 100, n = Gesamtwerte; Anzeige „Schätzung" statt Menge.
- Serien (v55): `streaks()` unter dem 7-Tage-Streifen (`#streakTxt`): Tage in Folge im Kalorienziel (ab gestern, ≤105 %) und mit Eiweißziel (heute zählt, wenn erreicht), angezeigt ab 2.
- CSV-Export (v55): Profil › Backup › „TABELLE" (`exportCSV`), eine Zeile pro Eintrag, Semikolon, Komma-Dezimal, BOM.
- `inputDialog(title, note, fields, okText, onOk)` = Dialog mit Eingabefeldern.
- Dark Mode: Hintergründe immer über `var(--card)`/`var(--bg)`/`var(--track)`, keine festen Farben.
Wochen- und Tagesansicht, Mahlzeiten (Frühstück/Mittag/Abend/Snack), aufklappbare Nährwert-Details pro Eintrag, Verschieben per Maus-Drag&Drop (PC) bzw. „Verschieben nach"-Knöpfen (Handy), Supplements als eigene Lebensmittel (Ashwagandha, Pre-Workout), Barcode-Scan, Gewichtsziel-Planer mit Reglern, Prognose.

## Erfahrungen / Fallen
- Touch-Drag per Long-Press kollidiert auf Android mit Textmarkierung → nur Maus-Drag, am Handy Buttons.
- Getränke-Erkennung (ml statt g): `DRINK_RE`/`NOT_DRINK_RE` (z. B. Thunfisch „in eigenem Saft" ist kein Getränk).
- Eingabereihenfolge im Formular entspricht der Nährwerttabelle auf der Packung.
- Pacer-Schritte-API: nicht umgesetzt (bräuchte OAuth + Proxy).
- GitHub-Secret-Scanning-Meldungen zum Firebase-Key: als „Won't fix" schließen (Web-Key ist öffentlich vorgesehen).

## Mögliche nächste Schritte
Pacer-Anbindung (OAuth 2.0 Authorization Code, client_id/secret von developer.mypacer.com, Secret in einem Cloudflare Worker; wartet auf Philipp), Brot-Eintrag 23.11 (unbekannt), weitere Auswertungen.
