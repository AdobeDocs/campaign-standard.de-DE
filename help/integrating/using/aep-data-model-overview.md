---
title: Übersicht über das Experience-Datenmodell
description: Das Experience-Datenmodell (XDM) ist ein Standardsatz von Datenschemata, in die Daten aufgenommen und mit Adobe Experience Platform-Lösungen und -Produkten verwendet werden können.
audience: administration
content-type: reference
topic-tags: configuring-channels
feature: Microsoft CRM Integration
old-role: Data Architect
role: Developer
level: Experienced
exl-id: cc1aa669-30cd-4ea4-9fab-4d1b6c373744
hide: true
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '249'
ht-degree: 100%
---
# Übersicht über das Experience-Datenmodell {#experience-data-model-overview}

>[!IMPORTANT]
>
>Adobe Experience Platform Data Connector befindet sich derzeit in der Betaversion, die häufig ohne Vorankündigung aktualisiert werden kann. Kunden müssen auf Azure gehostet werden (derzeit nur für Nordamerika in der Betaversion), um auf diese Funktionen zugreifen zu können. Wenden Sie sich an die Adobe-Kundenunterstützung, wenn Sie Zugriff haben möchten.

Das Experience-Datenmodell (XDM) ist ein Standardsatz von Datenschemata, in die Daten aufgenommen und mit Adobe Experience Platform-Lösungen und -Produkten verwendet werden können.

Die Erstellung und Verwaltung von XDM-Schemata ist mit einer speziellen API oder mit der XDM-Benutzeroberfläche möglich.

## XDM-Arbeitsbereich {#xdm-workspace}

Der XDM-Arbeitsbereich bietet die Möglichkeit, Datenschemata anzuzeigen, zu erstellen und zu erweitern.

Um auf die XDM-Benutzeroberfläche zuzugreifen, öffnen Sie Adobe Experience Platform. Navigieren Sie zum Fenster „Datenmodell“, um ein XDM-Schema zu erstellen oder zu erweitern.

Lesen Sie die vollständige [Dokumentation zum XDM-Arbeitsbereich](https://experienceleague.adobe.com/docs/experience-platform/xdm/api/getting-started.html?lang=de).

![](assets/aep_xdmworkspace.png)

## XDM-API {#xdm-api}

Sie können die folgenden Aktionen über die XDM-Schema-API ausführen:

* Liste vorhandener Schemata anzeigen
* Ein bestimmte Schema anzeigen, ein bestehende Schema erweitern
* Felder zu einer Erweiterung hinzufügen
* Neues Schema erstellen und aktualisieren
* Schema-Deskriptoren anzeigen
* Schema-Deskriptoren erstellen, aktualisieren und löschen

Alle Details zum Bearbeiten von API-Aufrufen finden Sie im [Entwicklerhandbuch](https://experienceleague.adobe.com/docs/experience-platform/xdm/api/getting-started.html?lang=de).
