---
title: Abonnement eines Dienstes bestätigen
description: Führen Sie die folgenden Schritte aus, um eine Bestätigungsnachricht für Profile zu erstellen, die einen Dienst in Adobe Campaign abonnieren.
audience: audiences
content-type: reference
topic-tags: managing-subscriptions
feature: Audiences
role: User
level: Intermediate
exl-id: 9992a05b-9f3c-4e6c-82e5-151c679565a1
TQID: 'https://experienceleague.adobe.com/ztI-eJdW855g7S99FTujQ6RyRm3iRF0ApASHNi3a6Pk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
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
source-wordcount: '1422'
ht-degree: 100%
---
# Abonnement eines Dienstes bestätigen{#confirming-subscription-to-a-service}

## Senden einer Anmeldebestätigung {#sending-subscription-confirmation}

In diesem Abschnitt wird beschrieben, wie Sie eine automatische benutzerdefinierte Bestätigungs-E-Mail an Profile senden, die einen Dienst abonnieren.

Sie können zur Bestätigung einer Anmeldung (oder der Abmeldung) für ein Abonnement entweder die Standardnachricht oder eine benutzerdefinierte Nachricht verwenden. Die Schritte zur Auswahl einer Bestätigungsnachricht finden Sie im Abschnitt [Dienst erstellen](../../audiences/using/creating-a-service.md).

Wenn Sie die Standardnachricht verwenden, können Sie den Inhalt mit folgenden Einschränkungen bearbeiten:
* Sie können zur Personalisierung des Nachrichteninhalts nur eine begrenzte Anzahl von Feldern aus dem Ereigniskontext verwenden.
* Die Nachricht ist für alle Dienste, die den Standardmodus verwenden, identisch.

