---
title: Wichtigste Schritte im Nachrichtenversand
description: Diese Schritte zeigen Ihnen, wie Sie Nachrichten mit Adobe Campaign erstellen und senden können.
audience: channels
content-type: reference
topic-tags: about-communication-channels
feature: Overview
role: User
level: Beginner
exl-id: a903d7e2-7654-46b3-bc61-4653a065faad
TQID: 'https://experienceleague.adobe.com/jEwlV4sdPtwlYNW-3uSWMBJOOCiffDv1GbCFMN1wNF4'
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
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 100%
---
# Wichtigste Schritte im Nachrichtenversand{#key-steps-to-send-a-message}

In diesem Abschnitt erfahren Sie, wie Sie mit Adobe Campaign Standard Nachrichten personalisieren und gezielt an eine bestimmte Zielgruppe senden können.

Näheres dazu, wie Sie die einzelnen Kommunikationskanäle erstellen und konfigurieren, finden Sie in den folgenden Abschnitten:

* [E-Mails erstellen](../../channels/using/creating-an-email.md)
* [SMS erstellen](../../channels/using/creating-an-sms-message.md)
* [Briefpostversand erstellen](../../channels/using/creating-the-direct-mail.md)
* [Push-Benachrichtigung erstellen](../../channels/using/preparing-and-sending-a-push-notification.md).
* [In-App-Nachricht vorbereiten und senden](../../channels/using/preparing-and-sending-an-in-app-message.md)

Näheres über Best Practices beim Versand finden Sie in [diesem Abschnitt](../../sending/using/delivery-best-practices.md).

## Nachricht erstellen

Verwenden Sie die [Marketing-Aktivitäten](../../start/using/marketing-activities.md) in Campaign Standard, um eine E-Mail oder SMS, einen Briefpostversand, eine Push-Benachrichtigung oder eine In-App-Nachricht zu erstellen.

![](assets/marketing-activities.png)

Nachrichten können entweder über die Liste der Marketing-Aktivitäten oder über einen Workflow mit [speziellen Aktivitäten](../../automating/using/about-channel-activities.md) erstellt werden.

![](assets/steps-channel.png)

## Zielgruppe definieren

Definieren Sie die Empfänger Ihrer Nachricht. Verwenden Sie dazu den [Abfrage-Editor](../../automating/using/editing-queries.md) im linken Bereich, um die in Ihrer Datenbank enthaltenen Daten zu filtern und Regeln zur Bestimmung Ihrer Zielgruppe zu erstellen.

Es stehen verschiedene Zielgruppen zur Verfügung:

* **[!UICONTROL Zielgruppe]** gibt die Hauptzielgruppe Ihrer E-Mail an,
* **[!UICONTROL Testprofile]** sind die Profile, mit denen Sie Ihre E-Mail testen und validieren können (siehe [Verwaltung von Testprofilen](../../audiences/using/managing-test-profiles.md)).

![](assets/steps-audience.png)

## Inhalt erstellen und personalisieren

Im Block **[!UICONTROL Inhalt]** können Sie Ihre Nachricht mithilfe von Feldern aus Ihrer Datenbank erstellen und personalisieren. Weitere Informationen zur Erstellung von Inhalten für einen bestimmten Kanal finden Sie in den Abschnitten oben auf dieser Seite.

![](assets/steps-content.png)

## Vorbereiten und Testen

Die Nachricht [vorbereiten](../../sending/using/preparing-the-send.md). Im Rahmen dieses Vorgangs wird die Zielpopulation berechnet und die personalisierte Nachricht vorbereitet.

![](assets/steps-prepare.png)

**Überprüfen und testen Sie Ihre Nachricht** mithilfe der Campaign Standard-Funktionen für Vorschau, E-Mail-Rendering, Testversand usw., bevor Sie sie absenden. Weitere Informationen dazu finden Sie in [diesem Abschnitt](../../sending/using/previewing-messages.md).

Verwenden Sie den Block **[!UICONTROL Planung]**, um zu definieren, wann Ihre Nachrichten gesendet werden (siehe [Versandplanung](../../sending/using/about-scheduling-messages.md)).

![](assets/steps-schedule.png)

## Senden und verfolgen

Sobald die Nachricht fertig ist, können Sie den Versand bestätigen. Im Block für die **[!UICONTROL Bereitstellung]** werden Fortschritt und Ergebnis des Versands angezeigt.

![](assets/steps-send.png)

Es stehen mehrere Protokolle zur Verfügung, mit denen Sie den Versand Ihrer Nachrichten überwachen können (siehe [Versand überwachen](../../sending/using/monitoring-a-delivery.md)). Sie können außerdem mithilfe der [Tracking-Funktionen](../../sending/using/tracking-messages.md) von Campaign Standard das Verhalten der Empfänger Ihres Versands verfolgen.

![](../../sending/using/assets/tracking_logs.png)

Messen Sie die Effektivität Ihrer Nachrichten und die Entwicklung Ihrer Sendungen und Kampagnen anhand verschiedener Indikatoren und Diagramme (siehe [Zugriff auf Berichte](../../reporting/using/about-dynamic-reports.md)).

![](assets/steps-reports.png)
