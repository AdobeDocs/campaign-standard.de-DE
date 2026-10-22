---
title: Segmentierung
description: Mit der Segmentierung lassen sich von einer durch frühere Aktivitäten im Workflow berechneten Population ausgehend ein oder mehrere Segmente erstellen.
audience: automating
content-type: reference
topic-tags: targeting-activities
context-tags: segmentation,main
feature: Workflows
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: 3761ee4a-1ce5-4f9e-b2a5-84388b6b9db8
TQID: 'https://experienceleague.adobe.com/0JaRwv07dtCgzlGeRxr-AnLlPzvWUpH2zxS-Nzk1hVw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '999'
ht-degree: 100%
---
# Segmentierung{#segmentation}

## Beschreibung {#description}

![](assets/segmentation.png)

Mit der **[!UICONTROL Segmentierung]** lassen sich von einer durch frühere Aktivitäten im Workflow berechneten Population ausgehend ein oder mehrere Segmente erstellen. Diese können bei Abschluss der Aktivität in einer einzigen oder in verschiedenen Transitionen verarbeitet werden.

>[!NOTE]
>
>Ein Mitglied der eingehenden Population kann standardmäßig nur einem einzigen Segment angehören. Die Anwendung der Filter erfolgt in der Reihenfolge der Segmente in der Aktivität.

**Verwandte Themen:**
* [Anwendungsfall: Segmentierung am Standort](../../automating/using/workflow-segmentation-location.md)
* [Anwendungsfall: Segmentierung nach Altersklassen](../../automating/using/segmentation-age-groups.md)

## Anwendungskontext {#context-of-use}

Die Aktivität **[!UICONTROL Segmentierung]** wird im Allgemeinen nach den Zielgruppenbestimmungsaktivitäten platziert (Abfrage, Schnittmenge, Vereinigung, Ausschluss usw.), um die Standardpopulation zu definieren, auf deren Grundlage die Segmente gebildet werden.

**Verwandte Themen**

* [Anwendungsfall: Profile nach Altersklassen segmentieren](../../automating/using/segmentation-age-groups.md).

## Konfiguration {#configuration}

1. Ziehen Sie per Drag &amp; Drop eine **[!UICONTROL Segmentierung]** in Ihren Workflow.
1. Markieren Sie die Aktivität und öffnen Sie sie mithilfe der in der Schnellaktion angezeigten Schaltfläche ![](assets/edit_darkgrey-24px.png).
1. Wählen Sie im Tab **[!UICONTROL Allgemein]** den **[!UICONTROL Ressourcentyp]** aus, für den die Segmentierung durchgeführt werden soll:

   * **[!UICONTROL Datenbank-Ressource]**, wenn sich die Segmentierung auf bereits in der Datenbank existierende Daten bezieht. Wählen Sie die **[!UICONTROL Filterdimension]** entsprechend den Daten aus, die Sie segmentieren möchten. Standardmäßig bezieht sich die Segmentierung auf **Profile**.
   * **[!UICONTROL Temporäre Ressource]**, wenn sich die Segmentierung auf temporäre Daten des Workflows bezieht: Wählen Sie die **[!UICONTROL Zielmenge]** mit den zu segmentierenden Daten aus. Dieser Fall kann im Anschluss an einen Dateiimport auftreten oder wenn die Daten der Datenbank angereichert wurden.

1. Wählen Sie den gewünschten Typ der ausgehenden Transition aus:

   * **[!UICONTROL Pro Segment eine Transition erzeugen]**: Am Ende der Aktivität wird für jedes konfigurierte Segment eine ausgehende Transition hinzugefügt.
   * **[!UICONTROL Alle Segmente in derselben Transition erzeugen]**: Alle konfigurierten Segmente werden in ein und derselben ausgehenden Transition zusammengefasst. Geben Sie den Titel der Transition an. Die Mitglieder jedes Segments behalten den Segmentcode, der Ihnen zugewiesen worden ist.

1. Fügen Sie mithilfe der Schaltflächen ![](assets/add_darkgrey-24px.png) oder **[!UICONTROL Element hinzufügen]** ein Segment hinzu und geben Sie dessen allgemeine Eigenschaften an:

   * **[!UICONTROL Aktivieren Sie die Transition nicht, wenn die Population leer ist]**: Das Segment wird nur aktiviert, wenn Daten abgerufen werden.
   * **[!UICONTROL Ursprüngliche Population filtern (Abfrage)]**: ermöglicht das Filtern der Population des Segments.
   * **[!UICONTROL Segment-Population begrenzen]**: begrenzt die Größe des Segments.
   * **[!UICONTROL Segment-Population filtern und begrenzen]**: Mithilfe dieser Funktion kann die Population des Segments gefiltert und in ihrer Größe begrenzt werden.
   * **[!UICONTROL Titel]**: Titel des Segments.
   * **[!UICONTROL Segment-Code]**: Code, der der Segmentpopulation zugewiesen ist.Der Segment-Code kann mit einem Standardausdruck und mit Ereignisvariablen personalisiert werden (siehe [diese Seite](../../automating/using/customizing-workflow-external-parameters.md)).
   * **[!UICONTROL Segment von der Population ausschließen]**: Hierdurch lässt sich das bestimmte Segment aus der Ausgabepopulation der Aktivität ausschließen. Diese Möglichkeit besteht nur, wenn die Option **[!UICONTROL Alle Segmente in derselben Transition erzeugen]** ausgewählt wurde.

   ![](assets/wkf_segment_new_segment.png)

