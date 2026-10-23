---
title: Typologien verwalten
description: Erfahren Sie, wie Sie Typologien verwenden.
audience: administration
content-type: reference
topic-tags: working-with-typology-rules
context-tags: typology,overview;typologyRule,main;typologyRule,overview
feature: Typology Rules
role: User
level: Intermediate
exl-id: 10bd4e4f-78b4-4318-bded-4cf33b466f1d
TQID: 'https://experienceleague.adobe.com/1uLedUXL9KXfGfdTv05T6PVQGGcgy3orf2l6TgIi4Gw'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '332'
ht-degree: 100%
---
# Typologien verwalten {#managing-typologies}

## Über Typologien {#about-typologies}

Typologien sind Regelsätze, mit denen Sie die Gültigkeit Ihrer Nachricht überprüfen können, bevor Sie sie senden. Beispiel: Der Inhalt der Nachricht ist nicht leer, eine Abmeldung ist vorhanden, Ausschluss von Duplikaten usw.

Auf Typologien können Sie über das Menü **[!UICONTROL Administration]** > **[!UICONTROL Kanal]** > **[!UICONTROL Typologien]** zugreifen. Standardmäßig ist in der Anwendung eine Standardtypologie verfügbar. Sie können nach Bedarf auch eigene Typologien erstellen oder vorhandene abändern.

![](assets/typologies-list.png)

Für jede Typologie wird im Abschnitt **[!UICONTROL Typologieregeln]** der Regelsatz aufgelistet, der beim Einsatz der Typologie mit einer Nachricht ausgeführt wird.

![](assets/typology_typo-rule-list.png)

>[!NOTE]
>
>Wenn Sie weitere Informationen zu einer der Typologieregeln erhalten möchten, doppelklicken Sie darauf. Die Regel wird im schreibgeschützten Modus angezeigt.

## Typologie erstellen {#creating-a-typology}

Gehen Sie wie folgt vor, um eine neue Typologie zu erstellen:

1. Rufen Sie das Menü **[!UICONTROL Administration]** > **[!UICONTROL Kanal]** > **[!UICONTROL Typologien]** auf.

1. Die Liste der Typologien wird angezeigt. Wählen Sie die **[!UICONTROL Erstellen]**-Schaltfläche aus.

   ![](assets/typologies-create.png)

1. Definieren Sie den **[!UICONTROL Titel]** der Typologie und wählen Sie dann die Schaltfläche **[!UICONTROL Element hinzufügen]** aus, um die Typologieregeln auszuwählen, die Sie darin aufnehmen möchten. Weiterführende Informationen zu Typologieregeln finden Sie in diesem [Abschnitt](../../sending/using/managing-typology-rules.md).

   ![](assets/typology_addrules.png)

   >[!NOTE]
   >
   >Mit dem Feld **[!UICONTROL IP-Affinität]** können Sie die Affinitäten Ihrer Konfiguration entsprechend verwalten. Sie sind in der Konfigurationsdatei der Instanz definiert. Wenn Sie die Affinitäten verwenden möchten, wenden Sie sich an Ihren Administrator.

1. Wählen Sie **[!UICONTROL Erstellen]** aus, um Ihre Auswahl zu bestätigen. Ihre Typologie kann jetzt in Nachrichten genutzt werden.

## Typologien auf Nachrichten anwenden {#applying-typologies-to-messages}

Wenn Sie eine Typologie mit einer Nachricht oder Nachrichtenvorlage verknüpfen, werden die in der Typologie enthaltenen Typologieregeln ausgeführt, um die Gültigkeit der Nachricht zu überprüfen.

>[!NOTE]
>
>Eine Nachricht oder Nachrichtenvorlage kann jeweils nur mit einer Typologie verknüpft werden.

Gehen Sie wie folgt vor, um eine Typologie mit einer Nachricht zu verknüpfen:

1. Greifen Sie auf die Nachrichteneigenschaften zu. Beachten Sie, dass Nachrichtenvorlagen über das Navigationsmenü **[!UICONTROL Ressourcen]** > **[!UICONTROL Vorlagen]** verfügbar sind.

1. Wählen Sie im Abschnitt **[!UICONTROL Erweiterte Parameter]** > **[!UICONTROL Vorbereitung]** die Typologie aus, die mit der Nachricht verknüpft werden soll.

   ![](assets/typology_message.png)

1. Klicken Sie auf **[!UICONTROL Bestätigen]**.

   Die ausgewählte Typologie ist jetzt mit der Nachricht verknüpft. Alle zugehörigen Typologieregeln werden ausgeführt, um die Gültigkeit der Nachricht zu überprüfen.
