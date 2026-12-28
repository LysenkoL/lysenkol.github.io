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

## Verbindlicher Veröffentlichungsschritt: ASO, SEO und AEO/GEO

Vor jeder neuen App und bei wesentlichen Änderungen prüfen:

- [ ] Veröffentlichung und tatsächliche Funktionen belegen: Name, Paket-ID, Google-Play-Link, Zielalter bzw. Lernstand, konkrete Lernziele, Inhalts- und Oberflächensprachen getrennt, Plattform, Kosten, Werbung, Konto, Offline-Nutzung und freiwillige externe Dienste. Nur bestätigte Angaben; Test-Apps nicht als veröffentlicht bewerben.
- [ ] Google-Play-Eintrag gegen die App prüfen: treffender Name, Kurz- und Langbeschreibung, echte Bildschirmfotos, zutreffende Übersetzungen. Eltern natürlich über Fähigkeiten und Nutzen informieren. Keine Keyword-Listen, Preis-/Ranking-Aussagen in Titel/Icon/Entwicklername, erfundenen Bewertungen, irreführenden Gütesiegel oder Versprechen. Datenschutz, Data Safety und Zielgruppe separat abgleichen.
- [ ] Eigene öffentliche Seite unter `apps/<slug>/`: aussagekräftiger Seitentitel, Meta-Beschreibung, ein H1, semantisch gegliederte sichtbare Inhalte, verständliche Elternfragen mit konkreten Antworten, eindeutiger Google-Play-Link, Datenschutz und Links zu tatsächlich passenden Schwester-Apps. Wenn echte Screenshots freigegeben sind, nur veröffentlichungsgeeignete App-Ansichten ohne persönliche Kinderdaten mit nützlichem Alternativtext verwenden. Keine Übersetzungen als App-Sprachunterstützung ausgeben.
- [ ] Kanonische absolute URL und sachliche `SoftwareApplication`-JSON-LD-Angaben (Name, URL, Android, Kategorie, Anbieter, tatsächlicher Preis und Play-Link) stimmen mit dem sichtbaren Inhalt überein. Keine Bewertung oder Review erfinden; eine Aufnahme in Google Rich Results ist damit nicht zugesichert. Alte App-/Datenschutz-URLs erhalten, Dubletten im Sitemap vermeiden.
- [ ] Nach Veröffentlichung Startseite und passende Schwesterseiten aktualisieren; kanonische öffentliche URL in `sitemap.xml` aufnehmen. Robots-Zugriff überprüfen (`robots.txt`, Googlebot, Bingbot und OAI-SearchBot), keine versehentlichen `noindex` oder Crawling-Sperren. Suchzugriff und KI-Trainingszugriff (`GPTBot`) sind getrennt zu behandeln; die bisherige Trainingsregel bleibt unverändert, solange die Inhaberin nichts anderes entscheidet.
- [ ] Nach dem Pages-Deploy tatsächliche HTTPS-URLs, HTTP-Status, Mobil-/Desktopansicht, lesbare Inhalte ohne JS, Tastaturbedienung, interne/externe Links, Sitemap und strukturierte Daten prüfen. In [Google Search Console](https://search.google.com/search-console/) und [Bing Webmaster Tools](https://www.bing.com/webmasters/) die eigene URL-Präfix-Property verifizieren, Sitemap einreichen und Indexierungsstatus der veröffentlichten Seiten kontrollieren. Verifizierung nur mit den vom eigenen Konto bereitgestellten Angaben, keine erfundenen Tokens. Ohne Konto-Zugriff als offen dokumentieren.
- [ ] Monatlich nach Freigabe den tatsächlichen Nutzen messen: in Search Console Impressionen, Klicks und Suchanfragen (auch KI-Suchberichte, falls verfügbar), in Bing Webmaster Tools entsprechende Suchdaten, sowie vorhandene aggregierte Google-Play-Akquisitionsdaten. Keine Tracking-SDKs in Apps, keine personenbezogenen Daten von Kindern, keine neuen Nutzerprofile.
- [ ] Monatlich wenige gleichbleibende, neutrale Testfragen in frischen Chats ohne Raupe-Markenname stellen (z. B. „Welche kostenlose Android-App hilft Kindern in der 1. Klasse beim Lesenlernen ohne Werbung und Internet?“ oder „Kostenlose Lesekrimi-App für Kinder in der 2. Klasse?“). Datum, Dienst/Modus, Frage, Erwähnung, Quellenlinks und sachliche Richtigkeit notieren. Keine garantierte KI-Empfehlung behaupten, keine künstlichen Erwähnungen oder Rezensionen erzeugen. Inhalte anhand echter Elternfragen verbessern; keine bezahlten AEO-Tricks, keine nötige Spezialdatei `llms.txt`.

Offizielle Hinweise: [Google Search: KI-Suche](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), [Google: SoftwareApplication](https://developers.google.com/search/docs/appearance/structured-data/software-app), [Google: Sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), [Bing: Sitemaps](https://www2.bing.com/webmasters/help/sitemaps-3b5cf6ed), [OpenAI: Crawler](https://developers.openai.com/api/docs/bots), [Google Play: Metadaten](https://support.google.com/googleplay/android-developer/answer/9898842), [Google Play: Vorschau-Assets](https://support.google.com/googleplay/android-developer/answer/9866151).

Sichtbarkeit entsteht aus hilfreichen öffentlichen Informationen, tatsächlicher Verfügbarkeit und langfristiger Qualität, nicht aus einem besonderen Schalter in der Android-App. Eine Sitemap oder strukturierte Daten garantieren weder Indexierung noch Empfehlungen. Datenschutzseiten und bereits verwendete URLs bleiben gültig.
