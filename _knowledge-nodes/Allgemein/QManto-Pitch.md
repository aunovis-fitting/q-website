# Q!Manto

*Quelle: `Q!Manto-Pitch.pptx`*

## 1. Q!Manto

**Ihr Wissen. Ihre Antworten. Ihre Daten.**

Ilka Hesse . Nadine Müller . Andreas Fitting

> **Sprechernotiz:** KUNDENNAME, vielen Dank dass sie sich Zeit genommen haben für den heutigen Austausch.
>
> KENNENLERNSTORY. Deshalb möchte ich Ihnen heute zeigen, was hinter Q!Manto steht, was es ausmacht und wie es funktioniert.
>
> Ich gebe Ihnen zuerst anhand der Präsentation einen kurzen Überblick, etwa eine Viertelstunde. Danach zeigt Ihnen meine Kollegin das System live. Die restliche Zeit würden wir gerne nutzen, um mit Ihnen zu diskutieren, wo Sie Use Cases sehen.
>
> ÜBERLEITUNG: Ich fange zunächst mit dem Problem an, das wir lösen.

## 2. FAKTEN.

*FUNDIERT*

| | |
|---|---|
| **+25 Jahre** Kompetenz | **>60** Mitarbeitende |
| **6,3 Mio.** Umsatz | **PAS2060** Zertifizierung |

**>9 Jahre Innovationsdrive**
Forschungsprojekte, Partner-schaften und Kooperationen zur **Evaluierung** und **Integration** von **Schlüsseltechnologien** in innovative Produkte.

### Diese Kunden vertrauen uns

![Kundenlogos: stokar + partner projekt support, DBM Basel (Department of Biomedicine), Siemens, Schuler (Member of the Andritz Group), Linck, Trumpf](images/pitch-kundenlogos.png)

### Zertifikate

![Zertifikate: TÜV SÜD (Secure Product Development Lifecycle, IEC 62443-4-1), ISO 9001:2015 (certified by Vincotte/vicert), CPSA-F (iSAQB certified)](images/pitch-zertifikate.png)

### Vision

Wir entwickeln menschenzentrierte Softwarelösungen, die eine intelligente, technologiebasierte Zukunft für eine nachhaltige Welt ermöglichen.

## 3. VERTEILTES WISSEN.

*DER ENGPASS*

- Viele Quellen, wenig Überblick
- Historisch gewachsene Informationen
- Abhängigkeit von Expert:innen
- Zeitaufwändige Recherche
- Suchen kostet: Zeit, Ressourcen, Energie und Geld

![Zwei Personen suchen in einem Archivregal mit Aktenordnern](images/pitch-verteiltes-wissen-archiv.jpg)

> **Sprechernotiz:** In fast jeder Organisation, mit der wir sprechen, fehlt nicht das Wissen. Es ist vorhanden, aber verteilt: in vielen Ablagen, über Jahre gewachsen, in unterschiedlichen Formaten und Fassungen.
>
> Wer eine konkrete Frage hat, sucht lange oder fragt die eine Kollegin, die es weiß. Das kostet Zeit, Ressourcen und Geld, und es macht abhängig von wenigen Erfahrungsträgern.
>
> In regulierten Umgebungen kommt etwas dazu: Es reicht nicht, irgendeine Antwort zu finden. Man muss sicher sein, dass sie aus dem richtigen, gültigen Dokument stammt.
>
> ÜBERLEITUNG: Genau hier setzt Q!Manto an, und zwar mit drei Versprechen.

## 4. DREI DINGE, DIE Q!MANTO AUSMACHEN.

*AUF EINEN BLICK*

> *Wie viele Parkplätze sind bewilligt worden?*

Ein KI-Chatbot für Ihre Dokumente: Sie fragen in natürlicher Sprache und erhalten die Antwort aus Ihren eigenen Dokumenten.

| 1 | 2 | 3 |
|---|---|---|
| **BELEGT STATT BLACKBOX** | **KONTROLLIERTE QUALITÄT** | **KOMPLETT IN DER EU** |
| Jede Aussage mit Dokument, Fassung und Fundstelle. Ohne Beleg keine Antwort. | Berücksichtigt Fassungen und Vorrangregeln. Gemessen am Fragenkatalog. | Hosting bei Hetzner, KI von Mistral. Ablagen werden angebunden, nicht verschoben. |

