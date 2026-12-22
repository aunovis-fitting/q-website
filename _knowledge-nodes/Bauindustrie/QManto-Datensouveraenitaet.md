# Q!Manto – Datenschutz und Souveränität als Grundprinzip

*Quelle: `QManto-Datensouveränität.pptx`*

## Q!Manto

![Q!Manto Produktlogo](images/datensouveraenitaet-qmanto-logo.png)

**Datenschutz und Souveränität als Grundprinzip**

Nadine Müller · AUNOVIS GmbH

> **Sprechernotiz:** Gemeinsame Sitzung mit der Datenschutzbeauftragten der Universität Basel zum geplanten Einsatz von Q!Manto im Bauprojekt Kunde.
>
> Ausgangslage: Der Nutzen von Q!Manto ist bekannt und wurde über Stokar + Partner bereits vorgestellt. Im Mittelpunkt steht deshalb nicht das Produkt, sondern die Frage, was mit den Daten geschieht.

## Drei Dinge, die Q!Manto ausmachen.

*AUF EINEN BLICK*

Nicht möglichst viele Antworten sind entscheidend, sondern belastbare.

### 1 – Belegbare Antworten statt Blackbox-KI

Jede Aussage nennt Dokument, Fassung und Fundstelle. Ohne belegbare Grundlage wird keine Antwort erzeugt.

### 2 – Hohe und kontrollierte Antwortqualität

Fassungen, Vorrangregeln und Projektlogik werden berücksichtigt. Die Qualität wird am Fragenkatalog gemessen und bleibt stabil.

### 3 – Cloud-Betrieb und KI-Anbieter in der EU

Eigene Instanz bei Hetzner in der EU, Sprachmodell von Mistral aus der EU, kein US-Anbieter in der Kette. Ablagen werden angebunden, nicht verschoben.

> **Sprechernotiz:** Diese Folie ist die Botschaft, die folgenden neun Gründe sind der Beweis dafür. Bei Baukunden mit dem Untertitel einsteigen: In komplexen Projekten zählen belastbare Antworten, nicht viele.

## Vier Leitfragen.

*ZIEL DER SITZUNG · EIN ROTER FADEN*

Grundlage ist der geplante Einsatz von Q!Manto im Bauprojekt. Diese vier Fragen führen durch die Sitzung.

| # | Leitfrage | Inhalt |
|---|---|---|
| 1 | **Was passiert mit den Daten?** | Speicherorte, Verarbeitungsschritte und eingesetzte Modelle |
| 2 | **Wer hat Zugriff auf was?** | Projektteam, AUNOVIS, Hetzner und Mistral |
| 3 | **Was passiert am Ende?** | Aufbewahrung, Löschfristen und Vertragsende |
| 4 | **Welcher Rahmen gilt?** | Schweizer Recht, EU-Rechtsakte und Nachweise |

> **Sprechernotiz:** Kernaussage: Die Präsentation folgt dem Weg der Daten von der Projektablage bis zur Löschung. Drei Leitfragen ziehen sich durch alle Folien.
>
> Bezug: Q!Manto ist bereits in einem großen Schweizer Spitalbauprojekt im täglichen Einsatz. Für das Bauprojekt Kunde ist derselbe Aufbau vorgesehen.

## Vier Parteien, klare Aufgaben.

*ÜBERBLICK · DIE BETEILIGTEN*

| Partei | Rolle | Aufgabe |
|---|---|---|
| **Kunde** | Bauprojekt | Entscheidet über Zweck, Nutzung und gibt Zugriffe frei.<br>Nutzer stellen Fragen und erhalten Antworten. |
| **AUNOVIS GmbH** | Betreiber von Q!Manto | Richtet das System ein, betreut den Betrieb und sichert die Antwortqualität. Einziger Vertrags-/ und Ansprechpartner für den Kunden. |
| **Hetzner Online GmbH** | Rechenzentrum in der EU | Stellt Server und Speicher bereit. Dort liegen Dokumente, Datenbank und Chats. |
| **Mistral AI** | Sprachmodell aus der EU | Formuliert auf Anfrage die Antwort aus den gefundenen Textabschnitten. Keine Speicherung von Inhalten. |

