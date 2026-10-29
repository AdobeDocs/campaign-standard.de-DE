---
title: Nachrichten in der Zeitzone des Empfängers senden
description: Hier erfahren Sie, wie Sie Nachrichten in der Zeitzone des Empfängers senden.
audience: sending
content-type: reference
topic-tags: sheduling-messages
feature: Proofs
role: User
level: Intermediate
exl-id: 48f222bd-9c2f-4eeb-a12b-bbfc62119024
TQID: 'https://experienceleague.adobe.com/0ZBuZihQqaowNG6y5gzkh5Vpz86e6pjmTRd5bNDPGxg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: 458b98fa-9d41-55f3-9c8e-3aeb5c95457a
    internal-label: Proofs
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
workflow-type: ht
source-wordcount: '424'
ht-degree: 100%
---
# Nachrichten in der Zeitzone des Empfängers senden{#sending-messages-at-the-recipient-s-time-zone}

Wenn bei einer Kampagne das Datum und die Uhrzeit wichtig sind, können Sie den Versand so terminieren, dass die Ortszeit eines jeden Empfängers berücksichtigt wird. Ihre Empfänger erhalten dann E-Mails, SMS-Nachrichten oder Push-Benachrichtigungen zum von Ihnen festgelegten Zeitpunkt in ihrer eigenen Zeitzone.

>[!NOTE]
>
>Um diese Funktion verwenden zu können, muss in allen von Ihrem Versand eingeschlossenen Profilen in den Eigenschaften im Bereich **[!UICONTROL Adresse]** eine Zeitzone angegeben sein. Nähere Informationen zum Zugriff auf Profileigenschaften erhalten Sie in [diesem Abschnitt](../../audiences/using/editing-profiles.md).

Zum Senden einer Nachricht in der Zeitzone des Empfängers können Sie auch die Aktivität **[!UICONTROL Planung]** in einem Workflow verwenden. Weiterführende Informationen hierzu finden Sie auf dieser [Seite](../../automating/using/scheduler.md).

Im folgenden Beispiel möchten wir allen Kunden auf der ganzen Welt einen nur am Valentinstag gültigen Gutschein-Code senden. Damit im Laufe des Tages ausreichend Zeit zur Nutzung bleibt, muss die gesamte Kundschaft Ihre Nachricht je nach Zeitzone am 14. Februar um 8:00 Uhr erhalten.

1. Beginnen Sie mit der Erstellung Ihres Versands – in unserem Fall einer E-Mail – im Tab **[!UICONTROL Marketing-Aktivitäten]**. Weiterführende Informationen zur Versanderstellung finden Sie in diesem [Abschnitt](../../channels/using/creating-an-email.md).
1. Klicken Sie nach der Erstellung Ihrer Valentinstags-E-Mail auf **[!UICONTROL Erstellen]**, um das Versand-Dashboard zu öffnen. Weiterführende Informationen zur Erstellung von E-Mails finden Sie auf dieser [Seite](../../designing/using/personalization.md#example-email-personalization).

   ![](assets/send-time_opt_valentine_1.png)

1. Wählen Sie im Versand-Dashboard die Kachel **[!UICONTROL Planung]**.

   ![](assets/send-time_opt_valentine_2.png)

1. Wählen Sie die Option **[!UICONTROL Nachrichtenversand am unten angegebenen Datum]** aus. Legen Sie dann im Feld **[!UICONTROL Start des Versands am]** das Kontaktdatum fest, in unserem Fall den 14. Februar um 8:00 Uhr, sodass alle Empfangenden die Nachricht am Valentinstag erhalten.

   ![](assets/send-time_opt_valentine.png)

1. Wählen Sie im Feld **[!UICONTROL Zeitzone des Kontaktdatums]** aus, in welcher Zeitzone Ihr Versand standardmäßig durchgeführt werden soll.

   Wenn die **[!UICONTROL Zeitzone]** **[!UICONTROL Standard]** lautet, erhält der Empfänger die Nachricht entsprechend der hier ausgewählten Zeitzone.

1. Wählen Sie im Dropdown-Menü **[!UICONTROL Versandzeitpunkt für jeden Empfänger optimieren]** die Option **[!UICONTROL In der Zeitzone des Empfängers senden]** aus. Dadurch erhalten die Empfänger die Valentinstags-E-Mail am 14. Februar ihrer Zeitzone.

   ![](assets/send-time_opt_valentine_3.png)

1. Bestätigen Sie den Zeitplan Ihres Versands und klicken Sie auf die Schaltfläche **[!UICONTROL Vorbereiten]** und danach auf **[!UICONTROL Bestätigen]**.

   Nehmen Sie die Validierung mindestens 24 Stunden vor dem Versand vor. Andernfalls könnten manche Empfänger abhängig von ihrem Standort den Versand schon vor dem Valentinstag erhalten.

   ![](assets/send-time_opt_valentine_4.png)

Unabhängig davon, wo sie sich befinden, erhalten alle Empfangenden die Nachricht am 14. Februar um 8:00 Uhr Ortszeit.
