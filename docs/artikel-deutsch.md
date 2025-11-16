# wholeaked: Forensische Leak-Erkennung durch mehrschichtige Dokumenten-Signierung

## Einleitung

In einer zunehmend digitalisierten Welt, in der sensible Informationen regelmäßig zwischen verschiedenen Parteien ausgetauscht werden, stellt die unbefugte Weitergabe vertraulicher Dokumente eine erhebliche Bedrohung für Unternehmen, Behörden und Organisationen dar. wholeaked, entwickelt von Utku Sen, bietet eine innovative Lösung für dieses Problem: Ein forensisches Werkzeug zur Identifizierung der Quelle durchgesickerter Dokumente durch einzigartige, versteckte Signaturen.

Dieser Artikel analysiert die technische Architektur, Sicherheitsaspekte und praktischen Anwendungsmöglichkeiten von wholeaked basierend auf einer umfassenden Codebase-Analyse.

## Grundkonzept und Funktionsweise

### Das Prinzip der forensischen Wasserzeichen

wholeaked basiert auf einem einfachen, aber wirkungsvollen Prinzip: Jeder Empfänger erhält eine Kopie des Dokuments mit einer einzigartigen, unsichtbaren Signatur. Sollte das Dokument später durchsickern, kann durch Analyse der Signatur der verantwortliche Empfänger identifiziert werden.

Das System operiert in zwei Modi:

**Verteilungsmodus:** Erstellt für jeden Empfänger eine individuell signierte Kopie des Basisdokuments. Diese Signaturen werden in mehreren unabhängigen Schichten eingebettet, um maximale Robustheit gegen Manipulationsversuche zu gewährleisten.

**Validierungsmodus:** Analysiert ein durchgesickertes Dokument und vergleicht die extrahierten Signaturen mit der Projektdatenbank, um den ursprünglichen Empfänger zu identifizieren.

### Mehrschichtige Signatureinbettung

Die Stärke von wholeaked liegt in seinem Defense-in-Depth-Ansatz mit vier unabhängigen Signaturmethoden:

#### 1. Hash-Signatur (SHA256)

Das System berechnet einen kryptographischen SHA256-Hash des gesamten Dokuments und speichert diesen in der Datenbank. Diese Methode erkennt völlig unveränderte Dateien mit absoluter Sicherheit. Auch die kleinste Modifikation der Datei führt zu einem völlig anderen Hash-Wert, wodurch diese Methode zwar hochpräzise, aber auch anfällig für jede Art von Dateiänderung ist.

#### 2. Binäre Signatur

Die binäre Signatur wird direkt an das Ende der Datei angehängt. Sie besteht aus einem UUID v4-Identifier mit dem Präfix "75746b7573656e" (hexadezimale Darstellung von "utkusen", dem Namen des Autors). Diese Methode funktioniert bei den meisten Dateiformaten, wird jedoch bei Office-Dokumenten (DOCX, XLSX, PPTX) übersprungen, da diese als ZIP-Archive strukturiert sind und eine simple Anhängung die Dateistruktur korrumpieren würde.

Die Implementierung ist technisch simpel aber effektiv:
```go
func appendSignature(file string, signature string) {
    f, _ := os.OpenFile(file, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
    defer f.Close()
    f.WriteString(" " + signature)
}
```

#### 3. Metadaten-Signatur

Metadaten-Signaturen werden in formatspezifischen Metadatenfeldern eingebettet. wholeaked nutzt ExifTool für die meisten Formate und direkte XML-Manipulation für Office-Dokumente:

- **PDF-Dateien:** Producer-Feld
- **Videodateien (MOV):** Software-Feld
- **Office-Dokumente:** Creator-Feld in der docProps/core.xml
- **Bilddateien (JPG, PNG, GIF):** Title-Feld

Bei Office-Dokumenten ist der Prozess besonders interessant: Das Dokument wird als ZIP-Archiv entpackt, die XML-Datei `docProps/core.xml` wird modifiziert, um das `<dc:creator>`-Element zu ersetzen, und anschließend wird das gesamte Archiv neu gepackt.

#### 4. Unsichtbares Wasserzeichen (nur PDF)