> **Sprechernotiz:** Zugang nur für Personen, die auf Projektseite freigeschaltet werden. Anmeldung mit Zwei-Faktor-Authentifizierung (MFA). Q!Manto erweitert den Kreis nicht: Alle Nutzer sehen denselben Bestand wie bisher.
>
> Kleines Projekt- und Supportteam, zur Verschwiegenheit verpflichtet. Zugriff für Support und Qualitätssicherung. Kopie für die initiale Qualitätsprüfung in geschütztem internen Bereich, Löschung spätestens drei Monate nach Go-Live.
>
> Betreibt Server und Speicher, verarbeitet keine Inhalte. Daten sind pro Kunde getrennt abgelegt. Die Rechenleistung für die lokalen Modelle wird geteilt, ohne dass Inhalte gespeichert werden.
>
> Verarbeitet die Ausschnitte nur maschinell, um die Antwort zu formulieren. Danach wird nichts gespeichert, also gibt es dort auch nichts, worauf jemand zugreifen könnte.
>
> Kernaussage: An der Verarbeitung sind vier Parteien beteiligt. Dieses Bild taucht auf den folgenden Folien wieder auf, jeweils mit denselben Farben.
>
> Die datenschutzrechtlichen Rollen werden im Vertrag festgelegt. Hetzner und Mistral sind als Unterauftragnehmer von AUNOVIS eingebunden.
>
> Mögliche Nachfrage: Warum kein Rechenzentrum in der Schweiz?  
> Die rechenintensiven Teile der Verarbeitung laufen auf leistungsstarken Grafikprozessoren, die AUNOVIS bei Hetzner für mehrere Kunden gemeinsam betreibt. Bei einem Betrieb in der Schweiz müsste ein einzelner Kunde diese Infrastruktur allein tragen, was die Kosten deutlich erhöht. Zudem verfügt AUNOVIS dort über keine Betriebserfahrung. Hosting in der Schweiz ist deshalb derzeit nicht vorgesehen.

## Was verarbeitet wird.

*ÜBERBLICK · BETROFFENE DATEN*

| Datenart | Beschreibung | Speicherort |
|---|---|---|
| **Projektdokumente** | Zum Beispiel: Verträge, Pläne, Protokolle und Freigaben etc. Personenbezogene Daten kommen nur bedingt vor, etwa Namen und Kontaktdaten in Protokollen. | Rechenzentrum in der EU |
| **Nutzerkonten** | Name, E-Mail-Adresse und Rolle. Angelegt und verwaltet durch einen Administrator auf Projektseite. | Rechenzentrum in der EU |
| **Chats** | Fragen, Antworten und Belege, dem Nutzer-Konto zugeordnet. Nutzer können ihre Chats jederzeit selbst löschen. | Rechenzentrum in der EU |
| **Logs** | Anmeldungen, Kontoänderungen und Verbrauchszahlen. Keine Fragen, Antworten oder Dokumentinhalte. | Rechenzentrum in der EU |

> **Sprechernotiz:** Kernaussage: Im Kern geht es um Projektdokumente. Personenbezogene Daten entstehen vor allem durch die Nutzung selbst, also durch Konten, Chats und Protokolle.
>
> Alle vier Datenarten liegen im Rechenzentrum von Hetzner in der EU.
>
> Mögliche Nachfrage: Warum werden die Originaldokumente gespeichert?  
> Damit die Nutzer per Klick die Fundstelle im Original sehen können. Ein direkter Verweis in die ursprüngliche Projektablage würde voraussetzen, dass alle Nutzer dort Zugriffsrechte haben.

## Ihr Wissen bleibt bei Ihnen.

*ARCHITEKTUR · ENDE ZU ENDE AUF EINEN BLICK*

```mermaid
flowchart TB
    subgraph KUNDE["Kunde – Ihr Projekt"]
        direction LR
        PA["Projektablage<br/>Quelle und Master der Daten"]
        PT["Projektteam<br/>Login mit MFA"]
    end
    subgraph INST["Q!Manto-Instanz – Hetzner · EU · C5"]
        direction LR
        AB["Ablage<br/>Originale"] --> OCR["OCR<br/>lokal"] --> ZER["Zerlegen<br/>Abschnitte"] --> VEK["Vektoren<br/>lokal"] --> DB["Datenbank<br/>Suchindex"] --> SU["Suche<br/>Abschnitte"]
        CH["Chats<br/>löschbar"]
    end
    subgraph LLM["Sprachmodell – Mistral · EU"]
        direction LR
        HINWEIS["Nur Frage + passende Abschnitte · keine Speicherung · kein Training<br/>Andere Modelle auf Anfrage"]
        AF["Antwort formulieren<br/>Speichert keine Daten"]
    end
    subgraph AUN["AUNOVIS – Ihr zentraler Vertragspartner"]
        direction LR
        A1["Dokumente aufbereiten<br/>Scans, Handschrift, Pläne"]
        A2["KI & Systeme auswählen<br/>passend zum Use Case"]
        A3["KI einlernen<br/>Vorrangregeln, Projektlogik"]
        A4["Qualität nachweisen<br/>Golden Dataset, stabil"]
        A5["Betreiben & supporten<br/>Updates nur nach Freigabe"]
    end
    PA --> AB
    PT --> SU
    SU --> AF
    AF --> CH
    AB -.-> A1
```

**Zeitachse**

```mermaid
flowchart LR
    T1["Go-Live"] --> T2["≤ 3 Monate: QS-Kopie gelöscht"] --> T3["Sicherheitsprotokoll je 12 Monate"] --> T4["Vertragsende: alles gelöscht"]
```

## Wer sieht was. (ausgeblendet)

*LEITFRAGE 2 · WER HAT ZUGRIFF?*

