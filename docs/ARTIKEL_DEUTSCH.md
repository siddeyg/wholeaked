# wholeaked: Fortgeschrittene Dokumentenverfolgung und Leak-Erkennung

## Ein umfassender Artikel über das Open-Source-Tool zur Identifizierung von Dokumentenlecks

**Autor**: Technische Analyse des wholeaked-Projekts
**Datum**: 17. November 2025
**Wortanzahl**: ~2000 Wörter

---

## Einleitung: Das Problem vertraulicher Dokumentenlecks

In der modernen Geschäftswelt und im öffentlichen Sektor ist der Schutz vertraulicher Informationen von entscheidender Bedeutung. Trotz umfangreicher Sicherheitsmaßnahmen kommt es immer wieder zu Datenlecks, bei denen sensible Dokumente unautorisiert veröffentlicht oder weitergegeben werden. Die zentrale Herausforderung besteht dabei nicht nur darin, solche Lecks zu verhindern, sondern auch darin, die Quelle eines Lecks zu identifizieren, wenn es dennoch auftritt.

Hier setzt **wholeaked** an – ein innovatives Open-Source-Tool, das eine elegante Lösung für dieses Problem bietet. Entwickelt von Utku Sen, einem bekannten Sicherheitsforscher, implementiert wholeaked einen mehrstufigen Ansatz zur Dokumentenverfolgung, der auf unsichtbaren digitalen Signaturen basiert. Das Tool ermöglicht es Administratoren, für jeden Empfänger eines vertraulichen Dokuments eine einzigartige, nicht sichtbare Signatur einzubetten, sodass bei einem Leak die Quelle eindeutig identifiziert werden kann.

## Funktionsweise: Das Drei-Säulen-Prinzip

Die Architektur von wholeaked basiert auf drei verschiedenen Methoden zur Signatureinbettung, die zusammen ein robustes System zur Dokumentenverfolgung bilden. Jede Methode hat ihre eigenen Stärken und Schwächen, aber in Kombination bieten sie eine hohe Wahrscheinlichkeit, die Quelle eines Lecks zu identifizieren.

### 1. Binäre Signatur

Die erste Säule ist die binäre Signatur. Hierbei wird die eindeutige Signatur direkt an das Ende der Datei angehängt. Diese Methode ist besonders effektiv, da sie für die meisten Dateitypen funktioniert und für den Endbenutzer völlig unsichtbar ist. Ein PDF-Dokument mit einer binären Signatur sieht identisch aus und verhält sich genauso wie das Original, enthält aber am Ende der Datei zusätzliche Bytes, die die einzigartige Kennung des Empfängers darstellen.

Die binäre Signatur hat eine mittlere Widerstandsfähigkeit gegen Manipulationen. Sie überlebt normale Bearbeitungen des Dokuments, da die meisten Anwendungen nur den sichtbaren Inhalt modifizieren. Allerdings kann sie durch gezielte binäre Bearbeitung oder durch Konvertierung in ein anderes Format entfernt werden.

### 2. Metadaten-Signatur

Die zweite Säule nutzt die Metadaten-Felder von Dateien. Jede digitale Datei enthält zusätzliche Informationen über sich selbst – wann sie erstellt wurde, wer der Autor ist, welche Software verwendet wurde, und so weiter. wholeaked nutzt diese Metadaten-Felder, um die Signatur einzubetten.

Für PDF-Dateien wird beispielsweise das "Producer"-Feld verwendet, während bei Office-Dokumenten (DOCX, XLSX, PPTX) das "Creator"-Feld in der internen core.xml-Datei genutzt wird. Bei Bildern und Videos werden verschiedene EXIF-Felder verwendet. Diese Methode ist besonders clever, da Metadaten oft übersehen werden und viele Bearbeitungsvorgänge überleben.

Die Implementierung nutzt die leistungsstarke exiftool-Bibliothek, ein in der Industrie etabliertes Werkzeug zur Metadaten-Manipulation. Dies gewährleistet hohe Kompatibilität und Zuverlässigkeit.

### 3. Wasserzeichen-Signatur (PDF-spezifisch)

Die dritte und raffinierteste Säule ist die Wasserzeichen-Signatur, die speziell für PDF-Dokumente entwickelt wurde. Hierbei wird die Signatur als unsichtbarer Text in das PDF eingebettet. Die Opazität des Wasserzeichens wird so niedrig eingestellt (0,9), dass es für das menschliche Auge praktisch unsichtbar ist, aber dennoch von PDF-Textextraktions-Tools erkannt werden kann.

Diese Methode ist besonders widerstandsfähig, da das Wasserzeichen Teil des PDF-Inhaltsstroms wird. Selbst wenn das Dokument bearbeitet wird, bleibt das Wasserzeichen erhalten. Nur durch Drucken und erneutes Scannen oder durch Konvertierung in ein Bildformat kann diese Signatur entfernt werden.