> **Sprechernotiz:** Was ist Q!Manto überhaupt? Ganz einfach: ein KI-Chat für Ihre eigenen Dokumente. Sie stellen eine Frage in ganz normaler Sprache, so wie Sie eine Kollegin fragen würden. Und Q!Manto antwortet aus Ihrem eigenen Dokumentbestand, nicht aus dem Internet oder irgendeinem angelernten Wissen, dessen Ursprung man nicht kennt.
>
> Und da sind wir schon bei der ersten wichtigen Eigenschaft: Alles ist belegt.. Jede Aussage nennt Dokument, Ablageort und markiert die Fundstelle. Findet Q!Manto im Bestand keinen Beleg, gibt es keine Antwort, statt dass etwas erfunden wird. Also gibt es auch keine Halluzinationen.
>
> Zweitens: kontrollierte Qualität. Q!Manto berücksichtigt Fassungen und Vorrangregeln, und wir messen die Qualität an einem Fragenkatalog, bevor das System live geht.
>
> Drittens: Alles ist komplett in der EU. Betrieb bei Hetzner, Sprachmodell von Mistral, kein US-Anbieter in der Kette. Ihre Ablagen werden angebunden, nicht in eine fremde Plattform verschoben.
>
> Es geht nicht um möglichst gut tönende Antworten, sondern um belastbare.
>
> ÜBERLEITUNG: Wie kommt so eine Antwort zustande? Das zeige ich an einem einfachen Beispiel.

## 5. DER BESTAND BLEIBT, WO ER IST.

*DER WEG EINER FRAGE* — Beispiel (fiktiv)

```mermaid
flowchart LR
    subgraph PL["Projektleiter"]
        F["1 Frage<br/>„Wie viele Parkplätze sind bewilligt worden?“"]
        A["4 Antwort mit Beleg<br/>96 Parkplätze, also 80 % des Bedarfs von 120 sind bewilligt.<br/>Quellen: Baubewilligung 2025-114 · Bedarfsanalyse · Städtische Vorgaben"]
    end
    subgraph HZ["Rechenzentrum Hetzner · EU"]
        D["Dokumenteninhalte<br/>Tausende Abschnitte aufbereitet."]
        subgraph S["2 Suche: die passendsten Abschnitte"]
            S1["Bedarfsanalyse Parkierung · S. 4<br/>… Bedarf: 120 Parkplätze …"]
            S2["Städtische Vorgaben · Art. 7<br/>… max. 80 % des Bedarfs zulässig …"]
            S3["Baubewilligung 2025-114 · S. 2<br/>… bewilligt: 96 Parkplätze …"]
        end
        N["Nur diese Abschnitte und die Frage gehen weiter an das Sprachmodell."]
    end
    subgraph MI["Mistral · EU"]
        M["3 Empfängt Frage und Abschnitte, formuliert die Antwort und schickt sie zurück."]
        G["Gespeichert: nichts<br/>Keine Speicherung, kein Training"]
    end
    F --> D
    D --> S
    S --> M
    M --> S
    S --> A
```

> **Sprechernotiz:** Ein fiktives Beispiel. Jemand frägt den Projektleiter: „Wie viele Parkplätze sind bewilligt worden?“
>
> Schritt 1 und 2: Q!Manto durchsucht den gesamten Dokumentbestand im Rechenzentrum bei Hetzner in der EU und findet drei passende Stellen. Die Bedarfsanalyse ermittelt 120 Parkplätze. Die städtischen Vorgaben erlauben höchstens 80 Prozent des Bedarfs. Und die Baubewilligung hält fest: 96 Parkplätze sind bewilligt.
>
> Schritt 3 und 4: Nur die Frage und diese drei Abschnitte gehen an das Sprachmodell von Mistral, ebenfalls in der EU. Mistral formuliert die Antwort, speichert nichts und trainiert nicht damit.
>
> Schritt 5: Zurück kommt „96 Parkplätze, das sind 80 Prozent des ermittelten Bedarfs“, mit den drei Quellen.
>
> Alle drei Textabschnitte und die Frage, nicht mehr, geht an Mistral für die Generierung der Antwort. Dort haben wir vertraglich auch Zero Data Retention garantiert, so dass wir sicher sein können, dass direkt nach der Anfrage alle Daten dazu gelöscht werden und diese auch nicht für Training oder sonstiges von Mistral weiterverwendet werden dürfen.
>
> Der Bestand als solches verlässt das Rechenzentrum nie.
>
> Doch welche Textabschnitte mit welchen Inhalten werden bei dieser Suche priorisiert. Das ist nicht Zufall, sondern passiert anhand von kundenspezifischen Regeln,
>
> ÜBERLEITUNG: Womit wir bei der Qualität wären.

## 6. QUALITÄT, DIE SIE MESSEN KÖNNEN.

*KONTROLLIERTE QUALITÄT*

Q!Manto kennt die Regeln Ihres Projekts und weist seine Qualität vor dem Go-Live an Ihrem Fragenkatalog nach.

```mermaid
flowchart TD
    S1["1 Einlernen<br/>Vorrangregeln und Projektlogik aus Ihrem Fachbereich"] --> S2["2 Abnehmen<br/>Golden Dataset: Ihr Fragenkatalog, gemessen vor Go-Live"]
    S2 --> S3["3 Stabil halten<br/>Modell bleibt wie abgenommen, Updates nur nach Messung"]
```

**Beispiel Parkplätze: Was gilt?**

1. Baubewilligung
2. Städtische Vorgaben
3. Bedarfsanalyse

Kundenspezifisch nach Art, Fassung, Status oder Datum.

> **Sprechernotiz:** Q!Manto arbeitet nach den Regeln, die jeder Fachbereich für sich festlegt.
>
> Rechts sehen Sie das Beispiel von vorhin, die Frage nach den bewilligten Parkplätzen: Die Baubewilligung geht den städtischen Vorgaben vor, und diese wiederum der Bedarfsanalyse. Solche Vorrangregeln können sich aus der Dokumentart, der Fassung, dem Freigabestatus oder dem Datum ableiten. Es zählen nur freigegebene, gültige Fassungen. Gibt es für einen Widerspruch keine Regel, meldet Q!Manto ihn, statt zu raten.
>
> Die Qualität messen wir, bevor das System live geht. Der Kunde gibt einen Fragenkatalog mit erwarteten Antworten vor, das sogenannte Golden Dataset, und Q!Manto muss ihn bestehen.
>
> Danach bleibt das Modell so, wie es abgenommen wurde. Updates gibt es nur nach erneuter Messung. Es werden keine Modelle oder sonstige Sachen ausgetauscht. Auf dieselbe Frage bekommen Sie heute wie morgen dieselbe Antwort wie heute.
>
> ÜBERLEITUNG: Der dritte Punkt war die Souveränität.

## 7. NUR DIE PASSENDEN DOKUMENTE ZÄHLEN.

*DOKUMENT-SUCHFILTER*

Ein Suchfilter legt fest, welche Dokumente der Assistent durchsucht und welche zuerst zählen.

```mermaid
flowchart LR
    P1["1 Alle Dokumente<br/>■ passt ■ Archiv, fremd"] --> P2
    subgraph P2["2 Suchfilter wählt aus"]
        R1["+ Ordner „Bauakten“"]
        R2["+ Dokumenttyp „Norm“"]
        R3["– Ordner „Archiv“"]
        RH["Ausschluss hat immer Vorrang."]
    end
    P2 --> P3
    subgraph P3["3 Wichtiges zuerst"]
        K1["1 Normen"]
        K2["2 Aktuelle Stände"]
        K3["3 Allgemeines"]
        KH["Der Rest folgt danach."]
    end
```

| Passendere Antworten | Sofort wirksam | Pro Konversation wählbar | Einmal pflegen |
|---|---|---|---|
| Nur Dokumente zum Thema | Ab der nächsten Frage | z. B. „Normen“ | Oberste Regel gilt für alle |

> **Sprechernotiz:** Q!Manto arbeitet nach den Regeln, die jeder Fachbereich für sich festlegt.
>
> Rechts sehen Sie das Beispiel von vorhin, die Frage nach den bewilligten Parkplätzen: Die Baubewilligung geht den städtischen Vorgaben vor, und diese wiederum der Bedarfsanalyse. Solche Vorrangregeln können sich aus der Dokumentart, der Fassung, dem Freigabestatus oder dem Datum ableiten. Es zählen nur freigegebene, gültige Fassungen. Gibt es für einen Widerspruch keine Regel, meldet Q!Manto ihn, statt zu raten.
>
> Die Qualität messen wir, bevor das System live geht. Der Kunde gibt einen Fragenkatalog mit erwarteten Antworten vor, das sogenannte Golden Dataset, und Q!Manto muss ihn bestehen.
>
> Danach bleibt das Modell so, wie es abgenommen wurde. Updates gibt es nur nach erneuter Messung. Es werden keine Modelle oder sonstige Sachen ausgetauscht. Auf dieselbe Frage bekommen Sie heute wie morgen dieselbe Antwort wie heute.
>
> ÜBERLEITUNG: Der dritte Punkt war die Souveränität.

## 8. SOUVERÄN UND SICHER IN DER EU. (ausgeblendet)

*KOMPLETT IN DER EU*

Die KI kommt zu Ihren Daten – nie umgekehrt.

| ✓ Ihre eigene Instanz | ✓ Minimal nach außen | ✓ Löschen eingebaut | ✓ Kein Lock-in |
|---|---|---|---|
| Hetzner, EU, BSI C5 – getrennt je Kunde, Zugang nur mit MFA und TLS | Mistral (EU) sieht nur Frage und passende Abschnitte. Keine Speicherung, kein Training. | Chats jederzeit löschbar. Vertragsende: alles gelöscht. | Modelle und Komponenten jederzeit austauschbar. |

**SCHWARZ AUF WEISS**

`AV-Vertrag` · `BSI-C5-Testat` · `Zero Data Retention` · `TOMs` · `DSFA-Unterlagen` · `Löschkonzept`

> **Sprechernotiz:** Sicherheit und Datenschutz sind bei Q!Manto Teil der Architektur.
>
> Jeder Kunde bekommt eine eigene Instanz bei Hetzner in der EU, mit BSI-C5-Testat, getrennt von anderen Kunden. Zugang gibt es nur mit Zwei-Faktor-Anmeldung.
>
> Wie vorhin gesagt, nach außen geht nur das Minimum! : Mistral sieht pro Anfrage nur die Frage und die passenden Abschnitte, ohne Speicherung und ohne Training.
>
> Löschen ist eingebaut: Chats sind jederzeit löschbar, bei Vertragsende wird alles gelöscht. Und es gibt kein Lock-in, Modelle und Komponenten sind austauschbar.
>
> Das ist nicht nur ein Versprechen, sondern liegt schwarz auf weiß vor: AV-Vertrag, C5-Testat, vertraglich zugesicherte Zero Data Retention, technische und organisatorische Maßnahmen, Unterlagen für die Datenschutz-Folgenabschätzung und ein Löschkonzept.
>
> ÜBERLEITUNG: Wie sieht das im echten Einsatz aus?

## 9. WISSENASSISTENZ IN DER PRAXIS.

*REFERENZPROJEKT*

Bei einem der größten Schweizer Spitalbauprojekte klären Projektbeteiligte täglich mit **Q!**Manto, was vertraglich geschuldet ist, und zwar **in Sekunden** statt Tagen!

### Heterogene Datenbasis

- Etwa 20.000 Dokumente
- ~ 240.000 Seiten als PDF, Scan, Tabelle, Plan
- Keine manuelle Aufbereitung

### Maßgeschneiderte Gewichtung

- Projektspezifische Priorisierung: Änderungsanträge > Werkverträge > Protokolle und Zeitstempel-Relevanz

### Im täglichen Einsatz

- Sachverhalte können faktenbasiert argumentiert werden
- Unstimmigkeiten werden schneller geklärt

### Datenschutz und Governance

- EU-Betrieb: geschützt und dediziert
- Vollständige Berücksichtigung von: AVV, TOMs, DSFA

> **Sprechernotiz:** Q!Manto ist im produktiven Einsatz, in einem der größten Spitalbauprojekte der Schweiz. Ein Bauprojekt, ja, aber im Gesundheitswesen und mit hohen Anforderungen an Governance und Nachvollziehbarkeit.
>
> Rund 20.000 Dokumente, etwa 240.000 Seiten: PDFs, Scans, Tabellen, Pläne. Übernommen ohne manuelle Aufbereitung. Dazu projektspezifische Vorrangregeln, also genau das Prinzip, das ich eben gezeigt habe.
>
> Die Projektbeteiligten klären damit täglich, was vertraglich geschuldet ist, in Sekunden statt in Tagen. Sachverhalte lassen sich faktenbasiert argumentieren, Unstimmigkeiten werden schneller geklärt.
>
> Oben rechts sehen Sie, wie der Projektmanager von Stokar + Partner reagiert hat. Er hat erst mit einfachen Fragen getestet, dann mit komplexen, und war, wie er selbst sagte, „effektiv platt“.
>
> Die Dokumente sind andere als bei Ihren Kunden, das Prinzip ist dasselbe: viele Dokumente, viele Fassungen, und es muss klar sein, was gilt.
> AVV(AuftragsdatenVerarbeitungsVertrag)TOMs(Technischen Organisatorischen Maßnahmen) BOMs=Betrieblich…(Mitarbeiterschulung)
> DSFA(DatenSchutzFolgeAbklärung)
>
> ÜBERLEITUNG: Wie startet man so etwas?

## 10. KUNDENSTIMME.

*REFERENZPROJEKT*

> Ich habe die KI nun einmal – bzw. mehrere Male getestet –
> ich bin effektiv „platt“!
> Zuerst mit „einfachen Fragen“–
> dann etwas komplexer → PERFEKT!
>
> — **Stephan Rutner**, Projektmanager Stokar + Partner

> **Sprechernotiz:** Hier zeigen: Kunde ist begeistert.

## 11. EINFACH STARTEN.

*Q!MANTO*

Ihr Einstieg:

- Ein klar definierter Anwendungsfall
- Bis zu 10.000 Seiten Text
- Produktiver Start in 4 Wochen
- Sicherer Betrieb lokal oder in der EU
- Abnahme per Golden Dataset – Qualität nachgewiesen vor Go-Live

Der erste Schritt: ein gemeinsamer Workshop.

> **Starten Sie mit einem konkreten Use Case!**

![Q!Manto auf Laptop (Anmeldemaske), Monitor (Chat mit belegter Antwort und Quellen) und Smartphone](images/pitch-qmanto-geraete-ui.png)

> **Sprechernotiz:** Der Einstieg ist bewusst klein: ein klar definierter Anwendungsfall, bis zu 10.000 Seiten, und nach etwa vier Wochen ist das System produktiv.
>
> Der Betrieb läuft sicher in der EU, und die Qualität wird vor dem Go-Live am Golden Dataset nachgewiesen.
>
> Der erste Schritt ist ein gemeinsamer Workshop: Anwendungsfall auswählen, Datenbasis sichten, Erfolgskriterien festlegen.
>
> Beim eben erwähnten Referenzprojekt haben wir zum Beispiel erstmal nur die Dokumente rund um die Patientenzimmer hochgeladen. Da konnte man dann so Fragen stellen, wie beispielsweise der Medienversorgungskanal bestückt ist, oder wie groß der Öffnungswinkel des Fensterflügels minimum sein muss. Das war dann eben im Fragenkatalog so hinterlegt und das System hat im Pilotbetrieb gezeigt, dass es dazu die richtigen Antworten liefert.
>
> ÜBERLEITUNG: Genug Folien. Ich zeige Ihnen das System jetzt live.

## 12. Q!Manto. Just ask.

**Q!Manto.**
**Just ask.**

> **Sprechernotiz:** Hier zeigen: optischer Abschluss. Markiert psychologisch das Ende > nichts verpasst. Sehr gut.

## 13. WOHIN SICH Q!MANTO ENTWICKELT.

*AUSBLICK*

In Stufen, jede für sich lauffähig. Die Reihenfolge folgt dem Nutzen.

```mermaid
flowchart LR
    H["HEUTE<br/>Von Suchen zu Verstehen<br/><b>Belegte Antworten</b><br/>Jede Aussage mit Fundstelle, Qualität am Golden Dataset gemessen"]
    N["ALS NÄCHSTES<br/>Von Unsicherheit zu Verlässlichkeit<br/><b>Rechte und Verbesserungen</b><br/>Sichten je Rolle und Bestand, Feedback-Loops"]
    D["DANACH<br/>Von Antworten zu Ergebnissen<br/><b>Agent mit Werkzeugen und externe Quellen</b><br/>Begleitet mehrschrittige Aufgaben, die Herkunft jeder Antwort bleibt sichtbar"]
    V["VISION<br/>Von einmalig zu wiederverwendet<br/><b>Neue Dokumente aus Erfahrungswissen</b><br/>Protokolle und Berichte auf Basis früherer, vergleichbarer Fälle"]
    H --> N --> D --> V
```

**Der Mensch bleibt Entscheider: Q!Manto bereitet vor, wirksam wird nur, was Sie übernehmen.**

> **Sprechernotiz:** Zum Schluss ein Blick nach vorn. Q!Manto entwickelt sich in Stufen. Jede Stufe ist für sich lauffähig, und die Reihenfolge folgt dem Nutzen. Termine nenne ich bewusst nicht, die Reihenfolge steht.
>
> HEUTE: belegte Antworten. Das haben Sie gesehen: Jede Aussage hat eine Fundstelle, und die Qualität wird am Golden Dataset gemessen. Damit kommen wir vom Suchen zum Verstehen.
>
> ALS NÄCHSTES: Rechte und Nachvollziehbarkeit. Bestände lassen sich so führen, dass nicht jeder alles sieht, mit Sichten je Rolle und Bestand, dazu ein auswertbarer Audit Trail. Das ist die Voraussetzung, damit man sich auch in sensiblen Umgebungen auf das System verlassen kann.
>
> DANACH: ein Agent mit Werkzeugen. Er begleitet Aufgaben, die mehrere Schritte brauchen, und die Herkunft jeder Antwort bleibt sichtbar gekennzeichnet. Damit wird aus Antworten ein Arbeitsergebnis.
>
> VISION: Q!Manto erstellt neue Dokumente, etwa Protokolle und Berichte, und nutzt dabei das Erfahrungswissen aus früheren, vergleichbaren Fällen. Wiederkehrende Dokumente müssen dann nicht jedes Mal neu geschrieben werden.
>
> Und bei allem gilt: Der Mensch bleibt Entscheider. Q!Manto bereitet vor, wirksam wird nur, was der Mensch übernimmt.

## 14. IHR WISSEN BLEIBT BEI IHNEN.

*KOMPLETT IN DER EU*

```mermaid
flowchart LR
    subgraph KU["Kunde – Ihr Projekt"]
        PA["Projektablage<br/>Quelle und Master der Daten"]
        PT["Projektteam<br/>Login mit MFA"]
    end
    subgraph QI["Q!Manto-Instanz – Hetzner · EU · C5"]
        AB["Ablage<br/>Originale"] --> OCR["OCR<br/>lokal"] --> ZE["Zerlegen<br/>Abschnitte"] --> VE["Vektoren<br/>lokal"] --> DB["Datenbank<br/>Suchindex"] --> SU["Suche<br/>Abschnitte"]
        CH["Chats<br/>löschbar"]
    end
    subgraph SM["Sprachmodell – Mistral · EU"]
        SMT["Nur Frage + passende Abschnitte · keine Speicherung · kein Training<br/>Andere Modelle auf Anfrage"]
        AF["Antwort formulieren<br/>Speichert keine Daten"]
    end
    subgraph AU["AUNOVIS – Ihr zentraler Vertragspartner"]
        A1["Dokumente aufbereiten<br/>Scans, Handschrift, Pläne"] --- A2["KI & Systeme auswählen<br/>passend zum Use Case"] --- A3["KI einlernen<br/>Vorrangregeln, Projektlogik"] --- A4["Qualität nachweisen<br/>Golden Dataset, stabil"] --- A5["Betreiben & supporten<br/>Updates nur nach Freigabe"]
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

## 15. NEUN GRÜNDE FÜR Q!MANTO.

*ANHANG · IM VERGLEICH*

| Grund | Q!Manto | Allgemeine KI-Assistenten |
|---|---|---|
| 01  Betriebsort | Dedizierte Instanz in der EU-Cloud (Hetzner) | Anbieter bestimmt, teils außerhalb der EU |
| 02  Externe Nutzer | Einladung in einen freigegebenen Ausschnitt | Eigenes Konto und Lizenz nötig |
| 03  Widersprüche | Vorrangregeln aus dem Fachbereich, sonst Meldung | Gewichtet wird, was zur Frage passt |
| 04  Gültige Fassung | Fassung und Gültigkeit fließen in die Antwort ein | Genutzt wird, was passt – gültig oder nicht |
| 05  Stabile Qualität | Modell bleibt wie abgenommen, Änderung nur gemessen | Modelle wechseln laufend, nicht fixierbar |
| 06  Keine Erfindungen | Ohne Beleg keine Antwort | Inhalte ohne Quelle möglich |
| 07  Beleg je Aussage | Dokument, Fassung, Ablageort – Klick zur Fundstelle | Verweis auf Datei, seitengenau nur bei PDF |
| 08  Einrichtung | Inklusive – auch Scans, Handschrift, Zeichnungen | Aufbau und Pflege beim Kunden |
| 09  Oberfläche | Ihr Logo, Ihre Farben | Produkt des Anbieters erkennbar |

## 16. EINE INSTANZ, KLARE GRENZEN.

*ANHANG · ARCHITEKTUR FÜR IT UND ARCHITEKTEN*

Dedizierte Instanz je Kunde. Alles in der EU.

```mermaid
flowchart LR
    subgraph KUNDE["KUNDE"]
        NU["Nutzer<br/>Browser · Login mit MFA"]
        QS["Quellsysteme<br/>SharePoint, Fileshare, DMS, E-Mail – bleiben Master der Daten"]
        IDP["Identity Provider<br/>SSO / Entra ID (optional)"]
    end
    subgraph RZ["RECHENZENTRUM EU · HETZNER · BSI C5 (TYP 2)"]
        subgraph INST["Q!MANTO-INSTANZ · dediziert je Kunde · getrennte Datenhaltung"]
            subgraph ZA["ZUGANG & ANWENDUNG"]
                RP["Reverse Proxy<br/>TLS-Terminierung, WAF, Rate-Limits"]
                WA["Web-App & API<br/>Chat, Belege-Vorschau, Rollen & Rechte"]
                OR["Orchestrierung / Agent<br/>RAG, Vorrangregeln, Einzelbelege"]
            end
            subgraph VA["VERARBEITUNG"]
                IN["Ingestion<br/>Connectors → OCR → Chunking → Embedding"]
                LM["Lokale Modelle (GPU)<br/>OCR, Embedding, Reranking – in der Instanz"]
                MG["Modell-Gateway<br/>anbieterunabhängig, Version fixiert, ZDR"]
            end
            subgraph DH["DATENHALTUNG · verschlüsselt, pro Kunde getrennt"]
                OS["Object Storage<br/>Originale, Quellenansicht"]
                VDB["Vektor-DB<br/>Abschnitte + Metadaten"]
                PG["PostgreSQL<br/>Nutzer, Chats (löschbar)"]
                LOG["Logs & Monitoring<br/>ohne Inhalte, 12 Monate"]
            end
        end
    end
    subgraph MIS["MISTRAL AI · EU"]
        LLM["LLM-API<br/>Zero Data Retention · kein Training · nur Frage + Abschnitte · andere Modelle auf Anfrage"]
    end
    subgraph AUN["AUNOVIS · BETRIEB"]
        OPS["Operations & QS<br/>Monitoring, Updates nach Freigabe, Golden-Dataset-Prüfung, Support"]
    end
    NU -- "1" --> RP
    QS -- "2" --> IN
    MG -- "3" --> LLM
    OPS -- "4" --> INST
```

<small>1  HTTPS/TLS, MFA     2  Connector, lesend – Quellen werden angebunden, nicht kopiert     3  Nur Frage + passende Abschnitte, TLS, keine Speicherung     4  Betriebszugang über VPN, protokolliert     ·     Andere Sprachmodelle oder Betrieb in der Instanz auf Anfrage</small>