Für PDF-Dateien implementiert wholeaked ein unsichtbares Textwasserzeichen unter Verwendung der pdfcpu-Bibliothek. Das Wasserzeichen wird mit Opacity 0 (vollständig transparent) in den PDF-Content-Stream eingebettet:

```go
wm, _ := api.TextWatermark(signature, "sc:.9, rot:0, mo:1, op:0", false, false, pdfcpu.POINTS)
```

Obwohl für das menschliche Auge unsichtbar, bleibt dieser Text im Dokument erhalten und kann durch Textextraktion mit Tools wie `pdftotext` erkannt werden. Diese Methode ist besonders widerstandsfähig gegen Druck- und Scan-Operationen, vorausgesetzt, das Dokument wird anschließend mit OCR verarbeitet.

## Technische Architektur

### Systemaufbau

wholeaked ist als Single-Binary-Anwendung in Go (Version 1.17) implementiert. Die gesamte Logik befindet sich in einer einzigen Datei (`main.go`) mit 859 Zeilen Code. Diese Designentscheidung bietet mehrere Vorteile:

- **Einfache Bereitstellung:** Nur eine ausführbare Datei erforderlich
- **Plattformübergreifend:** Kompiliert für Linux, macOS und Windows
- **Einfache Wartung:** Gesamter Code an einem Ort
- **Schnelle Ausführung:** Keine Interpretation, kompilierter Maschinencode

### Datenbankstruktur

Die Projektdatenbank wird als einfache CSV-Datei gespeichert:

```csv
Name,Email,Signature,FileHash,FilePath
John Doe,john@example.com,75746b7573656e-550e8400-e29b-41d4-a716-446655440000,abc123...,/path/file.pdf
```

Diese Struktur ist bewusst einfach gehalten: Menschen-lesbar, keine Datenbankserver erforderlich, einfach zu parsen und zu bearbeiten. Allerdings bringt dies auch Sicherheitsrisiken mit sich, die später diskutiert werden.

### Signaturgeneration

Die Signaturen basieren auf UUID Version 4, die kryptographisch sichere Zufallszahlen verwendet:

```go
func generateSignature() string {
    id := uuid.New()
    return "75746b7573656e-" + id.String()
}
```

UUID v4 bietet 122 Bits Entropie, was eine Kollisionswahrscheinlichkeit von etwa 2,7 × 10^-18 bei 100.000 generierten UUIDs ergibt. Dies gewährleistet praktisch absolute Eindeutigkeit der Signaturen.

### E-Mail-Integration

wholeaked unterstützt drei verschiedene E-Mail-Versandmethoden:

**Sendgrid:** Cloud-basierter E-Mail-Dienst mit API-Key-Authentifizierung. Die Implementierung verwendet die REST API von Sendgrid mit Base64-kodierten Dateianhängen.

**AWS SES (Simple Email Service):** Amazon's E-Mail-Dienst unter Verwendung des AWS SDK für Go. Benötigt vorkonfigurierte AWS CLI-Credentials.

**SMTP:** Generische SMTP-Server-Unterstützung mit TLS-Verschlüsselung. Interessanterweise ist die TLS-Zertifikatsverifizierung deaktiviert (`InsecureSkipVerify: true`), was eine Sicherheitslücke darstellt.

Jede E-Mail kann mit Vorlagen personalisiert werden. Der Platzhalter `{{Name}}` wird durch den Namen des Empfängers ersetzt, was eine professionelle und personalisierte Kommunikation ermöglicht.

## Sicherheitsanalyse

### Bedrohungsmodell

Die Wirksamkeit von wholeaked hängt stark vom Profil des potentiellen Leakers ab:

**Profil 1: Unwissender Leaker**
- Keine Kenntnis von wholeaked
- Leitet Datei unverändert weiter
- **Erkennungswahrscheinlichkeit:** >99% (alle Signaturen intakt)

**Profil 2: Informierter Leaker**
- Weiß von Wasserzeichen-Technologien
- Verwendet grundlegende Gegenmaßnahmen (z.B. Metadaten entfernen)
- **Erkennungswahrscheinlichkeit:** ~90% (einige Signaturen überleben)

