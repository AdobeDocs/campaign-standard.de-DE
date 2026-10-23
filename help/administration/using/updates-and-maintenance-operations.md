---
title: Aktualisierungen und Wartungsmaßnahmen
description: Informationen zu Aktualisierungs- und Wartungsvorgängen für den Adobe Campaign-Server.
audience: administration
feature: Instance Settings
role: Admin
level: Experienced
exl-id: 4da0b7b0-a854-4935-9f5f-04bfc764b18d
TQID: 'https://experienceleague.adobe.com/aWpRR9r5jK3vVHxO9-xFPrVSyTI9Cg2rIBJ6AzvEONQ'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '169'
ht-degree: 100%
---
# Aktualisierungen und Wartungsmaßnahmen{#updates-and-maintenance-operations}

Der Adobe Campaign-Server wird zur Wartung täglich um 6 Uhr neu gestartet (Server-Zeitzone). Kontaktieren Sie Adobe, wenn Sie die Serverzeit erfahren möchten. Diese Maßnahme erfolgt automatisch und transparent. Wir empfehlen jedoch, unmittelbar vor dem Neustart keine Datenverarbeitungsvorgänge durchzuführen. So sollten Sie beispielsweise Workflows zeitlich so planen, dass sie nicht vor dem Server-Neustart beginnen, sondern eine Minute danach.

Adobe aktualisiert laufend seine Lösungen durch neue Funktionen, Verbesserungen und Fehlerkorrekturen. Mit jeder neuen Version werden alle Adobe Campaign Standard-Instanzen aktualisiert. Für diese Aktualisierung ist keine Maßnahme Ihrerseits erforderlich. Aktualisierungen werden in zwei Schritten bereitgestellt. Zuerst werden Staging-Instanzen aktualisiert, damit Sie neue Funktionen testen und Ihre Konfiguration bei Bedarf anpassen können. Danach werden die Produktionsinstanzen aktualisiert. In der [Releaseplanung](https://helpx.adobe.com/de/campaign/kb/acs-release-planning.html) können Sie sehen, wann die nächste Version veröffentlicht wird. Sehen Sie sich auch die Liste der [eingestellten und entfernten Funktionen](../../rn/using/deprecated-features.md) an.
