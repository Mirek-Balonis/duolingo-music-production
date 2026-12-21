# Runde 2 — Kreuzbewertung von Gemini
Eingegangen: 21.12.2026, 08:46 Uhr, über Mirek
Methode: Nicht interaktiv im Browser gespielt, aber vollständigen HTML/JS-Quellcode aller drei Prototypen im Detail gelesen und analysiert.

## Helga — 5 Screens: 7,0/10
Teilnoten: Lernwirkung 6 · Spielfreude 7 · Machbarkeit 8 · Besonderheit 7.
Anmerkung: Runde 1 war 7,3 nur auf Beschreibung; nach Code-Prüfung korrigiert auf 7,0.
Begründung: Rundester App-Rahmen, alle fünf Screens sauber im Querformat, 8-Step-Sequenzer und 8 weiße C-Dur-Tasten einsteigerfreundlich. Musikproduktions-Kern bricht an zwei Stellen: Studio-Duell ist Simon-Says-Gedächtnisspiel, Melodie-Puzzle verrät Lösung visuell durch aufleuchtende Tasten.
Pros: 8 Steps statt 16 lösen Daumen-Platzproblem pragmatisch; vollständige Produkt-Erzählung (Lernpfad, Liga, Herzen, Tagesziel, Fortschritt); C-Dur-Oktave nur weiße Tasten verhindert Überforderung.
Kontras: Duell würfelt zufällige Pad-Folge (Math.random), trainiert Kurzzeitgedächtnis, kein Gegner-Vergleich; Melodie-Puzzle leuchtet richtige Tasten auf (flashKey), rein visuell ohne Ton lösbar; kein echtes Elo (stumpf +6/+8), Übungen ergeben keinen gemeinsamen Song.
Beste Idee: Erste Lektionen mit 8 großen Steps statt 16 starten.

## ChatGPT — Build Your Track: 6,8/10
Teilnoten: Lernwirkung 7 · Spielfreude 6 · Machbarkeit 8 · Besonderheit 6.
Begründung: Wichtigste Antwort auf Langzeitbindung (jeder Schritt baut denselben Track), aber Spielmechanik blass, vom Schach-Kern bleibt kaum etwas, zwei Design-Fehler im Code bremsen Lernwirkung und Spielfreude.
Pros: wachsender eigener Track, Spuren bleiben im Raster und leben im Free Studio weiter, Besitzerstolz; Dramaturgie LISTEN→REBUILD→REMIX didaktisch sauber; nächste Spur als intrinsische Belohnung.
Kontras: Remix-Zwang zerstört Fundament — Level 1 Kick (Steps 1,5,9,13) muss in Remix-Phase geändert werden, sauberer 4-on-the-Floor muss kaputtgemacht werden vor Snare; Bass/Melodie nur getarnte Rhythmus-Zeilen, keine Tonhöhenwahl, Frequenzen fest verdrahtet; wenig Spannung, kein Elo/Gegner/Zeitdruck/Fehler-Feedback, setInterval-Clock ohne Lookahead, dünne Sinus-Klänge.
Beste Idee: Gelöste Aufgabe schaltet nächstes Instrument frei, baut dauerhaft am selben Track — mit optionalem statt erzwungenem Remix.

## Claude — Groove-Taktik: 8,4/10
Teilnoten: Lernwirkung 8 · Spielfreude 8 · Machbarkeit 9 · Besonderheit 9.
Begründung: Intellektuell schärfste und ehrlichste Übersetzung von Duolingo Schach. Taktik-Puzzles + Puzzle Rush + echtes zweiseitiges Elo statt künstlichem Beat-Duell. Prototyp technisch am weitesten: Lookahead-Sequencer, 4 Genres 90–172 BPM, echte Mix-Eingriffe mit Vorher/Nachher. Abzug, wo Quiz-Format aktives Produzieren verdrängt.
Pros: echtes Elo für Spieler UND Puzzles mit realer Formel und adaptiver Aufgabenauswahl inkl. Verlaufskurve; Mix-Taktik A/B (Sidechain, High-Pass, Swing 42 %, Hall-Convolver) trainiert Producer-Gehör; 4 Genres + ehrlicher Puzzle Rush 3 Min./3 Fehler ohne Kreativitäts-Jury.
Kontras: zu passiv, Quiz statt Instrument (falschen Step nur antippen, Mix nur Multiple Choice), nach 15 Min. Hörtest statt Musikmachen; kein eigenes kreatives Ergebnis, Loop verschwindet, keine Langzeitbindung; Zufalls-Fehler-Steps klingen bei Trap/DnB manchmal wie Synkope statt Fehler, Gegner DJ Byte nur Zufallstimer 9–16 Sek., kein Ghost-Match.
Beste Idee: Zweiseitiges Puzzle-Elo + Mix-Taktik mit Vorher/Nachher-Umschalter.

## Rangliste
1. Claude Groove-Taktik 8,4 — durchdachtestes Spielsystem, technisch sauberster Prototyp.
2. Helga 5 Screens 7,0 — marktreifer Rahmen, gute Anfänger-Reduktion, schwache Duell-Mechanik.
3. ChatGPT Build Your Track 6,8 — wichtigste strategische Idee, spielerisch dünn, Remix-Zwang.

## Beste Kombination aller vier
Zwei-Schleifen-Architektur: Taktik-Modus in 80-%-fertigen Genre-Loops (Gemini), Groove-/Mix-Taktik-Puzzles mit Puzzle-Rating, Vorher/Nachher, Puzzle Rush (Claude) — aber aktiv am Instrument (Steps selbst umsetzen, echte Regler statt Multiple Choice). Jede gelöste Einheit schaltet reparierte Spur frei und baut sie in eigenen wachsenden Track ein (ChatGPT, optionaler Remix). Rahmen: Helgas Breitbild-Lernpfad mit 8-Step-Einstieg und spätem DAW-/Audio-Export. Suchtpotenzial von Chess Puzzle Rush + „Ich habe das selbst gefixt und gebaut“-Stolz.
