---
title: Indikatorberechnung
description: Hier erhalten Sie Informationen über die Ergebnisse Ihrer Berichte mit einer Liste mit Metrik-Formeln.
audience: reporting
content-type: reference
topic-tags: about-reporting
feature: Reporting
role: Leader
level: Intermediate
exl-id: 47cc11d7-89e8-4d1c-9638-5f66a53cef7e
TQID: 'https://experienceleague.adobe.com/QgkQth22239fJIEoh5DWlTkx9ptFo7DpziHH0hLRt-U'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: bb37e2bfbc52de1b0cc03f0f8e03985caff5e5b0
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 100%
---
# Indikatorberechnung{#indicator-calculation}

>[!NOTE]
>
>Um große Volumen und Echtzeitanalysen besser verarbeiten und verwalten zu können, legt die dynamische Berichterstellung für die Zählung unterschiedlicher Werte approximierte Aggregationen zugrunde. Approximierte Aggregationen halten die Speichernutzung in Grenzen und sind häufig schneller als die Berechnung exakter Werte.

In den Tabellen unten finden Sie nach Versandtyp geordnet die Liste der Indikatoren, die in Berichten verwendet werden, sowie ihre Berechnungsformeln.

## E-Mail-Versand {#email-delivery}

<table> 
 <thead> 
  <tr> 
   <th> <strong>Titel</strong> <br /> </th> 
   <th> <strong>Feldname</strong> <br /> </th> 
   <th> <strong>Formel zur Indikatorberechnung</strong> <br /> </th> 
   <th> <strong>Erklärung</strong><br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Konto deaktiviert<br /> </td> 
   <td> @disabled<br /> </td> 
   <td> count(@failureReason=4)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Auf Blockierungsliste<br /> </td> 
   <td> @blacklisted<br /> </td> 
   <td> count(@failureReason=8, @failureType=2)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Blockierungslistenrate<br /> </td> 
   <td> @rateBlacklisted<br /> </td> 
   <td> @blacklisted/@sent<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert auf der Anzahl der gesendeten Nachrichten (Zugestellt + Bounces).<br /> </td> 
  </tr> 
  <tr> 
   <td> Bounces + Fehler<br /> </td> 
   <td> @bounces<br /> </td> 
   <td> count(@status=2)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Bounce- + Fehlerrate<br /> </td> 
   <td> @rateBounces<br /> </td> 
   <td> @bounces/@sent<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Klicks<br /> </td> 
   <td> @clicks<br /> </td> 
   <td> count(@trackingUrlType=1 oder 10 oder 11)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Durchklickrate<br /> </td> 
   <td> @clickthrough<br /> </td> 
   <td> @uniqueclicks/@delivered<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert nur auf der Anzahl der zugestellten Nachrichten.<br /> </td> 
  </tr> 
  <tr> 
   <td> Zugestellt<br /> </td> 
   <td> @delivered<br /> </td> 
   <td> count(@status=1)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Zustellrate<br /> </td> 
   <td> @rateDelivered<br /> </td> 
   <td> @delivered/@sent<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert auf der Anzahl der gesendeten Nachrichten (Zugestellt + Bounces).<br /> </td> 
  </tr> 
  <tr> 
   <td> Hardbounces<br /> </td> 
   <td> @hardBounces<br /> </td> 
   <td> count(@failureType=2 AND @failureReason=8)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Hardbounce-Rate<br /> </td> 
   <td> @rateHardBounces<br /> </td> 
   <td> @hardBounces/@sent<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert auf der Anzahl der gesendeten Nachrichten (Zugestellt + Bounces).<br /> </td> 
  </tr> 
  <tr> 
   <td> Ungültige Domain<br /> </td> 
   <td> @invalidDomain<br /> </td> 
   <td> count(@failureReason=2)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Postfach voll<br /> </td> 
   <td> @mailBoxFull<br /> </td> 
   <td> count(@failureReason=5)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Mirrorseite<br /> </td> 
   <td> @mirrorPage<br /> </td> 
   <td> count(@trackingUrlType=6)<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert nur auf der Anzahl der zugestellten Nachrichten.<br /> </td> 
  </tr> 
  <tr> 
   <td> Mirrorseitenrate<br /> </td> 
   <td> @rateMirrorPage<br /> </td> 
   <td> @mirrorPage/@delivered<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Nicht angemeldet<br /> </td> 
   <td> @notConnected<br /> </td> 
   <td> count(@failureReason=6)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Öffnungen<br /> </td> 
   <td> @uniqueOpens<br /> </td> 
   <td> count(@trackingUrlType=2 + unique(@trackingUrlType=1,2,3,6,10,11) - unique(@trackingUrlType=2))<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Öffnungsrate<br /> </td> 
   <td> @rateOpens<br /> </td> 
   <td> @opens/@delivered<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert nur auf der Anzahl der zugestellten Nachrichten.<br /> </td> 
  </tr> 
  <tr> 
   <td> Quarantäne<br /> </td> 
   <td> @quarantine<br /> </td> 
   <td> isQuarantine=true<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Quarantänerate<br /> </td> 
   <td> @rateQuarantine<br /> </td> 
   <td> @quarantine/@sent<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert auf der Anzahl der gesendeten Nachrichten (Zugestellt + Bounces).<br /> </td> 
  </tr>
  <tr> 
   <td> Zurückgewiesen<br /> </td> 
   <td> @rejected<br /> </td> 
   <td> count(@failureReason=20, @failureType=2)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Zurückweisungsrate<br /> </td> 
   <td> @rateRejected<br /> </td> 
   <td> @rejected/@sent<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert auf der Anzahl der gesendeten Nachrichten (Zugestellt + Bounces).<br /> </td> 
  </tr> 
  <tr> 
   <td> Verarbeitet/gesendet<br /> </td> 
   <td> @sent<br /> </td> 
   <td> @delivered + @bounces<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Softbounces<br /> </td> 
   <td> @softBounces<br /> </td> 
   <td> count(@failureType=1)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Softbounce-Rate<br /> </td> 
   <td> @rateSoftBounces<br /> </td> 
   <td> @softBounces/@sent<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert auf der Anzahl der gesendeten Nachrichten (Zugestellt + Bounces).<br /> </td> 
  </tr> 
  <tr> 
   <td> Einzelklicks<br /> </td> 
   <td> @uniqueclicks<br /> </td> 
   <td> Einzelklicks werden anhand von ThetaSketch-Konzepten berechnet. Weiterführende Informationen hierzu finden Sie in diesem <a href="https://experienceleague.adobe.com/docs/campaign-standard/using/reporting/about-reporting/troubleshooting.html?lang=de#unique-open-clicks-no-match">Beispiel</a>.<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Einzelöffnungen<br /> </td> 
   <td> @uniqueopens<br /> </td> 
   <td> unique(@trackingUrlType=1,2,3,6,10,11)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Unerreichbar <br /> </td> 
   <td> @unreachable<br /> </td> 
   <td> count(@failureReason=3)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Abgemeldet<br /> </td> 
   <td> @unsubscribes<br /> </td> 
   <td> count(@trackingUrlType=3)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Abmelderate<br /> </td> 
   <td> @rateUnsubscribes<br /> </td> 
   <td> @unsubscribes/@delivered<br /> </td> 
   <td> Der Denominator für die Berechnung der Rate basiert nur auf der Anzahl der zugestellten Nachrichten.<br /> </td> 
  </tr> 
  <tr> 
   <td> Unbekannter Nutzer<br /> </td> 
   <td> @unknownUser<br /> </td> 
   <td> count(@failureReason=1)<br /> </td> 
   <td> </td> 
  </tr> 
 </tbody> 
