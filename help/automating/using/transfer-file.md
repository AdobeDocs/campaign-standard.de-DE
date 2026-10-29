---
title: Dateiübertragung
description: Die Dateiübertragungsaktivität ermöglicht den Empfang und Versand von Dateien. Ferner können Sie damit die Präsenz von Dateien testen und die in Adobe Campaign vorhandenen Dateien auflisten.
audience: automating
content-type: reference
topic-tags: data-management-activities
context-tags: fileTransfer,main
feature: Workflows
old-role: Data Architect
role: Developer
level: Intermediate
exl-id: 736bf3dc-96c4-4518-96f8-d9aaa46d7f84
TQID: 'https://experienceleague.adobe.com/tl7zyRjRGu9XFjQbPnubDvwqTY-HV7DDPDfOdiKHSi4'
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
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: ht
source-wordcount: '1323'
ht-degree: 100%
---
# Dateiübertragung{#transfer-file}

## Beschreibung {#description}

![](assets/file_transfer.png)

Die **[!UICONTROL Dateiübertragung]** dient dem Empfang und Versand von Dateien. Sie ermöglicht es des Weiteren, die Präsenz von Dateien zu testen und die in Adobe Campaign enthaltenen Dateien aufzulisten.

## Anwendungskontext {#context-of-use}

Die Art der Datenextraktion wird im Zuge der Aktivitätskonfiguration definiert. Bei der zu ladenden Datei kann es sich z. B. um eine Kontaktliste handeln.

Sie können die Aktivität darüber hinaus dazu nutzen, Daten abzurufen, die im Anschluss mithilfe der **[!UICONTROL Datei laden]**-Aktivität strukturiert werden können.

**Verwandte Themen:**

* [Anwendungsfall: Daten basierend auf einem automatischen Datei-Download aktualisieren](../../automating/using/update-data-automatic-download.md)

## Konfiguration {#configuration}

1. Ziehen Sie eine **[!UICONTROL Dateiübertragung]** in den Workflow.
1. Markieren Sie die Aktivität und öffnen Sie sie mithilfe der in der Schnellaktion angezeigten Schaltfläche ![](assets/edit_darkgrey-24px.png).
1. Wählen Sie mithilfe der entsprechenden Dropdown-Liste die von der Aktivität auszuführende **[!UICONTROL Aktion]** aus:

   ![](assets/wkf_file_transfer_01.png)

   * **Datei-Download** - dient dem Herunterladen von Dateien.
   * **Datei-Upload** - dient dem Hochladen von Dateien. Durch das Hochladen einer Datei aus Adobe Campaign wird im Menü **[!UICONTROL Export-Audits]** ein Protokolleintrag erstellt. Weiterführende Informationen zu Export-Audits finden Sie im Abschnitt [Log-Exporte überprüfen](../../administration/using/auditing-export-logs.md).
   * **Existenztest einer Datei** - dient der Prüfung des Vorhandenseins einer Datei.
   * **Dateiauflistung**: ermöglicht das Auflisten der auf dem Server vorhandenen Dateien, die auf dem Tab **[!UICONTROL Protokoll]** definiert sind. Diese Aktion wird hauptsächlich zum Debugging verwendet. So lässt sich überprüfen, ob die Aktivität Ihren Anforderungen entsprechend konfiguriert ist, bevor die Dateien vom Remote-Server heruntergeladen werden.

