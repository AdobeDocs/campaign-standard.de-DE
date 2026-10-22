---
title: Integration von Campaign mit Analytics konfigurieren
description: Hier erfahren Sie, wie Sie die Integration von Adobe Analytics konfigurieren müssen, um die Wirkung Ihrer E-Mail-Sendungen zu messen.
audience: integrating
content-type: reference
topic-tags: working-with-campaign-and-analytics
feature: Triggers
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: a6748b4b-36c5-4961-a599-ace73a8504cc
TQID: 'https://experienceleague.adobe.com/bt1FQbafwhEuRao-YFhynO-ecg5EaiUDskSFvxuFv-k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '269'
ht-degree: 100%
---
# Integration von Campaign mit Analytics konfigurieren{#configure-campaign-analytics-integration}

Durch diese Integration können Sie Ihre KPI-Daten direkt von Adobe Campaign an Adobe Analytics Standard oder Premium übertragen.

Für die Integration von Adobe Campaign Standard mit Adobe Analytics müssen Sie zunächst das externe mit Adobe Analytics verknüpfte Konto konfigurieren.

Externe Konten und technische Workflows können nur vom funktionalen Administrator der Plattform verwaltet werden.

1. Greifen Sie mithilfe des Adobe Campaign-Logos oben links im Bildschirm und der Schaltflächen **[!UICONTROL Administration > Anwendungskonfiguration > externe Konten auf das entsprechende Menü zu]**.
1. Wählen Sie das externe Konto **[!UICONTROL KPIs mit Adobe Analytics teilen]** aus.

   ![](assets/analytics_2.png)

1. Geben Sie Ihren **[!UICONTROL Webdienst-Benutzernamen]** und die **[!UICONTROL Geheimfrage für Webdienst]** im Feld **[!UICONTROL Verbindung]** ein.

   Diese Parameter können in Analytics durch die Auswahl von **[!UICONTROL Admin > Unternehmenseinstellungen > Webdienste abgerufen werden]**.

   ![](assets/analytics_1.png)

1. Verwenden Sie die Schaltfläche **[!UICONTROL Report Suites aktualisieren]**.
1. Wählen Sie in der Dropdown-Liste **[!UICONTROL Standard-Report-Suite von Analytics]** die Adobe-Analytics-Report-Suite aus, die Sie mit Adobe Campaign-Daten anreichern möchten.

   Ihr externes Konto steht nun bereit und ist mit Adobe Analytics verknüpft. Sie können es jederzeit deaktivieren, indem Sie die Option **[!UICONTROL Aktiviert]** aktivieren.

   ![](assets/analytics.png)

Der technische Workflow **[!UICONTROL KPIs mit Adobe Analytics teilen]** wird jetzt automatisch gestartet und kann im erweiterten Menü über die Schaltflächen **[!UICONTROL Administration > Anwendungskonfiguration > Workflow]** aufgerufen werden. Dieser technische Workflow kann bis zu sechs Monate alte Broadlogs beibehalten. Beachten Sie, dass dieser Workflow inkrementell ist und die Daten vom Vortag überträgt.

![](assets/analytics_3.png)

Ihre Daten sind nun in Adobe Analytics verfügbar.

**Verwandte Themen:**

* [Externe Konten](../../administration/using/external-accounts.md)
* [Technische Workflows](../../administration/using/technical-workflows.md)
* Video [Share KPIs for integrated Campaign reporting](https://helpx.adobe.com/de/marketing-cloud/how-to/email-marketing.html)