| Partei | Zugriff |
|---|---|
| **Kunde** | Zugang nur für Personen, die auf Projektseite freigeschaltet werden. Anmeldung mit Zwei-Faktor-Authentifizierung (MFA). Q!Manto erweitert den Kreis nicht: Alle Nutzer sehen denselben Bestand wie bisher. |
| **AUNOVIS** | Kleines Projekt- und Supportteam, zur Verschwiegenheit verpflichtet. Zugriff für Support und Qualitätssicherung. Kopie für die initiale Qualitätsprüfung in geschütztem internen Bereich, Löschung spätestens drei Monate nach Go-Live. |
| **Hetzner** | Betreibt Server und Speicher, verarbeitet keine Inhalte. Daten sind pro Kunde getrennt abgelegt. Die Rechenleistung für die lokalen Modelle wird geteilt, ohne dass Inhalte gespeichert werden. |
| **Mistral** | Verarbeitet die Ausschnitte nur maschinell, um die Antwort zu formulieren. Danach wird nichts gespeichert, also gibt es dort auch nichts, worauf jemand zugreifen könnte. |

> **Sprechernotiz:** Kernaussage: Der Kreis der Personen mit Zugriff ist klein und klar abgegrenzt.
>
> Projektteam: Zugang erhalten nur Personen, die auf Projektseite freigeschaltet werden. Diese Personen haben heute bereits Zugriff auf denselben Bestand. Q!Manto erweitert den Kreis damit nicht.
>
> AUNOVIS: Das Projekt- und Supportteam umfasst weniger als zehn Personen. Alle sind per Vertraulichkeitsvereinbarung zur Verschwiegenheit verpflichtet. Der Zugriff dient ausschließlich dem Support und der Verbesserung der Antwortqualität, nicht der Auswertung einzelner Nutzer.
>
> Initiale Qualitätsprüfung: Für die erste Bewertung der Antwortqualität legt AUNOVIS eine Kopie des Bestands in einem geschützten internen Bereich ab, auf den nur das Projektteam zugreift. Die Kopie wird spätestens drei Monate nach Go-Live gelöscht. Sollte darüber hinaus Bedarf bestehen, holt AUNOVIS vorher die Zustimmung des Kunden ein.
>
> Mögliche Nachfrage: Teilen sich Kunden bei Hetzner Ressourcen?  
> Speicher und Daten sind pro Kunde getrennt. Geteilt wird nur die Rechenleistung der Grafikprozessoren für die lokalen Modelle. Dabei werden keine Inhalte gespeichert, die Verarbeitung erfolgt jeweils nur für die Dauer einer Anfrage.
>
> Mögliche Nachfrage: Gibt es unterschiedliche Leserechte je Ordner?  
> Derzeit sehen alle freigeschalteten Nutzer denselben Bestand. Das entspricht der heutigen Arbeitsweise im Projekt.

## Alles bleibt in der EU.

*LEITFRAGE 2 · WER HAT ZUGRIFF?*

### Verarbeitung vollständig in der EU

Dokumente, Datenbank, Chats und die Modelle für Texterkennung und Vektorisierung liegen in einer eigenen Instanz in der EU. Vertragspartner sind ausschließlich Unternehmen mit Sitz in der EU.

Damit unterliegt die Verarbeitung und Speicherung nicht dem US CLOUD Act. Es gilt durchgehend europäisches Datenschutzrecht.

| Maßnahme | Beschreibung |
|---|---|
| **BSI-C5-Testat (Typ 2)** | Sicherheitsnachweis für Cloud-Dienste, von unabhängigen Prüfern bestätigt |
| **Verschlüsselung** | Alle Verbindungen ausschließlich über TLS |
| **Zwei-Faktor-Anmeldung** | MFA für alle Konten |
| **Getrennte Datenhaltung** | Speicher und Daten pro Kunde getrennt |
| **Bedrohungsanalyse** | Systematisch über alle Komponenten und Datenflüsse |
| **Zero Data Retention** | Mistral speichert nichts, vertraglich zugesichert und unterliegt dem EU AI Act. |

> **Sprechernotiz:** Kernaussage: Die gesamte Verarbeitung bleibt in einer eigenen Instanz in der EU. Das ist die Architekturentscheidung, nicht ein Zertifikat.
>
> C5-Testat: Der Cloud Computing Compliance Criteria Catalogue des BSI ist ein Kriterienkatalog für sichere Cloud-Dienste. Beim Testat Typ 2 haben unabhängige Prüfer bestätigt, dass die Massnahmen über einen längeren Zeitraum wirksam waren. In Deutschland ist ein solches Testat Voraussetzung dafür, dass Arztpraxen und Kliniken Gesundheitsdaten in der Cloud verarbeiten lassen dürfen (§ 393 SGB V). Für das Projekt Kunde gilt diese Vorschrift nicht; sie zeigt nur, welches Vertrauen der deutsche Gesetzgeber in den Nachweis setzt. Bewusst nicht als Hauptargument im Vordergrund, sondern als einer von sechs Belegen.
>
> Bedrohungsanalyse: AUNOVIS hat für Q!Manto ein systematisches Threat Model über alle Komponenten und Datenflüsse erstellt, einschliesslich der Gegenmassnahmen.

