---
title: Versionshinweise 2025
description: Auf dieser Seite werden alle Versionen von Adobe Campaign Standard von 2025 aufgelistet.
feature: Overview
role: User
level: Beginner
exl-id: 9046db34-f610-4721-b6eb-92334149366d
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 100%
---
# Versionshinweise 2025 {#release-notes-2025}

## Version 25.2 – Version Sommer 2025 {#summer-25}

### Korrekturen von Sicherheitsproblemen {#summer-25-security}

* Diese Version enthält mehrere Korrekturen von Sicherheitsproblemen.
* Diese Version umfasst die folgende Sicherheitsaktualisierung: PostgreSQL 14.18, Migration von CentOS zu Rocky für Azure-Instanzen.

### Andere Fehlerbehebungen {#summer-25-fixes}

* Optimierte Handhabung der Sequenzerschöpfung, um die Systemzuverlässigkeit zu erhöhen. (CAMP-57281)
* Allgemeine Aktualisierungen zur Produktstabilisierung. (CAMP-57339)
* Optimierung dynamischer Berichte zum Erhöhen der Stabilität und Verringern von Datendiskrepanzen. (CAMP-58157)
* Es wurde ein Problem mit falschen Zeilenumbrüchen von Text in Dropdown-Menüs behoben. (CAMP-57360)
* Die Berichtfunktion wurde aktualisiert, damit Benutzende keine Daten abfragen können, die älter als zwei Jahre sind. (CAMP-59262)

## Version 25.1.2 {#25.1.2}

### Korrekturen von Sicherheitsproblemen {#25.1.2-security}

* Diese Version enthält mehrere Korrekturen von Sicherheitsproblemen.
* Diese Version umfasst die folgende Sicherheitsaktualisierung: Apache Tomcat wurde auf v10.1.36 aktualisiert.

### Andere Fehlerbehebungen {#25.1.2-fixes}

* Fehlerkorrektur – Es wurde ein Token-Parsing-Problem behoben, das für Benutzende eine Anmeldung über IMS verhindern konnte. (CAMP-57337)
* Fehlerkorrektur – Der Mechanismus für die ID-Generierung mit automatischer Sequenz wurde optimiert, um die Systemzuverlässigkeit zu erhöhen. (CAMP-57281)

## Version 25.1 – Version Winter 2025 {#winter-25}

### Korrekturen von Sicherheitsproblemen {#winter-25-security}

* Diese Version enthält mehrere Korrekturen von Sicherheitsproblemen.
* Diese Version umfasst die folgende Sicherheitsaktualisierung: Apache Tomcat wurde auf v10.1.33 aktualisiert.

### Andere Fehlerbehebungen {#winter-25-fixes}


* Fehlerkorrektur – Die Datenschema-URL im Bildschirm für die Zusammenfassung des Abonnements ist jetzt richtig (CAMP-56168, CAMP-56296).
* Fehlerkorrektur – Die Ermüdungsregeln werden jetzt nicht mehr umgangen, wenn die Option **Nachricht sofort senden** verwendet wird (CAMP-56866, CAMP-57033).
* Fehlerkorrektur – In Vorlagen tritt jetzt kein Duplikatproblem mehr auf (CAMP-56340).
* Fehlerkorrektur – Es wurde eine Tracking-Regression behoben, die auftrat, wenn in Adobe Experience Manager-Vorlagen dynamische URLs verwendet wurden (CAMP-51932).
* Fehlerkorrektur – Beim Abrechnungsprozess treten jetzt keine Leistungsprobleme mehr auf (CAMP-56796).
* Fehlerkorrektur – Es wurde ein HTML-Kodierungsproblem mit dem Zeichen „`>`“ auf JSSP-Web-Seiten behoben (CAMP-56497).
* Fehlerkorrektur – Bei der Verwendung der Option **In ausgewählten Zeilen anzeigen** in dynamischen Berichten tritt jetzt kein Fehler mehr auf (CAMP-55895).
