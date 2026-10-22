---
title: Campaign-Nachrichten mit POI-Daten personalisieren
description: Hier erfahren Sie, wie Sie durch die Integration von POI-Daten eine personalisierte Nachricht entsprechend dem Standort Ihrer Abonnenten erstellen.
audience: integrating
content-type: reference
topic-tags: working-with-campaign-and-analytics-for-mobile
feature: Audiences
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: fcc79829-902d-4547-87c5-8a213e1257b7
TQID: 'https://experienceleague.adobe.com/IaSdwDcX-TJSOGn9-9vbRi9zQmRkmyCXXlanq-FvGnQ'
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
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 100%
---
# Campaign-Nachrichten mit POI-Daten personalisieren{#personalizing-campaign-messages-with-point-of-interest-data}

Mit den von Abonnenten Ihrer Mobile App erfassten POI-Daten können Sie diesen Abonnenten über Adobe Campaign personalisierte Marketing-Nachrichten wie E-Mails senden.

Sie können auf POI-Daten nur mit Standardsendungen reagieren. [Transaktionsnachrichten](../../channels/using/getting-started-with-transactional-msg.md) können keine Standortdaten verwenden.

Die Reaktionszeit beträgt mindestens 10 Minuten.

Im Folgenden wird beschrieben, wie Sie Abonnenten, die innerhalb der letzten zwei Wochen Ihr Geschäft in Boston besucht haben, eine E-Mail senden können:

1. Erstellen Sie eine E-Mail-Marketing-Aktivität.
1. Ziehen Sie beim Bestimmen der Versand-Zielgruppe das Element **[!UICONTROL App-Abonnements]** in den Arbeitsbereich.

   ![](assets/poi_subscriptions_app.png)

   Die Verwaltung von Zielgruppen wird im Abschnitt [Zielgruppen bestimmen](../../audiences/using/creating-audiences.md) beschrieben.

1. Ziehen Sie im Fenster **[!UICONTROL Regel hinzufügen - Profil/App-Abonnements]** das Element **[!UICONTROL POI-Standortmitgliedschaft]** in den Arbeitsbereich.

   ![](assets/poi_add_rule_profile_subscription.png)

1. Geben Sie im Fenster **[!UICONTROL Regel hinzufügen - POI-Standortmitgliedschaft]** den Titel des POI ein, den Sie verwenden möchten.

   ![](assets/poi_location_subscription.png)

1. Wählen Sie im Feld **[!UICONTROL Filtertyp]** die Option **[!UICONTROL Relativ]** aus.
1. Markieren Sie die Option **[!UICONTROL In den letzten Tagen]** und geben Sie im entsprechenden Feld **[!UICONTROL 15]** ein.
1. Geben Sie an, wie oft der Benutzer den POI besucht haben muss.
1. Klicken Sie auf **[!UICONTROL Validieren]**, um Ihre Zielgruppe zu speichern.

   ![](assets/poi_subscriptions_app_audience_defined.png)

1. Fügen Sie zu Ihrer E-Mail Inhalt hinzu.

   ![](assets/poi_email_content.png)

1. Bestätigen Sie die Erstellung der Aktivität, um das Dashboard der E-Mail zu öffnen.
1. Senden Sie Ihre Nachricht.

Die E-Mail mit dem Angebot eines 10 %-Rabatts wird an Abonnenten gesendet, die:

* Ihr Geschäft in Boston mindestens einmal in den letzten zwei Wochen besucht haben,
* Hatten ihre Mobile App mindestens einmal während ihres Besuchs im Vordergrund geöffnet

**Verwandte Themen:**

* [E-Mails erstellen](../../channels/using/creating-an-email.md)
* [Inhalte erstellen](../../designing/using/personalization.md#example-email-personalization)
* [Nachrichten senden](../../sending/using/confirming-the-send.md)