## Es bleibt nichts zurück.

*LEITFRAGE 3 · WAS PASSIERT AM ENDE?*

**Nach Vertragsende wird die gesamte Instanz bei Hetzner unwiderruflich gelöscht.**

- ✓ **Dokumente** – Originaldokumente und Vektordatenbank
- ✓ **Nutzung** – Nutzerkonten und Chats
- ✓ **Protokolle** – Sämtliche Protokolle, auch das Sicherheitsprotokoll

- **Mistral:** Zu keinem Zeitpunkt gespeicherte Daten
- **AUNOVIS:** Kopie zur Qualitätsprüfung bereits spätestens drei Monate nach Go-Live gelöscht

> **Sprechernotiz:** Kernaussage: Nach Vertragsende wird die gesamte Q!Manto-Instanz des Projekts bei Hetzner unwiderruflich gelöscht. Das umfasst Originaldokumente, Vektordatenbank, Nutzerkonten, Chats und sämtliche Protokolle.
>
> Bei Mistral liegen aufgrund von Zero Data Retention zu keinem Zeitpunkt Daten vor.
>
> Die Kopie für die initiale Qualitätsprüfung bei AUNOVIS ist zu diesem Zeitpunkt bereits gelöscht, spätestens drei Monate nach Go-Live.

## Schicht für Schicht in EU-Hand. (ausgeblendet)

*LEITFRAGE 4 · WELCHER RAHMEN GILT?*

| Schicht | Umsetzung |
|---|---|
| **Rechtsraum** | Alle Vertragspartner mit Sitz in der EU, Verarbeitung vertraglich auf die EU festgelegt |
| **Infrastruktur** | Hetzner-Rechenzentren in der EU, BSI-C5-Testat (Typ 2), Daten pro Kunde getrennt |
| **Modelle** | Texterkennung und Vektorisierung lokal, Mistral ohne Speicherung und ohne Training |
| **Zugang** | Nur das freigeschaltete Projektteam mit MFA, alle Verbindungen über TLS |
| **Kontrolle** | Universität bestimmt Zweck und Nutzer, vollständige Löschung bei Vertragsende |

**Gezielt für diese Infrastruktur gebaut: kein Vertragspartner außerhalb der EU.**

> **Sprechernotiz:** Wichtig: Das ist keine zufällige Konstellation, sondern eine bewusste Architekturentscheidung von Q!Manto. Das Produkt ist gezielt für diese Infrastruktur gebaut. Souveränität heißt hier nicht nur Speicherort, sondern Kontrolle auf jeder Ebene: welches Recht gilt, wer die Infrastruktur betreibt, wo die Modelle laufen, wer Zugang hat und wer am Ende entscheidet. Wichtig für die Diskussion: Die Aussage bezieht sich auf die Vertragspartner. Ob Mistral für den Modellbetrieb Unterauftragsverarbeiter einsetzt, ist auf der Folie zu den Nachweisen als Prüfpunkt aufgeführt.

## Cloud Act, Data Act, AI Act.

*LEITFRAGE 4 · WELCHER RAHMEN GILT?*

### US CLOUD Act

US-Anbieter müssen Daten auch aus Rechenzentren in der EU herausgeben.

- Kein US-Anbieter in der Kette
- Partner mit Sitz in DE und FR
- EU-Cloud ohne externes US-Modell

**→ Kein US-Anbieter beteiligt**

### EU Data Act

Regelt Datenzugang, Cloud-Wechsel und Schutz vor Drittstaatenzugriff.

- Art. 32: Antwort der EU auf den CLOUD Act
- Schützt auch Pläne, Verträge und Protokolle
- Recht auf Wechsel, Export und Umzug

**→ Daten bleiben portabel**

### EU AI Act

Regelt KI-Systeme nach Risiko und Rolle der Beteiligten.

- Wissensassistenz, kein Hochrisiko-Einsatz
- Als KI erkennbar, jede Antwort mit Quelle
- Mistral unterliegt EU AI Act

**→ Einordnung: geringes Risiko**

<small>Einschätzung von AUNOVIS, im Einzelfall rechtlich zu prüfen.</small>

