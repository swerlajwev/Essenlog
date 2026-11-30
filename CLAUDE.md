# Essenlog – Projektwissen für Claude

## Arbeitsregeln (Philipp, der Nutzer)
- Immer auf **Deutsch**, locker/informell antworten, kurz halten.
- **Vor jeder Änderung (Code schreiben) erst nachfragen** und auf „go" warten.
- Bei Unklarheit **nachfragen statt raten**.
- Bei jedem Release: `CACHE` in `sw.js` hochzählen (aktuell `essenlog-v24`), Syntaxcheck, mit Playwright (file://, Netz blockiert) testen, dann pushen. Nutzer muss die App danach zweimal öffnen.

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
- Gewichtsziel: Defizit = kg·7700/Tage, Untergrenze = Grundumsatz. Zonen: grün ≤0,5 %KG/Woche, orange ≤1 %, rot darüber, grau unmöglich.
- Schritte: Profil-Option „Schritte tracken" (Standard aus); wenn an, zählt ein Tag ohne Eintrag 0 Schritte.
- Wochenansicht: Übersicht Tag|Woche (Mo–heute, Limit = Tagesziel × 7 fix, Referenzen × Anzahl Tage), Verlauf Tag|Woche mit Rückblick (Ø/Tag, Top 5 kcal/Protein, bester/schlechtester Tag, Protein-Tage, Lücken, Wochen-Navigation).

## Features
Wochen- und Tagesansicht, Mahlzeiten (Frühstück/Mittag/Abend/Snack), aufklappbare Nährwert-Details pro Eintrag, Verschieben per Maus-Drag&Drop (PC) bzw. „Verschieben nach"-Knöpfen (Handy), Supplements als eigene Lebensmittel (Ashwagandha, Pre-Workout), Barcode-Scan, Gewichtsziel-Planer mit Reglern, Prognose.

## Erfahrungen / Fallen
- Touch-Drag per Long-Press kollidiert auf Android mit Textmarkierung → nur Maus-Drag, am Handy Buttons.
- Getränke-Erkennung (ml statt g): `DRINK_RE`/`NOT_DRINK_RE` (z. B. Thunfisch „in eigenem Saft" ist kein Getränk).
- Eingabereihenfolge im Formular entspricht der Nährwerttabelle auf der Packung.
- Pacer-Schritte-API: nicht umgesetzt (bräuchte OAuth + Proxy).
- GitHub-Secret-Scanning-Meldungen zum Firebase-Key: als „Won't fix" schließen (Web-Key ist öffentlich vorgesehen).

## Mögliche nächste Schritte
Pacer-Anbindung, Brot-Eintrag 23.11 (unbekannt), weitere Auswertungen.
