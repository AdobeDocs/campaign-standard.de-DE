---
title: Campaign-Dimensionen und -Metriken in Analytics
description: Hier erhalten Sie Informationen über die in Adobe Analytics verfügbaren Dimensionen, mit denen Ihre E-Mail-Sendungen in Adobe Campaign verfolgt werden können.
audience: integrating
content-type: reference
topic-tags: working-with-campaign-and-analytics
feature: Triggers
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: 6516c71a-efa8-4778-82bb-10615378f985
TQID: 'https://experienceleague.adobe.com/PSAzSStMFWofMteBu3jMSizD2kj1M9F7-0iO3dcugjY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 100%
---
# Campaign-Dimensionen und -Metriken in Analytics{#campaign-dimensions-and-metrics-in-analytics}

Durch die Integration mit Adobe Analytics in Adobe Campaign können Sie jetzt die Wirkung Ihrer E-Mail-Sendungen direkt in Adobe Analytics verfolgen.

Unten finden Sie die in Analytics verfügbaren **[!UICONTROL Campaign-Dimensionen]**:

<table> 
 <thead> 
  <tr> 
   <th> Dimension<br /> </th> 
   <th> Definition<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Kennung der Kampagne<br /> </td> 
   <td> Interner Kampagnenname, wie er in Campaign angezeigt wird<br /> </td> 
  </tr> 
  <tr> 
   <td> Kampagnentitel<br /> </td> 
   <td> Titel der Kampagne, wie er in Campaign angezeigt wird<br /> </td> 
  </tr> 
  <tr> 
   <td> Versandkennung<br /> </td> 
   <td> Interner Name des Versands, wie er in Campaign angezeigt wird.<br /> Beispielsweise ist DM1 ein wiederkehrender Versand, gemäß dem jede Woche ein untergeordneter Versand erfolgt. DM2, DM3 und DM4 werden in den ersten drei Wochen gesendet. In der Dimension "Versandkennung" werden dann die Ergebnisse für jeden Versand, also DM1 bis DM4, angezeigt. <br /> </td> 
  </tr> 
  <tr> 
   <td> Versandtitel<br /> </td> 
   <td> Titel des Versands, wie er in Campaign angezeigt wird<br /> </td> 
  </tr> 
  <tr> 
   <td> Kennung des ausgeführten Versands<br /> </td> 
   <td> Interner Name des Versands, wie er in Campaign angezeigt wird Dies betrifft nur Sendungen, die in Campaign bereits ausgeführt wurden.<br /> Beispielsweise ist DM1 ein wiederkehrender Versand, gemäß dem jede Woche ein untergeordneter Versand erfolgt. DM2, DM3 und DM4 werden in den ersten drei Wochen gesendet. In der Dimension "Kennung des ausgeführten Versands" werden die Ergebnisse für die ausgeführten Sendungen, nämlich die untergeordneten Sendungen DM2, DM3 und DM4, aufgeführt. <br /> </td> 
  </tr> 
  <tr> 
   <td> Titel des ausgeführten Versands<br /> </td> 
   <td> Titel des Versands, wie er in Campaign angezeigt wird. Dies betrifft nur Sendungen, die in Campaign bereits ausgeführt wurden.<br /> </td> 
  </tr> 
 </tbody> 
</table>

Unten finden Sie die in Analytics verfügbaren **[!UICONTROL Campaign-Metriken]**:

<table> 
 <thead> 
  <tr> 
   <th> Metrik<br /> </th> 
   <th> Definition<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Haben geklickt<br /> </td> 
   <td> Die Anzahl der Klicks auf einen Inhalt in einem Versand.<br /> </td> 
  </tr> 
  <tr> 
   <td> Zugestellt<br /> </td> 
   <td> Anzahl der erfolgreich gesendeten Nachrichten in Bezug auf die Gesamtzahl der gesendeten Nachrichten<br /> </td> 
  </tr> 
  <tr> 
   <td> Haben geöffnet<br /> </td> 
   <td> Anzahl der Öffnungen einer Nachricht in einem Versand.<br /> </td> 
  </tr> 
  <tr> 
   <td> Gesendet<br /> </td> 
   <td> Gesamtzahl der gesendeten Nachrichten<br /> </td> 
  </tr> 
  <tr> 
   <td> Rücksendungen insgesamt<br /> </td> 
   <td> Gesamtzahl der über alle Sendungen hinweg kumulierten Fehler und der automatischen Bounce-Verarbeitung in Bezug auf die Gesamtzahl der gesendeten Nachrichten<br /> </td> 
  </tr> 
  <tr> 
   <td> Einzelöffnungen<br /> </td> 
   <td> Anzahl der Empfänger, die den Versand geöffnet haben<br /> </td> 
  </tr> 
  <tr> 
   <td> Einzelklicks<br /> </td> 
   <td> Anzahl der Empfänger, die einen Inhalt in einem Versand angeklickt haben<br /> </td> 
  </tr> 
  <tr> 
   <td> Abgemeldet<br /> </td> 
   <td> Gesamtanzahl der Klicks auf den Abmelde-Link.<br /> </td> 
  </tr> 
 </tbody> 
</table>
