---
title: Versanddatum berechnen
description: Hier erfahren Sie, wie Sie eine Nachricht an einem bestimmten Datum und zu einer bestimmten Uhrzeit senden.
audience: sending
content-type: reference
topic-tags: sheduling-messages
feature: Performance Monitoring
role: User
level: Intermediate
exl-id: 7a0cd10a-24e6-44d1-842c-2067bfbac838
TQID: 'https://experienceleague.adobe.com/p90XYfq1xHy3wLT6XX8itIHZer0Ix3FS6aq2r2u2HhI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: c03a11ff-bdf9-4e5b-b279-f468b4293464
    internal-label: Performance Monitoring
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: ht
source-wordcount: '1187'
ht-degree: 100%
---
# Versanddatum berechnen{#computing-the-sending-date}

Sie können eine Formel definieren, um die Nachricht an jeden Empfänger an einem bestimmten Datum und zu einer bestimmten Uhrzeit zu senden.

## Datumsformel anpassen {#customizing-date-formula}

Die Optimierung des Versandzeitpunkts ist beispielsweise während der Anlaufphase Ihrer Marketingaktivitäten nützlich.

Wenn E-Mails über eine neue Plattform versendet werden, sind ISPs normalerweise misstrauisch gegenüber den neuen IP-Adressen. Das plötzliche Versenden großer Mengen an E-Mails veranlasst ISPs oft dazu, sie als Spam zu qualifizieren.

Um dies zu verhindern, können Sie das Datenvolumen schrittweise erhöhen, indem Sie den Versand von großen Mengen von E-Mails auf mehrere Zeitpunkte aufteilen. Dies gewährleistet eine reibungslose Anlaufphase, da die Gesamtrate ungültiger Adressen verringert wird.

Sie können Ihre Ziel-Zielgruppe beliebig aufteilen und Ihren Versand beispielsweise in fünf Teilsendungen versenden. Sie senden einen ersten Batch, der 10 % Ihrer Zielgruppe entspricht, am 1. Juni um 10:00 Uhr und einen zweiten Batch 24 Stunden später mit 15 % der Zielgruppe und so weiter.

Diese Abfolge kann mit einem Workflow terminiert werden.

![](assets/send-time_opt_workflow1.png)

