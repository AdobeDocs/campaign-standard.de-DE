---
title: Kampagnen mithilfe von Adobe Experience Platform-Attributen personalisieren
description: Erfahren Sie, wie Sie Ihre Kampagnen mithilfe der Attribute von Adobe Experience Platform personalisieren.
audience: automating
content-type: reference
topic-tags: channel-activities
feature: Microsoft CRM Integration
old-role: Data Architect
role: Developer
level: Experienced
exl-id: 4d4e7e58-e161-4e5a-898a-b5c29ffb20e0
hide: true
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 100%
---
# Kampagnen mithilfe von Adobe Experience Platform-Attributen personalisieren {#personalizing-campaigns-using-aep-attributes}

>[!IMPORTANT]
>
>Der Audience Destinations-Dienst befindet sich derzeit in der Betaversion, die häufig ohne Vorankündigung aktualisiert werden kann. Kunden müssen auf Azure gehostet werden (derzeit nur für Nordamerika in der Betaversion), um auf diese Funktionen zugreifen zu können. Wenden Sie sich an die Adobe-Kundenunterstützung, wenn Sie Zugriff haben möchten.
>
>**Push**- und **In-App**-Kanäle stehen noch nicht zur Personalisierung mit kontextuellen Daten aus Adobe Experience Platform zur Verfügung.

Sobald Ihr Workflow mit einer [Adobe Experience Platform-Zielgruppe](../../integrating/using/aep-about-audience-destinations-service.md) konfiguriert wurde, können Sie Nachrichten mit Profilattributen personalisieren, die ausschließlich im Experience-Datenmodell (XDM) vorhanden sind.

Dazu müssen Sie die folgenden Attribute zur Aktivität **[!UICONTROL Zielgruppe lesen]** hinzufügen:

1. Öffnen Sie die Aktivität **[!UICONTROL Zielgruppe lesen]**. Klicken Sie im Tab **[!UICONTROL Zusätzliche Daten]** auf die Schaltfläche **[!UICONTROL Element erstellen]**.

   Beachten Sie, dass der Tab **[!UICONTROL Zusätzliche Daten]** erst verfügbar ist, nachdem eine Zielgruppe für Adobe Experience Platform ausgewählt wurde.

   ![](assets/aep_wkf_readaudience_attributes.png)

   >[!NOTE]
   >
   >Array- und Map-Datentypen werden in dieser Funktion nicht unterstützt. Außerdem werden nur Daten aus dem Vereinigungsschema in der Auswahl angezeigt.

1. Wählen Sie das gewünschte XDM-Feld aus der Liste aus und klicken Sie dann auf **[!UICONTROL Bestätigen]**.

   ![](assets/aep_wkf_readaudience_perso1.png)

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]**, um es der Liste der zusätzlichen Daten hinzuzufügen.

   ![](assets/aep_wkf_readaudience_perso3.png)

1. Wiederholen Sie diese Schritte für jedes XDM-Feld, das Sie Ihrem Workflow hinzufügen möchten.

   >[!NOTE]
   >
   >Sie können in der Aktivität **[!UICONTROL Zielgruppe lesen]** maximal 20 XDM-Felder hinzufügen.

1. Nachdem alle Felder hinzugefügt wurden, klicken Sie auf die Schaltfläche **[!UICONTROL Bestätigen]**, um die Änderungen zu speichern. Sie stehen nun zur Personalisierung Ihrer Sendungen zur Verfügung.

Weitere Informationen zum Erstellen und Personalisieren von Sendungen finden Sie in der Dokumentation zu Campaign Standard:

* [Kommunikationskanäle](../../channels/using/get-started-communication-channels.md)
* [Über Kanalaktivitäten](../../automating/using/about-channel-activities.md)
* [Sendungen personalisieren](../../designing/using/personalization.md)
