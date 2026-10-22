---
title: Briefpost erstellen
description: Diese Schritte zeigen Ihnen, wie Sie einen Briefpostversand mit Adobe Campaign erstellen können.
audience: channels
content-type: reference
topic-tags: direct-mail
context-tags: delivery,directMailContent,back
feature: Direct Mail
role: User
level: Intermediate
exl-id: 3e94c872-bf44-4d4c-b6eb-7731021c7931
TQID: 'https://experienceleague.adobe.com/z-rDsGlbZEzyIA-lxwtu-ujfxkeiblDnhK-jsXviFGQ'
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
subfeature_v2:
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '668'
ht-degree: 100%
---
# Briefpost erstellen{#creating-the-direct-mail}

Die Erstellung eines Briefpost-Versands ist der Erstellung einer üblichen E-Mail sehr ähnlich. Im Folgenden werden die Konfigurationsschritte für diesen Kanal beschrieben. Weiterführende Informationen zu anderen Optionen finden Sie in [E-Mails erstellen](../../channels/using/creating-an-email.md).

>[!NOTE]
>
>Es besteht außerdem die Möglichkeit, eine Briefpost-Aktivität in einem Workflow hinzuzufügen. Weitere Informationen hierzu finden Sie im [Workflow](../../automating/using/direct-mail-delivery.md)-Handbuch.

