---
title: Workflow-Oberfläche
description: Hier erhalten Sie Informationen über die Benutzeroberfläche und die Optionen zum Erstellen, Bearbeiten und Ausführen von Workflows.
audience: automating
content-type: reference
topic-tags: about-workflows-and-data-management
context-tags: workflow,main;workflow,overview
feature: Workflows
old-role: Data Architect
role: Developer
level: Beginner
exl-id: a3f35bb9-e61e-4f3f-b855-1d677422f75a
TQID: 'https://experienceleague.adobe.com/yE5oFC7pHpJPh1NC0jMvVu-VfY-sFhgbSB4tqw55R-M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '878'
ht-degree: 100%
---
# Workflow-Oberfläche{#workflow-interface}

Im Rahmen von Programmen und Kampagnen dienen Workflows der Automatisierung von umfangreichen Arbeitsabläufen.

Die Workflow-Benutzeroberfläche weist folgende Elemente auf:

* [Palette](#palette) mit den verfügbaren Aktivitäten
* [Arbeitsbereich](#workspace), in dem Aktivitäten angeordnet und konfiguriert werden
* [Symbolleiste](#action-bar) mit Schaltflächen, die die Interaktion mit dem Workflow und seinen Komponenten ermöglichen
* [Schnellaktionen](#quick-actions), die um eine ausgewählte Aktivität herum angezeigt werden und den Schnellzugriff auf diverse Aktionen ermöglichen

![](assets/wkf_overview.png)

![](assets/do-not-localize/how-to-video.png) [Erfahren Sie im Video, wie man einen Workflow erstellt](#video)

## Palette {#palette}

Die Palette befindet sich auf der linken Bildschirmseite. Die verfügbaren Aktivitäten sind verschiedenen Kategorien zugeordnet:

* [Zielgruppenbestimmung](../../automating/using/about-targeting-activities.md) - Aktivitäten, die der Erstellung von Zielgruppen und der Verwendung bzw. Filterung von Populationen dienen
* [Ausführung](../../automating/using/about-execution-activities.md) - Aktivitäten, die der Organisation und Ausführung von Workflows dienen
* [Kanäle](../../automating/using/about-channel-activities.md) - Aktivitäten, die die verschiedenen Kommunikationskanäle repräsentieren
* [Data Management (ETL)](../../automating/using/about-data-management-activities.md) - Aktivitäten, die dem Umgang mit Daten dienen

Ziehen Sie die für Ihren Workflow erforderlichen Aktivitäten aus der Palette an die gewünschte Stelle im Arbeitsbereich.

Jede Aktivität muss separat konfiguriert werden, bevor Sie den Workflow starten.

![](assets/workflow_palette.png)

## Arbeitsbereich {#workspace}

Die zentrale Fläche im Editor bildet den Arbeitsbereich des Workflows. Hier werden die verwendeten Aktivitäten abgelegt, mithilfe von Transitionen in Beziehung gesetzt und konfiguriert.

Um zwei Aktivitäten miteinander zu verbinden, ziehen Sie das Ende des Pfeils der ersten Aktivität zur nächsten Aktivität, bis sie miteinander verbunden werden. Sie können die Aktivität auch zur davorliegenden Pfeilspitze ziehen, um diese Aktivität mit der vorhergehenden zu verbinden. Wenn eine der zwei Aktivitäten verschoben wird, bleiben sie trotzdem verbunden.

Bei Aktivitäten, die Daten verarbeiten, enthalten die ausgehenden Transitionen die Zwischenergebnisse. Sie können darauf zugreifen, wenn Sie im Abschnitt **[!UICONTROL Ausführung]** der Workflow-Eigenschaften die Option **[!UICONTROL Zwischenergebnis festhalten]** angekreuzt haben.

>[!CAUTION]
>
>Diese Option belegt viel Speicherplatz. Sie hilft Ihnen aber bei der Erstellung eines Workflows, dessen Konfiguration und Verhalten fehlerfrei sind. Aktivieren Sie sie nicht bei Produktionsinstanzen.


Bei Markierung einer Aktivität erscheinen um diese herum die Schnellaktionen, die den Schnellzugriff auf diverse Aktionen ermöglichen. Um beispielsweise eine Aktivität zu konfigurieren, können Sie diese markieren und mithilfe der Schnellaktions-Schaltfläche ![](assets/edit_darkgrey-24px_table.png) öffnen.

Gewisse Funktionen stehen nur im Arbeitsbereich zur Verfügung:

* Zeichnen einer Auswahlzone um mehrere Aktivitäten und Transitionen, um diese gleichzeitig zu markieren.
* Taste **Strg** + Linksklick zur Auswahl mehrerer Aktivitäten und/oder Transitionen.
* Taste **Enter** zum Zugriff auf die Detailansicht der aktuell ausgewählten Aktivität oder Transition.
* Taste **Entf** zum Löschen der aktuell ausgewählten Aktivität.
* Verwenden Sie **Strg + C**, um die ausgewählten Aktivitäten zu kopieren, und **Strg + V**, um sie in den Arbeitsbereich einzufügen.

![](assets/workflow_workspace.png)

## Aktionsleiste {#action-bar}

Je nach den im Arbeitsbereich ausgewählten Elementen oder dem Workflow-Status sind in der Aktionsleiste unterschiedliche Schaltflächen verfügbar.

<img height="21px" src="assets/edit_darkgrey-24px.png" /> **[!UICONTROL Aktivität öffnen]**<br/>Erlaubt die Bearbeitung der Workflow-Eigenschaften.

<img height="21px" src="assets/play_darkgrey-24px_table.png" /> **[!UICONTROL Starten]**<br/>Startet den Workflow.

<img height="21px" src="assets/pause_darkgrey-24px_table.png" /> **[!UICONTROL Unterbrechen]**<br/>Unterbricht den Workflow.

<img height="21px" src="assets/stop_darkgrey-24px_table.png" /> **[!UICONTROL Anhalten]**<br/>Stoppt die Ausführung des Workflows. Eine Wiederaufnahme an der Stelle, an der er gestoppt wurde, ist nicht möglich.

<img height="21px" src="assets/pauseplay_darkgrey-24px_table.png" /> **[!UICONTROL Neu starten]**<br/>Startet den Workflow neu.

<img height="21px" src="assets/printpreview_darkgrey-24px_table.png" /> **[!UICONTROL Protokoll und Aufgaben]**<br/>Öffnet den Ausführungslog des Workflows.

<img height="21px" src="assets/checkcircle_darkgrey-24px_table.png" /> **[!UICONTROL Mehrfachauswahl aktivieren]**<br/>Ermöglicht die Mehrfachauswahl. Der Workflow muss mindestens zwei Aktivitäten enthalten.

<img height="21px" src="assets/closecircle_darkgrey-24px_table.png" /> **[!UICONTROL Mehrfachauswahl deaktivieren]**<br/>Deaktiviert die Mehrfachauswahl.<br />

<img height="21px" src="assets/targeted.png" /> **[!UICONTROL Transition öffnen]**<br/>Öffnet die ausgewählte Transition.<br />

<img height="21px" src="assets/check_darkgrey-24px_table.png" />  **[!UICONTROL Normale Ausführung]**<br/>Reaktiviert die markierte Aktivität, wenn diese ausgesetzt oder deaktiviert war.<br />

<img height="21px" src="assets/check_pause_darkgrey-24px_table.png" /> **[!UICONTROL Ausführung ab Markierung aussetzen]**<br/>Setzt den Workflow bei der markierten Aktivität aus.<br />

<img height="21px" src="assets/checkdisable.png" /> **[!UICONTROL Keine Ausführung]**<br/>Deaktiviert die Aktivität.<br />

<img height="21px" src="assets/delete_darkgrey-24px_table.png" /> **[!UICONTROL Auswahl löschen]**<br/>Löscht die markierten Aktivitäten.<br />

<img height="21px" src="assets/copy_24px.png" /> **[!UICONTROL Auswahl kopieren]**<br/>Kopiert die markierten Aktivitäten.

<img height="21px" src="assets/paste_24px.png" /> **[!UICONTROL Einfügen]**<br/>Fügt die kopierten Aktivitäten ein.

## Schnellaktionen {#quick-actions}

Bei Markierung einer Aktivität erscheinen um diese herum die Schnellaktions-Schaltflächen, die den direkten Zugriff auf gewisse Funktionen ermöglichen.

<img height="21px" src="assets/edit_darkgrey-24px.png" /> **[!UICONTROL Aktivität öffnen]**<br/>Öffnet die ausgewählte Aktivität.

<img height="21px" src="assets/copy_24px.png" /> **[!UICONTROL Auswahl kopieren]**<br/>Kopiert die ausgewählte Aktivität.

<img height="21px" src="assets/wkf_dlv_act_params_icon.png" /> **[!UICONTROL Erweiterte Optionen der Aktivität öffnen]**<br/>Öffnet die erweiterten Optionen der ausgewählten E-Mail- oder SMS-Versand-Aktivität.

<img height="21px" src="assets/check_darkgrey-24px_table.png" /> **[!UICONTROL Normale Ausführung]**<br/>Reaktiviert die markierte Aktivität, wenn diese ausgesetzt oder deaktiviert war.

<img height="21px" src="assets/check_pause_darkgrey-24px_table.png" /> **[!UICONTROL Ausführung ab Markierung aussetzen]**<br/>Setzt den Workflow bei der markierten Aktivität aus.

<img height="21px" src="assets/checkdisable.png" /> **[!UICONTROL Keine Ausführung]**<br/>Deaktiviert die Aktivität.

<img height="21px" src="assets/pending_darkgrey-24px_table.png" /> **[!UICONTROL Vorgezogene Ausführung]**<br/>Löst die augenblickliche Ausführung der markierten Aktivität aus. Diese Schaltfläche steht nur für die Aktivitäten <span class="uicontrol">Planung</span> und <span class="uicontrol">Warten</span> zur Verfügung.

<img height="21px" src="assets/delete_darkgrey-24px_table.png" /> **[!UICONTROL Auswahl löschen]**<br/>Löscht die markierten Aktivitäten.

## Workflow-Aktivitäten duplizieren {#duplicating-workflow-activities}

Sie können in einem Arbeitsbereich Aktivitäten duplizieren, indem Sie sie mit Copy &amp; Paste in denselben Workflow oder einen anderen Workflow derselben Campaign-Instanz einfügen.

Die Konfiguration der duplizierten Aktivitäten bleibt dabei unverändert. Bei Versandaktivitäten (E-Mail, SMS, Push-Benachrichtigungen etc.) wird das an die Aktivität angehängte Versandobjekt dupliziert.

>[!NOTE]
>
>Workflow-Aktivitäten einer Instanz können nicht in einer anderen Instanz dupliziert werden. Aktivitäten von technischen Workflows können nicht dupliziert werden.

Um eine Aktivität zu duplizieren, gehen Sie wie folgt vor:

1. Wählen Sie die Aktivität und danach in der Schnellaktion die Schaltfläche **[!UICONTROL Auswahl kopieren]** aus.

   Sie können auch die Tastenkombination **Strg + C** verwenden.

   ![](assets/wkf_copypaste1.png)

1. Rechtsklicken Sie auf den Arbeitsbereich des Ziel-Workflows und wählen Sie dann die Schaltfläche **[!UICONTROL Einfügen]** aus.

   Sie können auch die Tastenkombination **Strg + V** verwenden.

   ![](assets/wkf_copypaste2.png)

1. Die Aktivität wird mit allen zuvor konfigurierten Einstellungen dupliziert.

Sie können auch mehrere Aktivitäten mit Copy-and-Paste kopieren, sodass ein gesamter Workflow dupliziert werden kann.

Wählen Sie dabei die Aktivitäten aus, indem Sie rund um sie einen Kreis ziehen. Wählen Sie dann in der Aktionsleiste die Schaltfläche **[!UICONTROL Auswahl kopieren]** aus (oder drücken Sie **Strg+C**). Danach können Sie die Aktivitäten an der gewünschten Position einfügen.

![](assets/wkf_copypaste3.png)

## Anleitungsvideo {#video}

In diesem Video wird gezeigt, wie man einen Workflow erstellt.

>[!VIDEO](https://video.tv.adobe.com/v/30204?captions=ger&quality=12)

Weitere Anleitungsvideos zu Campaign Standard finden Sie [hier](https://experienceleague.adobe.com/docs/campaign-standard-learn/tutorials/overview.html?lang=de).
