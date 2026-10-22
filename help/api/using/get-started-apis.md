---
title: Erste Schritte mit Campaign Standard-APIs
description: Erstellen Sie Integrationen und bauen Sie Ihr eigenes Ökosystem, indem Sie Campaign mit einer Reihe von Technologien verbinden.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
feature: API
old-role: Data Architect
role: Developer
level: Experienced
exl-id: c6968252-a012-4029-bbb8-66f4f693e99b
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '247'
ht-degree: 100%
---
# Erste Schritte mit Campaign Standard-APIs {#get-started-apis}

Mit Campaign Standard-APIs können Sie **Integrationen** für Adobe Campaign Standard erstellen und **Ihr eigenes Ökosystem einrichten**, indem Sie Adobe Campaign Standard mit den von Ihnen verwendeten Technologien verbinden.

Über die Adobe Campaign Standard-APIs erhalten Sie Zugriff auf folgende Funktionen:

<table style="table-layout:fixed; margin-top: 0px; margin-bottom: 0px;">
<tbody><tr style="border: 0;background-color: #FFFFFF;">
<td valign="top"><a href="../../api/using/retrieving-profiles.md"><img width="50px" alt="Bedingungen" src="assets/icon_profile.svg"/></a><p><a href="../../api/using/retrieving-profiles.md">Profile</a></p></td>
<td valign="top"><a href="../../api/using/creating-a-service.md"><img width="50px" alt="Bedingungen" src="assets/icon_services.svg"/></a><p><a href="../../api/using/creating-a-service.md">Dienste und Abonnements</a></p></td>
<td valign="top"><a href="../../api/using/interacting-with-custom-resources.md"><img width="50px" alt="Bedingungen" src="assets/icon_customresources.svg"/></a><p><a href="../../api/using/interacting-with-custom-resources.md">Benutzerdefinierte Ressourcen</a></p></td>
<td valign="top"><a href="../../api/using/interacting-with-marketing-history.md"><img width="50px" alt="Bedingungen" src="assets/icon_marketinghistory.svg"/></a><p><a href="../../api/using/interacting-with-marketing-history.md">Marketing-Verlauf</a></p></td>
</tr>
<tr style="border: 0;background-color: #FFFFFF;">
<td valign="top"><a href="../../api/using/creating-a-privacy-request.md"><img width="50px" alt="Bedingungen" src="assets/icon_privacy.svg"/></a><p><a href="../../api/using/creating-a-privacy-request.md">Datenschutzverwaltung</a></p></td>
<td valign="top"><a href="../../api/using/managing-transactional-messages.md"><img width="50px" alt="Bedingungen" src="assets/icon_transactionalmessage.svg"/></a><p><a href="../../api/using/managing-transactional-messages.md">Transaktionsnachrichten</a></p></td>
<td valign="top"><a href="../../api/using/controlling-a-workflow.md"><img width="50px" alt="Bedingungen" src="assets/icon_workflows.svg"/></a><p><a href="../../api/using/controlling-a-workflow.md">Workflows</a></p></td>
<td valign="top"><a href="../../api/using/retrieving-an-organizational-unit.md"><img width="50px" alt="Bedingungen" src="assets/icon_units.svg"/></a><p><a href="../../api/using/retrieving-an-organizational-unit.md">Organisationseinheiten</a></p></td>
</tr></tbody></table>

>[!NOTE]
>
>Bevor Sie API-Aufrufe ausführen, überprüfen Sie bitte die Volumenbeschränkungen in Ihrer Lizenzvereinbarung. Weitere Informationen hierzu finden Sie auf [dieser Seite](https://helpx.adobe.com/de/legal/product-descriptions/campaign-standard.html#ITInfrastructureResourcesbyActiveProfilesTiers).

Zur Verwendung der Campaign Standard-API benötigen Sie ein Adobe I/O-Konto. Dies ist ein notwendiger erster Schritt zum Kennenlernen der API-Funktionen.
Weiterführende Informationen hierzu finden Sie in [diesem Abschnitt](../../api/using/setting-up-api-access.md).

Die APIs, die wir bereitstellen, basieren auf **Standardkonzepten** mit einer REST-Schnittstelle und JSON-Payloads.

>[!NOTE]
>
>Alle Beispiele arbeiten mit Postman; Sie können aber auch Ihren bevorzugten REST-Client nutzen.

Alle Endpunkte werden in dieser Dokumentation mit allgemeinen Konzepten zur Bearbeitung der API, der vollständigen API-Referenz, Codebeispielen und Schnellstartanleitungen ausführlich beschrieben.

Wenn etwas fehlt oder fehlerhaft erscheint, fragen Sie bitte die [Community](https://experienceleaguecommunities.adobe.com/t5/adobe-campaign-standard/ct-p/adobe-campaign-standard-community?profile.language=de).