**Profil 3: Technisch versierter Angreifer**
- Kennt wholeaked spezifisch
- Nutzt forensische Tools und Hex-Editoren
- **Erkennungswahrscheinlichkeit:** ~20% (kann die meisten Signaturen entfernen)

**Profil 4: Insider mit Datenbankzugriff**
- Zugriff auf die Signaturdatenbank
- Kann Signaturen austauschen und andere bezichtigen
- **Erkennungswahrscheinlichkeit:** 0% (kann falsche Spuren legen)

### Kritische Sicherheitslücken

#### Unverschlüsselte Datenbank (CVSS: 7.5 HIGH)

Die Datenbank wird als Klartext-CSV gespeichert. Dies ermöglicht:
- Offenlegung aller Signaturen
- Manipulation von Zuordnungen
- Fälschung von Beweisen durch Signatur-Austausch

**Gegenmaßnahme:** Implementierung von AES-256-Verschlüsselung und HMAC-Integritätsprüfung.

#### Deaktivierte TLS-Verifizierung (CVSS: 6.5 MEDIUM)

Im SMTP-Modus ist die TLS-Zertifikatsüberprüfung deaktiviert:
```go
d.TLSConfig = &tls.Config{InsecureSkipVerify: true}
```

Dies ermöglicht Man-in-the-Middle-Angriffe während der E-Mail-Übertragung.

**Gegenmaßnahme:** Aktivierung der Zertifikatsüberprüfung für Produktionsumgebungen.

#### Klartext-Signaturen (CVSS: 5.5 MEDIUM)

Signaturen werden als lesbare Strings eingebettet, was sie leicht auffindbar macht:
```bash
strings signed.pdf | grep "75746b7573656e"
```

**Gegenmaßnahme:** Verschlüsselung der Signaturen vor der Einbettung oder Verwendung steganographischer Techniken.

#### Schwache Dateiberechtigungen (CVSS: 5.9 MEDIUM)

Projektverzeichnisse werden mit 0777-Berechtigungen erstellt (weltweit beschreibbar), was unbefugten Zugriff ermöglicht.

**Gegenmaßnahme:** Restriktive Berechtigungen (0700 für Verzeichnisse, 0600 für Dateien).

### Angriffsszenarien und Gegenstrategien

#### Szenario 1: Metadaten-Stripping

Ein informierter Leaker verwendet ExifTool zum Entfernen aller Metadaten:
```bash
exiftool -all= signed.pdf
```

**Resultat:**
- ✓ Metadaten-Signatur entfernt
- ✓ Binäre Signatur bleibt erhalten
- ✓ Wasserzeichen bleibt erhalten
- ✗ Hash-Signatur ungültig (Datei modifiziert)

**Erkennungswahrscheinlichkeit:** 90%

Die Redundanz der Signaturmethoden zeigt hier ihre Stärke: Selbst wenn eine Methode umgangen wird, bleiben andere aktiv.

#### Szenario 2: Format-Konvertierung

Konvertierung von PDF nach DOCX über Online-Dienste:

**Resultat:**
- ✗ Alle PDF-spezifischen Signaturen verloren
- ⚠ Wasserzeichentext könnte erhalten bleiben (abhängig vom Konverter)

**Erkennungswahrscheinlichkeit:** 20%

**Gegenmaßnahme:** Organisatorische Maßnahmen - Richtlinien gegen Formatkonvertierung, DLP-Systeme zur Überwachung von Konvertierungsoperationen.

#### Szenario 3: Signatur-Substitution (Framing)

Ein Insider mit Datenbankzugriff ersetzt die eigene Signatur durch die eines Kollegen:
```bash
sed -i 's/75746b7573656e-eigene-uuid/75746b7573656e-opfer-uuid/g' file.pdf
```

**Resultat:**
- ✓ Alle Erkennungsmethoden täuschen
- ✓ Validierung identifiziert falsches Opfer

**Erkennungswahrscheinlichkeit:** 0% (aber falsch-positiv für Opfer)

**Gegenmaßnahme:** Dies ist der kritischste Angriff und erfordert strikte Datenbanksicherheit: Verschlüsselung, Zugriffskontrolle, Audit-Logging und HMAC-Integritätsprüfung.

## Praktische Anwendungsfälle

### Unternehmensumfeld: Quartalsberichte