</table>

## Push-Benachrichtigungsversand {#push-notification-delivery}

<table> 
 <thead> 
  <tr> 
   <th> <strong>Titel</strong> <br /> </th> 
   <th> <strong>Feldname</strong> <br /> </th> 
   <th> <strong>Formel zur Indikatorberechnung</strong> <br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Verarbeitet/gesendet<br /> </td> 
   <td> @sent<br /> </td> 
   <td> @count(status=sent)<br /> </td> 
  </tr> 
  <tr> 
   <td> Zugestellt<br /> </td> 
   <td> @delivered<br /> </td> 
   <td> @count(status=delivered)<br /> </td> 
  </tr> 
  <tr> 
   <td> Zustellrate<br /> </td> 
   <td> @rateDelivered<br /> </td> 
   <td> (@delivered/@sent)*100<br /> </td> 
  </tr> 
  <tr> 
   <td> Bounce- + Fehlerrate<br /> </td> 
   <td> @rateBounces<br /> </td> 
   <td> (@delivered/@sent)*100<br /> </td> 
  </tr> 
  <tr> 
   <td> Öffnungen<br /> </td> 
   <td> @opens<br /> </td> 
   <td> @count(status=open)<br /> </td> 
  </tr> 
  <tr> 
   <td> Öffnungsrate<br /> </td> 
   <td> @rateOpens<br /> </td> 
   <td> (@opens/@delivered)*100<br /> </td> 
  </tr> 
  <tr> 
   <td> Einzelöffnungen<br /> </td> 
   <td> @uniqueopens<br /> </td> 
   <td> Einzelöffnungen werden anhand von ThetaSketch-Konzepten von einzelnen Empfänger-IDs berechnet. Weiterführende Informationen hierzu finden Sie in diesem <a href="https://experienceleague.adobe.com/docs/campaign-standard/using/reporting/about-reporting/troubleshooting.html?lang=de#unique-open-clicks-no-match">Beispiel</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> Impressions<br /> </td> 
   <td> @impressions<br /> </td> 
   <td> @count(status=delivered)<br /> </td> 
  </tr> 
  <tr> 
   <td> Einzel-Impressions<br /> </td> 
   <td> @uniqueimpressions<br /> </td> 
   <td> @unique(@count(status=view))<br /> </td> 
  </tr> 
  <tr> 
   <td> Klicks<br /> </td> 
   <td> @clicks<br /> </td> 
   <td> @count(status=interact)<br /> </td> 
  </tr> 
  <tr> 
   <td> Einzelklicks<br /> </td> 
   <td> @uniqueclicks<br /> </td> 
   <td> Einzelklicks werden anhand von ThetaSketch-Konzepten berechnet. Weiterführende Informationen hierzu finden Sie in diesem <a href="https://experienceleague.adobe.com/docs/campaign-standard/using/reporting/about-reporting/troubleshooting.html?lang=de#unique-open-clicks-no-match">Beispiel</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> Durchklickrate<br /> </td> 
   <td> @clickthrough<br /> </td> 
   <td> (@interact/@delivered)*100<br /> </td> 
  </tr> 
 </tbody> 
