---
title: Integriertes Kundenprofil
description: 'Sie können alle Kundeninteraktionen in einer gemeinsamen Übersicht verfolgen: Das integrierte Kundenprofil von Adobe Campaign wird während des gesamten Lebenszyklus eines Kunden aktualisiert.'
audience: audiences
content-type: reference
topic-tags: managing-profiles
context-tags: marketingHistory,main
feature: Profiles
role: User
level: Beginner
exl-id: cf3c6408-7fa0-423a-b34b-f4fee771fb47
TQID: 'https://experienceleague.adobe.com/a-v47cX0DxN6dzLQs-r4e2yMajLD6GHIVXXEX9Ol-lY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '284'
ht-degree: 100%
---
# Integriertes Kundenprofil{#integrated-customer-profile}

Für jeden Kontakt in Ihrer Datenbank ist ein integriertes Kundenprofil verfügbar. In diesem Marketing-Verlauf finden Sie die wichtigsten Marketing-Informationen zu einem Kundenkontakt in einer einzigen Ansicht zusammengefasst. Somit haben Sie von einer zentralen Stelle aus Zugriff auf alle Online-Verhaltensdaten: Kontaktinformationen, erhaltene E-Mails, Trackinglogs, An- und Abmeldungen etc.

Um auf das integrierte Kundenprofil zuzugreifen, gehen Sie folgendermaßen vor:

1. Öffnen Sie auf der Adobe Campaign-Startseite die Karte **[!UICONTROL Kundenprofile]** oder den Tab **Profile**, um die Profilliste anzuzeigen.

1. Um ein Profil anhand eines bestimmten Felds zu suchen, öffnen Sie den Suchbereich und wählen Sie das Feld aus, in dem Sie die Suche durchführen möchten.


   ![](assets/profile-search.png)

1. Geben Sie den zu suchenden Wert an und drücken Sie dann die Eingabetaste.

   >[!NOTE]
   >
   >Beachten Sie, dass Suchvorgänge basierend auf den Feldern &quot;E-Mail&quot;, &quot;Vorname&quot; und &quot;Nachname&quot; sowie auf benutzerdefinierten Feldern durchgeführt werden können, die beim Erweitern der Ressource hinzugefügt wurden.
   >
   >Bei der Suche wird zwischen Groß- und Kleinschreibung unterschieden, und es wird nur nach Präfixen gesucht. Sie können beispielsweise nicht anhand der letzten Buchstaben des Nachnamens nach einem Profil suchen.

1. Wählen Sie einen Kontakt aus, um sein Profil zu öffnen.

   ![](assets/mkt_hist_access.png)

Sie werden zum **Marketing-Verlauf** des Profils weitergeleitet.

Auf dieser Seite werden Schlüsselinformationen zum Profil sowie die Liste der Ereignisse erfasst.

Klicken Sie auf ein Ereignis in der Liste, um es zu öffnen. Dort können Sie auf die gesendeten Nachrichten oder die vom Profil abonnierten Dienste zugreifen.

![](assets/mkt_hist_view.png)

>[!NOTE]
>
>Der Marketing-Verlauf kann auch über die Adobe Campaign Standard API aufgerufen werden. Weiterführende Informationen finden Sie in der [entsprechenden Dokumentation](../../api/using/interacting-with-marketing-history.md).
