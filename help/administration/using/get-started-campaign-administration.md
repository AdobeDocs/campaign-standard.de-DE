---
title: Erste Schritte mit der Administration von Campaign Standard
description: Erfahren Sie mehr über die Verwaltung von Benutzern und Berechtigungen, Richtlinien für das Überwachen, kanalspezifische Konfigurationen und Richtlinien für Programmeinstellungen
audience: administration
feature: Access Management
role: Admin
level: Experienced
exl-id: 9676b5e8-4c34-4848-8616-235e0bac5d6b
TQID: 'https://experienceleague.adobe.com/FKO2q2Cn5rO8aKh0d88eaFi7p1Xa608fOmEZiCRazBc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b4ecd69f-2adf-4219-bc47-c9cd9a53c118
    internal-label: Channel configuration
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '652'
ht-degree: 100%
---
# Erste Schritte mit der Administration von Campaign Standard {#about-administrating-adobe-campaign}

<table>
<tr><td><img src="assets/do-not-localize/icon_menu.svg" width="60px"><p><a href="#administration-menu">Menü "Administration"</a></p></td>
<td><img src="assets/do-not-localize/icon_users.svg" width="60px"><p><a href="#users-security">Benutzer und Sicherheit</a></p></td>
<td><img src="assets/do-not-localize/icon_channels.svg" width="60px"><p><a href="#channels-configuration">Konfiguration von Kanälen</a></p></td>
<td><img src="assets/do-not-localize/icon_settings.svg" width="60px"><p><a href="#application-settings">Anwendungskonfiguration</a></p></td></tr>
</table>

Als Cloud-basierte Lösung bietet Adobe Campaign Administratoren unterschiedliche Konfigurationsmöglichkeiten. Obwohl die Konfiguration der Infrastruktur von Adobe durchgeführt wird, können funktionale Administratoren verschiedene Konfigurationsvorgänge ausführen, die nachfolgend beschrieben werden.

>[!NOTE]
>
>Wenn Sie Fragen oder Anliegen zur Implementierung und Konfiguration haben, kontaktieren Sie Ihren Adobe-Kundenbetreuer.

Beachten Sie, dass Admin-Benutzer auch das Control Panel von Campaign nutzen können, um die Einstellungen zu verwalten und die Nutzung für jede Ihrer Instanzen zu verfolgen. Weiterführende Informationen finden Sie im [entsprechenden Handbuch](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=de).

## Menü &quot;Administration&quot; {#administration-menu}

<img src="assets/do-not-localize/icon_menu.svg" width="60px">

