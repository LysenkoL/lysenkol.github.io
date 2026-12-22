# Apps by Lena – öffentliche Website

Ein öffentliches Repository ausschließlich für öffentlich bestimmte Website-Inhalte, App-Informationen, Datenschutz und Support. Kein App-Quellcode, keine APK/AAB, keine Secrets oder Nutzerdaten.

## Veröffentlichung
GitHub Pages: `main`, `/`. Statisches HTML/CSS, keine externen Skripte, Schriften oder Tracking.

## Dauerhafte URLs
- `/`: Hauptseite
- `/apps/leseraupe/`: App-Information
- `/privacy/leseraupe.html`: Datenschutz Lese-Raupe (kanonisch)
- `/leseraupe/privacy.html`: bestehende, in veröffentlichten App-Versionen hinterlegte Datenschutz-URL — dauerhaft als inhaltlich identische Seite erhalten
- `/leseraupe/`: ältere App-URL — App-Information
- `/leseraupe/sw.js`: deaktiviert den früheren Service Worker ohne Löschung lokal gespeicherter App-Daten
- `/apps/spurenraupe/`: App-Information Spuren-Raupe: Lesekrimi (`app.spurenraupe`)
- `/privacy/spurenraupe.html`: Datenschutz Spuren-Raupe (in der App und in der Play Console hinterlegt)
- `/privacy/rechenraupe.html`: Datenschutz Rechen-Raupe (`app.rechenraupe`, noch nicht veröffentlicht; in der App im Bereich für Erwachsene hinterlegt)
- `/privacy/denk-raupe.html`: Datenschutz Denk-Raupe (`de.denkraupe.app`, noch nicht veröffentlicht; in der App im Bereich „Für Eltern“ hinterlegt; Quelle: `docs/DATENSCHUTZ.md` im App-Repository)
- `/datenschutz.html`: Website-Datenschutz und App-Übersicht
- `/kontakt.html`: Kontakt und Support

Die beiden Datenschutz-Dateien für Lese-Raupe müssen bei Änderungen inhaltlich synchron bleiben.

## Neue Apps
Quellcode-Repositories privat halten. Vor der Veröffentlichung für jede App `apps/<slug>/index.html` und `privacy/<slug>.html` anlegen, Datenschutzerklärung auf tatsächliche Datenverarbeitung prüfen, öffentliche HTTPS-Adresse testen und in Google Play Console und in der App hinterlegen. Die zentralen App- und Datenschutzübersichten ergänzen. Alte URLs nicht löschen oder umbenennen.
