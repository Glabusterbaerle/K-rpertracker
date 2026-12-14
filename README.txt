KÖRPERTRACKER 1.0

INSTALLATION (GitHub Pages)
1. ZIP entpacken und alle Dateien in ein neues GitHub-Repository hochladen (direkt auf oberster Ebene, nicht in einem Unterordner).
2. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
3. Die von GitHub Pages angezeigte HTTPS-Adresse in Safari auf dem iPhone öffnen.
4. Teilen > Zum Home-Bildschirm > Hinzufügen. App vom Home-Bildschirm öffnen, einmal vollständig online laden.
5. Unter Daten wird angezeigt, ob der Offline-Cache bereit ist.

Die HTML-Datei kann auch direkt im Desktop-Browser geöffnet werden. Für eine zuverlässige Installation und Offline-Nutzung ist HTTPS notwendig. Es werden keine Bibliotheken oder externen Dienste benötigt.

DATEN
Alle Messwerte verbleiben in localStorage des jeweiligen Browsers bzw. der installierten Web-App. Es gibt keinen Account, keine automatische Synchronisierung und keine Übertragung von Messwerten an GitHub. Die öffentlich gehosteten Dateien enthalten keine Messwerte. Browser bzw. Home-Bildschirm-App können unterschiedliche Speicher verwenden. Vor Wechsel oder Löschen von Website-Daten Backup anlegen.

BACKUP
Daten > Backup exportieren: JSON-Datei in Dateien sichern (optional über Teilen-Menü). Wiederherstellung: Datei auswählen, Vorschau prüfen, zusammenführen (lokale Werte bei gleichem Datum haben Vorrang, fehlende Werte werden ergänzt, lokale Einstellungen bleiben) oder ersetzen (komplette Daten und Einstellungen aus Backup). CSV ist für Excel, nicht für Wiederherstellung. Bei Problemen mit iCloud/OneDrive Datei zunächst lokal herunterladen. Ein Export-Start bestätigt nicht, dass die Datei tatsächlich abgelegt wurde.

MESSEN
Gewicht täglich oder mehrmals pro Woche unter vergleichbaren Bedingungen. Umfänge wöchentlich oder alle zwei Wochen, nicht unmittelbar nach Training. Bauch immer auf derselben Höhe. Ein Eintrag pro Datum; vorhandene Werte werden beim Erfassen geladen und können bearbeitet werden. Körpergröße ist mit 175 cm vorbelegt, Ziele und Messwerte sind leer. Kein geschätzter Körperfettanteil.

UPDATE
Alle Dateien im gleichen Repository aktualisieren. Bei Änderungen am Offline-Cache CACHE-Version in sw.js erhöhen. Vor Updates immer JSON-Backup sichern.
