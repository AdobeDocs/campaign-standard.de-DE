---
title: Häufig gestellte Fragen zur Integration des Adobe Experience Platform SDK und Adobe Campaign
description: Häufig gestellte Fragen zur Integration des Adobe Experience Platform SDK und Adobe Campaign
audience: administration
feature: Instance Settings
role: Admin
level: Experienced
exl-id: 6b3c189d-8ddd-4dc0-8831-65ae62e04c70
TQID: 'https://experienceleague.adobe.com/o6mmez3uQ47pkbl-CXBR-CezbXVpf9Ef5L8oDZEToro'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: 7f0a1ee5-eeb8-5478-a9cd-b1896f033118
    internal-label: Instance Settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '995'
ht-degree: 100%
---
# Häufig gestellte Fragen zur Integration des Experience Platform SDK {#aep-faq}

Um Push-Benachrichtigungen und In-App-Nachrichten mithilfe der Experience-Platform-SDK-Anwendung zu senden, muss im Adobe Experience Platform SDK eine mobile App eingerichtet und in Adobe Campaign konfiguriert werden.

Im folgenden Abschnitt werden häufig gestellte Fragen zu dieser Synchronisation aufgeführt.

Weitere Informationen zu Push- oder In-App-Benachrichtigungen finden Sie in den folgenden häufig gestellten Fragen:

* [Häufig gestellte Fragen zu Push-Benachrichtigungen](../../channels/using/about-push-notifications.md#push-faq)
* [Häufig gestellte Fragen zu In-App-Nachrichten](../../channels/using/in-app-faq.md)
* [Häufig gestellte Fragen zur Synchronisierung von Tags in Adobe Experience Platform](../../administration/using/syncwithlaunch-faq.md)

## Nützliche Ressourcen vor dem Start {#resource-mobile-property}

Weitere Informationen zur Integration des Adobe Experience Platform SDK mit Campaign Standard finden Sie in den folgenden Ressourcen:

* Launch/Mobile [Übersichtsvideo](https://www.adobe.com/de/experience-platform/launch.html#acpl-mobile-video){target="_blank"}
* Launch/Mobile [Handbuch mit Tipps und Tricks](https://www.adobe.com/content/dam/dx/us/en/products/experience-platform/launch-tag-manager/pdfs/adobe-cloud-platform-launch-tips-and-tricks-sheet.pdf)

## Ist die Adobe Experience Platform SDK-Integration für sowohl Adobe Campaign Standard als auch Adobe Campaign Classic verfügbar? {#aep-validity}

Ja, die [!DNL Adobe Experience Platform SDK]-Integration ist für Adobe Campaign Standard und Adobe Campaign Classic verfügbar. Sie müssen die entsprechende **[!UICONTROL Erweiterung]** über die [!DNL Data Collection UI] installieren, um die Integration zu aktivieren.

Weiterführende Informationen hierzu finden Sie auf dieser [Seite](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-standard){target="_blank"}.

## Welche Funktionen ermöglicht die Adobe Experience Platform SDK-Integration in Adobe Campaign? {#aep-capabilities}

In der folgenden Tabelle finden Sie weitere Informationen zu diesen Funktionen.

![](assets/faq.png)

>[!NOTE]
>
>Die [!DNL Places]-Integration umfasst Ortsereignisse als Auslöser für In-App-Nachrichten (gilt nicht für Push-Benachrichtigungen), wodurch Profile mit [!DNL Places]-Daten und der Unterstützung lokaler Benachrichtigungen angereichert werden. Weitere Informationen finden Sie auf dieser [Seite](../../channels/using/preparing-and-sending-an-in-app-message.md). Die eingeschränkte <br>[!DNL Places]-Integration umfasst die Anreicherung von Profilen mit [!DNL Places]-Daten.

## Welchen Anwendungsfall ermöglicht die Adobe Experience Platform SDK-Integration in Adobe Campaign Standard? {#aep-use-cases}

Die folgenden Anwendungsfälle werden unterstützt:

* **[!UICONTROL Mobiles Profil]** in Campaign erhalten (durch ECID auf der Registerkarte **[!UICONTROL Administration]** > **[!UICONTROL Kanäle]** > **[!UICONTROL Mobile App (AEP SDK)]** > **[!UICONTROL Abonnenten der Mobile App]** gekennzeichnet)
* **[!UICONTROL Ein mobiles Profil]** in Adobe Campaign anreichern (**[!UICONTROL benutzerdefinierte Ressourcenerweiterung]** der appSubscriberRcp-Tabelle erforderlich)
* Push-Token zum Senden von Push-Nachrichten erhalten (Benutzer muss sich für den Empfang von Push-Nachrichten anmelden)
* Push- und In-App-Nachrichten senden
* Interaktion des Benutzers mit Push- und In-App-Nachrichten tracken und entsprechende Berichte bereitstellen

## Was muss ich tun, um ein mobiles Profil in Campaign zu erhalten? {#mobile-profile-campaign}

Gehen Sie dazu wie folgt vor:

1. Konfigurieren Sie eine **[!UICONTROL mobile Eigenschaft]** in [!DNL Launch].
1. Installieren Sie die Adobe Campaign Standard-Erweiterung. Beachten Sie, dass die Adobe Campaign Standard-Erweiterung auch die **[!UICONTROL Mobile Core]**-, **[!UICONTROL Profil]**- und **[!UICONTROL Lifecycle]**-Erweiterungen erfordert, die standardmäßig in [!DNL Launch] installiert sind.
   * Benutzer sollten den Sitzungs-Timeout in der **[!UICONTROL Mobile Core]**-Erweiterung konfigurieren, was sich auf die Häufigkeit der Lebenszyklusereignisse auswirkt.
   * Sobald die Erweiterung konfiguriert ist, sollten Benutzer mithilfe von Cocoapods für iOS und Gradle für Android entsprechende Abhängigkeiten in der Mobile App hinzufügen. Folgen Sie den Anweisungen [hier](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-standard).
   * Verwenden Sie immer die aktuellen Versionen der Bibliotheken.
   * Registrieren Sie die **[!UICONTROL Campaign]**-, **[!UICONTROL UserProfile]**-, **[!UICONTROL Identity]**-, **[!UICONTROL Lifecycle]**- und **[!UICONTROL Signal]**-Erweiterungen in der Mobile App. Folgen Sie den Anweisungen [hier](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-standard/#register-the-campaign-standard-extension-with-mobile-core).
   * Nachdem die Erweiterungen registriert sind, starten Sie ACPCore. Stellen Sie für Android sicher, dass Sie setApplication mit onCreate () festlegen. Befolgen Sie der Anleitung zur mobilen Installation für Ihre Eigenschaft für Mobilgeräte in Launch.
   * Die folgenden SDK-APIs sind ebenfalls erforderlich. Implementieren Sie die „Lifecycle Start“- und „Lifecycle Pause“-APIs, wie [hier](https://developer.adobe.com/client-sdks/documentation/mobile-core/lifecycle/android) für Android und hier für iOS beschrieben.
1. Konfigurieren Sie eine **[!UICONTROL Mobile Property]** in Adobe Campaign Standard. Folgen Sie dem Verfahren [hier](../../administration/using/configuring-a-mobile-application.md#channel-specific-config).

## Was muss ich tun, um ein mobiles Profil in Campaign anzureichern? {#enrich-mobile-profile}

Sie müssen ein CollectPII-Postback konfigurieren (siehe diese [Seite](../../administration/using/configuring-rules-launch.md#pii-postback)) und die CollectPII-API aus dem SDK implementieren (siehe diese [Seite](https://developer.adobe.com/client-sdks/documentation/mobile-core/api-reference)).

## Wie oft sollte ein CollectPII-Aufruf ausgelöst werden? {#collect-pii}

Das Ziel des CollectPII-Aufrufs ist es, das mobile Profil in Campaign anzureichern. Es sollte ausgelöst werden, wenn neue aussagekräftige Informationen vorliegen, die Kunden dem Profil je nach Anwendungsfall und Geschäftsanforderungen hinzufügen möchten.

## Können CollectPII-Aufrufe als Reaktion auf mehrere Trigger-Ereignisse ausgelöst werden? {#collect-pii-calls}

Ja. Je nach Ihren geschäftlichen Anforderungen können Sie CollectPII-Aufrufe beispielsweise auslösen, wenn sich eine Benutzerin bzw. ein Benutzer in der App anmeldet, einen Kauf tätigt, ein Lebenszyklusereignis eintritt oder die Benutzerin bzw. der Benutzer eine Geofence-Zone betritt. Kurz gesagt: bei jeder Interaktion der Benutzerin bzw. des Benutzers mit der App, die Informationen liefert, die Sie zur Profilanreicherung verwenden möchten.

## Kann ich als Reaktion auf alle mobilen Ereignisse CollectPII-Aufrufe auslösen? {#collect-pii-events}

Häufigkeit und Design von CollectPII-Aufrufen sollten von den Geschäftsanforderungen abhängen und nicht blind ausgelöst werden, da dies die DB zusätzlich belastet.

### Wenn ich versuche, auf Adobe Experience Platform-Apps in Campaign oder Launch zuzugreifen, wird manchmal ein Fehler angezeigt, in dem steht, dass die Eigenschaft nicht verfügbar ist. {#aep-error}

Das ist ein bekanntes Problem und tritt aufgrund des Ablaufs des Tokens auf. In diesem Fall sollten Sie sich ab- und wieder anmelden.

## Was wären nützliche Empfehlungen für Ressourcen, um mehr über das Adobe Experience Platform SDK (früher bekannt als SDK V5) zu erfahren?{#resource-aep}

Sehen Sie sich die folgenden Ressourcen an:

* [Dokumentation](https://developer.adobe.com/client-sdks/documentation/) zum Experience Platform SDK
* [Dokumentation](https://developer.adobe.com/client-sdks/documentation/getting-started/create-a-mobile-property/) zu den ersten Schritten mit Launch und dem Experience Platform SDK
* [Dokumentation](https://developer.adobe.com/client-sdks/resources/upgrade-platform-sdks/) zur Aktualisierung auf das Experience Platform SDK
* [Dokumentation](https://github.com/Adobe-Marketing-Cloud/acp-sdks/) zum Experience Platform SDK in Github

## Beim Erstellen eines Push-Benachrichtigungsversands erhalte ich die Fehlermeldung &quot;Sie haben keinen Schreibzugriff auf den Versand&quot;. {#write-access-error}

Überprüfen Sie Folgendes:

* Die Mobile App sollte der Organisationseinheit des Benutzers zugeordnet werden, der Push-Sendungen erstellen und ausführen muss. Benutzer einer untergeordneten Organisationseinheit können keinen Push-Versand mit einer Mobile App erstellen, die der übergeordneten Organisationseinheit zugeordnet ist.

* Die Kampagne oder das Programm, in der/dem der Push-Versand erstellt wird, sollte der Organisationseinheit des Benutzers zugeordnet werden, der Push-Sendungen erstellen und ausführen muss. Benutzer der untergeordneten Organisationseinheit können keinen Push-Versand in Kampagnen oder Programmen erstellen, die der übergeordneten Organisationseinheit zugeordnet sind.