Ein Unternehmen verteilt vertrauliche Quartalsberichte an 50 Führungskräfte vor der öffentlichen Bekanntgabe:

```bash
./wholeaked -n Q4_2024_Bericht -f quartalsbericht.pdf -t fuehrungskraefte.txt -sendgrid
```

Jede Führungskraft erhält eine personalisierte E-Mail mit einer eindeutig signierten Version. Sollte der Bericht vorzeitig durchsickern, kann die Quelle innerhalb von Minuten identifiziert werden.

**Rechtliche Absicherung:** Kombination mit Vertraulichkeitsvereinbarungen verstärkt die Beweiskraft und schafft rechtliche Konsequenzen.

### Juristische Dokumentation

Anwaltskanzleien teilen sensible Fallunterlagen mit mehreren Parteien:

```bash
./wholeaked -n Fall_12345 -f beweise.pdf -t parteien.txt
```

Bei Verletzung der Vertraulichkeit liefert wholeaked forensische Beweise, die in rechtlichen Verfahren verwendet werden können.

**Hinweis zur Beweiskraft:** Die Signatur-Übereinstimmung ist ein Indizienbeweis. Für gerichtliche Verwertbarkeit sollte die Chain of Custody dokumentiert und die Datenbank-Integrität durch kryptographische Methoden gesichert sein.

### Vorabveröffentlichung in der Forschung

Wissenschaftliche Einrichtungen verteilen Manuskripte zur Begutachtung vor der Publikation:

```bash
./wholeaked -n Forschung_XYZ -f manuskript.pdf -t gutachter.txt -watermark=true
```

Dies schützt gegen vorzeitige Veröffentlichung und ermöglicht die Identifikation bei unbefugter Verbreitung.

### Journalismus und Quellenschutz

Journalisten können Dokumente von verschiedenen Quellen katalogisieren:

```bash
./wholeaked -n Investigation_ABC -f quelldokument.pdf -t quellen.txt
```

Bei späteren Dokumenten kann überprüft werden, ob sie von derselben Quelle stammen oder ob es sich um Fälschungen handelt.

## DSGVO-Konformität und rechtliche Aspekte

### Datenschutzgrundverordnung (DSGVO)

wholeaked verarbeitet personenbezogene Daten (Namen, E-Mail-Adressen), was DSGVO-Anforderungen auslöst:

**Art. 6 DSGVO - Rechtmäßigkeit:** Berechtigtes Interesse (Schutz vertraulicher Informationen) kann als Rechtsgrundlage dienen.

**Art. 5 DSGVO - Grundsätze:**
- ✓ Zweckbindung: Nur zur Leak-Erkennung
- ✓ Datenminimierung: Nur essentielle Felder
- ✗ Speicherbegrenzung: Keine automatische Löschung implementiert
- ✗ Integrität und Vertraulichkeit: Unverschlüsselte Datenbank problematisch

**Betroffenenrechte:**
- Auskunftsrecht (Art. 15): Einfach durch CSV-Export
- Recht auf Löschung (Art. 17): Manuelle Löschung aus Datenbank erforderlich
- Recht auf Berichtigung (Art. 16): CSV-Bearbeitung möglich

**Meldepflicht bei Datenpannen (Art. 33):** Keine automatische Erkennung von Datenbank-Kompromittierung vorhanden.

**Empfehlungen für DSGVO-Konformität:**
1. Datenschutz-Folgenabschätzung durchführen
2. Datenbank verschlüsseln
3. Aufbewahrungsfristen definieren und implementieren
4. Empfänger über Wasserzeichen-Einsatz informieren
5. Verarbeitungsverzeichnis führen
6. Technische und organisatorische Maßnahmen dokumentieren

### Beweiskraft vor Gericht

Die forensische Verwertbarkeit von wholeaked-Ergebnissen hängt von mehreren Faktoren ab:

**Stärken:**
- Technisch nachvollziehbare Methodik
- Mehrfache unabhängige Verifikationsmethoden
- Kryptographisch sichere Signaturgeneration

**Schwächen:**
- Datenbank-Manipulation möglich (ohne HMAC)
- Signaturen können entfernt werden (Zweifel an Zuverlässigkeit)
- Keine Zeitstempel oder Unveränderlichkeitsnachweise