1. Erstellen Sie einen neuen Briefpost-Versand. Ein Versand kann über die Adobe Campaign-[Startseite](../../start/using/interface-description.md#home-page), im Rahmen einer [Kampagne](../../start/using/marketing-activities.md#creating-a-marketing-activity) oder in der [Liste der Marketing-Aktivitäten](../../start/using/programs-and-campaigns.md#creating-a-campaign) erstellt werden.

   ![](assets/direct_mail_1.png)

1. Wählen Sie entweder die Standardvorlage **[!UICONTROL Briefpost]** oder eine Ihrer eigenen Vorlagen. Weiterführende Informationen zu Vorlagen finden Sie im Abschnitt [Marketingaktivitäten-Vorlagen](../../start/using/marketing-activity-templates.md).

   ![](assets/direct_mail_2.png)

1. Geben Sie die allgemeinen Eigenschaften des Versands ein.

   ![](assets/direct_mail_3.png)

   >[!NOTE]
   >
   >Name und Kennung der Aktivität erscheinen in der Benutzeroberfläche, sind jedoch für die Nachrichtenempfangenden nicht sichtbar.
   >
   >Achten Sie darauf, dass das ID-Feld kein Leerzeichen enthält, um Unstimmigkeiten zu vermeiden, z. B. bei der Integration mit Adobe Analytics.

1. Definieren Sie die Zielgruppe, die in der Extraktionsdatei enthalten sein soll, sowie die Profile, die getestet und mit Fallen versehen werden sollen. Siehe [Briefpost-Zielgruppe definieren](../../channels/using/defining-the-direct-mail-audience.md).

   ![](assets/direct_mail_4.png)

   >[!NOTE]
   >
   >Die Definition der Zielgruppe erfolgt ähnlich der Definition einer gewöhnlichen E-Mail-Zielgruppe. Weiterführende Informationen dazu finden Sie im Abschnitt [Erstellung von Zielgruppen](../../audiences/using/creating-audiences.md).

1. Bearbeiten Sie den Inhalt Ihrer Datei: die Spalten für jedes Profil, Dateistruktur, Kopf- und Fußzeile. Siehe [Briefpost-Inhalt definieren](../../channels/using/defining-the-direct-mail-content.md).

   ![](assets/direct_mail_5.png)

1. Wählen Sie den Bereich **[!UICONTROL Planung]** des Versand-Dashboards aus, um das Kontaktdatum festzulegen. Für Briefpost ist die Angabe des Kontaktdatums erforderlich. Weiterführende Informationen finden Sie unter [Versanddatum planen](../../sending/using/about-scheduling-messages.md).

   ![](assets/direct_mail_8.png)

1. Wenn Sie Testprofile hinzufügen (siehe [Test- und Fallen-Profile hinzufügen](../../channels/using/defining-the-direct-mail-audience.md#adding-test-and-trap-profiles)), können Sie Ihren Versand testen, bevor Sie die endgültige Datei fertigstellen. Dadurch können Sie eine Beispieldatei erstellen, die nur die ausgewählten Testprofile enthält.

   Klicken Sie auf **[!UICONTROL Test]**, um die Beispieldatei zu erstellen. Wählen Sie links oben **[!UICONTROL Zusammenfassung]** aus und danach **[!UICONTROL Testsendungen]**. Wählen Sie auf der linken Bildschirmseite den Testversand aus und danach **[!UICONTROL Datei herunterladen]**.

   >[!NOTE]
   >
   >Die **[!UICONTROL Export]**-Rolle ist erforderlich, um Adobe Campaign zu ermöglichen, die Datei zu exportieren und für den Download verfügbar zu machen. Kontaktieren Sie diesbezüglich Ihren Administrator.

   ![](assets/direct_mail_19.png)

1. Nachdem Sie den Versandinhalt, die Zielgruppe und das Kontaktdatum definiert haben, wählen Sie die Schaltfläche **[!UICONTROL Vorbereiten]** im Versand-Dashboard aus.

   ![](assets/direct_mail_16.png)

   Typologieregeln wurden angewendet. So werden beispielsweise alle nicht angegebenen Anschriften aus der Zielgruppe ausgeschlossen. Deshalb müssen Sie darauf achten, dass in der Profilinformation die Option **[!UICONTROL Anschrift angegeben]** aktiviert ist (siehe [Empfehlungen](../../channels/using/about-direct-mail.md#recommendations)). Wenn Sie in den Briefposteigenschaften oder auf Vorlagenebene ein **[!UICONTROL Maximales Volumen der Nachrichten]** definiert haben, wird dies hier angewendet.

   ![](assets/direct_mail_25.png)

   >[!NOTE]
   >
   >Sie können globale, kanalübergreifende Ermüdungsregeln festlegen, mit denen Profile, die bereits zu oft angesprochen wurden, automatisch von Kampagnen ausgeschlossen werden. Näheres dazu finden Sie unter [Ermüdungsregeln](../../sending/using/fatigue-rules.md).

1. Verwenden Sie **[!UICONTROL Datei untersuchen]**, um die ersten 100 Zeilen der Datei in der Vorschau zu zeigen.

   ![](assets/direct_mail_18.png)

   Die komplette Datei kann auf der linken Bildschirmseite heruntergeladen werden. Durch das Herunterladen der Datei wird im Menü **[!UICONTROL Export-Audits]** ein Protokolleintrag erstellt. Weiterführende Informationen zu Export-Audits finden Sie im Abschnitt [Log-Exporte überprüfen](../../administration/using/auditing-export-logs.md).

   >[!NOTE]
   >
   >Die **[!UICONTROL Export]**-Rolle ist erforderlich, um Adobe Campaign zu ermöglichen, die Datei zu exportieren und für den Download verfügbar zu machen. Kontaktieren Sie diesbezüglich Ihren Administrator.

   Wenn Sie den Versandinhalt ändern müssen, wählen Sie einfach die Schaltfläche **[!UICONTROL Datei regenerieren]**, um die Änderungen zu berücksichtigen. Die Vorbereitung muss nicht wiederholt werden.

   ![](assets/direct_mail_21.png)

1. Um zu bestätigen, dass die Datei in der endgültigen Version ist, wählen Sie im Versand-Dashboard **[!UICONTROL Bestätigen]**.

   ![](assets/direct_mail_20.png)

Jetzt können Sie die Extraktionsdatei an Ihren Briefpost-Dienstleister senden. Dafür haben Sie mehrere Möglichkeiten:

* Senden Sie mit regulärer E-Mail und einem Dateianhang.
* Senden Sie über Campaign: Führen Sie Ihre Briefpost im Rahmen eines Kampagnen-[Workflows](../../automating/using/direct-mail-delivery.md) aus und fügen Sie eine **[!UICONTROL Dateiübertragung]** hinzu, um die Datei beispielsweise per FTP zu versenden. Siehe [Dateiübertragung](../../automating/using/transfer-file.md).

Der Provider ruft die Liste mit fehlerhaften Adressen ab und sendet diese Informationen an Adobe Campaign, wo die fehlerhaften Adressen automatisch auf die Blockierungsliste gesetzt werden. Siehe [Rücksendungen an den Absender](../../channels/using/return-to-sender.md).
