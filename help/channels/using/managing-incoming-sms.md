---
title: Eingehende SMS verwalten
description: Hier erfahren Sie, wie Sie STOP-SMS verwalten und eingehende SMS in Adobe Campaign speichern.
audience: channels
content-type: reference
topic-tags: sms-messages
delivercontext-tags: delivery,smsContent,back
feature: SMS
role: User
level: Intermediate
exl-id: 86cb6f4c-a5a7-4d9d-bbfd-4a70af38cf3a
TQID: 'https://experienceleague.adobe.com/jxyxboMVl7lyXQZmiOqQX-kZukFyUtMZSAUMVBtoRak'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '728'
ht-degree: 100%
---
# Eingehende SMS verwalten{#managing-incoming-sms}

## STOP-SMS verwalten {#managing-stop-sms}

Sie können einem Profil, das auf eine per Campaign gesendete SMS-Nachricht antwortet, eine automatische Nachricht sowie die auszuführende Aktion zurücksenden.

Diese Konfiguration wird im Bereich **[!UICONTROL Automatische Antwort auf MO]** des [externen SMS-Routing-Kontos](../../administration/using/configuring-sms-channel.md#defining-an-sms-routing) definiert. MO steht für &#39;Mobile Originated&#39;, was bedeutet, dass Sie für das Mobilgerät, von dem die SMS gesendet wurde, eine automatische Antwort konfigurieren können.

Gehen Sie dabei folgendermaßen vor:

1. Greifen Sie mithilfe des Adobe Campaign-Logos oben links im Bildschirm und der Schaltflächen **[!UICONTROL Administration > Anwendungskonfiguration > externe Konten]** und dann über das externe Konto **[!UICONTROL SMS-Routing durch SMPP]** auf das entsprechende Menü zu.
1. Klicken Sie unter der Kategorie **[!UICONTROL Automatische Antwort auf MO]** auf **[!UICONTROL Element erstellen]**, um Ihre automatische Antwort zu konfigurieren.

   ![](assets/sms_mo_1.png)

1. Wählen Sie das Schlüsselwort aus, das diese automatische Antwort auslöst. Bei den Schlüsselwörtern kann die Groß-/Kleinschreibung ignoriert werden. Wenn beispielsweise in unserem Beispiel die Empfänger das Schlüsselwort &quot;STOP&quot; senden, erhalten sie die automatische Antwort.

   Lassen Sie diese Spalte leer, wenn Sie unabhängig vom Schlüsselwort dieselbe Antwort senden möchten.

   >[!IMPORTANT]
   >
   >Nur alphanumerische Zeichen sind zulässig.

   ![](assets/sms_mo_2.png)

1. Spezifizieren Sie im Feld **[!UICONTROL Kurzwahlnummer]** die Nummer, die normalerweise für den Versand von Nachrichten verwendet wird. Sie dient als Absendername. Sie können die Spalte **[!UICONTROL Kurzwahlnummer]** leer lassen, wenn Sie unabhängig von der Kurzwahlnummer dieselbe Antwort senden möchten.

   ![](assets/sms_mo_4.png)

1. Geben Sie im Feld **[!UICONTROL Antworten]** die Antwort ein, die Sie Ihren Empfängern senden möchten.

   Lassen Sie die Spalte **[!UICONTROL Antworten]** leer, wenn nur eine Aktion ausgeführt, aber keine Antwort gesendet werden soll. Dies ermöglicht beispielsweise das Entfernen einer Telefonnummer eines Benutzers aus der Quarantäne, wenn er ein anderes Schlüsselwort als &quot;STOP&quot; sendet.

   ![](assets/sms_mo_3.png)

1. Im Feld **[!UICONTROL Zusätzliche Aktion]** kann Ihrer automatischen Antwort eine Aktion zugeordnet werden:

   * Mit der Aktion **[!UICONTROL Unter Quarantäne stellen]** wird die Telefonnummer des Profils automatisch unter Quarantäne gestellt.
   * Mit der Aktion **[!UICONTROL Aus Quarantäne holen]** wird die Telefonnummer des Profils aus der Quarantäne entlassen.
   * Mit der Aktion **[!UICONTROL Keine]** wird Ihre Nachricht ohne Aktion an die Empfänger gesendet.

   Wenn Empfänger beispielsweise in der folgenden Konfiguration das Schlüsselwort &quot;STOP&quot; senden, erhalten sie eine Abmeldebestätigung und ihre Telefonnummer wird mit dem Status **[!UICONTROL Auf Blockierungsliste]** unter Quarantäne gestellt. Der Status bezieht sich ausschließlich auf die Telefonnummer. Das Profil wird nicht auf die Blockierungsliste gesetzt, sodass der Empfänger nach wie vor E-Mail-Nachrichten erhält.

   ![](assets/sms_mo.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**.

1. Unter **[!UICONTROL Erweiterte Parameter]** Ihrer SMS-Versand-**[!UICONTROL Eigenschaften]** können Sie eine bestimmte **[!UICONTROL Kurzwahlnummer]** festlegen, um automatisch Empfänger auszuschließen, die sich per Opt-out abgemeldet haben. Weiterführende Informationen dazu finden Sie in [diesem Abschnitt](../../administration/using/configuring-sms-channel.md#configuring-sms-properties).

Mit dieser automatischen Antwort werden Ihre Empfänger automatisch vom Erhalt Ihrer Nachrichten abgemeldet und unter Quarantäne gestellt. Die unter Quarantäne gestellten Empfänger sind in der Tabelle **[!UICONTROL Adressen]** aufgeführt, die über das Menü **[!UICONTROL Administration]** > **[!UICONTROL Kanäle]** > **[!UICONTROL Quarantänen]** abrufbar ist. Weiterführende Informationen zu Quarantänen finden Sie in diesem [Abschnitt](../../sending/using/understanding-quarantine-management.md).

Diese eingehenden SMS-Nachrichten können bei Bedarf gespeichert werden. Weiterführende Informationen dazu finden Sie in diesem [Abschnitt](#storing-incoming-sms).

## Eingehende SMS speichern {#storing-incoming-sms}

Im externen Konto **[!UICONTROL SMS-Routing durch SMPP]** können Sie eingehende Nachrichten speichern, wenn beispielsweise ein Abonnent mit &quot;STOPP&quot; auf eine SMS-Nachricht antwortet, um von Ihren Empfängerlisten gelöscht zu werden.

![](assets/sms_config_mo_1.png)

Durch Aktivierung der Option **[!UICONTROL Eingehende MO in Datenbank speichern]** in der Kategorie **[!UICONTROL Parameter des SMPP-Kanals]** werden alle SMS-Nachrichten in der inSMS-Tabelle gespeichert und können über eine Abfrage-Aktivität in einem Workflow abgerufen werden.

Gehen Sie dabei folgendermaßen vor:

1. Aktivieren Sie im Feld **[!UICONTROL Parameter des SMPP-Kanals]** die Option **[!UICONTROL Eingehende MO in Datenbank speichern]**.

   ![](assets/sms_config_mo_2.png)

1. Wählen Sie auf der Registerkarte **[!UICONTROL Marketing-Aktivitäten]** die Option **[!UICONTROL Erstellen]** und dann **[!UICONTROL Workflow]**.

   ![](assets/sms_config_mo_3.png)

1. Wählen Sie den gewünschten Workflow-Typ aus.
1. Bearbeiten Sie die Eigenschaften Ihres Workflows und wählen Sie **[!UICONTROL Erstellen aus]**. Weiterführende Informationen zur Workflow-Erstellung finden Sie in diesem [Abschnitt](../../automating/using/building-a-workflow.md).
1. Ziehen Sie eine **[!UICONTROL Abfrage]**-Aktivität in den Arbeitsbereich und wählen Sie die Aktivität durch einen Doppelklick aus.
1. Wählen Sie im Tab **[!UICONTROL Eigenschaften]** der Abfrage im Feld **[!UICONTROL Ressource]** die Option **[!UICONTROL Eingehende SMS (inSMS)]** aus.

   ![](assets/sms_config_mo_4.png)

1. Ziehen Sie danach im Tab **[!UICONTROL Zielgruppe]** die Regel **[!UICONTROL Eingehende SMS Attribute]** in den Arbeitsbereich.

   ![](assets/sms_config_mo_5.png)

1. Hier möchten wir alle eingehenden Nachrichten vom Vortag in die Zielgruppe einbeziehen. Wählen Sie in der Kategorie **[!UICONTROL Feld]** die Option **[!UICONTROL Erstellungsdatum (created)]** aus.
1. Wählen Sie in **[!UICONTROL Filtertyp]** die Option **[!UICONTROL Relativ]** und danach in **[!UICONTROL Präzisionsniveau]** die Option **[!UICONTROL Tag]** aus.

   ![](assets/sms_config_mo_6.png)

1. Danach haben Sie die Möglichkeit auszuwählen, ob Daten vom aktuellen Tag, vom Vortag oder von den letzten Tagen abgerufen werden sollen. Klicken Sie auf **[!UICONTROL Bestätigen]**, wenn Ihre Abfrage fertig konfiguriert ist.

Mit dieser Abfrage werden alle empfangenen STOP-Nachrichten im ausgewählten Zeitrahmen abgerufen.

Diese Aktivität ermöglicht es Ihnen beispielsweise, eine Population zu erstellen und Ihre Sendungen besser zu personalisieren.
