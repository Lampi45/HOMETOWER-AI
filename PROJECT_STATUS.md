# HOMETOWER AI – Gemeinsamer Projektstatus

Stand: 26.12.2026 (Europe/Berlin). Initiale Dokumentation durch ChatGPT.

## Ziel und Geltungsbereich
HOMETOWER automatisierte Entwicklung (V5). Dieses private Repository dient derzeit als GitHub-Verbindungs- und Koordinationspunkt. ChatGPT und Claude sollen einen gemeinsamen, versionierten Projektstand nutzen; die eigentliche V5-Codebasis muss vor Programmierarbeiten separat verifiziert werden.

## Belegter GitHub-Stand vor Einrichtung
- Branch main, ursprünglicher Commit `719af4cf05b6f8b43bb69511f5405ae40ac8c401` (13.12.2026), README.md als einzige Datei.
- [Issue #1 – Verbindungstest](../../issues/1): Windows-Verbindung erfolgreich; ausdrücklich kein Programmierauftrag.
- [Issue #2 – PING](../../issues/2): V5-PONG, Windows-Test erfolgreich (13.12.2026, 14:23 Uhr MEZ); kein Codex- oder DEV-Transfer gestartet.
- Bei der Prüfung am 26.12.2026: beide Issues offen, keine weiteren Issues, keine offenen PRs, keine GitHub-Actions-Läufe. Keine neuen dokumentierten Worker-Arbeitsergebnisse seit dem Verbindungstest. Dies beweist nicht, dass außerhalb von GitHub keine Worker laufen.

## Bisheriger V5-Stand außerhalb GitHubs (aus früheren Projektgesprächen)
| Bereich | Letzter bekannter Stand | Einordnung |
| --- | --- | --- |
| V4-Starter | Unverändert als Rückfalllösung vorgesehen (13.12.) | Weiter erhalten |
| Worker-Konzept | Windows-Verbindung getestet; später Wechsel zum Unraid-Worker vorgesehen (13.12.) | Implementierung/aktuelles Verhalten offen |
| V5-Infrastruktur | Unraid-V5-Container, separates Netzwerk, Firewall-/Sandbox-Tests und Codex-Anmeldung im früheren Arbeitsstand berichtet (14.12.) | Nicht erneut live geprüft |
| Projekttransfer | V5-Projekt-ZIP mit SHA256 geprüft; zuletzt noch im Prüf-/Transferverzeichnis, nicht im Codex-Workspace (14.12.) | Sichere Übernahme nicht belegt |
| V5-Container | Nutzerkontext meldet laufenden HOMETOWER-AI-V5 (26.12.); ältere gestoppte Container vorhanden | Kein Nachweis aktiver Job-Ausführung |
| DEV/Release/Produktion | DEV- und Release-Bestandteile im Transferkontext erwähnt; DEV-Transfer und Freigabeprozess nicht als abgeschlossen belegt | Vor Eingriff Inventar und Trennung prüfen |

Historische Angaben beruhen auf Projektgesprächen, nicht auf einem aktuellen Serverzugriff. Kein Zugriff auf laufende Prozesse, Logs, Arbeitsverzeichnisse oder produktive Systeme in dieser Prüfung; daher Worker-Laufstatus, Queue, genaue Version und tatsächlich bereitgestellte Funktionen unbekannt.

## Monitoring und Koordination
Die bestehende stündliche ChatGPT-Prüfung auf neue GitHub-V5-Worker-Rückmeldungen bleibt bestehen und wurde nicht geändert. Als Prüfquelle dienen vorhandene Issues/Kommentare. Kein neuer Programmierauftrag wurde im Rahmen dieser Dokumentation erstellt, und kein Worker wurde gestartet oder gestoppt.

## Nächster Schritt
Gemeinsam mit dem Nutzer die aktuelle V5-Codebasis, den tatsächlichen Worker-/Queue-Status und den sicheren Transfer- und Freigabeprozess verifizieren. Siehe [TODO.md](TODO.md). Solange der Worker-Status unbekannt ist, keine möglicherweise kollidierenden Aufträge auslösen.

## Übergaben
Neueste belegte Übergabe steht oben. Nach tatsächlichen Änderungen ergänzen; keine Zugangsdaten oder unbereinigten Protokolle eintragen.

### 26.12.2026 – ChatGPT – Dokumentation
- Auftrag: Gemeinsame KI-Projektdokumentation einrichten.
- Umfang: Nur neue Markdown-Dateien; ursprüngliche README erhalten.
- Prüfung: GitHub-Dateibaum, Branch, Issues, Kommentare, PRs und Actions-Läufe lesend geprüft. Kein Softwaretest, kein Serverzugriff.
- Offen: Nutzer muss Claude Repositoryzugriff geben bzw. Dokumente bereitstellen; externe V5-Codebasis und Workerstatus verifizieren.
- Referenz: Dieser Dokumentations-Commit.

### Vorlage für weitere Übergaben
- Datum/Uhrzeit (mit Zeitzone), Bearbeiter/KI:
- Auftrag/Issue/PR/Commit:
- Basis-Branch und Revision, Umgebung (lokal/DEV/Release/Produktion):
- Status (offen / in Arbeit / blockiert / erledigt):
- Konkret geänderte Dateien und Entscheidungen:
- Tatsächlich ausgeführte Tests, Ergebnis bzw. nicht getestet:
- Worker-/Queue-Status (Quelle und Zeitpunkt, sonst unbekannt):
- Risiken, offene Fragen, Rollback:
- Nächster Schritt und erforderliche Freigabe:
