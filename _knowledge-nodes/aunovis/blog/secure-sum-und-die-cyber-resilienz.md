---
title: "AUNOVIS Secure Sum und die Cyber-Resilienz"
source: https://www.aunovis.de/blog/secure-sum-und-die-cyber-resilienz/
type: post
published: 2025-09-15
modified: 2025-10-10
mirrored: 2026-12-21
---

# AUNOVIS Secure Sum und die Cyber-Resilienz

> Künftig müssen Hersteller Cybersicherheit mitdenken, auch bei Drittkomponenten. AUNOVIS stellt dazu Open-Source-Software Secure Sum bereit.

Quelle: <https://www.aunovis.de/blog/secure-sum-und-die-cyber-resilienz/>

![](../images/aunovis-secure-sum-sicherheit-in-der-supply-chain.jpg)Das Schützen der Lieferkette

# AUNOVIS Secure Sum

# und die Cyber-Resilienz

Der Cyber Resilience Act verpflichtet Hersteller ab 2026 zur Meldung von Sicherheitslücken und zur Prüfung von Drittkomponenten. Manuell kaum machbar. Secure Sum automatisiert diesen Prozess. Das Tool analysiert die Abhängigkeiten regelmäßig, erstellt einen klaren Sicherheits-Score und macht Risiken sofort sichtbar.

Die EU hat mit dem **Cyber Resilience Act (CRA)** eine neue Ära der Cybersicherheit eingeläutet. Ab dem 11. September 2026 gelten erste Meldepflichten für Sicherheitslücken, und bis Dezember 2027 müssen alle Anforderungen vollständig umgesetzt sein. Für Entwickler:innen und Unternehmen, die Produkte mit digitalen Komponenten in der EU bereitstellen, bedeutet das, Sicherheitsstandards müssen von Anfang an mitgedacht und dokumentiert werden.

In [Art. 13 (5)](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX:32024R2847#art_13 "https://eur-lex.europa.eu/legal-content/de/txt/?uri=celex:32024r2847#art_13") heißt es, „die Hersteller [lassen] die gebotene Sorgfalt walten, wenn sie von Dritten bezogene Komponenten in ihre Produkte […] integrieren”. Die Intention ist klar: Das Risiko von Supply-Chain-Angriffen wie der [XZ Utils Backdoor](https://de.wikipedia.org/wiki/XZ_Utils_Backdoor "https://de.wikipedia.org/wiki/xz_utils_backdoor") soll reduziert werden.

#### Doch was bedeutet „gebotene Sorgfalt“?

Hersteller müssen sicherstellen, dass die Entwickler der eingebundenen Komponenten Cybersecurity ernst nehmen. Werden zum Beispiel Sicherheitsmeldungen entgegengenommen? Reagieren sie darauf? Wird das Projekt überhaupt noch aktiv gepflegt?

Hier zeigt sich schnell das Problem: Die meisten Softwareprodukte haben mindestens eine zweistellige Anzahl an Bibliotheken in direkter Abhängigkeit. Eine manuelle Überprüfung jeder Komponente regelmäßig durchzuführen, wird sehr schnell sehr aufwändig. Nur Automatisierung kann hier eine sinnvolle Lösung bieten.

Ein Bild zum Verständnis: Stellen Sie sich vor, Sie bauen ein Haus. Sie wählen dafür nicht nur Ihre eigenen Steine und Stützbalken, sondern auch Türen, Fenster und Schrauben von anderen Herstellern. Damit das Haus sicher ist, müssen Sie darauf vertrauen können, dass auch diese Bauteile stabil und geprüft sind. Bei Software ist es genauso: Jedes Programm besteht aus vielen „Bauteilen“ – oft sind das Bibliotheken aus der Open-Source-Welt. Wenn eine dieser Komponenten unsicher ist, kann das ganze System verwundbar werden.

Hier kommt das Open-Source Projekt**[Secure Sum](https://github.com/aunovis/secure_sum "https://github.com/aunovis/secure_sum")** von AUNOVIS ins Spiel. Es funktioniert wie ein automatischer Sicherheits-Check für diese digitalen Bauteile. Secure Sum nutzt [OSSF Scorecard](https://github.com/ossf/scorecard "https://github.com/ossf/scorecard"), um Antworten auf sicherheitsrelevante Fragen aus den Inhalten und Metadaten von Open-Source-Komponenten zu extrahieren. Da nicht alle Aspekte gleichermaßen relevant sind, kombiniert es sie anhand einer Metrik zu einem „Score“, einer Zahl zwischen 0 und 10, welche den Sicherheitszustand des Projekts widerspiegelt. Natürlich lassen sich auch die einzelnen Bewertungskriterien jederzeit einsehen.

Kurz gesagt: Das Tool prüft regelmäßig, ob Sicherheitslücken in der Lieferkette bekannt und die Projekte in einem sicheren Zustand sind.

#### Vorteile von Secure Sum

Da das Tool keine Nutzerinteraktion benötigt, kann es leicht automatisiert werden und die **Sicherheit der Komponenten** in einem festgelegten Rhythmus prüfen. Weiterhin bietet der Score ein einfaches, aber klares Kriterium, ob eine Komponente als zuverlässig oder nicht sicher einzustufen ist. So wird sofort klar: Ist das Teil sicher oder sollte man es lieber austauschen?

Zudem ist Cybersicherheit eng verflochten mit dem Kontext, in dem ein Produkt eingesetzt wird. Die geprüften Aspekte sind für unterschiedliche Produkte unterschiedlich relevant. Aus diesem Grund ermöglicht Secure Sum, die Metrik flexibel nach Belieben anzupassen.

Für Softwareprodukte, die über GitHub verwaltet werden, ist die Integration  besonders einfach. AUNOVIS bietet für diesen Zweck die**[secure-sum-action](https://github.com/marketplace/actions/check-1st-level-dependency-security "https://github.com/marketplace/actions/check-1st-level-dependency-security")** auf dem Marketplace an. Aber auch auf andere Ökosysteme lässt sich Secure Sum leicht übertragen.

#### Fazit

Das **Schützen der Lieferkette ist eine der anspruchsvollsten Anforderungen** des CRA – wenn man es von Hand versucht.

**[Secure Sum](https://github.com/aunovis/secure_sum "https://github.com/aunovis/secure_sum")** hingegen bietet einen pragmatischen, beherrschbaren und zuverlässigen Einstieg in die Welt der regulatorischen Sicherheit. Wer das Tool heute integriert, ist morgen besser vorbereitet – und schützt damit nicht nur das eigene Unternehmen, sondern auch die Nutzer:innen seiner Produkte.

![Porträt von Simon, Aunovis GmbH](../images/Simon-H_aunovis-1024x1024.jpg)

#### Autor:in

**Simon Heidrich** ist Softwareentwickler aus Leidenschaft und zertifizierter Cybersecurity-Experte ((ISC)²). Als Cybersecurity Officer trägt er bei AUNOVIS die Hauptverantwortung für diesen Bereich und bringt dabei seine wissenschaftliche Präzision als studierter Physiker sowie seine Begeisterung für moderne Technologien wie Rust ein. In seinem Einzelunternehmen *Weichwerke Heidrich Software* vertieft er seine Interessengebiete und spielt die gewonnenen Erfahrungen zurück an das Team von AUNOVIS – zum Nutzen innovativer Sicherheitsstrategien und robuster Softwarearchitekturen.

- [Simon Heidrich auf LinkedIn](https://www.linkedin.com/in/simon-heidrich/)

- 15. September 2025
Neugierig?

# Mehr aus unserem Magazin.

[![](../images/aunovis-vorteile-q-manto-ki-wissensassistenz-1024x576.jpg)](die-vorteile-von-aunovis-qmanto.md)

- 24. November 2026

### [Die Vorteile von AUNOVIS Q!Manto](die-vorteile-von-aunovis-qmanto.md)

Projekte sammeln über Jahre enorm viel Wissen an. Trotzdem dauert es oft Stunden, eine einzige Entscheidung nachzuvollziehen. Wie Q!Manto aus Ihren…[Ganzen Artikel lesen](die-vorteile-von-aunovis-qmanto.md)[![Schriftzug „EDGE.“ mit pinkem Punkt auf hellgrauem Technologie-Hintergrund, rechts unten das Aunovis-Logo](../images/aunovis-edge-kommt-vor-ki-1024x576.jpg)](die-meisten-reden-ueber-ki-die-wenigsten-kommen-an-ihre-daten.md)

- 11. August 2026

### [Die meisten reden über KI. Die wenigsten kommen an ihre Daten.](die-meisten-reden-ueber-ki-die-wenigsten-kommen-an-ihre-daten.md)

Seit über zehn Jahren sprechen wir über Industrie 4.0. Seit zwei Jahren über Künstliche Intelligenz. In vielen Werkshallen scheitert der Fortschritt…[Ganzen Artikel lesen](die-meisten-reden-ueber-ki-die-wenigsten-kommen-an-ihre-daten.md)[![](../images/aunovis-opc-ua-1024x576.jpg)](opc-ua-der-schluessel-zur-industriellen-maschineninteroperabilitaet.md)

- 12. Dezember 2025

### [OPC UA: Der Schlüssel zur industriellen Maschineninteroperabilität](opc-ua-der-schluessel-zur-industriellen-maschineninteroperabilitaet.md)

In der digitalisierten Industrie zählt eines mehr denn je: Interoperabilität. Maschinen, Anlagen und IT-Systeme müssen effizient, flexibel und standardisiert miteinander kommunizieren….[Ganzen Artikel lesen](opc-ua-der-schluessel-zur-industriellen-maschineninteroperabilitaet.md)
