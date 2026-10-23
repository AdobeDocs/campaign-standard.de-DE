---
title: Erste Schritte mit Transaktionsnachrichten
description: Machen Sie sich mit der Funktionsweise von Transaktionsnachrichten vertraut und lernen Sie die wichtigsten Schritte für die Einrichtung einer Transaktionsnachricht in Adobe Campaign Standard kennen.
audience: channels
content-type: reference
topic-tags: transactional-messaging
context-tags:
feature: Transactional Messaging
role: User
level: Beginner
exl-id: 49fba1af-3c99-45b7-bcbb-b9b9678eedcd
TQID: 'https://experienceleague.adobe.com/vveKWyxi6u44BmNqzEVeMwPvtvP8uWhAI-4UMD2CnVU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: f5407121-8933-4ac3-8e06-a9b692a4e88a
    internal-label: Campaign Standard
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '996'
ht-degree: 100%
---
# Erste Schritte mit Transaktionsnachrichten {#getting-started-with-transactional-messaging}

Bei einer Transaktionsnachricht handelt es sich um eine individuell zugeschnittene, eindeutige Mitteilung, die beispielsweise über eine Website in Echtzeit übermittelt wird. Sie wird erwartet, weil sie wichtige Informationen enthält, die der Empfänger überprüfen oder bestätigen möchte.

* **Wann wird diese Nachricht gesendet?** Da diese Nachricht wichtige Informationen enthält, erwartet die Benutzerin bzw. der Benutzer, dass sie in Echtzeit gesendet wird. Folglich muss die Verzögerung zwischen der Auslösung des Ereignisses und dem Eintreffen der Nachricht sehr kurz sein.

* **Warum ist das wichtig?** Im Allgemeinen hat eine Transaktionsnachricht hohe Öffnungsraten. Sie sollte daher sorgfältig gestaltet werden, da sie einen starken Einfluss auf das Kundenverhalten und die Kundenbeziehung im Allgemeinen haben kann.

* **Beispiel:** Es kann sich um eine Begrüßungsnachricht nach der Erstellung eines Kontos, eine Bestätigung, dass eine Bestellung versandt wurde, eine Rechnung, eine Nachricht zur Bestätigung einer Passwortänderung oder eine Benachrichtigung nach dem Besuch einer Website durch eine Kundin bzw. einen Kunden handeln.

In Adobe Campaign empfängt die entsprechende Funktion Ereignisse von einem Informationssystem, auf die sie mit personalisierten Transaktionsnachrichten reagiert.

Transaktionsnachrichten können je nach Ihren Optionen per E-Mail, SMS oder [Push-Benachrichtigung](../../channels/using/transactional-push-notifications.md) versendet werden. Prüfen Sie diesbezüglich Ihren Lizenzvertrag.

>[!NOTE]
>
>In Adobe Campaign hat die Verarbeitung von Transaktionsnachrichten Priorität vor allen anderen Sendungen.

<!--Guidelines to implement transactional messaging capabilities in your website are detailed in [this section](../../api/using/managing-transactional-messages.md).-->

Bevor Sie mit Transaktionsnachrichten beginnen, sollten Sie die entsprechenden [Best Practices und Einschränkungen](../../channels/using/transactional-messaging-limitations.md) lesen.

## Funktionsweise von Transaktionsnachrichten {#transactional-messaging-operating-principle}

Der gesamte Prozess der Transaktionsnachrichten kann wie folgt beschrieben werden:

![](assets/message-center-process.png)

Angenommen, Sie sind eine Firma mit einer Website, auf der Ihre Kunden Produkte kaufen können.

Mit Adobe Campaign können Sie eine Benachrichtigungs-E-Mail an Kunden senden, die ihrem Warenkorb Produkte hinzugefügt haben. Wenn ein Kunde Ihre Website verlässt, ohne seine Einkäufe zu tätigen (externes Ereignis, das ein Campaign-Ereignis auslöst), wird automatisch eine Warenkorbabbruchs-E-Mail an ihn gesendet (Versand einer Transaktionsnachricht).

