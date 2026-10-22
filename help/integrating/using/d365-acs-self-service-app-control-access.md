---
title: Zugriff auf die Selfservice-Anwendung zur Integration von Adobe Campaign Standard mit Dynamics 365 anfordern
description: Selfservice-Anwendung zur Integration von Adobe Campaign Standard mit Dynamics 365
products: SG_CAMPAIGN/STANDARD
audience: integrating
content-type: reference
topic-tags: working-with-campaign-and-microsoft-dynamics-365
feature: Microsoft CRM Integration
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: 44b59f56-99be-41ae-af8d-76272bb94d18
TQID: 'https://experienceleague.adobe.com/eSWqj-qyCQkrDNHl-7Pc6It5oBFHSBNG3-F0aoNiRYY'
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
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 100%
---
# Zugriff auf die Selfservice-Anwendung zur Integration von Adobe Campaign Standard mit Microsoft Dynamics 365

Für diese Konfiguration müssen Sie mit einem EC-Administrator (Experience Cloud) Ihres Unternehmens zusammenarbeiten. Dies sind die ersten Schritte, die erforderlich sind, damit Sie Zugriff auf die Benutzeroberfläche der Selfservice-Integrationsanwendung erhalten. Sobald Sie Zugriff auf das Tool haben, richten Sie Verbindungen zu Ihren Daten ein und konfigurieren Sie den Datenfluss zwischen Adobe Campaign und Microsoft Dynamics 365.

>[!NOTE]
>
>Nehmen Sie Kontakt zu Ihrem Adobe-Support-Mitarbeiter auf und geben Sie die Adobe Campaign Standard-Organisations- und -Instanznamen an. Daraufhin wird ein Ticket erstellt, um die Aktivierung der Integrationsanwendung für Ihr Unternehmen anzufordern.

## Produktprofil hinzufügen

In diesem Abschnitt erfahren Sie, wie Sie Zugriff auf die Selfservice-Anwendung zur Integration von Adobe Campaign Standard mit Microsoft Dynamics 365 gewähren. Benutzer, die in Adobe Experience Cloud Zugriff auf Ihr Unternehmen haben, haben keinen Zugriff auf die Selfservice-Integrationsanwendung. Führen Sie die folgenden Schritte aus, um ihnen Zugriff zu gewähren.

>[!IMPORTANT]
>
> Für diese Schritte benötigen Sie die **Administratorrolle** in Experience Cloud für Ihr Unternehmen.
>

1. Gehen Sie zu https://experience.adobe.com/ und melden Sie sich bei Adobe Experience Cloud an.
1. Rufen Sie die **Admin Console** auf.

   ![](assets/do-not-localize/d365-to-acs-access-3.png)

1. Klicken Sie auf **[!UICONTROL Produkte]**, um auf Ihre Experience Cloud-Lösungen zuzugreifen.

   ![](assets/do-not-localize/d365-to-acs-access-6.png)


   >[!IMPORTANT]
   >
   >Die restlichen Schritte in diesem Abschnitt müssen für jede Ihrer Campaign-Instanzen (Entwicklung, Text, Produktion) ausgeführt werden.
   >

1. Klicken Sie auf die erste Instanz, die Sie konfigurieren möchten.

   ![](assets/do-not-localize/d365-to-acs-access-6.png)

   Die Seite der Instanz sollte etwa wie folgt aussehen:

   ![](assets/do-not-localize/d365-to-acs-access-8.png)

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Neues Profil]** und fügen Sie einen neuen Eintrag namens **Campaign Standard - Name Ihrer Produktionsinstanz - D365/ACS Integration** hinzu.

   * Wenn Sie diesen Eintrag in der Liste sehen, müssen Sie nicht fortfahren. Klicken Sie im linken Menü auf **Adobe Campaign Standard** und überprüfen Sie die anderen Campaign-Instanzen.

   * Beachten Sie, dass Sie &quot;Name Ihrer Produktionsinstanz&quot; durch den tatsächlichen Namen Ihrer Instanz ersetzen müssen.

1. Sie können das Dropdown-Feld **[!UICONTROL Berechtigungsgruppe]** mit dem Standardwert unverändert lassen.

1. Wenn Ihre Einträge ähnlich wie die folgenden aussehen, klicken Sie auf die Schaltfläche **[!UICONTROL Fertig]**.

   ![](assets/do-not-localize/d365-to-acs-access-14.png)

   Das neue Profil wurde hinzugefügt.

   ![](assets/do-not-localize/d365-to-acs-access-15.png)

## Gewähren von Zugriff für Benutzende {#add-users-to-profile}

Wählen Sie auf der Seite **[!UICONTROL Produkte]** Ihre Campaign-Instanz aus und führen Sie die folgenden Schritte aus:

1. Klicken Sie auf das zuvor erstellte neue Profil: **Campaign Standard - Name Ihrer Produktionsinstanz - D365/ACS Integration**.

   ![](assets/do-not-localize/d365-to-acs-access-15.png)

1. Klicken Sie auf den Tab **[!UICONTROL Entwickler]**.

   ![](assets/do-not-localize/d365-to-acs-access-18.png)

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Entwickler hinzufügen]**

1. Geben Sie den Namen oder die E-Mail-Adresse des Benutzers ein, den Sie hinzufügen möchten.  Wählen Sie das Ergebnis aus, das dem Benutzer entspricht.

   Wenn der Benutzer zum ersten Mal zur Organisation hinzugefügt wird, geben Sie die erforderlichen Details ein.

1. Klicken Sie zur Bestätigung auf **[!UICONTROL Speichern]**.
