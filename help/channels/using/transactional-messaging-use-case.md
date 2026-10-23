---
title: Anwendungsfall für Transaktionsnachrichten
description: Machen Sie sich mit einem durchgehenden Beispiel des Transaktionsnachrichtenversands in Adobe Campaign vertraut.
audience: channels
content-type: reference
topic-tags: transactional-messaging
context-tags:
feature: Transactional Messaging
role: User
level: Intermediate
exl-id: ee1a9705-4c21-4d46-a178-fde2e059f443
TQID: 'https://experienceleague.adobe.com/beuMQ7GupAVxjEH26EcBTunk6geaBCTQr9yP4NNSHqs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '534'
ht-degree: 100%
---
# Anwendungsfall für Transaktionsnachrichten {#transactional-messaging-use-case}

In diesem Beispiel möchten Sie die Transaktionsnachrichtenfunktion von Adobe Campaign verwenden, um nach jedem Einkauf auf Ihrer Website eine Bestätigungs-E-Mail zu senden und Ihre Kunden anhand ihrer CRM-ID zu identifizieren.

Die Voraussetzungen sind wie folgt:

* Stellen Sie sicher, dass die Ressource **[!UICONTROL Profil]** entsprechend der CRM-ID um ein neues Feld erweitert wurde.

* Erstellen und veröffentlichen Sie eine benutzerdefinierte Ressource, die Käufen entspricht, und verknüpfen Sie sie mit der Ressource **[!UICONTROL Profil]**. Auf diese Weise können Sie Informationen aus dieser Ressource zur Anreicherung des Nachrichteninhalts abrufen.

Weitere Informationen zum Erweitern, Erstellen und Veröffentlichen von Ressourcen finden Sie in [diesem Abschnitt](../../developing/using/key-steps-to-add-a-resource.md).

Die wichtigsten Schritte zur Implementierung dieses Anwendungsfalls werden nachfolgend beschrieben.

