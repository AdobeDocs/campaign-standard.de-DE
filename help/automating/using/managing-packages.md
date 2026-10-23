---
title: Package-Verwaltung
description: Administratoren können Packages definieren, mit denen der Austausch von Ressourcen zwischen verschiedenen Adobe Campaign-Instanzen über strukturierte XML-Dateien ermöglicht wird.
audience: automating
content-type: reference
topic-tags: importing-and-exporting-data
context-tags: packageDef,overview;packageInstall,main
feature: Workflows
old-role: Data Architect
role: Developer
level: Experienced
exl-id: f9b36b4d-0e9d-4dcf-9079-91dc83764102
TQID: 'https://experienceleague.adobe.com/38gc6pZv3d9g2c9X1F3Xhx97xt-mwj-Ey03ZdAwWvgo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 100%
---
# Package-Verwaltung{#managing-packages}

Administratoren können Packages definieren, mit denen der Austausch von Ressourcen zwischen verschiedenen Adobe Campaign-Instanzen über strukturierte XML-Dateien ermöglicht wird. Packages können Konfigurationsparameter oder Daten enthalten.

Sie kommen insbesondere zur Replikation von Daten oder Parametern auf andere Server bzw. Instanzen zur Anwendung.

Packages sind über das Menü **[!UICONTROL Administration]** > **[!UICONTROL Freigabe]** > **[!UICONTROL Package-Exporte]** oder **[!UICONTROL Package-Importe]** verfügbar. Die Funktionen der beiden Menüs stimmen weitestgehend überein.

Die einzelnen Elemente der Export- oder Importliste werden standardmäßig in absteigender chronologischer Reihenfolge in Bezug auf die letzte Änderung oder Installation angezeigt.

![](assets/packages_1.png)

