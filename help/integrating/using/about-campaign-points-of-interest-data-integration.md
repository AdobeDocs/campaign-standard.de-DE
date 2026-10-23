---
title: Über die Integration von Campaign-POI-Daten
description: Durch die Integration mit Adobe Campaign können Sie Ihren Mobile-App-Abonnenten anhand der von ihnen erfassten POI-Daten standortbasierte Marketing-Nachrichten senden.
audience: integrating
content-type: reference
topic-tags: working-with-campaign-and-analytics-for-mobile
feature: Audiences
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: 358194f9-34ce-4dd5-b9b2-1a7d541879ab
TQID: 'https://experienceleague.adobe.com/NMHm-sHLhsjMqprniSnxca27zpoxGEhRGKlt1IJXfVg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '202'
ht-degree: 100%
---
# Über die Integration von Campaign-POI-Daten{#about-campaign-points-of-interest-data-integration}

Zusätzlich zum Tracken der Online-Anwesenheit von Kunden können Sie auch Informationen zu ihrem physischen Standort nutzen. Durch die Integration mit Adobe Analytics for Mobile können Sie Abonnenten Ihrer Mobile App mit Adobe Campaign standortbasierte Marketing-Nachrichten senden.

Ein POI wird durch einen Breitengrad, einen Längengrad, einen Radius sowie einen Titel bestimmt. Die entsprechende Definition finden Sie in der [Adobe-Mobile-Services](https://experienceleague.adobe.com/docs/mobile-services/using/home.html?lang=de)-Benutzeroberfläche.

Wenn ein Abonnent Ihre Mobile App öffnet und sein Standort mit einem POI übereinstimmt, erfasst Adobe Campaign die Daten mithilfe des Experience Cloud Mobile SDK. Sie können dann auf der Basis dieser Informationen personalisierte Nachrichten versenden (z. B. E-Mails, Push-Benachrichtigungen, SMS).

Beispielsweise könnten Sie Kunden, die Ihre Anwendung nutzen und innerhalb der letzten zwei Wochen eines Ihrer Geschäfte in Boston besucht haben, ein Angebot mit einem 10 %-Rabatt übermitteln.

Ein Anwendungsbeispiel wird im Abschnitt [Campaign-Nachrichten mit POI-Daten personalisieren](../../integrating/using/personalizing-campaign-messages-with-point-of-interest-data.md) beschrieben.