>[!NOTE]
>
>Eine grafische Darstellung des allgemeinen Transaktionsnachrichtenprozesses finden Sie in [diesem Schema](../../channels/using/getting-started-with-transactional-msg.md#key-steps).

## Schritt 1: Ereigniskonfiguration erstellen und veröffentlichen {#create-event-configuration}

1. Erstellen Sie ein neues Ereignis über den **[!UICONTROL E-Mail-Kanal]**. Siehe [Erstellen eines Ereignisses](../../channels/using/configuring-transactional-event.md#creating-an-event).

1. Wählen Sie die Zielgruppendimension **[!UICONTROL Profil]** aus, um eine [profilbasierte Transaktionsnachricht](../../channels/using/configuring-transactional-event.md#profile-based-transactional-messages) zu erstellen.

1. Definieren Sie die Attribute, die zur Personalisierung der Transaktionsnachricht verfügbar sein sollen. Fügen Sie in diesem Beispiel die Felder &quot;CRM-ID&quot; und &quot;Produkt-ID&quot; hinzu. Siehe [Ereignisattribute definieren](../../channels/using/configuring-transactional-event.md#defining-the-event-attributes).

   ![](assets/message-center_usecase1.png)

1. Um den Inhalt der Nachricht mit Informationen über die Käufe des Kunden anzureichern, erstellen Sie eine Anreicherung, die auf die **[!UICONTROL Kauf]**-Ressource abzielt. Siehe [Ereignisse anreichern](../../channels/using/configuring-transactional-event.md#enriching-the-transactional-message-content).

   ![](assets/message-center_usecase2.png)

1. Erstellen Sie eine Join-Bedingung zwischen dem zuvor zum Ereignis hinzugefügten Feld &quot;Produkt-ID&quot; und dem entsprechenden Feld in der Ressource **[!UICONTROL Kauf]**.

   ![](assets/message-center_usecase3.png)

1. Da dies für profilbasierte Ereignisse obligatorisch ist, müssen Sie auch eine Anreicherung erstellen, die auf die **[!UICONTROL Profil]**-Ressource abzielt.

1. Erstellen Sie eine Join-Bedingung zwischen dem zuvor zur Nachricht hinzugefügten Feld &quot;CRM-ID&quot; und dem entsprechenden Feld in der erweiterten Ressource **[!UICONTROL Profil]**. <!--What's the purpose to have created a CRM ID for this event and to have the CRM ID as a join condition? could it be any other field provided you created it in the event?-->.

   ![](assets/message-center_usecase4.png)

1. Wählen Sie dann im Bereich **[!UICONTROL Zielgruppenbestimmungs-Anreicherung]** die Anreicherung der Ressource **[!UICONTROL Profil]** aus, die beim Versand als Zielgruppe verwendet wird.

   ![](assets/message-center_usecase5.png)

1. Erstellen Sie eine Vorschau und veröffentlichen Sie das Ereignis. Siehe [Erstellen einer Vorschau und Veröffentlichen des Ereignisses](../../channels/using/publishing-transactional-event.md#previewing-and-publishing-the-event).

## Schritt 2: Transaktionsnachricht bearbeiten und veröffentlichen {#create-transactional-message}

1. Wechseln Sie zu der Transaktionsnachricht, die beim Veröffentlichen des Ereignisses automatisch erstellt wurde. Siehe [Transaktionsnachrichten aufrufen](../../channels/using/editing-transactional-message.md#accessing-transactional-messages).

1. Bearbeiten und personalisieren Sie die Nachricht. Siehe [Profil-Transaktionsnachrichten bearbeiten](../../channels/using/editing-transactional-message.md#editing-profile-transactional-message).

1. Durch Abstimmung mit dem Feld „CRM-ID“, das Sie der Ressource **[!UICONTROL Profil]** hinzugefügt haben, haben Sie direkten Zugriff auf alle Profilinformationen, um Ihre Nachricht zu [personalisieren](../../designing/using/personalization.md#inserting-a-personalization-field).

   ![](assets/message-center_usecase6.png)

1. Durch Abstimmung mit dem Feld „Produkt-ID“ können Sie den Inhalt der Nachricht mit Informationen zu den Käufen des Kunden anreichern, indem Sie ein Feld aus der Ressource **[!UICONTROL Kauf]** hinzufügen.

   ![](assets/message-center_usecase7.png)

   Wählen Sie dazu **[!UICONTROL Personalisierungsfeld einfügen]** aus der kontextuellen Symbolleiste aus. Öffnen Sie unter dem Knoten **[!UICONTROL Kontext]** > **[!UICONTROL Transaktionsereignis]** > **[!UICONTROL Ereigniskontext]** den Knoten, der der benutzerdefinierten Ressource **[!UICONTROL Kauf]** entspricht und wählen Sie ein beliebiges Feld aus.

1. Sie können Ihre Nachricht mit einem spezifischen Testprofil testen. Siehe [Transaktionsnachricht testen](../../channels/using/testing-transactional-message.md#testing-a-transactional-message).

1. Sobald der Inhalt fertig ist, speichern Sie die Änderungen und veröffentlichen Sie die Nachricht. Siehe [Transaktionsnachricht veröffentlichen](../../channels/using/publishing-transactional-message.md#publishing-a-transactional-message).

## Schritt 3: Ereignisaktivierung integrieren {#integrate-event-trigger}

Integrieren Sie das Ereignis in Ihre Website. Siehe [Ereignis-Aktivierung integrieren](../../channels/using/getting-started-with-transactional-msg.md#integrate-event-trigger).

## Schritt 4: Nachrichtenversand {#message-delivery}

Nachdem alle diese Schritte ausgeführt wurden, erhalten Kunden beim Kauf von Produkten auf Ihrer Website eine persönliche Bestätigungs-E-Mail mit Informationen zum Kauf.