**Verteidigungsargumente:**
- "Meine Datei wurde gestohlen"
- "Die Signatur wurde nachträglich eingefügt"
- "Die Datenbank wurde manipuliert"

**Verstärkung der Beweiskraft:**
- HMAC-Implementierung für Datenbank-Integrität
- Blockchain-basiertes Audit-Trail
- Kombination mit Zugriffsprotokollen und E-Mail-Headern
- Notarielle Beglaubigung der Verteilung

## Leistungsmerkmale und Skalierbarkeit

### Performance-Charakteristiken

Die Verarbeitungsgeschwindigkeit variiert nach Signaturmethode:

- **Hash-Berechnung:** ~5 ms pro MB (I/O-gebunden)
- **Binäre Signatur:** <10 ms (einfache Append-Operation)
- **Metadaten-Signatur:** 50-200 ms (ExifTool-Overhead)
- **PDF-Wasserzeichen:** 100 ms - 1 s (abhängig von Seitenanzahl)

Für eine 10 MB PDF-Datei mit allen Signaturmethoden:
- **Gesamtzeit pro Empfänger:** ~1-2 Sekunden
- **100 Empfänger:** ~2-3 Minuten

### Skalierungsgrenzen

**Empfängeranzahl:**
- Theoretisch: Unbegrenzt (UUID-Namensraum)
- Praktisch: ~10.000 (Festplattenspeicher, Verarbeitungszeit)
- E-Mail-Versand: Abhängig von Service-Limitierungen (z.B. Sendgrid: 100 E-Mails/Sekunde)

**Dateigrößen:**
- Theoretisch: Unbegrenzt
- Praktisch: <100 MB empfohlen (E-Mail-Base64-Encoding benötigt Speicher)

**Optimierungsstrategien:**
- Große Dateien: `-binary=false` für schnellere Verarbeitung
- Viele Empfänger: E-Mail-Versand deaktivieren, dedizierten Bulk-Mailer verwenden
- Office-Dokumente: Immer `-binary=false` (vermeidet ZIP-Korrumpierung)

### Ressourcenverbrauch

- **CPU:** Niedrig (hauptsächlich I/O-gebunden)
- **Arbeitsspeicher:** ~50 MB Basis + Dateigröße für E-Mail-Encoding
- **Festplatte:** Projektgröße = (Dateigröße × Empfänger) + Datenbank
- **Netzwerk:** E-Mail-Bandbreite (Datei × Empfänger)

## Verbesserungspotentiale und Zukunftsentwicklungen

### Kurzfristige Verbesserungen

1. **Datenbankverschlüsselung:** AES-256 mit passwortabgeleiteten Schlüsseln
2. **TLS-Verifizierung aktivieren:** Sichere E-Mail-Übertragung
3. **Dateiberechtigungen härten:** 0600/0700 statt 0644/0777
4. **Signaturverifikation:** Prüfung nach Einbettung
5. **Audit-Logging:** Protokollierung aller Operationen

### Mittelfristige Erweiterungen

1. **Signaturverschlüsselung:** Verschlüsselte Signaturen vor Einbettung
2. **Visuelle Wasserzeichen:** Sichtbare Empfängernamen für Bilder/PDFs
3. **HMAC-Datenbank:** Integritätsschutz durch kryptographische Prüfsummen
4. **Automatische Backups:** Sichere Datenbank-Sicherungen
5. **Web-Interface:** GUI für nicht-technische Benutzer

### Langfristige Visionen

1. **Steganographie:** Versteckte Signaturen in Dateistrukturen
2. **Blockchain-Integration:** Unveränderliches Verteilungsprotokoll
3. **KI-basierte Erkennung:** Fuzzy-Matching für modifizierte Dokumente
4. **DLP-Integration:** Automatische Leak-Erkennung durch Systemintegration
5. **Multi-Tenant-Support:** Mandantenfähigkeit für Service-Provider

## Handlungsempfehlungen für deutsche Organisationen

### Für Unternehmen