Um eine speziell auf einen Dienst abgestimmte Bestätigungs-E-Mail zu senden, können Sie eine benutzerdefinierte Nachricht erstellen, in der Sie auch Personalisierungsfelder von anderen Ressourcen nutzen können. Dazu müssen Sie eine Transaktionsnachricht erstellen und konfigurieren. Zu dieser Nachricht kann ein Verweis erstellt werden:
* Über den Dienst selbst. Weiterführende Informationen dazu finden Sie im Abschnitt [Bestätigungsnachricht über einen Dienst konfigurieren](#configuring-confirmation-message-from-service).
* Über eine Anmelde-Landingpage. Weiterführende Informationen dazu finden Sie im Abschnitt [Bestätigungsnachricht über eine Landingpage konfigurieren](#configuring-confirmation-message-from-landing-page).

## Bestätigungsnachricht über einen Dienst konfigurieren {#configuring-confirmation-message-from-service}

Nehmen wir an, Sie möchten Besuchern Ihrer Website, die Ihren Unternehmens-Newsletter abonnieren, automatisch eine Bestätigungsnachricht senden.

Dazu müssen Sie eine Transaktions-E-Mail konfigurieren und vom gewünschten Dienst auf diese Nachricht verweisen (in diesem Fall ist der Dienst das Abonnement Ihres Unternehmens-Newsletters). Um die Transaktionsnachricht mit Dienstinformationen anzureichern, können Sie beim Erstellen des Ereignisses eine Abstimmung definieren.

Wenn diese Nachricht über den Dienst konfiguriert wird, wird die Transaktionsnachricht zur Bestätigung nur gesendet, wenn ein Besucher diesen Dienst zum ersten Mal abonniert. Wenn ein Profil den Dienst bereits abonniert hat, wird keine weitere Bestätigungsnachricht an dieses Profil gesendet.

### Schritt 1: Bestätigungs-E-Mail erstellen {#step-1--create-the-confirmation-email-1}

Eine Bestätigungs-E-Mail wird automatisch an jedes Profil gesendet, das den Newsletter abonniert (über eine Landingpage oder andere Wege). Das Abonnement gilt als Ereignis und die E-Mail ist eine [Transaktionsnachricht](../../channels/using/getting-started-with-transactional-msg.md), die an jedes Profil gesendet wird, das den Dienst abonniert.

Die Schritte zum Erstellen der Bestätigungs-E-Mail werden unten beschrieben. Da im Dienst auf die Transaktionsnachricht verwiesen wird, müssen Sie diesen zuerst erstellen.

#### Ereignis erstellen {#create-the-event-1}

Die Bestätigungs-E-Mail ist eine Transaktionsnachricht, da sie auf ein Ereignis reagiert, nämlich das Abonnement eines Dienstes. Diese Nachricht wird gesendet, um die Anmeldung zu einem Abonnement für Ihren Newsletter zu bestätigen.

1. Greifen Sie über das Adobe Campaign-Logo auf **[!UICONTROL Marketing-Pläne]** > **[!UICONTROL Transaktionsnachrichten]** > **[!UICONTROL Ereigniskonfiguration]** zu und erstellen Sie ein Ereignis.
1. Geben Sie einen Titel ein und wählen Sie eine Zielgruppendimension und danach **[!UICONTROL Erstellen]** aus.

   Die Konfigurationsschritte finden Sie im Abschnitt [Transaktionsereignis konfigurieren](../../channels/using/configuring-transactional-event.md).

1. Wählen Sie im Bereich **[!UICONTROL Felder]** die Option **[!UICONTROL Element erstellen]** aus und fügen Sie **[!UICONTROL publicLabel]** in der Datenstruktur hinzu, um eine Abstimmung zu ermöglichen.

   ![](assets/confirmation_publicLabel-field.png)

   >[!NOTE]
   >
   >Das Feld **[!UICONTROL publicLabel]** muss unbedingt ausgefüllt werden. Wenn Sie diese Feld nicht zur Ereignisdatenstruktur hinzufügen, kann Adobe Campaign keine Abstimmung mit dem Dienst durchführen. Beim Abonnieren eines Dienstes wird dieses Feld mit dem **[!UICONTROL Diensttitel]** des entsprechenden Dienstes ausgefüllt.

1. Wählen Sie im Bereich **[!UICONTROL Anreicherung]** die Option **[!UICONTROL Element erstellen]** und danach die Zielressource **[!UICONTROL Dienst]** aus.

   ![](assets/confirmation_enrichment-service.png)

1. Mappen Sie im Bereich **[!UICONTROL Definition des Joins]** das Feld **[!UICONTROL publicLabel]** der Ressource **[!UICONTROL Dienst]** mit dem Feld **[!UICONTROL publicLabel]** der Ereigniskonfiguration.

   ![](assets/confirmation_publicLabel-join.png)

   >[!NOTE]
   >
   >Auf diese Weise können Sie Personalisierungsfelder aus der Ressource **[!UICONTROL Dienst]** in der Transaktionsnachricht verwenden.

1. Speichern Sie die Ereigniskonfiguration und wählen Sie **[!UICONTROL Veröffentlichen]** aus, um das Ereignis zu veröffentlichen.

Das Ereignis ist somit fertig eingerichtet. Jetzt können Sie die Transaktions-E-Mail erstellen.

#### Bestätigungsnachricht erstellen {#design-the-confirmation-message-1}

Die Bestätigungs-E-Mail ist eine Transaktionsnachricht, die auf dem soeben veröffentlichten Ereignis basiert.

1. Wählen Sie ausgehend vom Adobe Campaign-Logo die Option **[!UICONTROL Marketing-Pläne]** > **[!UICONTROL Transaktionsnachrichten]** und nochmals **[!UICONTROL Transaktionsnachrichten]**.
1. Wählen Sie die entsprechende Transaktions-E-Mail für das Ereignis aus, das Sie gerade veröffentlicht haben.

1. Wählen Sie im Bereich **[!UICONTROL Inhalt]** eine E-Mail-Vorlage aus. Weitere Informationen zur Bearbeitung von Transaktionsnachrichten finden Sie im Abschnitt [Transaktionsnachrichten bearbeiten](../../channels/using/editing-transactional-message.md).
1. Da Sie von der Ressource **[!UICONTROL Dienst]** aus auf alle Felder direkt zugreifen können, können Sie ein beliebiges Feld aus dem Knoten **[!UICONTROL Kontext]** > **[!UICONTROL Echtzeit-Ereignis (rtEvent)]** > **[!UICONTROL Ereigniskontext (ctx)]** > **[!UICONTROL Dienst]** auswählen, um Ihren Inhalt zu personalisieren.

   ![](assets/confirmation_personalization-service.png)

   Weitere Informationen zum Personalisieren einer Transaktionsnachricht finden Sie in [diesem Abschnitt](../../channels/using/editing-transactional-message.md#personalizing-a-transactional-message).

1. Sehen Sie sich Ihre Nachricht unter Verwendung eines Testprofils in der Vorschau an. Weitere Informationen hierzu finden Sie unter [Spezifische Testprofile definieren](../../channels/using/testing-transactional-message.md#defining-specific-test-profile).

1. Wählen Sie **[!UICONTROL Speichern &amp; schließen]** aus, um den Inhalt zu speichern.
1. Veröffentlichen Sie die Transaktionsnachricht. Siehe [Transaktionsnachricht veröffentlichen](../../channels/using/publishing-transactional-message.md#publishing-a-transactional-message).

### Schritt 2: Dienst erstellen und konfigurieren {#step-2--create-and-configure-the-service-1}

1. Erstellen Sie ausgehend vom Adobe Campaign-Logo im erweiterten Menü **Profile und Zielgruppen** > **Dienste** einen Dienst.
1. Gehen Sie zum Bereich **[!UICONTROL Diensteigenschaften]**, auf den Sie über die Schaltfläche ![](assets/edit_darkgrey-24px.png) im Dienst-Dashboard zugreifen können.
1. Füllen Sie das Feld **[!UICONTROL Diensttitel]** aus.

   ![](assets/confirmation_service-label.png)

   >[!NOTE]
   >
   >Sie müssen dieses Feld ausfüllen, um eine Abstimmung mit der Transaktionsnachricht zu ermöglichen.

1. Wählen Sie im Bereich **[!UICONTROL Bestätigungsnachrichten]** die Option **[!UICONTROL Benutzerdefinierte Nachricht]** aus: In diesem Modus können Sie für Profile, die Ihren Dienst abonnieren, einen Verweis auf eine spezifische Bestätigungsnachricht erstellen.
1. Wählen Sie die **[!UICONTROL Benutzerdefinierte Konfiguration des Anmeldeereignisses]** aus, die der von Ihnen erstellten Transaktionsnachricht zugeordnet ist.

   ![](assets/confirmation_service-confirmation-message.png)

1. Wählen Sie **[!UICONTROL Bestätigen]** aus und speichern Sie den Dienst.

Wenn sich nun Profile für diesen Service anmelden, erhalten sie die von Ihnen definierte Transaktionsnachricht mit personalisierten Feldern, die dem ausgewählten Service zugeordnet sind.

>[!NOTE]
>
>Die Nachricht wird nur dann gesendet, wenn sich ein Benutzer zum ersten Mal für das Abonnement anmeldet.

## Bestätigungsnachricht über eine Landingpage konfigurieren {#configuring-confirmation-message-from-landing-page}

Sie können auch auf einer Abonnement-Landingpage einen Verweis auf die Bestätigungsnachricht erstellen, indem Sie die Option **[!UICONTROL Absendung einer Nachricht auslösen]** im Bereich **[!UICONTROL Auftrag]** der Landingpage verwenden.

Beim Verweisen auf die Bestätigungsnachricht über die Landingpage wird jedes Mal eine Nachricht gesendet, wenn auf der Landingpage die Sendefunktion aktiviert wird (auch wenn das Profil bereits ein Abonnement hat).

### Schritt 1: Bestätigungs-E-Mail erstellen {#step-1--create-the-confirmation-email-2}

Über eine Landingpage wird automatisch eine Bestätigungs-E-Mail an jedes Profil gesendet, das den Newsletter abonniert. Das Abonnement gilt als Ereignis und die E-Mail ist eine [Transaktionsnachricht](../../channels/using/getting-started-with-transactional-msg.md), die an jedes Profil gesendet wird, das den Dienst abonniert.

Die Schritte zur Erstellung dieser Elemente werden unten beschrieben. Da der Verweis auf die Transaktionsnachricht über die Landingpage erfolgt, müssen Sie diese zuerst erstellen.

#### Ereignis erstellen {#create-the-event-2}

Die Bestätigungs-E-Mail ist eine [Transaktionsnachricht](../../channels/using/getting-started-with-transactional-msg.md), da sie auf ein Ereignis reagiert, nämlich das Abonnement eines Dienstes. Diese Nachricht wird gesendet, um die Anmeldung zu einem Abonnement für Ihren Newsletter zu bestätigen.

1. Greifen Sie über das Adobe Campaign-Logo auf **[!UICONTROL Marketing-Pläne]** > **[!UICONTROL Transaktionsnachrichten]** > **[!UICONTROL Ereigniskonfiguration]** zu und erstellen Sie ein Ereignis.
1. Geben Sie einen Titel ein und wählen Sie eine Zielgruppendimension und danach **[!UICONTROL Erstellen]** aus.

   Die Konfigurationsschritte finden Sie im Abschnitt [Transaktionsereignis konfigurieren](../../channels/using/configuring-transactional-event.md).

1. Wählen Sie im Bereich **[!UICONTROL Felder]** die Option **[!UICONTROL Element erstellen]** aus und fügen Sie **[!UICONTROL serviceName]** in der Datenstruktur hinzu, um eine Abstimmung zu ermöglichen.

   ![](assets/confirmation_serviceName-field.png)

   >[!NOTE]
   >
   >Das Feld **[!UICONTROL serviceName]** muss ausgefüllt werden. Wenn Sie dieses Feld nicht zur Ereignisdatenstruktur hinzufügen, kann Adobe Campaign keine Abstimmung mit dem abonnierten Dienst durchführen.

1. Wählen Sie im Bereich **[!UICONTROL Anreicherung]** die Option **[!UICONTROL Element erstellen]** und danach die Zielressource **[!UICONTROL Dienst]** aus.
1. Mappen Sie im Bereich **[!UICONTROL Definition des Joins]** das Feld **[!UICONTROL serviceName]** der Ressource **[!UICONTROL Dienst]** mit dem Feld **[!UICONTROL name]** der Ereigniskonfiguration.

   ![](assets/confirmation_serviceName-join.png)

   >[!NOTE]
   >
   >Auf diese Weise können Sie Personalisierungsfelder aus der Ressource [!UICONTROL Dienst] in der Transaktionsnachricht verwenden.

#### Bestätigungsnachricht erstellen {#design-the-confirmation-message-2}

Die Schritte zum Erstellen der Transaktionsnachricht werden in diesem [Abschnitt](#design-the-confirmation-message-1) beschrieben.

### Schritt 2: Dienst erstellen und konfigurieren {#step-2--create-and-configure-the-service-2}

1. Erstellen Sie ausgehend vom Adobe Campaign-Logo im erweiterten Menü **[!UICONTROL Profile und Zielgruppen]** > **[!UICONTROL Dienste]** einen Dienst.
1. Gehen Sie zum Bereich **[!UICONTROL Diensteigenschaften]**, auf den Sie über die Schaltfläche ![](assets/edit_darkgrey-24px.png) im Dienst-Dashboard zugreifen können.
1. Füllen Sie das Feld **[!UICONTROL Diensttitel]** aus. Dieser Titel wird in der Bestätigungsnachricht sowie in der Anmelde-Landingpage angezeigt.
1. Wählen Sie **[!UICONTROL Bestätigen]** aus und speichern Sie den Dienst.

### Schritt 3: Landingpage erstellen und konfigurieren {#step-3--create-and-configure-the-landing-page}

Erstellen Sie eine Abonnement-Landingpage, die schließlich auf Ihrer Website veröffentlicht wird.

Gehen Sie wie folgt vor, um diese Landingpage zu erstellen und zu konfigurieren:

1. Erstellen Sie auf der Basis der Vorlage [Abonnement](../../channels/using/getting-started-with-landing-pages.md) eine **[!UICONTROL neue Landingpage]**.
1. Bearbeiten Sie die Eigenschaften der Landingpage. Wählen Sie im Bereich **[!UICONTROL Auftrag]** > **[!UICONTROL Spezifische Aktionen]** die Option **[!UICONTROL Spezifischer Dienst]** aus und wählen Sie dann den soeben erstellten Dienst aus der Dropdown-Liste aus.

   ![](assets/confirmation_lp-specific-service.png)

1. Wählen Sie die Option **[!UICONTROL Absendung einer Nachricht auslösen]** und danach die soeben erstellte Transaktionsnachricht aus der Dropdown-Liste aus.

   ![](assets/confirmation_lp-start-sending-message.png)

1. Passen Sie den Inhalt der Landingpage an.

1. [Testen und veröffentlichen](../../channels/using/testing-publishing-landing-page.md) Sie die Landingpage.

Jedes Mal, wenn jetzt ein Profil Ihren Newsletter abonniert, indem es die Landingpage ausfüllt und auf die Schaltfläche zum Senden klickt, erhält es die von Ihnen definierte Bestätigungsnachricht, wobei die personalisierten Felder dem Service zugeordnet werden.

>[!NOTE]
>
>Diese Nachricht wird jedes Mal gesendet, wenn auf der Landingpage auf die Schaltfläche zum Senden geklickt wird, auch wenn das Profil bereits ein Abonnement hat.
