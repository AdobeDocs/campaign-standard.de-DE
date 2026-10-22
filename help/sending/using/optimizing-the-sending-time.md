---
title: Versandzeitpunkt optimieren
description: Hier erfahren Sie, wie Sie den Versandzeitpunkt festlegen und die Öffnungsrate Ihrer Nachrichten verbessern.
audience: sending
content-type: reference
topic-tags: sheduling-messages
feature: Send Time Optimization
role: User
level: Intermediate
exl-id: f35b46c6-de88-4efa-b3b7-8bb9024e40a8
TQID: 'https://experienceleague.adobe.com/FjL5t1ohvrgDdqLiCr03z1Nbq6IukIBysKkmXJ7561c'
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
source-wordcount: '306'
ht-degree: 73%
---
# Versandzeitpunkt optimieren{#optimizing-the-sending-time}

Um die Öffnungsrate Ihrer Nachrichten zu erhöhen, können Sie für jeden Empfänger manuell einen Versandzeitpunkt festlegen. Jedes Profil erhält dann die Nachricht zum spezifizierten Zeitpunkt.

Der Versandzeitpunkt kann auf Versandebene oder mit einem Workflow definiert werden.

Je nach der Auslastung des Servers und der Anzahl der weiteren Zustellversuche wird versucht, E-Mail-Nachrichten zu dem für jeden Empfänger festgelegten Zeitpunkt zu versenden.

* Die weiteren Zustellversuche hängen vom ISP und Ihrer Reputation ab. Wenn die Nachricht nicht beim ersten Versuch akzeptiert wird, werden möglicherweise mehrere weitere Zustellversuche unternommen. Näheres wird in Abschnitt [Liste der E-Mail-Kanal-Parameter](../../administration/using/configuring-email-channel.md) beschrieben.
* Wegen unzureichender Bandbreite können Verzögerungen beim Empfang der E-Mails auftreten.

Den tatsächlichen Versandzeitpunkt an jeden Empfänger finden Sie in den [Versandlogs](../../sending/using/monitoring-a-delivery.md#sending-logs).

Mehrere Optionen sind verfügbar:

* **[!UICONTROL Keine Optimierung]**: Der Versandzeitpunkt basiert auf der Zeitzone des Benutzers.

  Wenn Ihre Zeitzone beispielsweise GMT+1 lautet und Sie 9:00 Uhr im Feld **[!UICONTROL Versand starten von]** eingeben, erhält ein Empfänger in der Zeitzone GMT+3 die Nachricht um 11:00 Uhr Ortszeit für diesen Empfänger.

* **[!UICONTROL In der Zeitzone des Empfängers senden]**: Alle Empfänger erhalten die Nachricht unter Berücksichtigung ihrer Zeitzone.

  Wenn Sie beispielsweise 9:00 Uhr im Feld **[!UICONTROL Versand starten von]** eingeben, erhält ein Empfänger in der Zeitzone GMT+3 die Nachricht um 9:00 Uhr Ortszeit für diesen Empfänger.

  Siehe [Nachrichten in der Zeitzone des Empfängers senden](../../sending/using/sending-messages-at-the-recipient-s-time-zone.md).

* **[!UICONTROL Zu einem durch eine Formel definierten Datum senden]**: Jeder Empfänger erhält die Nachricht zu einem mit der speziellen Formel konfigurierten Zeitpunkt.

  Siehe [Versanddatum berechnen](../../sending/using/computing-the-sending-date.md).
