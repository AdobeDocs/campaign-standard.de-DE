---
title: Über Typologien und Typologieregeln
description: Erfahren Sie, wie Typologien und Typologieregeln in Adobe Campaign funktionieren.
audience: administration
content-type: reference
topic-tags: working-with-typology-rules
context-tags: typology,overview;typologyRule,main;typologyRule,overview
feature: Typology Rules
role: User
level: Intermediate
exl-id: dff72856-d28c-45c4-a073-12cc25f51f23
TQID: 'https://experienceleague.adobe.com/fFTJTgKfIhII-D6pefx9hqnX3a022odFZS5AAmNK1Ao'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '193'
ht-degree: 100%
---
# Über Typologien und Typologieregeln{#about-typology-rules}

Mit Campaign Standard können Sie eine Nachricht mit einer **Typologie** verknüpfen, um zu überprüfen, ob die Nachricht gültig ist und Ihre Qualitätskriterien erfüllt.

Typologien sind Gruppen von **Typologieregeln**, die während der Nachrichtenanalyse ausgeführt werden. Damit können Sie sicherstellen, dass Ihre E-Mails immer bestimmte Elemente (z. B. einen Link zur Abmeldung oder eine Betreffzeile) oder Filterregeln enthalten, um Gruppen aus Ihrer beabsichtigten Zielgruppe auszuschließen (z. B. ehemalige Abonnenten, Konkurrenten oder Kunden, die nicht Mitglied im Treueprogramm sind).

![](assets/typology_messagelink.png)

In Campaign Standard stehen gebrauchsfertige Typologien und Typologieregeln zur Verfügung. Je nach Bedarf können Sie auch neue Regeln erstellen und zu vorhandenen oder neuen Typologien hinzufügen, um eine Verknüpfung zu Ihren Nachrichten herzustellen.

Die Schritte zum Erstellen und Anwenden einer Typologie für Nachrichten sind:

1. Richten Sie Typologieregeln ein (siehe [diesen Abschnitt](../../sending/using/managing-typology-rules.md#creating-a-typology-rule)).
1. Erstellen Sie eine Typologie und referenzieren Sie diese mit den Regeln, die Sie erstellt haben (siehe [diesen Abschnitt](../../sending/using/managing-typologies.md#creating-a-typology)).
1. Konfigurieren Sie Ihren Versand für die Verwendung der von Ihnen erstellten Typologie (siehe [diesen Abschnitt](../../sending/using/managing-typologies.md#applying-typologies-to-messages)).
1. Während der Nachrichtenvorbereitung werden Profile ausgeschlossen, wenn das Kriterium erfüllt wird. In den Logs können Sie die Ausführung von Ausschlüssen überprüfen.
