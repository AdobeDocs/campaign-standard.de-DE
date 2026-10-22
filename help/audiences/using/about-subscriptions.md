---
title: Über Abonnements
description: Erfahren Sie mehr über Dienste und Abonnements in Campaign Standard.
feature: Audiences
role: User
level: Intermediate
exl-id: 177f0115-d269-44e8-94e0-123360ea6299
TQID: 'https://experienceleague.adobe.com/gsEh-PHBSQbDKZGZKklKBQv-rn78MOzciNC9aHuC-6I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '227'
ht-degree: 100%
---
# Über Abonnements{#about-subscriptions}

Mit Adobe Campaign können Sie Newsletter und kanalübergreifende Nachrichten mithilfe einer Reihe von **Services** erstellen und verwalten. Dabei werden Nachrichten nur an Profile gesendet, die sich ausdrücklich für den Dienst angemeldet haben. Diese Profile werden mithilfe eines speziellen Filters bei der Erstellung einer Nachricht identifiziert.

Sie können Anmeldemechanismen einrichten, um Ihren Kunden die Möglichkeit zu geben, sich vor allem über **E-Mails** und **Landingpages** für diese Dienste anzumelden.

Jeder Dienst ist mit folgenden Mechanismen ausgestattet:

* Mechanismen zur **Anmeldung** (Opt-in) und **[!UICONTROL Abmeldung]** (Opt-out).
* Vorhandensein von **Mechanismen zur Bestätigung** von An- und/oder Abmeldung.
* Verfolgung des **Verlaufs** von An- und Abmeldungen.

Abonnements können auch mithilfe der Adobe Campaign Standard API verwaltet werden. Weiterführende Informationen finden Sie in der [entsprechenden Dokumentation](../../api/using/creating-a-service.md).

## Wichtige Schritte zum Einrichten und Verwalten von Abonnements

Gehen Sie wie folgt vor, um einen Abonnement-Mechanismus zu erstellen:

1. **Erstellen eines Services** – führen Sie die [in diesem Abschnitt](../../audiences/using/creating-a-service.md) beschriebenen Schritte aus, um einen Abonnement-Service zu erstellen.
1. **Link freigeben** – erfahren Sie [auf dieser Seite](../../audiences/using/promoting-a-service.md), wie Sie Ihren Dienst fördern und freigeben können.
1. **Abonnements überwachen** – [in diesem Abschnitt](../../audiences/using/monitoring-subscriptions.md) finden Sie mehrere Möglichkeiten, Abonnements zu Ihrem Dienst zu überwachen.
1. **Abonnements bestätigen** – folgen Sie [diesem Tutorial](../../audiences/using/confirming-subscription-to-a-service.md), um eine Nachricht über eine Anmeldebestätigung zu senden.

## Zusätzliche Ressourcen

* [Anwendungsfall: Inkrementelle Abfrage bezüglich Dienst-Abonnenten](../../automating/using/incremental-query-on-subscribers.md)
* [Anwendungsfall: Mehrere Abonnementstatus über eine Datei aktualisieren](../../automating/using/updating-subscriptions-from-file.md)
* [Profile bei einem spezifischen Dienst nach dem Import einer Datei anmelden](../../automating/using/subscribing-profiles-from-file.md)
* [Opt-in- und Opt-out-Verfahren in Campaign](../../audiences/using/about-opt-in-and-opt-out-in-campaign.md)