> **Sprechernotiz:** Der rote Faden: Der CLOUD Act beschreibt das Risiko, der Data Act ist die europäische Antwort darauf, und Q!Manto setzt beides in der Architektur um.
>
> CLOUD Act: Das US-Gesetz verpflichtet Anbieter unter US-Jurisdiktion, Daten auf Anordnung herauszugeben, auch wenn sie ausserhalb der USA gespeichert sind. Entscheidend ist deshalb der Sitz der Anbieter, nicht nur der Speicherort. In der Kette von Q!Manto ist kein US-Anbieter Vertragspartner. Falls gefragt: Auch EU-Unternehmen mit US-Niederlassungen können theoretisch US-Anordnungen ausgesetzt sein; EU-Cloud pure und Lokal kommen ganz ohne externen Modellanbieter aus.
>
> Data Act (Verordnung (EU) 2023/2854, anwendbar seit 12. September 2025): Artikel 32 verpflichtet Cloud-Anbieter in der EU, unrechtmäßigen Zugriff ausländischer Behörden auf nicht-personenbezogene Daten abzuwehren. Das ergänzt die DSGVO genau dort, wo Projektdaten wie Pläne und Verträge keine Personendaten sind. Außerdem müssen Anbieter den Wechsel zu einem anderen Anbieter oder in die eigene Infrastruktur ermöglichen, mit Datenexport und begrenzten Fristen; Wechselentgelte entfallen ab 12. Januar 2027 ganz. Die drei Betriebsvarianten zeigen, dass der Weg in die eigene Infrastruktur im Konzept bereits angelegt ist. Die Universität Basel ist nicht direkt Adressatin, profitiert aber über AUNOVIS als Anbieter.
>
> AI Act: Q!Manto beantwortet Fragen zu Projektdokumenten mit Beleg und trifft keine Entscheidungen über Personen; nach Einschätzung von AUNOVIS fällt das nicht unter die Hochrisiko-Kategorien. Nutzer erkennen, dass sie mit einer KI arbeiten. Pflichten für das allgemeine Sprachmodell liegen beim Modellanbieter.
>
> Alle drei Einordnungen juristisch bestätigen lassen.

## IDG Basel-Stadt und DSG. (ausgeblendet)

*LEITFRAGE 4 · WELCHER RAHMEN GILT?*

| Anforderung | IDG BS | DSG Bund | Umsetzung in Q!Manto |
|---|---|---|---|
| Verantwortung | § 6 | Art. 5 lit. j | Universität bestimmt Zweck, Nutzer und Bestand |
| Bearbeitung im Auftrag | § 7 | Art. 9 | Vertrag mit AUNOVIS, Hetzner und Mistral offengelegt |
| Zweckbindung | § 12 | Art. 6 Abs. 3 | Kein Training, keine anderen Zwecke, kein Chat-Gedächtnis |
| Informationssicherheit | § 8 | Art. 8 | BSI-C5-Infrastruktur, MFA, TLS, getrennte Datenhaltung |
| Bekanntgabe ins Ausland | § 23 | Art. 16 | Nur EU-Staaten mit angemessenem Schutz (Anhang 1 DSV) |
| Folgenabschätzung | §§ 12a, 13 | Art. 22, 23 | Unterlagen für DSFA, Konsultation falls hohes Risiko |
| Fremdzugriff | — | — | Keine US-Vertragspartner, auf Wunsch EU-Cloud pure oder lokal |
| Löschung | — | Art. 6 Abs. 4 | Vollständige Löschung bei Vertragsende, QS-Kopie ≤ 3 Monate |

<small>Universität: IDG. DSG bei privatrechtlichem Handeln und für private Auftraggeber.</small>

> **Sprechernotiz:** Die Universität Basel ist ein öffentliches Organ des Kantons Basel-Stadt. Massgebend ist deshalb das kantonale Informations- und Datenschutzgesetz (IDG BS). Das Bundesgesetz über den Datenschutz (DSG) gilt für Private und Bundesorgane; für ein kantonales Organ greift es nach § 2 IDG nur, soweit es am wirtschaftlichen Wettbewerb teilnimmt und privatrechtlich handelt. Die DSG-Spalte zeigt, dass Q!Manto auch die Anforderungen des Bundesrechts abdeckt. Das ist relevant für private Schweizer Kunden, etwa Bauunternehmen oder Planungsbüros, und zeigt, dass beide Regelwerke inhaltlich weitgehend parallel laufen. Wichtigster Unterschied: Behörden brauchen nach § 9 IDG immer eine gesetzliche Grundlage, Private nach DSG nur bei einer Persönlichkeitsverletzung einen Rechtfertigungsgrund. Fremdzugriff und Löschung bei Vertragsende sind keine eigenen Normen, sondern ergeben sich aus Informationssicherheit, Auftragsbearbeitung und Verhältnismässigkeit. Paragrafen- und Artikelbezüge vor der Sitzung juristisch gegenlesen lassen.

## Was wir nachweisen.

*LEITFRAGE 4 · WELCHER RAHMEN GILT?*

| Prüfpunkt | Nachweis |
|---|---|
| Auftragsverarbeitung | AVV-Vertrag mit AUNOVIS |
| Unterauftragsverarbeiter | Vollständige Liste mit Standorten, auch für Mistral |
| Zero Data Retention | Vertragliche Zusage von Mistral, inklusive Ausschluss von Training |
| BSI-C5-Testat | Testatbericht Hetzner: Typ 2, Prüfzeitraum und Geltungsbereich |
| Technische Maßnahmen | TOM-Dokumentation und Bedrohungsanalyse aller Datenflüsse |
| Folgenabschätzung | Informationen für die DSFA |
| Löschkonzept | Fristen, Löschung der QS-Kopie, Löschbestätigung bei Vertragsende |
| Cloud-Wechsel (Data Act) | Exportformate, Fristen und Umzugsunterstützung vertraglich geregelt |