</table>

## In-App-Versand {#in-app-delivery}

<table> 
 <thead> 
  <tr> 
   <th> <strong>Titel</strong> <br /> </th> 
   <th> <strong>Feldname</strong> <br /> </th> 
   <th> <strong>Formel zur Indikatorberechnung</strong> <br /> </th> 
   <th> <strong>Erklärung</strong><br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Verarbeitet/gesendet<br /> </td> 
   <td> @sent<br /> </td> 
   <td> @count(status=sent)<br /> </td> 
   <td> sent=delivered<br /> </td> 
  </tr> 
  <tr> 
   <td> Zugestellt<br /> </td> 
   <td> @delivered<br /> </td> 
   <td> @count(status=delivered)<br /> </td> 
   <td> delivered=sent<br /> </td> 
  </tr> 
  <tr> 
   <td> Impressions<br /> </td> 
   <td> @impressions<br /> </td> 
   <td> @count(status=view) oder @count(status=button 1 click + button 2 click + dismissals)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Einzel-Impressions<br /> </td> 
   <td> @uniqueimpressions<br /> </td> 
   <td> @unique(@count(status=view))<br /> </td> 
   <td> Für die Vorlage<span class="uicontrol">Nutzer der Zielgruppe auf der Basis ihres Campaign-Profils (inAppProfile)</span> ist Benutzerin bzw. Benutzer = Empfänger-ID.<br /> Für die Vorlagen <span class="uicontrol">Alle Nutzer einer App auswählen (inAppBroadcast)</span> und <span class="uicontrol">Benutzende auf der Basis ihres mobilen Profils ansprechen (inApp)</span> ist Benutzerin bzw. Benutzer = MC-ID oder eine andere Kennung, die eine eindeutige Kombination aus Benutzerin bzw. Benutzer, App und Gerät darstellt.<br /> </td> 
  </tr> 
  <tr> 
   <td> In-App-Klicks <br /> </td> 
   <td> @inappclicks<br /> </td> 
   <td> @count (status=click)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> In-App-Einzelklicks<br /> </td> 
   <td> @uniqueinapp<br /> </td> 
   <td> @unique(@count (status=clicks))<br /> </td> 
   <td> Für die Vorlage <span class="uicontrol">Nutzer der Zielgruppe auf der Basis ihres Campaign-Profils (inAppProfile)</span> ist Benutzerin bzw. Benutzer = Empfänger-ID.<br /> Für die Vorlagen <span class="uicontrol">Alle Nutzer einer App auswählen (inAppBroadcast)</span> und <span class="uicontrol">Benutzende auf der Basis ihres mobilen Profils ansprechen (inApp)</span> ist Benutzerin bzw. Benutzer = MC-ID oder eine andere Kennung, die eine eindeutige Kombination aus Benutzerin bzw. Benutzer, App und Gerät darstellt.<br /> </td> 
  </tr> 
  <tr> 
   <td> In-App-Klickrate<br /> </td> 
   <td> @inappclickthrough<br /> </td> 
   <td> Gesamtklicks auf Schaltfläche 1 oder Schaltfläche 2/Gesamtzahl der Impressions * 100<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> In-App-Abweisung<br /> </td> 
   <td> @dismissal<br /> </td> 
   <td> @count (status=close)<br /> </td> 
   <td> </td> 
  </tr> 
  <tr> 
   <td> Einzelne In-App-Abweisungen<br /> </td> 
   <td> @uniquedismissal<br /> </td> 
   <td> @unique(@count (status=close))<br /> </td> 
   <td> Für die Vorlage <span class="uicontrol">Nutzer der Zielgruppe auf der Basis ihres Campaign-Profils (inAppProfile)</span> ist Benutzerin bzw. Benutzer = Empfänger-ID.<br /> Für die Vorlagen <span class="uicontrol">Alle Nutzer einer App auswählen (inAppBroadcast)</span> und <span class="uicontrol">Benutzende auf der Basis ihres mobilen Profils ansprechen (inApp)</span> ist Benutzerin bzw. Benutzer = MC-ID oder eine andere Kennung, die eine eindeutige Kombination aus Benutzerin bzw. Benutzer, App und Gerät darstellt.<br /> </td> 
  </tr> 
  <tr> 
   <td> In-App-Abweisungsrate<br /> </td> 
   <td> @dismissalrate<br /> </td> 
   <td> Gesamtzahl der Schließungen/Gesamt-Impressions * 100<br /> </td> 
   <td> </td> 
  </tr> 
 </tbody> 
</table>
