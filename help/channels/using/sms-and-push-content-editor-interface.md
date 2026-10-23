---
title: Benutzeroberfläche des Inhaltseditors für SMS und Push-Benachrichtigungen
description: Hier erhalten Sie Informationen zur Verwendung der verschiedenen Bereiche des Editors bei der Bearbeitung des Inhalts Ihrer SMS-Nachrichten und Push-Benachrichtigungen.
audience: designing
content-type: reference
topic-tags: editing-sms-and-push-content
context-tags: delivery,smsContent,back
feature: SMS
role: User
level: Intermediate
exl-id: d430d0e7-1201-49c6-aad3-a2c03d02290c
TQID: 'https://experienceleague.adobe.com/LQ6lGxtncdD2LoXmURVBcv0DZasNI2iMrntOSaWHv-k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '330'
ht-degree: 100%
---
# Benutzeroberfläche des Inhaltseditors für SMS und Push-Benachrichtigungen{#sms-and-push-content-editor-interface}

Der Inhaltseditor für SMS und Push-Benachrichtigungen besteht aus zwei Bereichen, mit denen eine Nachricht angezeigt und bearbeitet werden kann.

1. In der **Symbolleiste** bieten Schaltflächen Zugriff auf die verfügbaren Aktionen. Hier haben Sie die Möglichkeit, Personalisierungsfelder einzufügen, bedingte Texte hinzuzufügen und SMS-Inhalt in der Vorschau anzusehen. Siehe auch den Abschnitt [Aktionsleiste des Inhaltseditors für SMS und Push-Benachrichtigungen](#sms-and-push-content-editor-action-bar).
1. Im **Arbeitsbereich** des Bildschirms können Sie Text direkt eingeben und auswählen, wo eine Personalisierung eingefügt werden soll. Siehe auch den Abschnitt [Bearbeitungsmodi von Inhalten von SMS und Push-Benachrichtigungen](#sms-and-push-content-edition-modes).

## Aktionsleiste des Inhaltseditors für SMS und Push-Benachrichtigungen {#sms-and-push-content-editor-action-bar}

Die Aktionsleiste enthält Schaltflächen, die die Bearbeitung des angezeigten Inhalts ermöglichen.

<table> 
 <thead> 
  <tr> 
   <th> Symbol<br /> </th> 
   <th> Schaltflächenname<br /> </th> 
   <th> Kanal<br /> </th> 
   <th> Beschreibung<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <img height="21px" src="assets/viewon_darkgrey-24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Vorschau</span> <br /> </td> 
   <td> Nur SMS<br /> </td> 
   <td> Stellt eine E-Mail so dar, wie sie beim Empfänger erscheint. Siehe <a href="../../sending/using/previewing-messages.md">Vorschau der Nachricht erzeugen</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> <img height="21px" src="assets/undo_darkgrey-24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Rückgängig</span> <br /> </td> 
   <td> SMS und Push-Benachrichtigung<br /> </td> 
   <td> Macht die letzte Aktion rückgängig.<br /> </td> 
  </tr> 
  <tr> 
   <td> <img height="21px" src="assets/redo_darkgrey-24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Wiederherstellen</span> <br /> </td> 
   <td> SMS und Push-Benachrichtigung<br /> </td> 
   <td> Stellt die letzte rückgängig gemachte Aktion wieder her.<br /> </td> 
  </tr> 
  <tr> 
   <td> <img height="21px" src="assets/personalization_field_darkgrey-24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Personalisierungsfeld einfügen</span> <br /> </td> 
   <td> SMS und Push-Benachrichtigung<br /> </td> 
   <td> Fügt den Wert eines Datenbankfelds in den Inhalt ein. Weitere Informationen finden Sie unter <a href="../../designing/using/personalization.md#inserting-a-personalization-field" target="_blank">Einfügen eines Personalisierungsfeldes</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> <img height="21px" src="assets/personalization_block_darkgrey-24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Inhaltsbaustein einfügen</span> <br /> </td> 
   <td> SMS und Push-Benachrichtigung<br /> </td> 
   <td> Fügt einen personalisierten Inhaltsbaustein ein. Weitere Informationen finden Sie unter <a href="../../designing/using/personalization.md#adding-a-content-block" target="_blank">Einfügen eines Inhaltsbausteins</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> <img height="21px" src="assets/dynamiccontent_24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Dynamischen Text aktivieren</span> <br /> </td> 
   <td> SMS und Push-Benachrichtigung<br /> </td> 
   <td> Ermöglicht das Einfügen von dynamischem Text in den Nachrichtenkörper. Weitere Informationen finden Sie unter <a href="../../channels/using/defining-dynamic-text.md" target="_blank">Definieren von dynamischem Text</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> <img height="21px" src="assets/dynamiccontentdisable_24px.png" /> <br /> </td> 
   <td> <span class="uicontrol">Dynamischen Text deaktivieren</span> <br /> </td> 
   <td> SMS und Push-Benachrichtigung<br /> </td> 
   <td> Ermöglicht das Löschen von dynamischem Text.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Bearbeitungsmodi von Inhalten von SMS und Push-Benachrichtigungen {#sms-and-push-content-edition-modes}

Der Inhaltseditor für SMS und Push-Benachrichtigungen bietet die folgenden Funktionen:

* Text erfassen
* Personalisierungsfeld hinzufügen; Weiterführende Informationen dazu finden Sie im Abschnitt [Personalisierungsfelder einfügen](../../designing/using/personalization.md#inserting-a-personalization-field).
* Inhaltsbaustein hinzufügen; Weiterführende Informationen dazu finden Sie im Abschnitt [Inhaltsbausteine](../../designing/using/personalization.md#adding-a-content-block).
* Dynamischen Text hinzufügen; Weiterführende Informationen dazu finden Sie im Abschnitt [Dynamische Texte definieren](../../channels/using/defining-dynamic-text.md).
* Den Namen des SMS-Absenders personalisieren (nur für SMS). Weiterführende Informationen dazu finden Sie im Abschnitt [SMS-Konfiguration](../../administration/using/configuring-sms-channel.md#configuring-sms-properties).