> **Sprechernotiz:** Diese Folie lädt den Datenschutzbeauftragten ein, nicht zu glauben, sondern zu prüfen. Vor der Sitzung sicherstellen, dass alle genannten Nachweise tatsächlich vorliegen und übergeben werden können. Für die Universität Basel gilt als öffentliches Organ das Informations- und Datenschutzgesetz des Kantons Basel-Stadt (IDG), ergänzend je nach Konstellation DSG oder DSGVO. Die EU-Staaten gelten als Staaten mit angemessenem Schutzniveau; die Bekanntgabe ist damit zulässig, sollte aber dokumentiert sein.

## Drei Stufen, ein Prinzip. (ausgeblendet)

*AUSBLICK · BETRIEBSVARIANTEN*

| | EU-Cloud pure | EU-Cloud + Mistral | Lokal *(IN PLANUNG)* |
|---|---|---|---|
| *Einordnung* | Alles in der EU-Cloud | Für das Kundenprojekt | Individuell |
| Speicher | Hetzner · EU | Hetzner · EU | beim Kunden |
| OCR, Vektoren | in der Instanz | in der Instanz | lokal |
| Sprachmodell | in der Instanz | Mistral · EU | lokal |
| | **Keine Inhalte verlassen die Instanz.** | **Nur Frage und Abschnitte gehen an Mistral, ohne Speicherung.** | **Alles bleibt in der eigenen Infrastruktur.** |

In allen Stufen gleich: Zugang mit MFA, Protokolle ohne Inhalte, vollständige Löschung bei Vertragsende.

> **Sprechernotiz:** Q!Manto ist bewusst so gebaut, dass die Betriebsform zum Schutzbedarf passt. EU-Cloud pure: Alle Modelle, auch das Sprachmodell, laufen in der eigenen Instanz bei Hetzner in der EU; kein externer Modellanbieter. EU-Cloud mit Mistral: so wie für das Bauprojekt Kunde geplant; nur Frage und passende Abschnitte gehen an Mistral, ohne Speicherung und ohne Training. Lokal: individuell realisierbar in der Infrastruktur des Kunden. Die Abwägung zwischen Antwortqualität, Rechenleistung und Kosten wird im Einzelfall mit AUNOVIS geklärt.

## Gebaut für sensible Daten.

*ZUSAMMENFASSUNG · VIER LEITFRAGEN, VIER ANTWORTEN*

### Die KI kommt zu den Daten.

Q!Manto lässt den gesamten Dokumentbestand in einer abgeschotteten EU-Infrastruktur. Das Sprachmodell erhält nur, was es für eine Antwort braucht, und löscht es sofort.

Damit erfüllt der Ansatz die Basisanforderung für Industrie, kritische Infrastruktur und sogar Gesundheitsdaten.

| # | Leitfrage | Antwort |
|---|---|---|
| 1 | **Wo liegen die Daten?** | In der eigenen Instanz bei Hetzner in der EU. Das Modell sieht nur Frage und passende Abschnitte. |
| 2 | **Wer hat Zugriff?** | Nur das freigeschaltete Projektteam mit MFA, AUNOVIS für Support. Kein US-Anbieter in der Kette. |
| 3 | **Was passiert am Ende?** | Chats jederzeit löschbar, Protokolle nach 12 Monaten, bei Vertragsende wird alles unwiderruflich gelöscht. |
| 4 | **Welcher Rahmen gilt?** | IDG Basel-Stadt und DSG erfüllt, EU-Rechtsakte berücksichtigt, Nachweise liegen zur Prüfung bereit. |

> **Sprechernotiz:** Schluss: Die vier Leitfragen vom Anfang werden hier beantwortet. Wo liegen die Daten: in der eigenen Instanz in der EU, das Modell sieht nur Frage und Abschnitte. Wer hat Zugriff: nur das freigeschaltete Team mit MFA, AUNOVIS für Support, kein US-Anbieter. Was passiert am Ende: Chats löschbar, Protokolle 12 Monate, bei Vertragsende vollständige Löschung. Welcher Rahmen: IDG Basel-Stadt und DSG, EU-Rechtsakte, Nachweise bereit.
>
> Kernbotschaft links: Q!Manto bringt die KI zu den Daten, nicht die Daten zur KI. Damit erfüllt der Ansatz die Basisanforderung für Industrie, kritische Infrastruktur und sogar Gesundheitsdaten. Bei Gesundheitsdaten ehrlich einordnen: Das C5-Testat ist in Deutschland Voraussetzung (§ 393 SGB V), aber nicht allein ausreichend; DSFA, AV-Verträge und bei Berufsgeheimnisträgern § 203 StGB kommen hinzu.

## Vom Upload bis zur Suche. (ausgeblendet)

*DER WEG EINES DOKUMENTS*