Die wichtigsten Schritte für die Einrichtung sind nachfolgend in [diesem Abschnitt](#key-steps) beschrieben.

## Transaktionsnachrichtentypen {#transactional-message-types}

In Adobe Campaign sind zwei Arten von Transaktionsnachrichten verfügbar.

**Ereignis-Transaktionsnachrichten** beziehen sich auf Daten, die im Ereignis selbst enthalten sind. Für diese Nachrichten gilt:
* Sie enthalten keine Profilinformationen und können daher keine Abmelde-Links enthalten.
* Sie sind nicht mit Ermüdungsregeln kompatibel (auch nicht im Falle einer Anreicherung mit Profilen).
* Die Zielgruppe des Versands wird durch die Daten definiert, die im Ereignis selbst enthalten sind.

Möglicherweise möchten Sie eine Ereignis-Transaktionsnachricht an einen Kunden senden, der zum Beispiel ein vergessenes Passwort abrufen oder eine Bestellung bestätigen muss. Sie möchten nicht, dass Ihr Empfänger sich von dieser Art von Mitteilungen abmeldet, und diese Benachrichtigung sollte nicht im Rahmen einer Ermüdungsregel zum Zähler der Marketing-Meldungen hinzugefügt werden.

**Profil-Transaktionsnachrichten** beziehen sich auf Profile in der Marketing-Datenbank von Campaign. Mit dieser Art von Nachrichten können Sie:
* die in der Adobe Campaign-Datenbank enthaltenen Daten nutzen.
* Ihre Nachricht mit Profilinformationen personalisieren, indem Sie der Ereigniskonfiguration eine [Anreicherung](../../channels/using/configuring-transactional-event.md#enriching-the-transactional-message-content) hinzufügen.
* [Marketing-Typologieregeln](../../sending/using/managing-typology-rules.md) oder [Ermüdungsregeln](../../sending/using/fatigue-rules.md) anwenden.
* einen Abmelde-Link in die Nachricht einfügen
* die Transaktionsnachrichten zur allgemeinen Versandberichterstattung hinzufügen
* die Transaktionsnachrichten für die Customer Journey nutzen

Beispielsweise können Sie diese Art von Nachrichten verwenden, wenn Sie Ihre Kunden kontaktieren, nachdem sie ihren Warenkorb auf Ihrer Website verlassen haben, um sie zu ermutigen, mit ihrem Kauf fortzufahren. Auf diese Weise können Sie Ihre Nachricht einfacher personalisieren, indem Sie direkt auf alle Informationen aus Ihrer Profildatenbank zugreifen, Marketing-Regeln anwenden und diese Nachricht in die globale Customer Journey und Berichte einbinden, um einen besseren Überblick über Ihr Kundenverhalten zu erhalten.

Der Nachrichtentyp wird bei der Konfiguration des Ereignisses definiert, das eine Transaktionsnachricht auslösen soll. Weitere Informationen finden Sie in den Abschnitten zur Konfiguration [ereignisbasierter Transaktionsnachrichten](../../channels/using/configuring-transactional-event.md#event-based-transactional-messages) und [profilbasierter Transaktionsnachrichten](../../channels/using/configuring-transactional-event.md#profile-based-transactional-messages).

## Die wichtigsten Schritte {#key-steps}

Die wichtigsten Schritte beim Erstellen und Verwalten personalisierter Transaktionsnachrichten in Adobe Campaign sind im folgenden Schema zusammengefasst.

![](assets/message-center-overview.png)

Jeder dieser Schritte wird im Folgenden näher erläutert.

>[!IMPORTANT]
>
>Nur Benutzer mit der Rolle [Administration](../../administration/using/users-management.md#functional-administrators) können Transaktionsereignisse konfigurieren und auf Transaktionsnachrichten zugreifen.

### Schritt 1: Ereigniskonfiguration erstellen und veröffentlichen {#create-event-configuration}

<!--<img src="assets/do-not-localize/icon_config.svg" width="60px">-->

| Erstellen eines Ereignisses | Benutzer | Aktion | Ergebnis |
| --- |--- |--- |--- |
| <img src="assets/do-not-localize/icon_config.svg" width="60px"> | Dieser Schritt muss von einem Administrator durchgeführt werden, der [Administratorrechte](../../administration/using/users-management.md#functional-administrators) besitzt. | Konfigurieren Sie ein Ereignis mit dem Namen „Warenkorbabbruch“ und veröffentlichen Sie diese Ereigniskonfiguration. | Die von Ihrem Website-Entwickler verwendete API wird bereitgestellt und eine Transaktionsnachricht automatisch erstellt. |

Das Erstellen und Veröffentlichen eines Ereignisses wird in den Abschnitten [Transaktionsereignisse konfigurieren](../../channels/using/configuring-transactional-event.md) und [Transaktionsereignisse veröffentlichen](../../channels/using/publishing-transactional-event.md) beschrieben.

### Schritt 2: Transaktionsnachricht bearbeiten und veröffentlichen {#create-transactional-message}

<!--<img src="assets/do-not-localize/icon_notification.svg" width="40px">-->

| Bearbeiten der Nachricht | Benutzer | Aktion | Ergebnis |
| --- |--- |--- |--- |
| <img src="assets/do-not-localize/icon_notification.svg" width="40px"> | Dieser Schritt kann von einem Marketing-Benutzer durchgeführt werden, der [Administratorrechte](../../administration/using/users-management.md#functional-administrators) besitzt. | Bearbeiten und personalisieren Sie die Transaktionsnachricht, testen Sie sie und veröffentlichen Sie sie dann. | Die Transaktionsnachricht ist dann versandfertig. |

Weitere Informationen zum Bearbeiten und Veröffentlichen einer Transaktionsnachricht finden Sie unter [Transaktionsnachrichten bearbeiten](../../channels/using/editing-transactional-message.md) und [Lebenszyklus von Transaktionsnachrichten](../../channels/using/publishing-transactional-message.md).

### Schritt 3: Ereignisaktivierung integrieren {#integrate-event-trigger}

<!--<img src="assets/do-not-localize/icon_api.svg" width="55px">-->

Nach der Erstellung eines Ereignisses muss die Auslösung dieses Ereignisses in Ihre Webseite integriert werden.<!--In this example, you want a "Cart abandonment" event to be triggered whenever one of your clients leaves your website before purchasing the products in their cart.--> Zu diesem Zweck muss die Web-Entwicklerin bzw. der Web-Entwickler Ihrer Website die **Adobe Campaign Standard-REST-API verwenden**.

| Implementieren des Auslösers | Benutzer | Aktion | Ergebnis |
| --- |--- |--- |--- |
| <img src="assets/do-not-localize/icon_api.svg" width="55px"> | Dieser Schritt wird vom Entwickler Ihrer Website ausgeführt. | Verwenden Sie die REST-Transaktionsnachrichten-API, um das Ereignis in Ihre Website zu integrieren. | Das Ereignis wird ausgelöst, wenn ein Kunde seinen Warenkorb abbricht. |

Weitere Informationen zur Verwendung der Campaign REST-API zum Verwalten von Transaktionsnachrichten finden Sie in der [REST-API-Dokumentation](../../api/using/managing-transactional-messages.md).

### Schritt 4: Nachrichtenversand {#message-delivery}

<!--<img src="assets/do-not-localize/icon_channels.svg" width="60px">-->

Sobald alle oben genannten Schritte ausgeführt wurden, kann die Nachricht versendet werden.

| Versenden der Nachricht | Benutzer | Aktion | Ergebnis |
| --- |--- |--- |--- |
| <img src="assets/do-not-localize/icon_channels.svg" width="60px"> | Dieser Schritt wird von den Kunden ausgeführt, die Ihre Website besuchen. | Sobald ein Benutzer oder eine Benutzerin die Website verlässt, ohne die Produkte in seinem/ihrem Warenkorb zu bestellen, wird das entsprechende Campaign-Ereignis ausgelöst. | Der Benutzer erhält automatisch eine Benachrichtigungs-E-Mail. |

## Verwandte Themen

* [Wichtigste Schritte im Nachrichtenversand](../../channels/using/key-steps-to-send-a-message.md)
* [Erste Schritte mit Kommunikationskanälen](../../channels/using/get-started-communication-channels.md)
* [Transaktions-Push-Benachrichtigung](../../channels/using/transactional-push-notifications.md)
* [Folgenachrichten](../../channels/using/follow-up-messages.md)