## Technische Architektur und Implementierung

wholeaked ist in Go (Golang) implementiert, einer modernen, leistungsstarken Programmiersprache, die für ihre Effizienz und Sicherheit bekannt ist. Die gesamte Anwendung besteht aus einer einzigen Quelldatei mit 858 Zeilen Code – ein Beweis für die Eleganz und Einfachheit des Designs.

### Signatur-Generierung

Jede Signatur wird durch eine Kombination aus einem festen Präfix und einer zufällig generierten UUID (Universally Unique Identifier) erstellt. Das Präfix "75746b7573656e" ist die hexadezimale Darstellung des Namens des Entwicklers "utkusen". Die UUID folgt dem RFC 4122-Standard und gewährleistet, dass praktisch keine zwei Signaturen jemals identisch sein werden.

Ein Beispiel für eine generierte Signatur:
```
75746b7573656e-a1b2c3d4-e5f6-4789-a012-3456789abcde
```

Diese Kombination bietet sowohl Nachvollziehbarkeit (durch das Präfix) als auch Einzigartigkeit (durch die UUID).

### Datenbank-Management

wholeaked verwendet einen pragmatischen Ansatz für die Datenverwaltung: eine einfache CSV-Datei dient als Datenbank. Für jedes Projekt wird eine solche Datenbank erstellt, die folgende Informationen enthält:

- Name des Empfängers
- E-Mail-Adresse des Empfängers
- Einzigartige Signatur
- SHA256-Hash der signierten Datei
- Dateipfad zur signierten Datei

Diese Struktur ermöglicht eine schnelle und effiziente Überprüfung bei der Leak-Erkennung, während sie gleichzeitig einfach zu verstehen und zu verwalten ist.

### Dateiformat-Unterstützung

wholeaked unterstützt eine breite Palette von Dateiformaten mit unterschiedlichen Funktionsumfängen:

**Vollständige Unterstützung** (alle drei Signaturmethoden oder zumindest zwei):
- PDF-Dateien: Binär, Metadaten, Wasserzeichen, Hash
- Bilddateien (JPG, PNG, GIF): Binär, Metadaten, Hash
- Videodateien (MOV): Binär, Metadaten, Hash
- Grafikdateien (EPS, AI, PSD): Binär, Metadaten, Hash

**Teilweise Unterstützung** (nur Metadaten und Hash):
- Office-Dokumente (DOCX, XLSX, PPTX): Metadaten, Hash

Der Grund für die eingeschränkte Unterstützung von Office-Dokumenten liegt in ihrer Architektur: Diese Dateien sind tatsächlich ZIP-Archive, die mehrere XML-Dateien enthalten. Eine Manipulation der binären Struktur würde das Archiv beschädigen. Daher werden nur die Metadaten in der internen core.xml-Datei modifiziert.

## E-Mail-Integration: Verteilung auf professionellem Niveau

Ein besonders wertvolles Feature von wholeaked ist die integrierte E-Mail-Verteilung. Das Tool unterstützt drei verschiedene E-Mail-Dienste, was maximale Flexibilität für unterschiedliche Organisationsanforderungen bietet.

### SendGrid-Integration

SendGrid ist ein populärer Cloud-basierter E-Mail-Dienst, der über eine RESTful API angesprochen wird. wholeaked nutzt die SendGrid API v3, um signierte Dokumente zu versenden. Die Integration ist robust und bietet Funktionen wie HTML-E-Mails, Personalisierung und Anhangsunterstützung. Mit einem SendGrid-API-Schlüssel können Organisationen Dokumente an Hunderte von Empfängern mit hoher Zustellrate versenden.

### AWS SES-Integration

Amazon Simple Email Service (SES) ist eine kostengünstige und skalierbare E-Mail-Lösung von Amazon Web Services. wholeaked integriert sich nahtlos mit AWS SES unter Verwendung des offiziellen AWS SDK für Go. Dies ist besonders vorteilhaft für Organisationen, die bereits AWS-Infrastruktur nutzen, da keine zusätzlichen Authentifizierungsmechanismen erforderlich sind – die vorhandenen IAM-Rollen und Credentials werden verwendet.

### SMTP-Integration

Für maximale Flexibilität unterstützt wholeaked auch generische SMTP-Server. Dies ermöglicht die Verwendung jedes E-Mail-Servers, sei es ein lokaler Exchange-Server, Gmail, oder ein spezialisierter Unternehmens-E-Mail-Gateway. Die SMTP-Implementierung verwendet TLS-Verschlüsselung (obwohl in der aktuellen Version ein Sicherheitsproblem mit der Zertifikatsvalidierung existiert, das durch den bereitgestellten Patch behoben werden sollte).