```mermaid
flowchart LR
    PA["Projektablage<br/>DBM"] --> S1
    subgraph RZ["Rechenzentrum Hetzner · EU"]
        direction LR
        S1["1 · Ablage<br/>Originale im geschützten Speicher, Grundlage der Quellenansicht"] --> S2["2 · Texterkennung<br/>Lokales Modell liest den Text aus, auch aus Scans"] --> S3["3 · Zerlegen<br/>Text wird in kurze Abschnitte geteilt"] --> S4["4 · Vektorisierung<br/>Lokales Modell übersetzt jeden Abschnitt in eine Zahlenfolge"] --> S5["5 · Datenbank<br/>Abschnitte werden für die Suche abgelegt"]
    end
    RZ -.-> MO["Mistral OCR<br/>optional<br/>Für Schritt 2, falls mehr Qualität nötig ist. Gleicher Vertrag: Verarbeitung in der EU, keine Speicherung."]
```

**Alle Schritte laufen auf Rechnern von Hetzner in der EU.** Die Modelle für Texterkennung und Vektorisierung laufen dort lokal.

> **Sprechernotiz:** Kernaussage: Die Aufbereitung der Dokumente läuft vollständig auf Rechnern von Hetzner in der EU. Die Modelle für Texterkennung und Vektorisierung laufen dort lokal, es werden keine externen Dienste aufgerufen.
>
> Vektorisierung: Jeder Textabschnitt wird in eine Zahlenfolge übersetzt, die seine Bedeutung abbildet. So findet die Suche auch Stellen, die andere Wörter verwenden als die Frage.
>
> Optional Mistral OCR: Sollte die Qualität der lokalen Texterkennung für einzelne Dokumente nicht ausreichen, kann die Texterkennung von Mistral eingesetzt werden. Dafür gilt derselbe Vertrag wie für das Sprachmodell: Verarbeitung in der EU, keine Speicherung, kein Training.
>
> Mögliche Nachfrage: Welche Modelle werden eingesetzt?  
> Etablierte Modelle, die AUNOVIS selbst auf den Hetzner-Rechnern betreibt. Entscheidend für den Datenschutz ist, dass sie lokal laufen und die Daten dabei das Rechenzentrum nicht verlassen.

## Der Bestand bleibt, wo er ist. (ausgeblendet)

*DER WEG EINER FRAGE* – Beispiel

```mermaid
flowchart LR
    subgraph PT["Projektteam DBM"]
        F["1 · Frage<br/>„Bis wann muss die Fassadenbemusterung freigegeben sein?“"]
        A["5 · Antwort mit Beleg<br/>Freigabe bis KW 20. Ursprünglich KW 18, verschoben durch Änderungsantrag 112.<br/>Quellen: Protokoll KOO 14, S. 3 · Änderungsantrag 112, S. 1"]
    end
    subgraph RZ["Rechenzentrum Hetzner · EU"]
        DB["Gesamter Dokumentbestand<br/>Tausende Abschnitte gespeichert"]
        subgraph SU["2 · Suche: die passendsten Abschnitte"]
            T1["Protokoll KOO 14 · S. 3<br/>… Freigabe der Fassadenmuster bis KW 18 …"]
            T2["Terminplan Rev. C<br/>… Meilenstein M7: Fassade freigegeben …"]
            T3["Änderungsantrag 112 · S. 1<br/>… Verschiebung der Bemusterung um zwei Wochen …"]
        end
    end
    subgraph MI["Mistral · EU"]
        M["3 · 4<br/>Empfängt Frage und Abschnitte, formuliert die Antwort und schickt sie zurück."]
        G["Gespeichert: nichts<br/>Keine Speicherung, kein Training"]
    end
    F --> DB
    SU --> M
    M --> SU
    SU --> A
```

**Nur diese Abschnitte und die Frage gehen weiter an das Sprachmodell.**

> **Sprechernotiz:** Kernaussage: Der Dokumentbestand bleibt vollständig im Rechenzentrum. An das Sprachmodell gehen pro Anfrage nur die Frage und wenige passende Textabschnitte.
>
> Ablauf am fiktiven Beispiel:  
> 1. Eine Person aus dem Projektteam stellt eine Frage.  
> 2. Q!Manto durchsucht im Rechenzentrum den gesamten Bestand und wählt die passendsten Abschnitte aus.  
> 3. Nur die Frage und diese Abschnitte werden verschlüsselt an Mistral übertragen.  
> 4. Mistral verarbeitet die Ausschnitte nur maschinell, um die Antwort zu formulieren. Danach wird nichts gespeichert, also gibt es dort auch nichts, worauf jemand zugreifen könnte.  
> 5. Die Antwort kommt mit Quellenangaben zurück. Ein Klick öffnet die Fundstelle im Original.
>
> Mistral ist vertraglich zur Verarbeitung in der EU und zu Zero Data Retention verpflichtet, also zur sofortigen Verwerfung der Daten nach der Anfrage. Ein Training mit den Daten findet nicht statt.
>
> Mögliche Nachfrage: Können die Abschnitte Personendaten enthalten?  
> Ja, wenn sie in den Dokumenten stehen, etwa ein Name in einem Protokoll. Deshalb gelten für Mistral dieselben vertraglichen Zusicherungen wie für alle anderen Beteiligten.

## Q!Manto. Just ask.

