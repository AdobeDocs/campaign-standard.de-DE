---
title: Fehlerbehebung bei Integrationsproblemen
description: Hier erfahren Sie, wie Sie Probleme bei der gemeinsamen Nutzung von Ressourcen beheben können.
audience: integrating
content-type: reference
topic-tags: working-with-campaign-and-audience-manager-or-people-core-service
feature: Triggers
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: 5882ada6-dff4-4fd1-a433-0eb31570f73c
TQID: 'https://experienceleague.adobe.com/Im9-z6yuesgiE6sMO-dM9WgPbty2C9d-PWCv5AE-kNY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '372'
ht-degree: 100%
---
# Fehlerbehebung{#troubleshooting}

Bei der Verwendung der Integration mit Audience Manager oder People Core Service können Fehler auftreten.

Achten Sie in diesem Fall darauf, dass die folgenden Elemente richtig konfiguriert sind:

* **Externe Konten**

  Vergewissern Sie sich, dass die folgenden externen S3-Konten richtig in **[!UICONTROL Administration]** > **[!UICONTROL Anwendungskonfiguration]** > **[!UICONTROL Externe Konten]** konfiguriert sind. Die genannten S3-Server sollten während der Bereitstellung konfiguriert worden sein.

  * **[!UICONTROL importSharedAudience]**: S3-Konto für den Zielgruppen-Import.
  * **[!UICONTROL exportSharedAudience]**: S3-Konto für den Zielgruppen-Export.

* **Freigegebene Datenquellen**

  Vergewissern Sie sich unter **[!UICONTROL Administration]** > **[!UICONTROL Anwendungskonfiguration]** > **[!UICONTROL Freigegebene Datenquellen]**, dass die freigegebene Datenquelle richtig konfiguriert ist.

  Wenn mehrere Datenquellen definiert sind, wird die Option **[!UICONTROL Priorität]** verwendet. Mit dieser Option wird festgelegt, welche Datenquelle mit den entsprechend der definierten Reihenfolge erhaltenen Alias abgeglichen wird. **[!UICONTROL Priorität]** wird nur für die Triggers-Implementierung benötigt.

  Prüfen Sie, ob der Abstimmschlüssel korrekt ist. Der Export und Import von Zielgruppen wird mit dem Hash-Wert/verschlüsselten Wert dieses Felds durchgeführt.

  Prüfen Sie im Fall von Hashing oder Verschlüsselung der Declared ID, ob dieselben Parameter/Verschlüsselungsalgorithmen auf Ihrer Website verwendet werden.

  Nur ein Verschlüsselungsalgorithmus wird unterstützt: AES im CBC-Modus mit Schlüsselgrößen von 128, 192 oder 256 Bit mit PKCS-Padding.

  Wenn der AES-Verschlüsselungsalgorithmus ausgewählt wird, müssen die folgenden zusätzlichen Felder richtig definiert werden:

  * **Verschlüsselungsschlüssel** für AES
  * **Verschlüsselung IV** (Initialisierungsvektor) für AES
  * **Kanal** (E-Mail/SMS/Sonstige): Dieses Feld ermöglicht die direkte Entschlüsselung von E-Mail-Adressen und SMS-Nummern. Achten Sie darauf, dass der Abstimmschlüssel mit der Einstellung im Feld **Channel** übereinstimmt. Wenn Sie &quot;Sonstige&quot; auswählen, wird diese Entschlüsselung nicht durchgeführt, sondern der Abstimmschlüssel wird für die Abstimmung der Daten verwendet.

  Möglicherweise werden Audiences in Experience Cloud nicht freigegeben, da der technische Workflow angehalten oder ausgesetzt wurde. Öffnen Sie den Workflow **[!UICONTROL Freigegebene Zielgruppe importieren]** durch direkte Auswahl der Option **[!UICONTROL Workflow Freigegebene Zielgruppe importieren zeigen]** in Ihrer Datenquelle.

Es kann vorkommen, dass manche Daten bei der Freigabe einer Zielgruppe über People Core Service oder beim Import einer Zielgruppe fehlen. Es werden nämlich nur Einträge übertragen, deren ID („Visitor ID“ oder „Declared ID“) mit der Profildimension abgestimmt werden konnte. Von Adobe Campaign nicht erkannte Kennungen, die People-Core-Service-Segmenten entstammen, werden nicht importiert.
