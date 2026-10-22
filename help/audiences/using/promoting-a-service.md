---
title: Dienst bewerben
description: Mit Adobe Campaign können Sie einen Dienst bewerben und Ihre Kunden über Landingpages, E-Mails oder direkt auf Ihrer Website ansprechen.
audience: audiences
content-type: reference
topic-tags: managing-subscriptions
feature: Audiences
role: User
level: Intermediate
exl-id: c1f8770a-8b25-41db-aa52-828e181a563d
TQID: 'https://experienceleague.adobe.com/7WD3y15WK-NJeWZJFIv-crMu5UZ4m8V3KfYbamSY9WA'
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
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '196'
ht-degree: 100%
---
# Dienst bewerben{#promoting-a-service}

Es gibt verschiedene Möglichkeiten, um Abonnements für einen Dienst anzubieten. Zusätzlich können Sie Ihren Besuchern ermöglichen, ihre Abonnements zu verwalten.

Mit Campaign können Sie einen Dienst folgendermaßen bewerben:

* [Einfügen von Anmelde-Links für und Abmelde-Links von Diensten in E-Mails](../../designing/using/links.md#inserting-a-link)

* [Einfügen von Links auf einer Anmelde- oder Abmelde-Landingpage in E-Mails](../../designing/using/links.md). In diesem Fall muss der Dienst direkt in den Eigenschaften der zugehörigen Landingpages referenziert werden (siehe [Verknüpfen einer Landingpage mit einem Service](../../channels/using/configuring-landing-page.md#linking-a-landing-page-to-a-service)).

  >[!NOTE]
  >
  >Es ist auch wichtig, den Abonnierenden die Möglichkeit zu geben, sich abzumelden. Fügen Sie dazu einen Dienst <b>Abmelde-Link</b> in die Bestätigungs-E-Mail (definiert in den Eigenschaften des Dienstes) ein, die automatisch an die neuen Abonnierenden gesendet wird, sowie in zukünftige Newsletter-E-Mails.

* Durch Einbettung einer An- oder Abmelde-Landingpage in eine Webseite: Die Landingpage-URLs müssen verschlüsselte Parameter wie den zugeordneten Dienst und die Kennung des die Seite aufrufenden Profils enthalten. Diese Kennung kann in den Landingpage-Parametern definiert werden (siehe [Konfigurieren einer Landingpage](../../channels/using/configuring-landing-page.md)).
