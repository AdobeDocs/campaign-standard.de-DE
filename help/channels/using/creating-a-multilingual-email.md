---
title: Mehrsprachige E-Mail erstellen
description: Führen Sie diese Schritte aus, um eine mehrsprachige E-Mail an Empfänger mit unterschiedlichen bevorzugten Sprachen zu senden.
audience: channels
content-type: reference
topic-tags: email-messages
feature: Email
role: User
level: Intermediate
exl-id: fcf192cb-f2d5-4340-bc2f-add0c195ad4e
TQID: 'https://experienceleague.adobe.com/dz14KptzZtyP8Oo-RaYvZKP5D3L4akcJJmY2f-p1nuE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 100%
---
# Erstellen einer mehrsprachigen E-Mail{#creating-a-multilingual-email}

Sie können eine mehrsprachige E-Mail an Profile mit unterschiedlichen bevorzugten Sprachen senden: Jedes Profil erhält eine E-Mail-Variante in der jeweils bevorzugten Sprache.

Überprüfen Sie zunächst, ob eine mehrsprachige E-Mail-Vorlage verfügbar ist. Ist dies nicht der Fall, erfahren Sie in [diesem Abschnitt](../../channels/using/multilingual-messages-template.md), wie Sie eine erstellen können.

Die Zielgruppe besteht aus Profilen, in denen die bevorzugte Sprache angegeben ist.

1. Erstellen Sie eine neue E-Mail basierend auf einer [mehrsprachigen Vorlage](../../channels/using/multilingual-messages-template.md).

   ![](assets/multi_create1.png)

1. Definieren Sie die allgemeinen Eigenschaften sowie die Ziel-Zielgruppe der E-Mail auf die gleiche Weise wie für eine Standard-E-Mail. Lesen Sie diesbezüglich auch den Abschnitt [Erstellung von Zielgruppen](../../audiences/using/creating-audiences.md).

1. Definieren Sie die Optionen der Variante im vierten Schritt des Erstellungsassistenten. Wenn die [mehrsprachige Vorlage](../../channels/using/multilingual-messages-template.md) bereits alle gewünschten Parameter enthält, können Sie gleich auf die Schaltfläche **[!UICONTROL Erstellen]** klicken.

   ![](assets/multi_create4.png)

   Fügen Sie bei Bedarf Varianten mit der Schaltfläche **[!UICONTROL Element hinzufügen]** hinzu. **[!UICONTROL Die Variante Standard]** darf nicht gelöscht werden. Mit der Auswahl **[!UICONTROL Standard]** [wird die bevorzugte Sprache des Profils ](../../audiences/using/creating-profiles.md) für die Auswahl der Variante herangezogen. Sie können für die Variante **[!UICONTROL Standard]** auch eine beliebige andere Sprache auswählen.

1. Bestätigen Sie die Erstellung der E-Mail: Daraufhin wird das Dashboard der E-Mail angezeigt.
1. Definieren Sie den E-Mail-Inhalt für jede Variante. Je nach zuvor ausgewählter Vorlage können Sie verschiedene Betreffe, verschiedene Absendernamen oder verschiedene Inhalte angeben. Über die Dropdown-Liste können Sie zwischen den verschiedenen Varianten hin und her wechseln. Lesen Sie für weiterführende Informationen den Abschnitt [Inhaltseditor](../../designing/using/designing-content-in-adobe-campaign.md).

   ![](assets/multi_selectcontent.png)

1. Testen und validieren Sie Ihre Nachricht. Weiterführende Informationen finden Sie im Abschnitt [Testversand durchführen](../../sending/using/sending-proofs.md).
1. Planen Sie den Versand mit der Option **[!UICONTROL Versand nach Bestätigung]**.
1. Nachdem Ihre E-Mail gesendet wurde, können Sie Protokolle und Berichte aufrufen, um den Erfolg Ihrer Kampagne zu messen. Weiterführende Informationen zum Reporting finden Sie in [diesem Abschnitt](../../reporting/using/about-dynamic-reports.md).