1. Gehen Sie in die Liste der Marketing-Aktivitäten und erstellen Sie einen neuen Workflow. Lesen Sie diesbezüglich auch den Abschnitt [Workflows erstellen](../../automating/using/building-a-workflow.md#creating-a-workflow).
1. Ziehen Sie eine **Abfrage** in den Workflow-Arbeitsbereich und öffnen Sie sie. Siehe den Abschnitt [Abfrage](../../automating/using/query.md).
1. Wählen Sie eine Zielgruppe aus, z. B. alle Ihre Gold-Kunden und klicken Sie auf **[!UICONTROL Bestätigen]**, um die Abfrage zu speichern.
1. Ziehen Sie eine **Segmentierung** in den Workflow-Arbeitsbereich und öffnen Sie sie. Siehe den Abschnitt [Segmentierung](../../automating/using/segmentation.md).
1. Definieren Sie fünf Segmente. Gehen Sie für jedes Segment folgendermaßen vor:

   * Füllen Sie das Feld **[!UICONTROL Segmentcode]** aus: Geben Sie manuell den gewünschten Zeitpunkt für den Versand der Nachricht ein.

     Beispiel: Sie möchten den ersten Batch am 1. Juni um 10:00 Uhr GMT+1 senden. Verwenden Sie das folgende Format: **`YYYY-MM-DD hh:mm:ss+tz`**.

     ![](assets/send-time_opt_segment_configuration.png)

     Um die nächste Teilsendung am nächsten Tag durchzuführen, geben Sie **2017-06-02 10:00:00+01** ein.

     Definieren Sie die nächsten Teilsendungen für die restlichen Segmente folgendermaßen:

     * **2017-06-03 10:00:00+01**
     * **2017-06-04 10:00:00+01**
     * **2017-06-05 10:00:00+01**

   * Wählen Sie die Option **[!UICONTROL Segmentpopulation begrenzen]** aus.

     Wählen Sie im Tab **[!UICONTROL Begrenzung]** die Option **[!UICONTROL Zufällige Auswahl]** aus und geben Sie für jedes Segment den gewünschten Prozentsatz ein: 10 für die erste Teilsendung, 15 für die zweite etc.

     ![](assets/send-time_opt_segment_limitation.png)

1. Wählen Sie **[!UICONTROL Alle Segmente in derselben Transition erzeugen]** aus und danach **[!UICONTROL Bestätigen]**.

   ![](assets/send-time_opt_segment_dates.png)

1. Ziehen Sie einen **E-Mail-Versand** in den Workflow-Arbeitsbereich und öffnen Sie ihn. Siehe den Abschnitt [E-Mail-Versand](../../automating/using/email-delivery.md).
1. Wählen Sie den Bereich **[!UICONTROL Planung]** im E-Mail-Dashboard und danach **[!UICONTROL Nachrichten werden automatisch am unten spezifizierten Datum gesendet]** aus.
1. Definieren Sie im Feld **[!UICONTROL Start des Versands am]** ein Kontaktdatum.
1. Wählen Sie aus der Sedezeitoptimierungs-Dropdown-Liste **[!UICONTROL Zu einem durch eine Formel definierten Datum senden]** aus.
1. Wählen Sie die Schaltfläche **[!UICONTROL Ausdruck bearbeiten]** im Feld **[!UICONTROL Benutzerdefinierte Datumsformel]** aus.

   ![](assets/send-time_opt_formula_define.png)

1. Erstellen Sie mit der Funktion **[!UICONTROL ToDateTime]** und dem Feld **[!UICONTROL Segmentcode]** den folgenden Ausdruck. Sie können den Ausdruck auch direkt eingeben. Achten Sie jedoch dabei auf die korrekte Syntax und Schreibweise.

   ```
   ToDateTime([targetData/@segmentCode])
   ```

   Die Funktion **[!UICONTROL ToDateTime]** wandelt den Segmentcode von einem Textstring in einen Datums- und Uhrzeit-Wert um.

   Bestätigen Sie den Ausdruck, um zum vorherigen Bildschirm zurückzukehren.

   ![](assets/send-time_opt_formula_define_segment.png)

   Im Fenster **[!UICONTROL Planung]** wird die benutzerdefinierte Datumsformel folgendermaßen dargestellt:

   ```
   ToDateTime([targetData/@segmentCode])
   ```

   ![](assets/send-time_opt_custom_formula.png)

1. Validieren Sie die Planung, speichern Sie den Versand und starten Sie den Workflow.

Der Versand wird auf fünf Tage verteilt an alle Empfänger gesendet.

>[!NOTE]
>
>Achten Sie bei der Validierung des Versands darauf, dass alle Daten in der Zukunft liegen. Ansonsten werden die Nachrichten unmittelbar nach der Validierung gesendet.

## Ausdruck verwenden {#using-an-expression}

Die Versandzeitoptimierung ist auch für Callcenter-Kampagnen hilfreich. Damit können Sie gewährleisten, dass nicht alle Nachrichten zur selben Zeit beim Empfänger eintreffen. Dadurch kann Ihr Unternehmen die Anzahl der Anrufe entsprechend seiner Kapazität steuern.

Beispiel: Sie laden in einer E-Mail Ihre Kunden ein, das Callcenter zu kontaktieren, um ein Werbeangebot einzulösen. Damit das Callcenter nicht mit Anrufen überflutet wird, segmentieren Sie Ihre Ziel-Zielgruppe zufällig und senden Ihre E-Mails in vier Teilsendungen.

Diese Abfolge kann mit einem Workflow terminiert werden.

![](assets/send-time_opt_workflow2.png)

1. Gehen Sie in die Liste der Marketing-Aktivitäten und erstellen Sie einen neuen Workflow. Lesen Sie diesbezüglich auch den Abschnitt [Workflows erstellen](../../automating/using/building-a-workflow.md#creating-a-workflow).
1. Ziehen Sie eine **Abfrage** in den Workflow-Arbeitsbereich und öffnen Sie sie. Siehe den Abschnitt [Abfrage](../../automating/using/query.md).
1. Wählen Sie eine Zielgruppe aus, z. B. 35 Profile, und klicken Sie auf **[!UICONTROL Bestätigen]**, um die Abfrage zu speichern.
1. Ziehen Sie eine **Segmentierung** in den Workflow-Arbeitsbereich und öffnen Sie sie. Siehe den Abschnitt [Segmentierung](../../automating/using/segmentation.md).
1. Definieren Sie vier Segmente. Gehen Sie für jedes Segment folgendermaßen vor:

   * Definieren Sie die Segmentcodes:

     * 8:00 – 10:00 Uhr: **0**. Die Nachricht wird um 8:00 Uhr (Kontaktdatum) an das erste Viertel der Zielpopulation gesendet.
     * 10:00 – 12:00 Uhr: **2**. Die Nachricht wird um 10:00 Uhr an das zweite Viertel der Zielpopulation gesendet (Kontaktdatum + 2 Stunden).
     * 14:00 – 16:00 Uhr: **6**. Da das Callcenter zwischen 12:00 Uhr und 14:00 Uhr geschlossen ist, wird die Nachricht um 14:00 Uhr an das dritte Viertel der Zielpopulation gesendet (Kontaktdatum + 6 Stunden).
     * 16:00 – 18:00 Uhr: **8**. Die Nachricht wird um 16:00 Uhr an das letzte Viertel der Zielpopulation gesendet (Kontaktdatum + 8 Stunden).

     >[!NOTE]
     >
     >Das Kontaktdatum wird später im Workflow in der E-Mail-Versand-Aktivität definiert.

   * Wählen Sie die Option **[!UICONTROL Segmentpopulation begrenzen]** aus.
   * Wählen Sie im Tab **[!UICONTROL Begrenzung]** die Option **[!UICONTROL Zufällige Auswahl]** aus und geben Sie für jedes Segment den gewünschten Prozentsatz ein: **25**.

1. Wählen Sie **[!UICONTROL Alle Segmente in derselben Transition erzeugen]** aus und danach **[!UICONTROL Bestätigen]**.

   ![](assets/send-time_opt_segment.png)

1. Ziehen Sie einen **E-Mail-Versand** in den Workflow-Arbeitsbereich und öffnen Sie ihn. Siehe den Abschnitt [E-Mail-Versand](../../automating/using/email-delivery.md).
1. Wählen Sie im E-Mail-Dashboard den Bereich **[!UICONTROL Planung]** aus.
1. Wählen Sie **[!UICONTROL Nachrichten werden automatisch am unten spezifizierten Datum gesendet]** aus.
1. Definieren Sie im Feld **[!UICONTROL Start des Versands am]** ein Kontaktdatum.

   Wählen Sie für dieses Beispiel den 25. Mai um 8:00 Uhr aus.

1. Wählen Sie aus der Sedezeitoptimierungs-Dropdown-Liste **[!UICONTROL Zu einem durch eine Formel definierten Datum senden]** aus und klicken Sie auf die Schaltfläche **[!UICONTROL Ausdruck bearbeiten]**.

   ![](assets/send-time_opt_formula_expression.png)

1. Definieren Sie im **[!UICONTROL Ausdruckseditor]** das Datum und die Segmentcodes, um für jeden Kunden das Datum zu berechnen.

   Wählen Sie in der Funktionsliste die Option **[!UICONTROL AddHours aus]**.

   ![](assets/send-time_opt_formula_expression_addhours.png)

   Wählen Sie in den verfügbaren Feldern **[!UICONTROL Aktueller Versand]** > **[!UICONTROL Versandauslösung]** > **[!UICONTROL Kontaktdatum]** aus.

   ![](assets/send-time_opt_formula_expression_contact_date.png)

   Dadurch können Sie das im Feld **[!UICONTROL Start des Versands am]** spezifizierte Datum und die Uhrzeit abrufen.

   Wählen Sie in der Funktionsliste die Option **[!UICONTROL ToInteger aus]**. Wählen Sie in den verfügbaren Feldern **[!UICONTROL Zusatzdaten]** > **[!UICONTROL Segmentcode]** aus.

   ![](assets/send-time_opt_formula_expression_segment_code.png)

   Dadurch können Sie die in den Segmentcodes spezifizierten Zahlen abrufen.

   Sie erhalten die folgende Formel:

   ```
   AddHours([currentDelivery/scheduling/@contactDate], ToInteger([targetData/@segmentCode]))
   ```

1. Validieren Sie Ihren Ausdruck, um ihn zu speichern. Validieren Sie die Planung, speichern Sie den Versand und starten Sie den Workflow.

* Das erste Segment erhält die Nachricht am Kontaktdatum (25. Mai um 8:00 Uhr).
* Das zweite Segment erhält die Nachricht zwei Stunden später (25. Mai um 10:00 Uhr).
* Das dritte Segment erhält die Nachricht sechs Stunden später (25. Mai um 14:00 Uhr).
* Das vierte Segment erhält die Nachricht acht Stunden später (25. Mai um 16:00 Uhr).