Die verschiedenen Administrationsvorgänge in Adobe Campaign werden über das Menü ]**Administration**[!UICONTROL  ausgeführt, das durch Klicken auf das Adobe Campaign-Logos oben links aufgerufen werden kann. Auf diesen Bereich der Benutzeroberfläche können nur funktionale Plattform-Administratoren zugreifen.

Folgende Menüs stehen zur Verfügung:

* [Benutzer &amp; Sicherheit](../../administration/using/about-access-management.md) - ermöglicht die Verwaltung der Zugriffsberechtigungen zur Plattform (Benutzer, Benutzerrollen, Sicherheitsgruppen, Geografische Einheiten und Organisationseinheiten).
* [Kanäle](../../administration/using/about-channel-configuration.md): Dieses Menü enthält die technischen Parameter, die mit den Plattformkanälen (E-Mail, SMS) verknüpft sind sowie die Typologie- und Quarantäneverwaltung.
* [Anwendungskonfiguration](../../administration/using/external-accounts.md) - ermöglicht die Konfiguration verschiedener Anwendungselemente (externe Konten, Optionen, technische Workflows).
* [Entwicklung](../../developing/using/data-model-concepts.md) - ermöglicht die Erstellung und Verwaltung benutzerdefinierter Ressourcen sowie den Zugriff auf Monitoring-Tools.
* [Instanzenkonfiguration](../../administration/using/branding.md) - erlaubt die Definition verschiedener Marken und ihrer Parameter (Logo, Trackingverwaltung, Domain der Landingpage-URLs etc.).
* [Bereitstellung](../../automating/using/managing-packages.md) - bietet Zugriff auf die Package-Exporte und -Importe.
* [Kundenmetriken](../../audiences/using/active-profiles.md): Adobe Campaign erstellt einen Bericht, in dem die Anzahl der aktiven Profile dargestellt wird. Dieser Bericht hat nur informativen Charakter und keine direkte Auswirkung auf die Rechnungsstellung.
* [Datenschutz-Tools](../../start/using/privacy-management.md): In diesem Menü können Sie einen DSGVO-konformen Zugriff erstellen sowie Abfragen löschen und ihre Entwicklung verfolgen.

## Benutzer und Sicherheit {#users-security}

<img src="assets/do-not-localize/icon_users.svg"  width="60px">

Hier können Sie Benutzer einladen, auf die Anwendung zuzugreifen, und **Sicherheitsgruppen** verwalten. Sicherheitsgruppen sind Benutzer, die innerhalb Ihres Unternehmens dieselben Rollen und Rechte haben. Adobe Campaign bietet standardmäßig eine Auswahl an **Benutzerrollen** zur Definition von Einzelberechtigungen für Benutzer und Benutzergruppen. Gemeinsam mit **Organisationseinheiten** bieten Rollen Benutzern eine gefilterte Ansicht der Benutzeroberfläche und definieren ihren Zugriff auf die unterschiedlichen Funktionen.

Mit Campaign Standard können Sie auch sicherheitsrelevante Informationen überwachen. Sie können Informationen zu den von Benutzern durchgeführten Datenexporten über den Bildschirm **[!UICONTROL Export-Audits]** abrufen und den Bildschirm **[!UICONTROL Lizenzen]** nutzen, um alle installierten Campaign-Lizenzen innerhalb Ihrer Organisation sowie verschiedene Informationen wie die Build-Nummer, die Versionsnummer und die Vertragsbedingungen zu überwachen.

mehr dazu:

* [Benutzerverwaltung](../../administration/using/users-management.md)
* [Organisationseinheiten](../../administration/using/organizational-units.md)
* [Liste der Rollen](../../administration/using/list-of-roles.md)
* [Gruppen und Benutzer verwalten](../../administration/using/managing-groups-and-users.md)
* [Log-Exporte überprüfen](../../administration/using/auditing-export-logs.md)
* [Lizenzen](../../administration/using/licenses.md)

## Konfiguration von Kanälen {#channels-configuration}

<img src="assets/do-not-localize/icon_channels.svg" width="60px">

Alle Kommunikationskanäle in Adobe Campaign müssen korrekt konfiguriert sein, damit Nachrichten effektiv gesendet werden können. Im Menü **[!UICONTROL Kanal]** können Sie die technischen Parameter verwalten, die mit den verschiedenen Kanälen verknüpft sind.

Konfigurieren Sie verschiedene **E-Mail**-Parameter: Verarbeitungsregeln für Bounce, Quarantänen, E-Mail-Eigenschaften und Routing-Parameter, Typologieregeln. Definieren Sie Routing-Konfigurationen und -Eigenschaften für den **SMS**-Kanal sowie SMS-Kodierung und -Formate.

Richten Sie **Mobile Apps** ein, um In-App-Nachrichten und Push-Benachrichtigungen mit Adobe Experience Platform-SDKs senden zu können.

mehr dazu:

* [Über die Konfiguration von Kanälen](../../administration/using/about-channel-configuration.md)
* [E-Mail-Kanal konfigurieren](../../administration/using/configuring-email-channel.md)
* [SMS-Kanal konfigurieren](../../administration/using/configuring-sms-channel.md)
* [Mobile App konfigurieren](../../administration/using/configuring-a-mobile-application.md)

## Anwendungskonfiguration {#application-settings}

<img src="assets/do-not-localize/icon_settings.svg" width="60px">

Campaign Standard enthält verschiedene Anwendungselemente, die entsprechend Ihren Anforderungen konfiguriert werden können.

Richten Sie **externe Konten** ein, über die Adobe Campaign mit externen Servern verbunden werden kann. Greifen Sie auf Campaign Standard-Zielgruppen-Mapping zu und überwachen Sie Ihre Plattform mithilfe von **technischen Workflows**.

Definieren Sie eine oder mehrere **Marken** für Ihr Unternehmen und konfigurieren Sie bei wichtigen Systemaktivitäten den Versand von **Benachrichtigungen in Echtzeit** innerhalb der Anwendung.

mehr dazu:

* [Über Einstellungen in Campaign Standard](../../administration/using/about-campaign-standard-settings.md)
* [Externe Konten](../../administration/using/external-accounts.md)
* [Zielgruppen-Mappings in Campaign](../../administration/using/target-mappings-in-campaign.md)
* [Technische Workflows](../../administration/using/technical-workflows.md)
* [Branding](../../administration/using/branding.md)
* [Interne Benachrichtigungen senden](../../administration/using/sending-internal-notifications.md)
