---
title: Exportieren/Importieren benutzerdefinierter Ressourcen
description: In diesem Tutorial erfahren Sie, wie Sie ein Package mit benutzerdefinierten Ressourcen exportieren und importieren können.
audience: automating
content-type: reference
topic-tags: data-management-activities
feature: Workflows
old-role: Data Architect
role: Developer
level: Experienced
exl-id: f8e7eb96-9541-4d28-9d8d-f06af822debd
TQID: 'https://experienceleague.adobe.com/3WJ46WcDxxGM-6Cx6Owk-p0z6J4k6KVRx8TqdbKFz9c'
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
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '690'
ht-degree: 100%
---
# Exportieren/Importieren benutzerdefinierter Ressourcen {#exporting-importing-custom-resources}

Das Ziel dieser kurzen Einführung besteht darin, den Export und Import eines Pakets mit benutzerdefinierten Ressourcen aus einer Entwicklungsumgebung in eine Produktionsumgebung zu zeigen.

Dieses Beispiel ist an funktionale Adobe Campaign-Administratoren gerichtet.

Folgende Voraussetzungen müssen erfüllt sein:

* **Eine oder mehrere benutzerdefinierte Ressourcen**, die verfügbar und veröffentlicht sind.

  Darüber hinaus müssen Sie einen eindeutigen Schlüssel für diese Ressourcen definiert haben, da die automatischen Primärschlüssel nicht in die Packages exportiert werden. Die Ressource kann daher über einen Primärschlüssel und einen zusätzlichen eindeutigen Schlüssel verfügen, um die Einzigartigkeit der Datensätze zu gewährleisten.
* Der Benutzer muss über die für Package-Erstellung und -Export **erforderlichen Berechtigungen** verfügen.

Zusätzliche Ressourcen:

* [Package-Verwaltung](../../automating/using/managing-packages.md)
* [Package-Bereitstellung: Grundprinzip](../../developing/using/data-model-concepts.md)
* [Ressource hinzufügen oder erweitern](../../developing/using/key-steps-to-add-a-resource.md)

## Struktur exportieren {#exporting-the-structure}

In diesem Schritt nehmen wir einen ersten Package-Export vor, der die Beschreibung der physischen Datenstruktur der benutzerdefinierten Ressource enthält.

Unser Beispiel umfasst zwei benutzerdefinierte Ressourcen: **Artikel** und **Bestellungen**.

1. Gehen Sie zum Menü **[!UICONTROL Administration]** / **[!UICONTROL Bereitstellung]** / **[!UICONTROL Package-Exporte]**.

   Wir werden ein neues Package erstellen, um die **[!UICONTROL Benutzerdefinierte Ressource (cusResource)]** zu exportieren, die mit den beiden benutzerdefinierten Ressourcen &quot;Artikel&quot; und &quot;Bestellungen&quot; gefiltert wurde.

1. Wählen Sie auf der Seite **[!UICONTROL Package-Exporte]** zur Erstellung eines neuen Packages die Schaltfläche **[!UICONTROL Erstellen]** aus.
1. Füllen Sie den Titel aus und wählen Sie dann **[!UICONTROL Element erstellen]** aus.

   ![](assets/cusresources_export1.png)

1. Wählen Sie **[!UICONTROL Benutzerdefinierte Ressource (cusResource)]** aus der Liste der Ressourcen aus.

   ![](assets/cusresources_export2.png)

1. Konfigurieren Sie die **[!UICONTROL Benutzerdefinierte Ressource]** im Detail, indem Sie in den Filterbedingungen die beiden Ressourcen **Artikel** und **Bestellungen** auswählen.

   Vergessen Sie dabei nicht, den logischen Operator zu ändern. Der Wert muss **ODER** sein, damit die Struktur beider Ressourcen, „Artikel“ und „Bestellungen“, in das Paket integriert wird.

   ![](assets/cusresources_export3.png)

1. Validieren und speichern Sie das definierte Package.

Sie können nun mithilfe der gleichnamigen Schaltfläche den **[!UICONTROL Export starten]**.

![](assets/cusresources_export4.png)

Das generierte Paket ist im Ordner „Downloads“ verfügbar. Der Name der ZIP-Datei wird nach dem Zufallsprinzip generiert. Sie können sie umbenennen.

## Daten exportieren {#exporting-the-data}

Mithilfe dieses zweiten Exports lassen sich die Daten der benutzerdefinierten Ressourcen **Artikel** und **Bestellungen** exportieren.

Bei der Erstellung des zweiten, die Daten enthaltenden Packages nutzen Sie denselben Exporttyp wie beim Strukturexport.