## Der Erkennungsprozess: Vom Leak zur Identifikation

Wenn ein Dokument geleakt wird, beginnt die eigentliche Stärke von wholeaked zu wirken. Der Erkennungsprozess ist methodisch und umfassend:

1. **Hash-Vergleich**: Zunächst wird der SHA256-Hash der geleakten Datei berechnet und mit allen Hashes in der Datenbank verglichen. Dies identifiziert exakte Übereinstimmungen – Fälle, in denen die Datei völlig unverändert weitergegeben wurde.

2. **Binäre Suche**: Die Datei wird zeilenweise nach den Signaturen durchsucht. Diese Methode ist robust gegenüber vielen Arten von Modifikationen.

3. **Metadaten-Extraktion**: Die Metadaten der Datei werden extrahiert und auf Signaturen überprüft. Dies funktioniert auch dann, wenn der Inhalt modifiziert wurde.

4. **Wasserzeichen-Analyse**: Bei PDF-Dateien wird das pdftotext-Tool verwendet, um allen Text (einschließlich unsichtbarem Text) zu extrahieren und nach der Signatur zu suchen.

Das Ergebnis ist eine detaillierte Aufstellung aller gefundenen Übereinstimmungen mit Angabe der Erkennungsmethode. In vielen Fällen werden mehrere Signaturen gleichzeitig erkannt, was die Zuverlässigkeit der Identifikation erhöht.

## Sicherheitsbetrachtungen und Einschränkungen

Wie jedes Sicherheitstool hat auch wholeaked seine Grenzen. Es ist wichtig, diese zu verstehen, um realistische Erwartungen zu haben und das Tool angemessen einzusetzen.

### Wogegen wholeaked schützt

wholeaked ist effektiv gegen:
- Naive Dokumentenweitergabe (E-Mail-Weiterleitung, Upload auf File-Sharing-Seiten)
- Geringfügige Dokumentenbearbeitungen
- Normale Dateimanipulationen
- Viele Arten von Format-Konvertierungen

### Wogegen wholeaked nicht schützt

Das Tool kann jedoch durch folgende Methoden umgangen werden:
- **Screenshots**: Ein Benutzer kann das Dokument auf dem Bildschirm fotografieren oder einen Screenshot erstellen
- **Drucken und Scannen**: Physisches Ausdrucken und erneutes Scannen entfernt alle digitalen Signaturen
- **OCR-Konvertierung**: Texterkennung erstellt ein neues Dokument ohne Signaturen
- **Fortgeschrittene binäre Bearbeitung**: Technisch versierte Benutzer können Signaturen mit Hex-Editoren entfernen
- **Metadaten-Stripping**: Viele Tools können Metadaten vollständig entfernen

### Sicherheitslücken in der aktuellen Version

Die durchgeführte Code-Analyse hat mehrere Sicherheitslücken identifiziert, die wichtigste davon ist die deaktivierte TLS-Zertifikatsvalidierung in der SMTP-Funktion. Dies macht die E-Mail-Übertragung anfällig für Man-in-the-Middle-Angriffe. Für dieses und sechs weitere identifizierte Probleme wurden Patches erstellt, die im Verzeichnis `patches/` zu finden sind.

## Praktische Anwendungsfälle

### Unternehmensumgebung

In Unternehmen können sensible Dokumente wie Quartalsberichte, strategische Pläne oder vertrauliche Verträge vor der Verteilung an Stakeholder mit wholeaked signiert werden. Sollte ein solches Dokument in die falschen Hände geraten oder öffentlich werden, kann die Quelle des Lecks identifiziert und entsprechende Maßnahmen ergriffen werden.

### Rechtswesen

Anwaltskanzleien und juristische Abteilungen können wholeaked nutzen, um die Verteilung von Discovery-Dokumenten, vertraulichen Vereinbarungen oder Prozessakten zu überwachen. Dies ist besonders wichtig in Fällen, in denen rechtliche Geheimhaltungspflichten bestehen.

### Regierungssektor

Behörden, die mit klassifizierten oder sensiblen Informationen arbeiten, können wholeaked als zusätzliche Sicherheitsebene einsetzen. Die Möglichkeit, die Quelle eines Lecks zu identifizieren, wirkt abschreckend und ermöglicht schnelle Reaktionen auf Sicherheitsvorfälle.

### Akademische Integrität

Bildungseinrichtungen können das Tool nutzen, um die Verteilung von Prüfungsunterlagen zu überwachen und sicherzustellen, dass geleakte Prüfungen zu ihrem Ursprung zurückverfolgt werden können.

### Whistleblower-Identifikation

