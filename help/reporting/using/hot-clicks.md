---
title: Klicks
description: Im vordefinierten Bericht über Klicks erfahren Sie, welche Links Ihre Kunden im Versand angeklickt haben.
audience: reporting
content-type: reference
topic-tags: list-of-reports
context-tags: deliveryHotClicksReport,main
feature: Reporting
role: Leader
level: Intermediate
exl-id: 5af37156-e93b-4ae9-9856-053364f211ef
TQID: 'https://experienceleague.adobe.com/YOdwQfIEEENsn3ZkEYqNOLPgZqlWB7dyzty7z9FYr4g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '515'
ht-degree: 100%
---
# Klicks{#hot-clicks}

>[!IMPORTANT]
>
>Der Bericht „Klicks“ zeigt ausschließlich die HTML-Version der E-Mail an und unterstützt nicht die Textversion.

Dieser Bericht kann über die Schaltfläche **[!UICONTROL Berichte]** in jedem Versand oder jeder Transaktionsnachricht geöffnet werden.

![](assets/delivery_reports_hot-clicks_4.png)

Er zeigt den Inhalt der Nachricht sowie den Prozentsatz der Klicks auf jeden Link.

![](assets/delivery_reports_10.png)

Wenn Sie für Ihren Versand dynamischen Inhalt erstellt haben, können Sie die Prozentsätze für jede von Ihnen definierte Bedingung einsehen. Weiterführende Informationen zum Einfügen von bedingtem Inhalt in einen Versand finden Sie im Abschnitt [Dynamische Inhalte definieren](../../designing/using/personalization.md#defining-dynamic-content-in-an-email).

Nehmen wir zum Beispiel an, Sie hätten einen Versand mit den folgenden Bedingungen erstellt:

* Der Link im Hauptbild ändert sich je nachdem, ob der Empfänger ein Mann oder eine Frau ist.
* Sie haben auch einen Link zu einem speziellen Angebot eingefügt, das nur für Empfänger sichtbar ist, die mindestens 25 Jahre alt sind.

Wählen Sie nach dem Versand der Nachricht aus dem Versand-Dashboard **[!UICONTROL Berichte]** > **[!UICONTROL Klicks]**.

Standardmäßig ist kein Profil ausgewählt. Angezeigt werden nur Klicks durch Empfänger, deren Geschlecht unbekannt ist und die unter 25 Jahre alt sind oder deren Alter unbekannt ist.

![](assets/delivery_reports_hot-clicks_1.png)

Um Klicks für Frauen anzuzeigen, wählen Sie die Schaltfläche **[!UICONTROL Profil wechseln]** und dann das Testprofil einer Frau. Um Klicks für Männer anzuzeigen, gehen Sie analog vor und wählen Sie ein Testprofil für Männer aus.

![](assets/delivery_reports_hot-clicks_2.png)

Um Klicks für Empfänger anzuzeigen, die mindestens 25 Jahre alt sind, klicken Sie auf die Schaltfläche **[!UICONTROL Profil wechseln]** und wählen Sie dann ein Testprofil aus, dessen Geburtsdatum dieser Bedingung entspricht.

Weiterführende Informationen zu Testprofilen finden Sie im Abschnitt [Über Testprofile](../../audiences/using/managing-test-profiles.md).

>[!NOTE]
>
>Die Anzahl der Klicks auf einen bestimmten Link ist der Prozentsatz aller Klicks auf alle bedingten Inhalte in einem Versand. Deshalb beläuft sich die Summe der für ein bestimmtes Testprofil angezeigten Prozentsätze möglicherweise nicht auf 100, wenn dynamischer Inhalt definiert wurde.

Analog können Sie für wiederkehrende Sendungen und Transaktionsnachrichten das Testprofil auswählen, das dem dynamischen Inhalt entspricht, den Sie darstellen möchten. Sie können aber auch die Klick-Prozentsätze entsprechend dem ausgewählten Ausführungsversand anzeigen.

Ein Ausführungsversand ist eine nicht funktionelle und nicht ausführbare technische Nachricht, die in den folgenden Fällen erstellt wird:

* Jedes Mal, wenn ein wiederkehrender Versand ausgeführt oder aktualisiert wird.

  Wenn der Workflow für diesen Versand beispielsweise einmal im Monat ausgeführt wird, gibt es einen Ausführungsversand pro Monat. Zusätzlich wird jedes Mal, wenn der Inhalt des Versands aktualisiert wird, ein zusätzlicher Ausführungsversand erstellt.

  Weiterführende Informationen zu wiederkehrendem E-Mail-Versand finden Sie im Abschnitt [E-Mail-Versand](../../automating/using/email-delivery.md).

* Standardmäßig einmal im Monat für Transaktionsnachrichten und jedes Mal, wenn eine Transaktionsnachricht bearbeitet und wieder veröffentlicht wird

  Weitere Informationen zu Transaktionsnachrichten finden Sie unter [Erste Schritte mit Transaktionsnachrichten](../../channels/using/getting-started-with-transactional-msg.md).

>[!NOTE]
>
>Da die Kennungen für die getrackten URLs bei jeder Ausführung unterschiedlich sind, können die Hot-Klick-Daten nicht für alle Ausführungssendungen einer bestimmten Nachricht aggregiert werden. Sie können nur jeweils für einen einzigen Ausführungsversand angezeigt werden.

Wählen Sie nach dem Versand der Nachricht aus dem Versand-Dashboard **[!UICONTROL Berichte]** > **[!UICONTROL Klicks]**.

Standardmäßig ist der letzte Ausführungsversand ausgewählt. Klicken Sie auf die Schaltfläche **[!UICONTROL Ausführungsversand ändern]**, um einen anderen Ausführungsversand auszuwählen.

![](assets/delivery_reports_hot-clicks_3.png)

Nur die Klick-Prozentsätze für die ausgewählte Versandausführung werden angezeigt.