1. Wählen Sie auf der Seite **[!UICONTROL Package-Exporte]** zur Erstellung eines neuen Packages die Schaltfläche **[!UICONTROL Erstellen]** aus.
1. Vergeben Sie den Titel **[!UICONTROL Daten meiner Ressourcen exportieren]** und verwenden Sie im Anschluss im Tab **[!UICONTROL Definition des Exports]** die Schaltfläche **[!UICONTROL Element erstellen]**.
1. Wählen Sie **Artikel** aus der Liste der Ressourcen aus.

   ![](assets/cusresources_exportdata1.png)

1. Konfigurieren Sie eine erweiterte **Filterbedingung** mit **@Label IS NOT NULL**.

   ![](assets/cusresources_exportdata2.png)

1. Überprüfen Sie die Anzahl.

   ![](assets/cusresources_exportdata3.png)

1. Wiederholen Sie den gleichen Vorgang für die benutzerdefinierte Ressource **Bestellungen**.

   ![](assets/cusresources_exportdata4.png)

1. Validieren und speichern Sie das definierte Package.

Sie können nun mithilfe der gleichnamigen Schaltfläche den **[!UICONTROL Export starten]**.

![](assets/cusresources_exportdata5.png)

Das generierte Paket ist im Ordner „Downloads“ verfügbar. Der Name der ZIP-Datei wird nach dem Zufallsprinzip generiert. Sie können sie umbenennen.

## Struktur importieren {#importing-the-structure}

### Package importieren {#importing-the-structure-package}

1. Loggen Sie sich in die **Zielinstanz** ein, in die Sie die gerade erstellten Packages importieren möchten.
1. Gehen Sie zum Menü **[!UICONTROL Administration]** / **[!UICONTROL Bereitstellung]** / **[!UICONTROL Package-Importe]**, um ein neues Package zum Import der aus dem ersten Export hervorgehenden Datei zu erstellen.
1. Ziehen Sie die **Strukturdatei** in den dafür vorgesehenen Bereich. Die akzeptierten Formate sind ZIP oder XML.

   ![](assets/cusresources_import2.png)

1. Ändern Sie den Titel z. B. in **Struktur importieren** und klicken Sie auf **[!UICONTROL Speichern]**.
1. Verwenden Sie die Schaltfläche **[!UICONTROL Import starten]**.

   ![](assets/cusresources_import3.png)

### Veröffentlichen {#publish-structure}

1. Gehen Sie zum Menü **[!UICONTROL Administration]** / **[!UICONTROL Entwicklung]** / **[!UICONTROL Veröffentlichung]**.
1. Verwenden Sie die Schaltflächen **[!UICONTROL Veröffentlichung vorbereiten]** und anschließend **[!UICONTROL Veröffentlichen]**, um die Instanz mit den Daten der neuen benutzerdefinierten Ressourcen zu aktualisieren.
1. Die dem installierten Package entsprechenden Menüeinträge werden in das Menü **[!UICONTROL Benutzerdefinierte Daten]** eingefügt.

   ![](assets/cusresources_import1.png)

## Daten importieren {#importing-the-data}

In diesem Schritt werden wir die mit dem im vorangehenden Schritt in der Instanz installierten Package verknüpften **Daten importieren**.

Der Schritt ist hier ebenfalls in zwei Etappen unterteilt: den Package-Import und die Veröffentlichung.

### Package importieren {#importing-the-data-package}

1. Gehen Sie zum Menü **[!UICONTROL Administration]** / **[!UICONTROL Bereitstellung]** / **[!UICONTROL Package-Importe]**, um ein neues Package zum Import der die Daten enthaltenden Datei zu erstellen.
1. Verschieben Sie die Datendatei per Drag-and-Drop in den dafür vorgesehenen Bereich. Die akzeptierten Formate sind ZIP oder XML.
1. Ändern Sie den Titel z. B. in &quot;Daten importieren&quot; und wählen Sie **[!UICONTROL Speichern]** aus.
1. Verwenden Sie die Schaltfläche **[!UICONTROL Import starten]**.

   ![](assets/cusresources_importdata.png)

### Veröffentlichen {#publish-data}

1. Gehen Sie zum Menü **[!UICONTROL Administration]** / **[!UICONTROL Entwicklung]** / **[!UICONTROL Veröffentlichung]**.
1. Verwenden Sie die Schaltflächen **[!UICONTROL Veröffentlichung vorbereiten]** und anschließend **[!UICONTROL Veröffentlichen]**, um die Instanz mit den Daten der benutzerdefinierten Ressourcen zu aktualisieren.
