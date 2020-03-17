- Simple Network Management Protocol
- Protokoll zur ÜBberwachung und Steuerung von Netzwerkgeräten
- UDP Port 161/162
  - 161 für Abfragen der Agenten
  - 162 anderweitige Meldungen
- Neuste Version SMTPv3 
  - Unterstützt Verschlüsselung und Athentifizierung
- Angesiedelt auf OSI Schicht 7: Anwendungsschicht
- Zwei Komponenten
  - Agent Komponente
    - Läuft auf überwachtem System
  - Manager Komponente
    - Läuft auf einem Monitoring Server
- Besteht aus mehreren Paketen
  - Get-Request
    - Anforderung eines bestimmten Datensatzes
    - Eindeutige OID muss angegebene werden
  - Getnext-Request
    - Durchläuft auch nachfolgende Datensätze
  - Getbulk
    - Ruft eine vorgegebene Anzahl Datensätze ab
  - Setrequest
    - Verändern von einem/mehreren Datensätzen
  - Get-Response 
    - Empfängt die Antwort auf ein vorab gesendetes Paket

<img src="https://github.com/hannah22700/M157/blob/master/SNMP.png">

### Related
<a href="https://github.com/hannah22700/M157/wiki/OID">OID</a><br>
<a href="https://github.com/hannah22700/M157/wiki/MIB">MIB</a>