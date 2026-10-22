---
title: Über Profile
description: Kontakte werden als Profile in der Campaign-Datenbank gespeichert und während ihres gesamten Lebenszyklus aktualisiert.
audience: audiences
content-type: reference
topic-tags: managing-profiles
context-tags: recipient,overview
feature: Profiles
role: User
level: Beginner
exl-id: 65310e00-567f-4fae-89bc-b1d5591fca77
TQID: 'https://experienceleague.adobe.com/8netKX93BsN9JxgyckV44tpKK5uPjFMrrnD8F4FCpJM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '155'
ht-degree: 100%
---
# Über Profile{#about-profiles}

Die Adobe Campaign-Plattform ermöglicht die Verwaltung von Kontakten über den gesamten Zyklus hinweg, von der Erstellung bzw. dem Import über die Zielgruppenbestimmung und das Tracking bis hin zur Aktualisierung. Kontakte werden in der Datenbank in Form von Profilen mit den entsprechenden Informationen – Nachname, Vorname, Adressdaten, Abonnements, Sendungen etc. – gespeichert.

>[!NOTE]
>
>Profile sind auch über die Adobe Campaign Standard API verfügbar. Weiterführende Informationen finden Sie im [entsprechenden Handbuch](../../api/using/retrieving-profiles.md).

![](assets/marketing_history.png)

Bei der Erstellung von Kampagnen kann die Versandzielgruppe aus Profilen nach einfachen oder erweiterten Kriterien zusammengestellt werden. Technisch betrachtet ist ein Profil ein Eintrag in einer Datenbank, der alle zur Zielgruppenbestimmung, zur Qualifizierung und zum Tracking von Verhalten erforderlichen Informationen enthält.

Bei einem Profil kann es sich – je nach den in der Organisation verwendeten Bezeichnungen – um Kunden, Interessenten, Newsletter-Abonnenten, Empfänger, Benutzer etc. handeln. Unterschiedliche Typen von Profilen werden mit [Zielgruppendimensionen](../../automating/using/query.md#targeting-dimensions-and-resources) definiert.