**Q!Manto.**
**Just ask.**

> **Sprechernotiz:** Hier zeigen: optischer Abschluss. Markiert psychologisch das Ende > nichts verpasst. Sehr gut.

## Kein allgemeiner KI-Chatdienst.

*ANHANG · ABGRENZUNG*

| | Allgemeine KI-Chatdienste | Q!Manto mit Mistral |
|---|---|---|
| **Anbieter** | Häufig US-Unternehmen, es gilt auch US-Recht | Unternehmen mit Sitz in der EU, Verarbeitung in der EU vertraglich zugesichert |
| **Speicherung** | Eingaben werden je nach Dienst gespeichert | Keine Speicherung (Zero Data Retention) |
| **Training** | Nutzung für Training je nach Dienst und Einstellung | Kein Training mit Projektdaten |
| **Wissensbasis** | Allgemeines Wissen aus dem Internet | Ausschließlich der freigegebene Projektbestand, mit Beleg |
| **Zugang** | Offen für alle, die ein Konto anlegen | Nur das freigeschaltete Projektteam, mit MFA |

> **Sprechernotiz:** Kernaussage: Q!Manto ist kein allgemeiner KI-Chatdienst. Die Schlagzeilen der letzten Zeit betrafen öffentlich zugängliche Chatdienste großer US-Anbieter, etwa die gerichtlich angeordnete Aufbewahrung von Chatverläufen. Diese Dienste funktionieren grundlegend anders.
>
> Mistral AI ist ein Unternehmen mit Sitz in Paris. Q!Manto nutzt die Geschäftsschnittstelle (API) von Mistral, nicht ein Endkundenprodukt. Vertraglich zugesichert sind die Verarbeitung in der EU, Zero Data Retention und der Ausschluss von Training.
>
> Fairerweise: Auch große Anbieter bieten für Geschäftskunden Einstellungen ohne Training an. Der entscheidende Unterschied liegt im Rechtsraum des Anbieters und darin, dass Q!Manto ausschließlich mit dem freigegebenen Projektbestand arbeitet.

## Was festgehalten wird.

*ANHANG · PROTOKOLLIERUNG*

**Grundsatz: Logs enthalten keine Inhalte, also keine Fragen, keine Antworten und keine Dokumenttexte.**

### Verbrauchsprotokoll · ohne Personenbezug

| Feld | Beispiel |
|---|---|
| Zeitpunkt | 01.10., 10:14 |
| Vorgang | Antwort erzeugt |
| Textmenge | 1.840 Tokens hinein, 320 Tokens hinaus |
| Dauer | 2,1 Sekunden |
| Ergebnis | erfolgreich |

Kein Name, keine Frage, keine Antwort. Nur dass etwas passiert ist und wie lange es gedauert hat.

### Sicherheitsprotokoll · mit Personenbezug

| Feld | Beispiel |
|---|---|
| Zeitpunkt | 01.10., 09:58 |
| Konto | Kennung 7f3a…c21 (interne ID) |
| Aktion | Anmeldung erfolgreich |

Hält fest, wer sich wann angemeldet hat oder welche Konten geändert wurden.

- **Sicherheitsprotokoll:** Aufbewahrung zwölf Monate, danach automatische Löschung
- **Chats:** Im eigenen Verlauf gespeichert, jederzeit durch die Nutzer löschbar

> **Sprechernotiz:** Kernaussage: Protokolle halten fest, dass etwas passiert ist, aber nie, was gefragt oder geantwortet wurde.
>
> Verbrauchsprotokoll: Erfasst jeden Aufruf eines Modells mit Zeitpunkt, Art des Vorgangs, Textmenge, Dauer und Ergebnis. Es enthält bewusst keinen Bezug zu einzelnen Personen. Tokens sind Textbausteine, mit denen Sprachmodelle die Textmenge messen.
>
> Sicherheitsprotokoll: Erfasst sicherheitsrelevante Vorgänge wie Anmeldungen, fehlgeschlagene Zwei-Faktor-Prüfungen und Kontoänderungen. Das Konto erscheint als interne Kennung, nicht als E-Mail-Adresse. Die Einträge sind gegen nachträgliche Änderung geschützt.
>
> Aufbewahrung: Das Sicherheitsprotokoll wird zwölf Monate aufbewahrt und danach automatisch gelöscht. Die Frist berücksichtigt den Support, der meist nur die letzten Wochen braucht, und die Aufklärung von Sicherheitsvorfällen, die oft erst später auffallen. Sie orientiert sich zudem an der in der Schweiz für Protokolle üblichen Aufbewahrungsdauer von einem Jahr.
>
> Chats: Werden im Verlauf des eigenen Kontos gespeichert und können von den Nutzern jederzeit gelöscht werden. Mit einem Konto werden auch dessen Chats gelöscht.
>
> Mögliche Nachfrage: Gibt es weitere technische Protokolle?  
> Ja, etwa zum Status der Dokumentaufbereitung und zur Systemverfügbarkeit. Auch dort gilt: keine Inhalte, kein Personenbezug.