1. Wählen Sie das Protokoll aus, das Sie verwenden möchten:
   * [HTTP](#HTTP-configuration-wf)
   * [SFTP](#SFTP-configuration-wf)
   * [Amazon S3](#S3-configuration-wf)
   * [Microsoft Azure Blob Storage](#azure-blob-configuration-wf)
   * [Auf dem Adobe Campaign-Server vorhandene Datei(en)](#files-server-configuration-wf)

1. Im Bereich **[!UICONTROL Weitere Optionen]**, der je nach gewähltem Protokoll angezeigt wird, ist die Konfiguration weiterer Protokollparameter möglich.

   Sie haben folgende Möglichkeiten:

   * **[!UICONTROL Quelldateien nach der Übertragung löschen]**: löscht die Dateien auf dem Remote-Server. Wenn Sie diese Option deaktiviert lassen, müssen Sie die Größe des archivierten Inhalts im SFTP-Verzeichnis manuell überwachen.

   * **[!UICONTROL Sortieren von Dateien]**: ermöglicht die alphanumerische Sortierung von Dateien. Standardmäßig ist diese Option deaktiviert.

     <!--**[!UICONTROL Disable passive mode]**: allows you to specify the connection port to be used for data transfer.-->

   * **[!UICONTROL Alle Dateien auflisten]**: Diese Option ist verfügbar, wenn die Aktion **[!UICONTROL Dateiauflistung]** auf der Registerkarte **[!UICONTROL Allgemein]** ausgewählt wird. Mithilfe dieser Option können alle auf dem Server verfügbaren Dateien in der Ereignisvariable **vars.filenames** verzeichnet werden. Darin sind die Dateinamen durch die Zeichen **&#39;n&#39;** getrennt.

1. Im Bereich **[!UICONTROL Bei Abwesenheit von Dateien]** des Tabs **[!UICONTROL Erweiterte Optionen]** können Sie bestimmen, was geschehen soll, wenn die gewünschten Dateien beim Start der Aktivität nicht auffindbar sind.

   Sie können darüber hinaus Neuversuche definieren. Die einzelnen Versuche erscheinen im Ausführungsprotokoll des Workflows.

   ![](assets/wkf_file_transfer_09.png)

1. Validieren Sie die Konfiguration der Aktivität und speichern Sie Ihren Workflow.

### Konfiguration mit HTTP {#HTTP-configuration-wf}

Das HTTP-Protokoll ermöglicht den Download einer Datei über ein externes Konto oder mithilfe einer URL.

Bei diesem Protokoll können Sie die Option **[!UICONTROL In einem externen Konto definierte Verbindungsparameter verwenden]** auswählen. Wählen Sie in diesem Fall das gewünschte Konto aus und geben Sie den Pfad der herunterzuladenden Datei an.

![](assets/wkf_file_transfer_03.png)

Sie können sich auch für die Option **[!UICONTROL Schnelle Konfiguration]** entscheiden. Sie müssen nur die URL in das URL-Feld eingeben.
![](assets/wkf_file_transfer_04.png)

Wenn Sie das HTTP-Protokoll auswählen, sind die zusätzlichen verfügbaren Optionen **[!UICONTROL Weiterleitungen verfolgen]**, **[!UICONTROL HTTP-Rückgabecode ignorieren]** und **[!UICONTROL Empfangene HTTP-Header zur Datei hinzufügen]**.

### Konfiguration mit SFTP {#SFTP-configuration-wf}

Das SFTP-Protokoll ermöglicht den Download einer Datei mithilfe einer URL oder über ein externes Konto.

Bei diesem Protokoll können Sie die Option **[!UICONTROL In einem externen Konto definierte Verbindungsparameter verwenden]** auswählen. Wählen Sie anschließend das gewünschte Konto aus und geben Sie den Pfad der herunterzuladenden Datei an.
![](assets/wkf_file_transfer_07.png)

>[!CAUTION]
>
>Platzhalter werden unterstützt.

Sie können sich auch für die Option **[!UICONTROL Schnelle Konfiguration]** entscheiden. Sie müssen nur die URL in das URL-Feld eingeben.

### Konfiguration mit Amazon S3 {#S3-configuration-wf}

Das S3-Protokoll ermöglicht den Download einer Datei über ein externes Konto oder mithilfe einer URL über den Amazon Simple Storage Service (S3).

1. Wählen Sie ein externes Amazon S3-Konto aus. Weiterführende Informationen hierzu finden Sie auf dieser [Seite](../../administration/using/external-accounts.md#amazon-s3-external-account).

2. Entscheiden Sie, ob Sie einen **[!UICONTROL Dateipfad definieren]** oder einen **[!UICONTROL Dynamischen Dateipfad verwenden]** möchten.

3. Geben Sie den Pfad der herunterzuladenden Datei an.

   ![](assets/wkf_file_transfer_08.png)

   >[!CAUTION]
   >
   > Platzhalter werden in Amazon S3 nicht unterstützt.
   >
   > Um mehrere Dateien wie `my_file_02` und `my _file_3433` auszuwählen, können Sie die folgende Syntax verwenden: `acs-myawsbucket.s3.amazonaws.com/object-path/my_file_`.

4. Wenn Sie Ihre Quelldateien nach Abschluss der Übertragung löschen möchten, aktivieren Sie die Option **[!UICONTROL Quelldateien nach der Übertragung löschen]**.

### Konfiguration mit Microsoft Azure Blob Storage {#azure-blob-configuration-wf}

Das Microsoft Azure Blob-Protokoll erlaubt Ihnen Zugriff auf einen Blob in einem Microsoft Azure Blob Storage-Konto.

1. Wählen Sie ein externes **[!UICONTROL Microsoft Azure Blob]**-Konto. Weiterführende Informationen hierzu finden Sie auf dieser [Seite](../../administration/using/external-accounts.md#microsoft-azure-external-account).

1. Entscheiden Sie, ob Sie einen **[!UICONTROL Dateipfad definieren]** oder einen **[!UICONTROL Dynamischen Dateipfad verwenden]** möchten.

   ![](assets/wkf_file_transfer_10.png)

1. Geben Sie den Pfad der herunterzuladenden Datei an; er kann mit verschiedenen Blobs übereinstimmen. In diesem Fall aktiviert die Aktivität **[!UICONTROL Dateiübertragung]** die ausgehende Transition einmal pro gefundenem Blob. Sie werden dann in alphabetischer Reihenfolge verarbeitet.

   >[!CAUTION]
   >
   >Platzhalter für das Finden mehrerer Dateinamen werden nicht unterstützt. Stattdessen müssen Sie ein Präfix eingeben. Alle Blob-Namen, die mit diesem Präfix übereinstimmen, sind geeignet.

   Nachfolgend finden Sie eine Liste mit Beispielen für Dateipfade:

   * **&quot;Campaign/&quot;**: findet alle Blobs im Ordner „Campaign“, der sich im Stammordner des Containers befindet.
   * **&quot;campaign/new-&quot;**: findet alle Blobs mit einem Dateinamen, der mit „new-“ beginnt und sich im Ordner „Campaign“ befindet.
   * **&quot;&quot;**: Wenn Sie einen leeren Pfad hinzufügen, können Sie alle im Container verfügbaren Blobs finden.

### Konfiguration mit Dateien, die auf dem Adobe Campaign-Server vorhanden sind {#files-server-configuration-wf}

Das Protokoll **[!UICONTROL Auf dem Adobe Campaign-Server vorhandene Datei(en)]** entspricht dem Repository, das die abzurufenden Dateien enthält.
Metazeichen oder Platzhalter (zum Beispiel &#42; oder ?) können zum Filtern von Dateien verwendet werden.

Wählen Sie aus, ob Sie einen **[!UICONTROL Dateipfad definieren]** oder einen **[!UICONTROL dynamischen Dateipfad verwenden]** möchten.
Mit der Option **[!UICONTROL Dynamischen Dateipfad verwenden]** können Sie einen Standardausdruck und Ereignisvariablen verwenden, um den Dateinamen für die Übertragung zu personalisieren. Weitere Informationen hierzu finden Sie auf [dieser Seite](../../automating/using/customizing-workflow-external-parameters.md).

Hinweis: Der Pfad muss relativ zum Speicherort des Adobe Campaign-Servers angegeben werden. Die Dateien befinden sich im Verzeichnis **sftp&lt;yourinstancename>/**. Darüber hinaus können dem Speicherort übergeordnete Verzeichnisse nicht durchsucht werden.

Beispiel:

`user&lt;yourinstancename>/my_recipients.csv` Ist richtig.

`../hello/my_recipients.csv` ist falsch.

`//myserver/hello/myrecipients.csv` ist falsch.

## Verlaufsparameter {#historization-settings}

Jedes Mal, wenn die Aktivität **[!UICONTROL Dateiübertragung]** ausgeführt wird, werden die hoch- oder heruntergeladenen Dateien in einem bestimmten Ordner gespeichert. Für jede Aktivität **[!UICONTROL Dateiübertragung]** in einem Workflow wird ein Ordner erstellt. Deshalb ist es wichtig, die Größe dieses Ordners zu begrenzen, um physischen Platz auf dem Server zu sparen.

Zu diesem Zweck können Sie die **[!UICONTROL Verlaufsparameter]** in **[!UICONTROL Erweiterte Optionen]** der Aktivität **[!UICONTROL Dateiübertragung]** definieren.

**[!UICONTROL In Verlaufsparameter]** können Sie eine Höchstzahl an Dateien oder die Gesamtgröße des Ordners für die Aktivität definieren. Standardmäßig sind 100 Dateien und 50 MB zugelassen.

Jedes Mal, wenn die Aktivität ausgeführt wird, wird der Ordner folgendermaßen überprüft:

* Nur Dateien, die mehr als 24 Stunden vor der Durchführung der Aktivität erstellt wurden, werden berücksichtigt.
* Wenn die Anzahl der berücksichtigten Dateien größer ist als der Parameterwert **[!UICONTROL Maximale Dateianzahl]**, werden die ältesten Dateien gelöscht, bis die zulässige **[!UICONTROL Maximale Dateianzahl]** erreicht ist.
* Wenn die Gesamtzahl der berücksichtigten Dateien größer ist als der Wert des Parameters **[!UICONTROL Maximale Größe (in MB)]**, werden die ältesten Dateien gelöscht, bis die zulässige **[!UICONTROL Maximale Größe (in MB)]** erreicht ist.

>[!NOTE]
>
>Wenn die Aktivität nicht ausgeführt wird, wird der Ordner weder überprüft noch geleert. Seien Sie deshalb achtsam beim Transfer großer Dateien.

## Ausgabevariablen {#output-variables}

Die Aktivität **[!UICONTROL Dateiübertragung]** erzeugt Ereignisvariablen als Ausgabe, die Sie in anderen Aktivitäten nutzen können, z. B., um die Anzahl der heruntergeladenen Dateien mit der Aktivität [Test](../../automating/using/test.md) zu überprüfen.

Beachten Sie, dass Ereignisvariablen auch über ein externes Signal an einen anderen Workflow übergeben werden können (siehe [Workflow mit externen Parametern anpassen](../../automating/using/customizing-workflow-external-parameters.md)).

Verfügbare Ausgabevariablen sind:

* **[!UICONTROL fileName]**: Name der übertragenen Dateien.
* **[!UICONTROL filesCount]**: Anzahl der übertragenen Dateien.
