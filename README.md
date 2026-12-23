# Jass-Zähler PWA

## Bereitstellung über GitHub Pages
1. Auf https://github.com einloggen und ein neues **öffentliches Repository** namens `jass-zaehler` erstellen.
2. Alle Dateien aus diesem ZIP direkt in das Stammverzeichnis des Repositorys hochladen (nicht den ZIP-Ordner).
3. Unter **Settings → Pages → Build and deployment** als Source **Deploy from a branch** wählen, Branch **main**, Ordner **/(root)**, danach **Save**.
4. Nach Veröffentlichung die unter **Settings → Pages** angezeigte HTTPS-Adresse öffnen. Typischerweise: `https://BENUTZERNAME.github.io/jass-zaehler/`.
5. iPhone: Seite in Safari öffnen → Teilen → **Zum Home-Bildschirm**. Android: Chrome → Menü → **App installieren** bzw. **Zum Startbildschirm hinzufügen**.
6. Für den QR-Code die **tatsächlich veröffentlichte URL** verwenden, nicht die Beispieladresse.

## Funktionen
Zwei Teams, Teamnamen/Bilder, 157 Kartenpunkte, automatische Gegenpunkte, Matchbonus, Stöck, mehrfacher Weis, Spielfaktoren, variables Ziel, Bestätigungen, Siegeranzeige, gemeinsames Diagramm, automatische lokale Speicherung, Offline-Cache.

## Hinweise
- Spielstände werden **pro Gerät und Browser** gespeichert, nicht zwischen Geräten synchronisiert. Keine Cloud, kein Login. Browserdaten löschen oder privater Modus kann Daten entfernen.
- Offline-Funktion steht nach dem ersten erfolgreichen Laden über HTTPS zur Verfügung.
- Änderungen an Dateien: in `sw.js` den CACHE-Namen erhöhen, damit installierte Apps aktualisieren.
- QR-Code und echte öffentliche Bereitstellung sind erst nach Veröffentlichung unter einer konkreten Webadresse möglich.
- Faktoren Obenabe/Undenufe sind derzeit ×1; Regeln können lokal abweichen.