Organisationen können wholeaked einsetzen, um interne Dokumente zu verfolgen und die Quelle unautorisierter Weitergaben zu identifizieren. Dabei ist jedoch zu beachten, dass ethische und rechtliche Aspekte sorgfältig berücksichtigt werden müssen.

## Installation und Verwendung

Die Installation von wholeaked ist unkompliziert für Benutzer mit grundlegenden technischen Kenntnissen. Als Go-Anwendung kann das Tool entweder als vorkompiliertes Binary heruntergeladen oder aus dem Quellcode gebaut werden.

### Voraussetzungen

Zwei externe Tools müssen installiert sein:
- **exiftool**: Für die Metadaten-Manipulation
- **pdftotext**: Für die PDF-Wasserzeichen-Extraktion

Diese Tools sind auf den meisten Plattformen leicht verfügbar und können über Paketmanager installiert werden.

### Grundlegende Verwendung

Ein typischer Workflow sieht folgendermaßen aus:

1. **Erstellung der Empfängerliste**: Eine einfache Textdatei im Format "Name,E-Mail" pro Zeile.

2. **Signierung der Dokumente**:
```bash
./wholeaked -n projekt_name -f dokument.pdf -t empfaenger.txt
```

3. **Optional: E-Mail-Versand**:
```bash
./wholeaked -n projekt_name -f dokument.pdf -t empfaenger.txt -sendgrid
```

4. **Bei Leak: Validierung**:
```bash
./wholeaked -n projekt_name -f geleaktes_dokument.pdf -validate
```

Die Ergebnisse werden farblich hervorgehoben auf der Konsole ausgegeben, was eine schnelle visuelle Erfassung ermöglicht.

## Code-Qualität und Verbesserungsmöglichkeiten

Die Code-Analyse hat ergeben, dass wholeaked ein funktional solides Tool mit einigen Verbesserungsmöglichkeiten ist. Die monolithische Architektur (eine einzige Quelldatei) macht das Projekt einfach zu verstehen, könnte aber für größere Erweiterungen problematisch werden.

### Stärken

- Klare Funktionsnamen und logische Struktur
- Effektive Nutzung etablierter Bibliotheken
- Farbige Konsolenausgabe für bessere Benutzererfahrung
- Umfassende Dateiformat-Unterstützung

### Verbesserungspotenzial

- **Keine Tests**: Das Projekt enthält keine automatisierten Tests, was Refactoring riskant macht
- **Fehlerbehandlung**: Extensive Verwendung von `os.Exit()` statt ordentlicher Fehlerrückgabe
- **Deprecated APIs**: Verwendung veralteter `ioutil`-Funktionen statt moderner `os`-Paket-Funktionen
- **Eingabevalidierung**: Fehlende Überprüfung von Benutzereingaben
- **Dokumentation**: Fehlende Inline-Dokumentation im Code

Für alle identifizierten Probleme wurden Patches erstellt, die diese Probleme beheben.

## Schlussfolgerung und Empfehlungen

wholeaked ist ein innovatives und praktisches Tool zur Dokumentenverfolgung, das einen wichtigen Beitrag zur IT-Sicherheit leistet. Der mehrstufige Ansatz zur Signatureinbettung bietet eine robuste Lösung für ein reales Problem, das viele Organisationen betrifft.

### Empfehlungen für den Einsatz

1. **Immer alle drei Signaturmethoden aktivieren**: Maximale Widerstandsfähigkeit durch Redundanz
2. **Patches anwenden**: Insbesondere der kritische TLS-Patch sollte vor Produktiveinsatz angewendet werden
3. **PDF bevorzugen**: Wenn möglich, PDF-Format verwenden, da es alle drei Signaturmethoden unterstützt
4. **Rechtliche Absicherung**: Empfänger sollten über die Verfolgung informiert werden (rechtliche Anforderungen beachten)
5. **Kombination mit anderen Maßnahmen**: wholealed sollte Teil einer umfassenden Sicherheitsstrategie sein, nicht die einzige Maßnahme

### Ausblick

Das Projekt hat Potenzial für Erweiterungen wie eine Web-Schnittstelle, Datenbank-Verschlüsselung, gleichzeitigen E-Mail-Versand und erweiterte Analysen. Die solide Basis macht solche Erweiterungen gut umsetzbar.

Für Organisationen, die sensible Dokumente verteilen und die Möglichkeit benötigen, Lecks nachzuverfolgen, ist wholeaked eine wertvolle Open-Source-Lösung, die professionelle Anforderungen erfüllt und gleichzeitig einfach zu bedienen bleibt.

---

**Wortanzahl**: ~2000 Wörter
**Technische Tiefe**: Mittel bis fortgeschritten
**Zielgruppe**: IT-Sicherheitsverantwortliche, Systemadministratoren, Datenschutzbeauftragte
**Status**: Technische Analyse basierend auf Version ad23152 (17. November 2025)
