---
title: Häufig gestellte Fragen zu Email Designer
description: Häufig gestellte Fragen zu Email Designer.
audience: designing
content-type: reference
topic-tags: working-with-campaign-and-analytics
feature: Email Design
role: User
level: Intermediate
exl-id: f3208380-a4cf-4944-aa24-883995d1075d
TQID: 'https://experienceleague.adobe.com/E-pr-K2MhoGRnz46df3Dz%2D%2D%2Ds3NRdSbweBFhTAMgSw4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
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
source-wordcount: '445'
ht-degree: 100%
---
# Häufig gestellte Fragen zu Email Designer

## Was ist der Unterschied zwischen Inhaltsbausteinen und Inhaltsfragmenten?

Inhaltsbausteine und Inhaltsfragmente sind Teile wiederverwendbarer Inhalte, die in mehreren E-Mails verwendet werden. Sie werden verwendet, um E-Mails einheitlich zu gestalten und die Erstellung von E-Mails zu optimieren/zu standardisieren. Inhaltsbausteine und Inhaltsfragmente unterscheiden sich im Grad der möglichen Anpassung.

* Bei Inhaltsbausteinen handelt es sich um reines HTML, in den HTML-Code manuell eingefügt wird (keine benutzerfreundliche Benutzeroberfläche, sondern direkter Quellcode). Obwohl diese Funktionalität eigentlich für Personen mit HTML-Kenntnissen bereitgestellt wird, erlaubt sie einen Grad der Personalisierung, der in Inhaltsfragmenten nicht verfügbar ist.

* Inhaltsfragmente sind visuelle Inhalte, die über Email Designer mithilfe seiner benutzerfreundlichen Benutzeroberfläche erstellt werden. Es ist jedoch nicht möglich, den Inhalt zu personalisieren. Wenn eine Personalisierung erforderlich ist, kann diese nur über Inhaltsbausteine erfolgen.

## Wie kann ich einem Element aus der HTML-Struktur einen Abstand hinzufügen?

Mit HTML-Breadcrumb können Sie einen Abstand hinzufügen.

1. Klicken Sie unten links im Bildschirm auf HTML-Breadcrumb.

   ![](assets/do-not-localize/breadcrumb.png)

1. Klicken Sie auf das Element, dem Sie einen Abstand hinzufügen möchten.
1. Klicken Sie auf das übergeordnete Tag im HTML-Breadcrumb.
Sie können diesem Element jetzt einen Abstand hinzufügen.

## Kann ich HTML-Inhalte in Email Designer importieren?

Sie können Ihre eigenen HTML-Inhalte in Email Designer hochladen. Wenn der Inhalt nicht mit Email Designer erstellt wurde, wird er im Kompatibilitätsmodus geladen, der darauf ausgelegt ist, Ihr Original-HTML beizubehalten, aber bestimmte Bearbeitungsmöglichkeiten über die Benutzeroberfläche einschränkt.

Weitere Informationen finden Sie unter [Kompatibilitätsmodus](../../designing/using/using-existing-content.md#compatibility-mode)

## Wie erstelle ich meinen ersten E-Mail-Inhalt?

Erstellen Sie zunächst von der Startseite aus eine E-Mail.
Um einer E-Mail dann Inhalte hinzuzufügen, müssen Sie eine Strukturkomponente hinzufügen und darin eine Inhaltskomponente einfügen.

Weitere Informationen finden Sie unter [E-Mail neu erstellen](../../designing/using/quick-start.md#from-scratch-email)

## Warum muss ich Fragmente aktualisieren?

Email Designer wird laufend verbessert. Wenn Sie einen E-Mail-Inhalt von Grund auf neu oder aus einer nativen Vorlage erstellt haben oder wenn Sie Fragmente erstellt haben, müssen Sie Ihren Inhalt möglicherweise auf die neueste Version aktualisieren, um Schwierigkeiten wie CSS-Kollisionsprobleme zu vermeiden.

Weitere Informationen finden Sie unter [Aktualisieren von Fragmenten](../../designing/using/designing-content-in-adobe-campaign.md#email-designer-updates)

## Kann ich Stile in einem Thema speichern?

Stile lassen sich nicht als Thema zur künftigen Wiederverwendung speichern. Doch der CSS-Stil kann in einer Inhaltsvorlage oder einer E-Mail gespeichert werden.

Weitere Informationen finden Sie unter [Stile](../../designing/using/styles.md)

## Welche Schriftarten sind verfügbar?

Beim Bearbeiten von Stilen sind standardmäßig nur die von den meisten E-Mail-Clients offiziell unterstützten Web-Schriftarten über die Benutzeroberfläche verfügbar. Die Verwendung benutzerdefinierter Schriftarten erfordert eine Aktualisierung des HTML-Codes.