Klicken Sie zur Anzeige und Bearbeitung des Inhalts eines Elements auf dessen Titel. Lesen Sie diesbezüglich auch die Abschnitte [Package exportieren](#exporting-a-package) und [Package importieren](#importing-a-package).

## Package-Exporte {#package-exports}

### Standard-Packages {#standard-packages}

**[!UICONTROL Die nativen Packages der Anwendung, Plattform]** und **[!UICONTROL Administration]**, enthalten jeweils eine vordefinierte Liste an zu exportierenden Ressourcen. Sie sind schreibgeschützt und können nur exportiert werden.

![](assets/packages_14.png)

>[!IMPORTANT]
>
>Der Package-Export ist nicht zulässig, wenn die zu exportierenden Ressourcen Standard-Kennungen aufweisen. Deshalb ist es notwendig, die Kennungen exportierbarer Ressourcen so abzuändern, dass sie sich von den automatisch vergebenen Kennungen in Adobe Campaign Standard unterscheiden. Zum Beispiel darf beim Export von Testprofilen keine Kennung verwendet werden, die den Wert &quot;SDM&quot; bzw. &quot;sdm&quot; enthält.
>
>Wenn Sie versuchen, Packages zu exportieren, die Standard-Kennungen enthalten, wird beispielsweise folgender Fehler angezeigt: &quot;Die Entität vom Typ &#39;Marken (Branding)&#39; verwendet eine Standard-Kennung (&#39;BRD1&#39;), die beim Package-Import einen Konflikt auslösen könnte. Ändern Sie die Kennung und wiederholen Sie den Vorgang.&quot;

Der Package-Export wird im Abschnitt [Package exportieren](#exporting-a-package) beschrieben.

* Das **[!UICONTROL Plattform]**-Package enthält alle Ressourcen, die im Zuge der technischen Konfiguration hinzugefügt werden: benutzerdefinierte Ressourcen, benutzerdefinierte Ressourcensets, Triggers und Anwendungsoptionen vom Typ **[!UICONTROL System]**.
* Das **[!UICONTROL Administration]**-Package enthält alle Objekte, die im Zuge der anwendungsbezogenen Konfiguration hinzugefügt werden: z. B. Kampagnenvorlagen, Inhaltsvorlagen, Versandvorlagen, Landingpage-Vorlagen, Programmvorlagen und Workflow-Vorlagen.

  Es enthält auch die folgenden Objekte: Inhaltsbausteine, Zielgruppen-Mappings, externe Konten, Organisationseinheiten, Anwendungsoptionen vom Typ **[!UICONTROL Benutzer]**, Rollen, Typologien, Typologieregeln und Benutzer.

>[!NOTE]
>
>Der Inhalt dieser beiden Packages kann nicht verändert werden. Diese Packages enthalten immer die aktuellsten Daten. Sie können [Ihre eigenen Packages erstellen](#creating-a-package), um bestimmte Elemente zu exportieren.

### Package-Erstellung {#creating-a-package}

Zum Export bestimmter Datensätze müssen Sie ein Package erstellen.

Zur Erstellung eines Packages benötigen Sie Administratorrechte.

1. Wählen Sie in **[!UICONTROL Administration]** > **[!UICONTROL Freigabe]** > **[!UICONTROL Package-Exporte]** in der Liste der Package-Definition die **[!UICONTROL Erstellen]**-Schaltfläche.

   Das Element wird sofort erstellt. Sollten Sie das Package doch nicht benötigen, müssen Sie es in der Liste ankreuzen und wie zuvor beschrieben löschen.

1. Benennen Sie im Definitionsbildschirm das Package und passen Sie gegebenenfalls die Kennung an.
1. Die Schaltfläche **[!UICONTROL Eigenschaften bearbeiten]** ermöglicht es Ihnen, eine Beschreibung hinzuzufügen oder den Zugriff auf bestimmte Benutzer zu begrenzen.

   ![](assets/packages_18.png)

1. Wählen Sie im Tab **[!UICONTROL Definition des Exports]** mithilfe der Schaltfläche **[!UICONTROL Element erstellen]** die Ressourcen aus, die exportiert werden sollen.

   ![](assets/packages_2.png)

1. Die verfügbaren Ressourcen werden in alphabetischer Reihenfolge angezeigt und können nach Namen gefiltert werden. Ihr technischer Name wird in Klammern angezeigt. Markieren Sie ein Element der Liste und validieren Sie die Auswahl.

   ![](assets/packages_3.png)

1. Der Name der hinzugefügten Ressource erscheint nun im Tab **[!UICONTROL Definition des Exports]**. Um die Ressource zu bearbeiten, kreuzen Sie sie an und verwenden Sie die Schaltfläche **[!UICONTROL Detail des ausgewählten Elements anzeigen]**.

   ![](assets/packages_4.png)

1. Daraufhin öffnet sich der Abfrage-Editor und Sie können die zu exportierenden Elemente filtern. Weiterführende Informationen hierzu finden Sie im Abschnitt [Abfragetool](../../automating/using/editing-queries.md#creating-queries).

   ![](assets/packages_5.png)

   >[!NOTE]
   >
   >Pro Ressource können bis zu 5000 Objekte exportiert werden.

1. Speichern Sie Ihre Auswahl, sobald Sie alle zu exportierenden Ressourcen definiert haben.

Ihr Package wurde erstellt und kann jetzt exportiert werden.

### Package exportieren {#exporting-a-package}

Durch den Export von Packages können Sie einen bestimmten Status einer Ressource speichern. Diese können Sie in eine andere Instanz oder zu einem späteren Zeitpunkt in derselben Instanz wieder importieren

>[!CAUTION]
>
>Der Package-Export ist nicht zulässig, wenn die zu exportierenden Ressourcen Standard-Kennungen aufweisen. Deshalb ist es notwendig, die Kennungen exportierbarer Ressourcen so abzuändern, dass sie sich von den automatisch vergebenen Kennungen in Adobe Campaign Standard unterscheiden. Zum Beispiel darf beim Export von Testprofilen keine Kennung verwendet werden, die den Wert &quot;SDM&quot; bzw. &quot;sdm&quot; enthält.

1. Wählen Sie in **[!UICONTROL Administration]** > **[!UICONTROL Freigabe]** > **[!UICONTROL Package-Exporte]** ein Package, um dessen Details anzuzeigen.
1. Prüfen Sie, ob das Package die gewünschten Daten enthält.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Export starten]**.

Die exportierte Datei wird im Download-Verzeichnis des verwendeten Browsers gespeichert. Die Benennung erfolgt automatisch in &quot;package_xxx.xml&quot;, wobei &quot;xxx&quot; der Kennung des Packages entspricht.

Nach Abschluss des Vorgangs werden weitere Informationen angezeigt:

* **[!UICONTROL Der Exportstatus]** gibt Auskunft darüber, ob der Export korrekt ausgeführt wurde.

  ![](assets/packages_6.png)

* Im **[!UICONTROL Protokoll]**-Tab werden alle Logs zu diesem und früheren Exporten angezeigt. Darin ist der Status aller früher durchgeführten Exporte zu sehen.

  ![](assets/packages_7.png)

>[!NOTE]
>
>Wenn Sie ausgehend von der Package-Definition-Liste ein Element öffnen, das bereits exportiert wurde, stehen die Tabs **[!UICONTROL Protokoll]** und **[!UICONTROL Letzter Export]** noch immer zur Verfügung.

## Package-Importe {#package-imports}

### Systemaktualisierung {#system-updates}

Die Liste der Package-Importe enthält insbesondere die im Zuge von Aktualisierungen durch Adobe vorgenommenen automatischen Importe.

![](assets/packages_15.png)

In der **[!UICONTROL Ausführungslogs]**-Ansicht werden alle Importetappen angezeigt. Im seitlichen Menü werden allgemeine Informationen angezeigt.

![](assets/packages_11.png)

>[!NOTE]
>
>Diese Informationen sind schreibgeschützt.

### Package importieren {#importing-a-package}

Ein Administrator kann ein zuvor aus einer Adobe Campaign-Instanz exportiertes Package manuell importieren. Weiterführende Informationen finden Sie im Abschnitt [Package-Exporte](#package-exports).

Der manuelle Package-Import erfolgt in zwei Schritten: Eine Datei muss zunächst hochgeladen werden, bevor ihr Inhalt importiert werden kann.

1. Wählen Sie in **[!UICONTROL Administration]** > **[!UICONTROL Freigabe]** > **[!UICONTROL Package-Importe]** in der Liste der Package-Importe die **[!UICONTROL Erstellen]**-Schaltfläche.

   Das Element wird sofort erstellt. Sollten Sie das Package doch nicht benötigen, müssen Sie es in der Liste ankreuzen und wie zuvor beschrieben löschen.

1. Geben Sie einen Namen und eine Kennung für den neuen Import an.
1. Ziehen Sie die zu importierende Datei in den hierfür vorgesehenen Bereich oder verwenden Sie den Link **[!UICONTROL Festplatte durchsuchen]**.

   Importierte Dateien müssen entweder das Format XML oder ZIP (mit einer XML-Datei) aufweisen.

   ![](assets/packages_16.png)

   >[!NOTE]
   >
   >Um eine bereits hochgeladene Datei zu ersetzen, muss diese zunächst mithilfe des Kreuzes rechts von ihrem Namen gelöscht werden, bevor eine andere Datei hochgeladen werden kann.

1. Nach dem Hochladen der Datei kann ihr Inhalt über die Schaltfläche **[!UICONTROL Import starten]** in die Datenbank integriert werden.

   ![](assets/packages_19.png)

Nach Abschluss des Vorgangs werden weitere Informationen angezeigt:

* **[!UICONTROL Der Importstatus]** gibt Auskunft darüber, ob der Import korrekt ausgeführt wurde.
* In der **[!UICONTROL Ausführungslogs]**-Ansicht werden alle Importetappen und insbesondere Fehler angezeigt. Ein bereits importiertes Package kann nicht erneut importiert werden.

  ![](assets/packages_20.png)

Nur sein Titel und seine Kennung können angepasst werden. Sie können nur den Titel und die Kennung ändern.

Um dieselben Daten erneut zu importieren, ist ausgehend von der Package-Liste ein neues Package zu erstellen und der Importvorgang wie zuvor beschrieben zu wiederholen.
