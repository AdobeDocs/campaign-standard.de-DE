---
title: Datenbeibehaltung
description: Erfahren Sie mehr über die standardmäßigen Beibehaltungswerte für Standardtabellen
audience: administration
feature: Instance Settings
role: Admin
level: Experienced
exl-id: 01cfa2a0-4ff5-4520-a515-11676de82528
TQID: 'https://experienceleague.adobe.com/MKbmxOV4o1R-x8HwnWdd1ewflrckuahOmO36Fu1lhfQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: 7f0a1ee5-eeb8-5478-a9cd-b1896f033118
    internal-label: Instance Settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 100%
---
# Datenbeibehaltung{#data-retention}

>[!NOTE]
>
>Datenberichte sind nur für die letzten zwei Jahre verfügbar. Weitere Informationen zu Datenspeicherungszeiträumen erhalten Sie vom Adobe-Beratungspersonal oder von Ihren technischen Admins.

Die Standard-Protokolltabellen in Campaign haben voreingestellte Aufbewahrungsfristen, die die Dauer der Datenspeicherung begrenzen, um eine Überlastung Ihres Systems zu vermeiden.

Die Konfiguration der Datenaufbewahrung wird von den technischen Administrierenden von Adobe während der Implementierung festgelegt, und die Werte können bei jeder Implementierung je nach Kundenanforderungen variieren.

Wenden Sie sich an das Beratungspersonal von Adobe oder die technischen Administrierenden, um mehr über die Aufbewahrungsfristen zu erfahren, die für Ihre Umgebung gelten, oder um individuelle Aufbewahrungsfristen festzulegen.

Beachten Sie, dass es mit der standardmäßigen Workflow-Funktionalität möglich ist, Aufbewahrungsfristen für jede benutzerdefinierte Tabelle einzurichten.

Nachfolgend finden Sie die standardmäßigen Aufbewahrungsfristen für Standardtabellen. Wann immer möglich und abhängig von Ihrer Datennutzung empfiehlt Adobe Ihnen, die empfohlenen Aufbewahrungsfristen einzuhalten, um die Performance Ihrer Campaign-Instanz zu verbessern.

* **Konsolidiertes Tracking**: 6 Monate (empfohlen: 1 Monat)
* **Versandlogs**: 6 Monate (empfohlen: 1 Monat)
* **Trackinglogs**: 6 Monate (empfohlen: 1 Monat)
* **Ereignisse**: 1 Monat
* **Statistiken zur Ereignisverarbeitung**: 6 Monate (empfohlen: 1 Monat)
* **Archivierte Ereignisse**: 6 Monate (empfohlen: 1 Monat)
* **Vorläufige Entitäten**: 7 Tage
* **Ignorierte Pipeline-Ereignisse**: 1 Monat
* **Versandwarnungen**: 1 Monat
* **Export-Audit**: 6 Monate (empfohlen: 1 Monat)
* **Sendungen**: 2 Jahre

## Aufbewahrungszeitraum für Sendungen {#deliveries}

<!-- By default, the retention period for deliveries is unlimited.-->

Ab dem 1. Juni 2025 sind nur noch Sendungen aus den letzten zwei Jahren im System verfügbar. Weitere Informationen finden Sie nachfolgend:

* Sendungen, die älter als zwei Jahre sind, werden dauerhaft entfernt und sind nicht mehr zugänglich.
* Diese Bereinigung umfasst nur gesendete und fehlgeschlagene Sendungen. Wiederkehrende Sendungen, Versandentwürfe und Vorlagen sind davon nicht betroffen.
* Sobald ein Versand entfernt wurde, werden auch alle verknüpften Tracking- oder Versandinformationen dauerhaft gelöscht.
* Marketing- oder Transaktionsversandvorlagen werden nicht gelöscht.
* Bei wiederkehrenden Sendungen werden untergeordnete Sendungen, deren Aggregat-Zeitraum auf Monat oder Jahr festgelegt ist, nicht gelöscht.

Wenn Sie Prozesse wie den Workflow **[!UICONTROL Header aus Versandvorlagen kopieren]** beschleunigen möchten, kann die Aufbewahrungsfrist für Sendungen reduziert werden. Bitte wenden Sie sich zu diesem Zweck an Ihre Kontaktperson beim Adobe-Support.

<!--

However, if there is a high volume of deliveries on your instance, you can update the **NmsCleanup_DeliveryPurgeDelay** option available from the **[!UICONTROL Administration]** > **[!UICONTROL Application settings]** menu.

Each time the **[!UICONTROL Database cleanup]** workflow is run, the deliveries meeting the conditions set for this option will be deleted.

-->

<!--

When updating the **NmsCleanup_DeliveryPurgeDelay** option, it is recommended to proceed gradually with multiple iterations. For example, you can start by setting the value to 300 days, then 180 days, then 120 days, and so on - making sure iterations are at least 2 days apart. Otherwise, the **[!UICONTROL Database cleanup]** workflow may take much longer because of a large number of deliveries to delete.

This action can help speeding up processes such as the **[!UICONTROL Copy headers from delivery templates]** workflow. Learn more on technical workflows in [this section](technical-workflows.md).

The default value for the **NmsCleanup_DeliveryPurgeDelay** option is `-1`. In this case, no delivery is deleted.

For example, if you set it to `180`, any non-template deliveries that have not been updated in the last 180 days will be deleted when the **[!UICONTROL Database cleanup]** workflow is run.

-->