1. Greifen Sie auf die Konfigurationsparameter zu, indem Sie in der Segmentliste der Aktivität das entsprechende Kästchen ankreuzen und mithilfe der Schaltfläche ![](assets/wkf_segment_parameters_24px.png) die Detailansicht öffnen.
1. Wenn Sie die Option zum Filtern der Ursprungspopulation angekreuzt haben, öffnen Sie den **[!UICONTROL Filter]**-Tab und bestimmen Sie die Population Ihres Segments. Die Filter basieren auf der in Etappe 4 ausgewählten Filterdimension. Weiterführende Informationen zum Filtern von Populationen finden Sie im Abschnitt [Abfrage-Bearbeitung](../../automating/using/editing-queries.md).

   Wenn sich die Segmentierung auf eine temporäre Ressource bezieht, sind Zählung und Vorschau der Population in diesem Tab nicht verfügbar.

1. Wenn Sie die Option zur Reduzierung der Segmentgröße angekreuzt haben, öffnen Sie den Tab **[!UICONTROL Begrenzung]**.

   Wählen Sie zunächst den **[!UICONTROL Begrenzungstyp]** aus, den Sie anwenden möchten.

   * **[!UICONTROL Zufallsauswahl]**: Die Auswahl der Population des Segments ist willkürlich und berücksichtigt ggf. die im **[!UICONTROL Filter]**-Tab vorgenommene Konfiguration.
   * **[!UICONTROL Geordnete Auswahl]**: Die Population des Segments wird sortiert und die ersten X Elemente werden ausgewählt. Sie müssen folglich die zu berücksichtigenden Spalten sowie die Art der anzuwendenden Sortierung definieren. Wenn Sie z. B. das Feld **Alter** als Sortierungsspalte wählen, dabei eine **[!UICONTROL Absteigende Sortierung]** anwenden und anschließend 100 als Höchstgrenze festsetzen, werden lediglich die Profile der 100 ältesten Personen ausgewählt.

   Legen Sie anschließend die **[!UICONTROL maximale Größe]** des Segments fest.

   * **[!UICONTROL Größe (in % der Ursprungspopulation)]**: Bestimmen Sie mithilfe eines Prozentsatzes der Ursprungspopulation der Aktivität die Größe des Segments.
   * **[!UICONTROL Maximale Größe]**: Bestimmen Sie eine maximale Anzahl an Mitgliedern für die Segmentpopulation.
   * **[!UICONTROL Durch Datengruppierung]**: Die Segmentpopulation kann in Abhängigkeit von Werten eines bestimmten Felds der eingehenden Population begrenzt werden. Wählen Sie das Feld aus, nach dem die Population gruppiert werden soll, und geben Sie die zu verwendenden Werte an.
   * **[!UICONTROL Durch Datengruppierung (in %)]**: Die Segmentpopulation kann in Abhängigkeit von Werten eines bestimmten Felds der eingehenden Population auf einen bestimmten Prozentsatz begrenzt werden. Wählen Sie das Feld aus, nach dem die Population gruppiert werden soll, und geben Sie die zu verwendenden Werte an.

     >[!NOTE]
     >
     >Für jeden Wert kann eine unterschiedliche Begrenzung gewählt werden. Beispielsweise lässt sich eine Gruppierung für das Feld **[!UICONTROL Geschlecht]** festlegen und die Population mit dem Geschlecht **[!UICONTROL Männlich]** auf 10, die Population mit dem Geschlecht **[!UICONTROL Weiblich]** auf 30 Personen begrenzen. Bei der Verwendung mehrerer, der Datengruppierung dienender Felder müssen alle Gruppierungen dieselbe Größe aufweisen.

   ![](assets/wkf_segment_limit_by_grouping.png)

1. Validieren Sie die Konfiguration Ihres Segments.
1. Fügen Sie so viele Segmente wie nötig hinzu, indem Sie die Etappen 6 bis 10 dieser Prozedur erneut durchlaufen.
1. Passen Sie bei Bedarf die Parameter des **[!UICONTROL Erweiterte Optionen]**-Tabs der Aktivität an:

   * Die Option **[!UICONTROL Überlappung der Ausgabepopulationen zulassen]** definiert, wie Profile verwaltet werden, die zu mehreren Segmenten gehören:
     * Wenn die Option nicht aktiviert ist, prüft die Aktivität **[!UICONTROL Segmentierung]**, ob in verschiedenen ausgehenden Transitionen kein Profil vorhanden ist, selbst wenn das Profil die Kriterien unterschiedlicher Teilmengen erfüllt.
     * Wenn die Option aktiviert ist, können die Profile in mehreren Teilmengen gefunden werden, falls sie ihren Filterkriterien entsprechen.
   * Wenn der eingehenden Population bereits ein Segment-Code zugewiesen wurde, den Sie beibehalten möchten, aktivieren Sie die Option **[!UICONTROL Alle Segment-Codes konkatenieren]**. Der innerhalb der Aktivität zugewiesene Segment-Code wird dem ursprünglichen Segment-Code hinzugefügt.
   * Wenn Sie die verbleibende Population nutzen müssen, aktivieren Sie die Option **[!UICONTROL Komplement erzeugen]**. Siehe [Anwendungsfall: Erstellen von Sendungen mit einem Komplement](../../automating/using/workflow-created-query-with-complement.md).

1. Validieren Sie die Konfiguration der Aktivität und speichern Sie Ihren Workflow.
