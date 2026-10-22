---
title: Eine Push-Benachrichtig erstellen und senden
description: Diese Schritte zeigen Ihnen, wie Sie mit Adobe Campaign einen einmaligen Push-Benachrichtigungs-Versand erstellen können.
audience: channels
content-type: reference
topic-tags: push-notifications
context-tags: delivery,mobileAppContent,back
feature: Push
role: User
level: Intermediate
exl-id: 41b83014-aea9-4ec2-b20e-c0a05bcad503
TQID: 'https://experienceleague.adobe.com/gTGkg0NPjtcDsY5RcaVwHklBVZ-dpLAe5qM9fcS9Bj4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '910'
ht-degree: 100%
---
# Push-Benachrichtigung vorbereiten und senden{#preparing-and-sending-a-push-notification}

## Benachrichtigung vorbereiten {#preparing-the-notification}

Die Erstellung einer Push-Benachrichtigung in Adobe Campaign umfasst folgende Etappen:

1. Erstellen Sie im Fenster **[!UICONTROL Marketing-Aktivitäten]**[eine neue Marketing-Aktivität](../../start/using/marketing-activities.md#creating-a-marketing-activity).

   Eine einzelne Push-Benachrichtigung kann auch in einer [Kampagne](../../start/using/marketing-activities.md#creating-a-marketing-activity) oder auf der [Startseite](../../start/using/interface-description.md#home-page) von Adobe Campaign erstellt werden.

   Es besteht außerdem die Möglichkeit, eine Aktivität für einen Push-Benachrichtigungsversand innerhalb eines Workflows zu verwenden. Diese Aktivität wird im Abschnitt [Push-Benachrichtigungsversand](../../automating/using/push-notification-delivery.md) beschrieben.

1. Wählen Sie **[!UICONTROL Push-Benachrichtigungen aus]**.
1. Wählen Sie eine Vorlage aus.

   ![](assets/push_notif_type.png)

   Standardmäßig haben Sie die Wahl zwischen zwei Vorlagen:

   * **[!UICONTROL Push-Benachrichtigungen an Campaign-Profile senden]**: Verwenden Sie diese Vorlage, um die Adobe Campaign-CRM-Profile auszuwählen, die sich bei Ihrer Mobile App angemeldet und ausdrücklich um die Zusendung von Push-Benachrichtigungen ersucht haben. Sie können [Personalisierungsfelder](../../designing/using/personalization.md#inserting-a-personalization-field) in Ihre Push-Benachrichtigung einfügen, wie etwa den Vornamen des Empfängers.
   * **[!UICONTROL Push-Benachrichtigung an App-Abonnenten senden]**: Mit dieser Vorlage können Sie eine Push-Benachrichtigung an alle bekannten und anonymen Benutzer einer Mobile App senden, die Benachrichtigungen von Ihrer App erhalten möchten. Sie können diese Nachrichten mit Daten personalisieren, die von Ihrer Mobile App stammen.

   Es stehen auch mehrsprachige Vorlagen zur Auswahl. Weiterführende Informationen dazu finden Sie unter [Mehrsprachige Push-Benachrichtigungen erstellen](../../channels/using/creating-a-multilingual-push-notification.md).

   Weiterführende Informationen zu Vorlagen finden Sie im Abschnitt [Marketingaktivitäten-Vorlagen](../../start/using/marketing-activity-templates.md).

1. Geben Sie die Eigenschaften der Push-Benachrichtigung ein und wählen Sie im Feld **[!UICONTROL Mobile App einem Versand zuordnen]** die entsprechende Mobile App aus.

   Bitte beachten Sie, dass in der Dropdown-Liste sowohl SDK V4- als auch Experience Platform SDK-Anwendungen enthalten sind.

   ![](assets/push_notif_properties.png)

   Sie können die Push-Benachrichtigung mit einer Kampagne verknüpfen. Wählen Sie diese dazu aus den bereits existierenden Kampagnen aus.

1. Im darauffolgenden Bildschirm besteht die Möglichkeit, eine Zielgruppe zu definieren (beispielsweise alle VIP-Kunden, die eine bestimmte Mobile App abonniert haben). Weiterführende Informationen dazu finden Sie im Abschnitt [Erstellung von Zielgruppen](../../audiences/using/creating-audiences.md).

   Ihre Zielgruppe wird automatisch auf der Basis der Mobile App gefiltert, die im vorherigen Schritt ausgewählt wurde.

   ![](assets/push_notif_audience.png)

1. Sie können jetzt Ihre Push-Benachrichtigung anpassen. Wählen Sie zuerst den Nachrichtenstil aus: **[!UICONTROL Alert/Message/Badge]** oder **[!UICONTROL Stilles Pushen]**. Die Typen von Push-Benachrichtigungen werden im Abschnitt [Über Push-Benachrichtigungen](../../channels/using/about-push-notifications.md) beschrieben.

   Bearbeiten Sie den Inhalt Ihrer Push-Benachrichtigung und definieren Sie die erweiterten Optionen. Siehe [Push-Benachrichtigung anpassen](../../channels/using/customizing-a-push-notification.md).

   ![](assets/push_notif_content.png)

   Der Push-Benachrichtigungs-Inhalt und die Optionen, die hier konfiguriert werden, werden in Form von Payload an Ihr Mobile App übertragen. Die Struktur der Payload wird in der Technote [Payload-Struktur der Push-Nachrichten in Campaign Standard verstehen](../../administration/using/push-payload.md) beschrieben.

1. Wählen Sie **[!UICONTROL Erstellen]** aus.

   ![](assets/push_notif_content_2.png)

1. Vor dem Versand der Benachrichtigung können Sie diese mit Testprofilen testen und überprüfen, wie die Benachrichtigung in der Inbox der Empfänger dargestellt wird. Wählen Sie in der Versandzusammenfassung **[!UICONTROL Zielgruppen]** und danach den Tab **[!UICONTROL Testprofile]** aus.

   Weiterführende Informationen zum Senden von Testnachrichten finden Sie in [Testprofile](../../sending/using/sending-proofs.md).

1. Wählen Sie Ihre Testprofile und danach **[!UICONTROL Vorschau]** aus, um die Benachrichtigung anzuzeigen: Der Inhalt wird mit den Daten des jeweiligen Testprofils personalisiert.
1. Überprüfen Sie das Layout der Push-Benachrichtigung auf unterschiedlichen Geräten: Wählen Sie iPhone, Android-Smartphone, iPad oder Android-Tablet aus, um sich die jeweilige Darstellung in der Vorschau anzusehen.

   ![](assets/push_notif_preview.png)

1. Die **[!UICONTROL Geschätzte Payload-Größe]** ist eine ungefähre Schätzung auf der Basis von Testprofildaten. Die tatsächliche Payload-Größe kann davon abweichen. Die maximale Größe einer Nachricht beträgt 4 KB.

   >[!CAUTION]
   >
   >Wenn die Payload-Größe die 4-KB-Grenze überschreitet, wird die Nachricht nicht zugestellt.

Beachten Sie, dass die Personalisierungsdaten sich auf die Größe der Nachricht auswirken.

## Benachrichtigung senden {#sending-the-notification}

Push-Benachrichtigungen können an eine ausgewählte Zielgruppe in Adobe Campaign gesendet werden, indem die Kriterien der Zielgruppe definiert werden. Beispielsweise besteht die unten ausgewählte Zielgruppe aus vier Mobile-App-Abonnenten.

1. Wählen Sie **[!UICONTROL Vorbereiten]** aus, um die Zielgruppe zu berechnen und die Benachrichtigungen zu erstellen.

   ![](assets/push_send_1.png)

1. Nach dem erfolgreichen Abschluss der Vorbereitung werden im Fenster **[!UICONTROL Bereitstellung]** die folgenden KPIs angezeigt: **[!UICONTROL Zielgruppe]** und **[!UICONTROL Zu senden]**. Beachten Sie, dass die Anzahl der Profile in **[!UICONTROL Zu senden]** aufgrund von Ausschlüssen niedriger ist als in **[!UICONTROL Zielgruppe]**. Die Ausschlüsse können durch Auswahl der Schaltfläche ![](assets/lp_link_properties.png) am unteren Rand des Fensters **[!UICONTROL Bereitstellung]** aufgerufen werden.

   ![](assets/push_send_2.png)

1. Im Tab **[!UICONTROL Ausschlusslogs]** befinden sich die Liste aller vom Versand an die Zielgruppe ausgeschlossenen Nachrichten sowie der Ausschlussgrund.

   In unserem Beispiel sehen wir, dass einer unserer Mobile-App-Abonnenten ausgeschlossen wurde, weil seine Adresse auf der Blockierungsliste steht, und die anderen Abonnenten, weil ihr Profil ein Duplikat war.

   ![](assets/push_send_5.png)

1. Wählen Sie den Tab **[!UICONTROL Ausschlussgründe]** aus, um die Anzahl der ausgeschlossenen Nachrichten anzuzeigen.

   ![](assets/push_send_7.png)

1. Wählen Sie dann **[!UICONTROL Bestätigen]** aus, um mit dem Versand der Push-Benachrichtigungen zu beginnen.
1. Prüfen Sie den Status Ihres Versands über das Nachrichten-Dashboard und die entsprechenden Protokolle. Weiterführende Informationen dazu finden Sie unter [Nachrichten versenden](../../sending/using/confirming-the-send.md) und [Versandlogs](../../sending/using/monitoring-a-delivery.md#delivery-logs).

   In diesem Beispiel wird im Nachrichten-Dashboard angezeigt, dass Adobe Campaign versucht hat, zwei Push-Benachrichtigungen zu senden: eine wurde erfolgreich zugestellt und die andere ist fehlgeschlagen. Wenn Sie feststellen möchten, warum der Versand Fehler enthält, wählen Sie die Schaltfläche ![](assets/lp_link_properties.png) am unteren Rand des Fensters **[!UICONTROL Bereitstellung]** aus.

   ![](assets/push_send_4.png)

1. Wählen Sie im Fenster **[!UICONTROL Bereitstellung]** den Tab **[!UICONTROL Versandlogs]** aus, um auf die Liste gesendeter Push-Benachrichtigungen und ihren Status zuzugreifen. Bei diesem Versand wurde die eine Push-Benachrichtigung erfolgreich gesendet, während die andere wegen eines fehlerhaften Geräte-Tokens fehlgeschlagen ist. Dieser Abonnent wird dann auf die Blockierungsliste gesetzt und erhält keine weiteren Sendungen mehr.

   >[!NOTE]
   >
   >Die Gründe dafür können diverse Fehler im Anschluss an die Verarbeitung durch Adobe Campaign sein. Im Fall von Fehlern beim Provider, wie apns und FCM, werden diese im Grund aufgeführt. Weiterführende Informationen über Fehler bei Providern finden Sie in der Dokumentation von [Apple](https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/CommunicatingwithAPNs.html) und [Android](https://firebase.google.com/docs/cloud-messaging/http-server-ref).

   ![](assets/push_send_6.png)

Jetzt können Sie die Wirkung Ihres Push-Benachrichtigungs-Versands mit dynamischen Berichten ermitteln.

**Verwandte Themen:**

* [Bericht zu Push-Benachrichtigungen](../../reporting/using/push-notification-report.md)
* [Push-Benachrichtigungen in einem Workflow versenden](../../automating/using/push-notification-delivery.md)
