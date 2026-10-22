---
title: E-Mail-Rendering
description: Hier erfahren Sie Näheres zur E-Mail-Rendering-Funktion.
audience: sending
content-type: reference
topic-tags: preparing-and-testing-messages
feature: Send Time Optimization
role: User
level: Intermediate
exl-id: 31f4e557-55b3-4bf5-8d5d-9d412b7670a6
TQID: 'https://experienceleague.adobe.com/LTrGN21kDYUVuUOAY55S1cITYYhCVE9O-wJm0ubrtzI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: 0d3d7867-163e-5570-9cfc-7132e55fb049
    internal-label: Send Time Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '538'
ht-degree: 100%
---
# E-Mail-Rendering{#email-rendering}

Bevor Sie die Schaltfläche **[!UICONTROL Senden]** betätigen, sollten Sie sicherstellen, dass Ihre Nachricht in unterschiedlichen Web-Clients, Web-Mails und Geräten optimal dargestellt wird.

Zu diesem Zweck unterstützt Adobe Campaign das Rendering und stellt dessen Ergebnisse in einem entsprechenden Bericht zur Verfügung. Dadurch können Sie sich ansehen, wie Nachrichten je nach verwendetem Empfangsmedium beim Empfänger dargestellt werden.

Die für das **E-Mail-Rendering** in Adobe Campaign verfügbaren Clients für Mobilgeräte, SMS und Webmail finden Sie auf der Litmus-[Website](https://litmus.com/email-testing) (wählen Sie dazu die Option zum **Ansehen aller E-Mail-Clients** aus).

## E-Mail-Rendering generieren {#checking-the-email-rendering-report}

Nachdem Sie Ihren E-Mail-Versand erstellt und seinen Inhalt sowie die Zielpopulation definiert haben, folgen Sie den unten stehenden Schritten.

1. Wählen Sie **Zielgruppe** aus, um den Tab **[!UICONTROL Testprofile]** zu öffnen.

   ![](assets/email_rendering_05.png)

1. Definieren Sie über den Abfrage-Editor die Testprofile, die Sie verwenden möchten, einschließlich der Testprofile für das **E-Mail-Rendering**. Siehe [Über Testprofile](../../audiences/using/managing-test-profiles.md).

   ![](assets/email_rendering_06.png)

1. Bestätigen Sie Ihre Abfrage und speichern Sie Ihre Änderungen.
1. Verwenden Sie hierzu die Schaltfläche **[!UICONTROL Testen]** in der Aktionsleiste.

   ![](assets/email_rendering_07.png)

1. Wählen Sie die Option **[!UICONTROL E-Mail-Rendering]** aus und bestätigen Sie Ihre Auswahl mit der Schaltfläche **[!UICONTROL OK]**.

   ![](assets/email_rendering_08.png)

   >[!NOTE]
   >
   >Mit der Option **[!UICONTROL Testversand + E-Mail-Rendering]** können Sie gleichzeitig den Testversand und die E-Mail-Rendering-Funktion ausführen. Ihre Nachricht wird von den Empfängern des Testversands validiert und gleichzeitig können Sie auch feststellen, wie Ihre Nachricht in der Inbox des Empfängers dargestellt wird. In diesem Fall müssen Sie auch Testprofile mit der Proof-Funktion auswählen. Siehe [Über Testprofile](../../audiences/using/managing-test-profiles.md).

   Der Testversand wird durchgeführt.

1. Die Rendering-Miniaturansichten sind einige Minuten nach dem Versand der Nachrichten verfügbar. Um sie zu öffnen, wählen Sie **[!UICONTROL Testsendungen]** in der Dropdown-Liste **[!UICONTROL Zusammenfassung]** aus.

   ![](assets/email_rendering_03.png)

1. Wählen Sie in der Liste **[!UICONTROL Testsendungen]** das Symbol **[!UICONTROL Zugriff auf das E-Mail-Rendering]** aus.

   ![](assets/email_rendering_04.png)

Der E-Mail-Rendering-Bericht wird angezeigt. Siehe [Beschreibung des E-Mail-Rendering-Berichts](#email-rendering-report-description).

**Verwandte Themen**:

* [E-Mails erstellen](../../channels/using/creating-an-email.md)
* [Testversand durchführen](../../sending/using/sending-proofs.md)
* [Abfrage-Editor](../../automating/using/editing-queries.md#about-query-editor)

## E-Mail-Rendering-Bericht {#email-rendering-report-description}

Dieser Bericht enthält Informationen zum E-Mail-Rendering, d. h. zur Darstellung der E-Mail in der Inbox des Empfängers. E-Mail-Renderings können unterschiedlich aussehen, je nachdem ob die E-Mail in einem Browser, auf einem Mobilgerät oder über eine E-Mail-Anwendung geöffnet wird.

### E-Mail-Rendering-Token

Die Anzahl der verfügbaren Renderings ist in Ihrem Lizenzvertrag vermerkt. Mit jedem Versand, bei dem die Option **E-Mail-Rendering** aktiviert ist, werden Ihre verfügbaren Renderings (auch Token genannt) um eins verringert.

Token gelten für jedes einzelne Rendering, und nicht für den gesamten E-Mail-Rendering-Bericht. Das bedeutet:

* **Jedes Mal**, wenn ein E-Mail-Rendering-Bericht erstellt wird, wird pro E-Mail-Client ein Token abgezogen: ein Token für das Rendering in Outlook 2000, einer für das Rendering in Outlook, einer für das Rendering in Apple Mail usw.

* Wenn Sie **für denselben Versand** das E-Mail-Rendering wiederholen, wird die Anzahl der verfügbaren Token nochmals um die Anzahl der erzeugten Renderings reduziert.

### Zusammenfassung des Berichts

Die Zusammenfassung des Berichts zeigt die Anzahl an empfangenen, als Spam gekennzeichneten und nicht empfangenen Nachrichten oder die Anzahl an Nachrichten, deren Empfang ausstehend ist.

![](assets/inbox_rendering_report.png)

Der Bericht ist in drei Bereiche unterteilt: **[!UICONTROL Mobilgeräte]**, **[!UICONTROL E-Mail-Clients]** und **[!UICONTROL Webmails]**. Scrollen Sie im Bericht nach unten, um alle in diese drei Kategorien eingeteilten Renderings anzusehen.

![](assets/inbox_rendering_report_3.png)

Klicken Sie auf eine der Karten, um das entsprechende Rendering im Detail anzusehen. Das Rendering wird für das jeweils ausgewählte Empfangsmedium angezeigt.

![](assets/inbox_rendering_report_2.png)

Mithilfe des Tabs **[!UICONTROL Technische Daten]** lassen sich weitere Informationen wie die Daten des Empfangs und der Rendering-Aufnahme sowie die vollständigen Header von E-Mails abrufen.
