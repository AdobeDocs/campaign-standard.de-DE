---
title: Definieren der richtigen Zielgruppe
audience: delivery
content-type: reference
topic-tags: deliveries-best-practices
index: true
description: Wenn Ihr Inhalt bereit ist, müssen Sie sorgfältig festlegen, wer Ihre Nachricht erhalten soll.
feature: Deliverability
role: User
level: Intermediate
exl-id: 1e06fd9d-e850-4856-8f7b-b581dbe157df
TQID: 'https://experienceleague.adobe.com/keRwWGnvoXbhg4XhReRZzSF1L9x93BbNu8YhBWtUoNM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '526'
ht-degree: 100%
---
# Definieren der richtigen Zielgruppe {#define-the-right-audience}

Die Bestimmung der Zielpopulation ist besonders wichtig. Gehen Sie bei der Erstellung Ihrer Listen sorgfältig vor, testen Sie Ihre E-Mails in den gängigsten E-Mail-Clients sowie auf den gängigsten Mobilgeräten und stellen Sie sicher, dass Ihre E-Mail-Listen aktuell sind (und keine unbekannten oder veralteten Adressen enthalten). Sie können auch Testsendungen vornehmen, um einen vollständigen Validierungszyklus durchzuführen.

Weiterführende Informationen zu Zielpopulationen finden Sie in [diesem Abschnitt](../../audiences/using/selecting-an-audience-in-a-message.md).

## Ansprechen der richtigen Zielgruppe {#target-the-right-audience}

Wenn Ihr Inhalt fertiggestellt ist, müssen Sie sorgfältig auswählen, wer Ihre Nachricht erhalten soll.

Um einen erfolgreichen Versand durchzuführen, müssen Sie möglichst relevanten personalisierten Inhalt an die richtigen Empfänger senden. Mit Adobe Campaign können Sie eine äußerst präzise Zielgruppe erstellen: Sie können die Empfängerinnen und Empfänger beispielsweise nach Alter, Ort, Kaufverhalten und Klicks auf Links in früheren Sendungen auswählen. Mit Adobe Campaign können Sie Testprofile, Kontrollgruppen und Testadressen definieren, um sicherzustellen, dass Ihre Zielgruppe korrekt ist.

## Zielgruppen-Mappings {#target-mappings}

Standardmäßig werden bei Versandvorlagen **Profile** angesprochen. Adobe Campaign ermöglicht aber auch andere Zielgruppen-Mappings für Ihre Sendungen, die Sie entsprechend Ihren Anforderungen anpassen können.

Diese Zuordnungen (Mapping) werden [in diesem Abschnitt](../../automating/using/query.md#targeting-dimensions-and-resources) dargestellt.

Sie können auch ein benutzerdefiniertes Zielgruppen-Mapping erstellen und verwenden. Weiterführende Informationen hierzu finden Sie in [diesem Abschnitt](../../administration/using/target-mappings-in-campaign.md).

## Externe Daten {#external-data}

Sie können Nachrichten an Empfangende senden, die in einer externen Datei anstatt in der Datenbank gespeichert sind. Zu diesem Zweck entwerfen Sie einen Workflow, der Daten aus einer Datei in Ihre Datenbank lädt und eine zugeordnete Zielgruppe erstellt.  Weitere Informationen finden Sie [in diesem Anwendungsbeispiel](../../automating/using/use-case-calling-workflow.md). Siehe auch [Aufrufen eines Workflows mit Parametern](../../automating/using/calling-a-workflow-with-external-parameters.md).

## Versand an Ihre Abonnenten {#send-to-subscribers}

Um den Abonnenten eines Newsletters Nachrichten zu senden, können Sie die Abonnenten des jeweiligen Informationsdienstes direkt anschreiben. Weiterführende Informationen finden Sie [in diesem Abschnitt](../../audiences/using/about-subscriptions.md).

**Tipp** – Sie können eine Listenzielgruppe erstellen, die mit Hilfe eines Workflows die Abonnenten Ihres Newsletters anspricht. Sie können diese Zielgruppe dann in einem Versand auswählen. Weiterführende Informationen dazu finden Sie im Abschnitt [Erstellung von Listenzielgruppen](../../audiences/using/creating-audiences.md#creating-list-audiences).

## Testsendungen, Testprofile und Kontrollgruppen {#proofs-test-control-groups}

Nutzen Sie Testsendungen, bevor Sie Ihre Nachricht an die Hauptzielgruppe senden.
Achten Sie darauf, geeignete Testversand-Empfänger auszuwählen, da diese die Form und den Inhalt Ihrer Nachricht validieren. Die Schritte zur Durchführung von Testsendungen werden [in diesem Abschnitt](../../sending/using/sending-proofs.md) beschrieben.

Weiterführende Informationen zu Testprofilen finden Sie in [diesem Abschnitt](../../audiences/using/managing-test-profiles.md).

Sie können jetzt [Kontrollgruppen](../../sending/using/control-group.md) verwenden, um die Wirkung Ihrer Kampagnen zu messen, indem Sie einen Teil ihrer Zielgruppe ausschließen. Sie können dann das Verhalten der Zielpopulation, die die Nachricht erhalten hat, mit dem Verhalten der Kontakte vergleichen, die nicht in der Zielpopulation enthalten waren. Anhand der Versandlogs können Sie auch eine Kontrollgruppe in zukünftigen Kampagnen auswählen.

## Deduplizieren von Adressen {#deduplicate-addresses}

Vermeiden Sie doppelte E-Mail-Adressen, da sich dies auf Ihre Zielgruppe auswirken kann:

* Wenn eine Zielgruppe geteilt wird, kann es vorkommen, dass dieselbe Nachricht öfter als ein Mal gesendet wird.

* Wenn sich ein Empfänger nach dem Erhalt einer Nachricht abmeldet, könnten an sein dupliziertes Profil weiterhin Nachrichten gesendet werden.

Die Deduplizierung von Adressen schützt Ihre Reputation und gewährleistet eine gute Quarantäneverwaltung.

Weitere Informationen finden Sie [in diesem Anwendungsbeispiel](../../automating/using/deduplicating-data-imported-file.md).
