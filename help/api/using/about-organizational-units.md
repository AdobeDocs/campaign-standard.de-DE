---
title: Über Organisationseinheiten
description: Erfahren Sie mehr über Organisationseinheiten und APIs.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 100%
---

# Über Organisationseinheiten {#about-organizational-units}

Über den Endpunkt **orgUnitBase** können Sie mit Organisationseinheiten interagieren und beispielsweise deren Attribute bzw. die Organisationseinheit eines Profils aktualisieren. Weiterführende Informationen zu Organisationseinheiten in Campaign finden Sie in der [Campaign-Dokumentation](https://experienceleague.adobe.com/docs/campaign-standard/using/administrating/users-and-security/organizational-units.html?lang=de#administrating).

Bei Erweiterung der Profilressource wird das Feld **Organisationseinheit** zu einem Profil hinzugefügt. Daher sollten Sie stets den Endpunkt **profileAndServicesExt** verwenden, um mit geografischen Einheiten zu interagieren. Weiterführende Informationen zur Ressourcenerweiterung des Profils finden Sie in der [Campaign-Dokumentation](https://experienceleague.adobe.com/docs/campaign-standard/using/administrating/users-and-security/organizational-units.html?lang=de#partitioning-profiles).