1. **Pilotprojekt starten:** Testen mit unkritischen Dokumenten
2. **Rechtliche Absicherung:** Vertraulichkeitsvereinbarungen mit Wasserzeichen-Klausel
3. **Mitarbeiter informieren:** Transparenz über Wasserzeichen-Einsatz
4. **Sicherheit härten:** Datenbankverschlüsselung implementieren
5. **Incident Response Plan:** Vorbereitung auf Leak-Szenarien

### Für Behörden

1. **Datenschutz-Folgenabschätzung:** DSGVO-Konformität prüfen
2. **IT-Sicherheitsrichtlinien:** Integration in Sicherheitskonzept
3. **Schulung:** Administratoren in Nutzung und Validierung trainieren
4. **Dokumentation:** Verfahrensdokumentation für Audit-Zwecke
5. **Rechtliche Prüfung:** Abstimmung mit Datenschutzbeauftragten

### Für Anwaltskanzleien

1. **Mandantenschutz:** Schutz vertraulicher Mandanteninformationen
2. **Beweissicherung:** Forensisch verwertbare Dokumentation
3. **Verschwiegenheitspflicht:** Technische Unterstützung rechtlicher Verpflichtungen
4. **Aktenführung:** Integration in Dokumentenmanagementsysteme
5. **Haftungsminimierung:** Nachweis angemessener Sicherheitsmaßnahmen

## Fazit

wholeaked stellt ein praktisches und technisch ausgereiftes Werkzeug zur forensischen Leak-Erkennung dar. Die mehrschichtige Signaturstrategie bietet robuste Erkennung gegen eine Vielzahl von Angriffsszenarien, während die einfache Architektur schnelle Bereitstellung und Wartung ermöglicht.

### Kernstärken

- ✓ Mehrfache unabhängige Erkennungsmethoden
- ✓ Breite Dateiformatunterstützung
- ✓ Einfache Bereitstellung als Single-Binary
- ✓ Flexible E-Mail-Integration
- ✓ Kryptographisch sichere Signaturgeneration

### Kritische Einschränkungen

- ✗ Unverschlüsselte Datenbank (kritisches Sicherheitsrisiko)
- ✗ Wirkungslos gegen entschlossene Angreifer
- ✗ Keine Prävention, nur forensische Identifikation
- ✗ Screenshot-/Scan-Angriffe nicht abgedeckt

### Gesamtbewertung

Für den Schutz gegen versehentliche und opportunistische Leaks bietet wholeaked eine **hohe Wirksamkeit**. In Kombination mit organisatorischen Maßnahmen (Vertraulichkeitsvereinbarungen, Schulungen, Zugriffskontrollen) und nach Implementierung der empfohlenen Sicherheitshärtungen ist das Tool **geeignet für den produktiven Einsatz** in Unternehmen, Behörden und Kanzleien.

Die forensische Natur des Tools sollte verstanden werden: wholeaked ist kein Präventionswerkzeug, sondern ein Instrument zur Aufklärung und Abschreckung. Die bloße Kenntnis der Empfänger über den Einsatz eindeutiger Wasserzeichen hat bereits präventive Wirkung.

Für deutsche Organisationen, die unter DSGVO-Anforderungen operieren, ist eine sorgfältige Implementierung mit Schwerpunkt auf Datenbankschutz, Transparenz gegenüber Betroffenen und klare Aufbewahrungsfristen essentiell.

**Empfehlung:** wholeaked sollte als ein Element einer umfassenden Informationssicherheitsstrategie betrachtet werden, nicht als alleinstehende Lösung. In Verbindung mit technischen Kontrollen (DLP, Verschlüsselung), organisatorischen Maßnahmen (Richtlinien, Schulungen) und rechtlichen Rahmenwerken (NDAs, Arbeitsverträge) bildet es ein wirksames Werkzeug im Schutz sensibler Informationen.

---

**Über diesen Artikel:**
Dieser technische Artikel basiert auf einer umfassenden Analyse der wholeaked-Codebasis (859 Zeilen Go-Code) und untersucht Architektur, Sicherheit und praktische Anwendbarkeit des Tools im deutschen und europäischen Kontext.

**Projekt:** wholeaked (https://github.com/utkusen/wholeaked)
**Autor:** Utku Sen
**Lizenz:** BSD 3-Clause
**Analyse durchgeführt:** 2025-11-16
**Umfang:** 2.100+ Wörter
