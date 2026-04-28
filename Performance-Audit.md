# Performance Audit - Sjiek aan de Amstel

Ik ga een [Performance Audit](https://github.com/fdnd-task/performance-audit/blob/main/docs/INSTRUCTIONS.md#1-lighthouse-performance-test) test doen op de website van Sjiek aan de Amstel
____________________________________________

## 1. Lighthouse Performance test (mobiel)

<img width="897" height="694" alt="Scherm­afbeelding 2026-04-14 om 20 43 08" src="https://github.com/user-attachments/assets/85758e5a-9f17-4bd6-be15-640ffb49efba" />

<img width="891" height="664" alt="Scherm­afbeelding 2026-04-14 om 21 14 03" src="https://github.com/user-attachments/assets/e8e9e2f6-7acc-4b7f-8b76-7576209e8410" />



## Diagnostics (6) - Problemen

1. Image elements do not have explicit width and height - Afbeeldingen hebben geen vaste hoogte en breedte 
   > Geef een vaste breedte en hoogte voor de afbeeldingen zodat de pagina niet verschuift en alles gewoon netjes blijft staan. [meer info](https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools#images_without_dimensions)

2. Minify JavaScript - Minimaliseer JavaScript
   > Door JavaScript-bestanden kleiner te maken, worden ze minder groot en laden ze sneller. [meer info](https://developer.chrome.com/docs/lighthouse/performance/unminified-javascript?utm_source=lighthouse&utm_medium=devtools&hl=nl)

3. Reduce unused CSS - Verminder ongebruikte CSS
   > Verwijder CSS die niet wordt gebruikt en laad de styling die je pas later nodig hebt wat later in, zodat er minder data wordt gebruikt en de pagina sneller laadt. [meer info](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules?utm_source=lighthouse&utm_medium=devtools&hl=nl)

4. Reduce unused JavaScript - Verminder ongebruikte JS
   > Gebruik minder JavaScript die je niet nodig hebt en laad scripts pas als ze echt nodig zijn, zodat de website minder data gebruikt en sneller werkt. [meer info](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript?utm_source=lighthouse&utm_medium=devtools&hl=nl)

5. Avoid enormous network payloads - Vermijd enorme netwerkbelastingen.
   > Als een website veel data gebruikt, kost dat mensen meer geld en duurt het ook langer voordat de pagina klaar is met laden. [meer info](https://developer.chrome.com/docs/lighthouse/performance/total-byte-weight?utm_source=lighthouse&utm_medium=devtools&hl=nl)

6. Avoid long main-thread tasks - Vermijd taken die lang op de hoofdthread draaien.
   > Laat zien welke taken het langst duren op de hoofdtaak van de computer, zodat je kunt zien wat de website traag maakt en invoer vertraagt. [meer info](https://web.dev/articles/optimize-long-tasks?utm_source=lighthouse&utm_medium=devtools)



## Passed audits (15) - Goede uitkomsten

* Document request latency - Documentverzoek latentie
* Optimize DOM size - Optimaliseer DOM-grootte
* Duplicated JavaScript - Gedupliceerde JavaScript
* INP breakdown - INP-uitsplitsing
* LCP request discovery - LCP-verzoekontdekking
* Legacy JavaScript - Verouderde JavaScript
* Modern HTTP - Moderne HTTP
* Render blocking requests - Render-blokkerende verzoeken
* Optimize viewport for mobile - Optimaliseer viewport voor mobiel
* Minify CSS - Minimaliseer CSS
* User Timing marks and measures - Gebruikstiming markeringen en metingen
* JavaScript execution time - JavaScript uitvoeringstijd
* Minimizes main-thread work - Minimaliseert werk op de hoofdthread
* Avoid non-composited animations - Vermijd niet-samengestelde animaties
* Page didn't prevent back/forward cache restoration - Pagina verhinderde herstel van voor-/achteruitcache niet



## 1. Lighthouse Performance test (desktop)

<img width="897" height="684" alt="Scherm­afbeelding 2026-04-14 om 22 13 33" src="https://github.com/user-attachments/assets/e0f996c8-b144-4013-8af0-63ba92cc1ccf" />

<img width="893" height="362" alt="Scherm­afbeelding 2026-04-14 om 22 14 31" src="https://github.com/user-attachments/assets/af2bf8aa-caa5-47ea-a2ea-a8b3f2028a08" />



## Diagnostics verschillen mobiel en desktop

Er is echt amper verschil tussen de problemen. De enige twee kleine verschillen zijn bij 

* Avoid enormous network payloads

  > Desktop - total size desktop > 12,261 KIB

  > Mobiel - total size mobiel > 7,724 KIB 

* Avoid long main-thread tasks

  > Desktop - 1 long task found

  > Mobiel - 2 long task found 


## 2. [PageSpeed Insights](https://pagespeed.web.dev/)

### Mobiel

<img width="857" height="665" alt="Scherm­afbeelding 2026-04-14 om 22 46 53" src="https://github.com/user-attachments/assets/88c235a2-7ba9-4f67-8d53-474b2ec98bb1" />

### Verschil lighthouse en pagespeed (mobiel)

Er is een verschil van 17% tussen de twee testen. Het grootste verschil wat ik gelijk zie is dat bij de lighthouse test de 'Total Blocking Time' en 'Speed Index' groen is en de rest oranje of rood en dat het nu bij de pagespeed test juist andersom is. De twee zijn rood en oranje en de andere drie delen zijn groen. Bij deze test zie ik ook dat vooral JavaScript ervoor zorgt dat de pagina een niet snelt laadt.

### Desktop

<img width="857" height="665" alt="Scherm­afbeelding 2026-04-14 om 23 08 38" src="https://github.com/user-attachments/assets/2f0092ff-564f-4215-9509-a12270599aa5" />

### Verschil lighthouse en pagespeed (desktop)

Er is een verschil van 21% tussen de twee testen. Net zoals bij mobiel zijn de 'Total Blocking Time' en 'Speed Index' niet goed. BIj Total Blocking Time is het zelfs van 0s naar 1.140 ms gegaan, ik denk ook dat dit een grote rol speelt dat het percentage 21% minder is. Daarnaast is het net zoals bij mobiel dat javascript er voor zorgt dat de website langere tijd nodig heeft om te laden.

## Chrome User Experience Report ([Crux](https://developer.chrome.com/docs/crux?hl=nl))

Bij de test van mobiel kon je ook de Chrome User Experience Report zien. Hij is niet geslaagd, dat kom doordat de Interaction to Next Paint (INP) niet voldoet aan de goede resultaten. Hij moet namelijk onder de 200ms zijn en hij is 202ms waardoor hij nu _needs improvement_ is inplaats van _good_.

<img width="992" height="528" alt="Scherm­afbeelding 2026-04-14 om 23 37 53" src="https://github.com/user-attachments/assets/af3bc181-af47-4481-954c-4a119bd7b67d" />

<img width="929" height="223" alt="Scherm­afbeelding 2026-04-14 om 23 46 22" src="https://github.com/user-attachments/assets/58965133-e1fb-4b64-9b53-f676f60dc03d" />

https://web.dev/articles/vitals - [LCP](https://web.dev/articles/lcp) - [INP](https://web.dev/articles/inp) - [CLS](https://web.dev/articles/cls)

## 3. Waterfall [WebPageTest](https://www.webpagetest.org/)

<img width="1200" height="1000" alt="waterfall-sjiek" src="https://github.com/user-attachments/assets/3882bd09-39af-4fd0-bf2f-66c7564bac54" />

### Bevindingen

Ik vind het nog lastig om te de performance problemen te verklaren ook, maar wat mij gelijk opvalt is javascript een groot deel is dat de website sloom laadt, omdat ze veel secondes nodig hebben om te laden.

Plaatjes kunnen wel tegelijk ingeladen worden (paarse blokjes) en andere dingen zijn vaak afhankelijk van elkaar wat er ingeladen wordt. De fonts (blauwe blokjes) kunnen zoals je ziet soms wel tegelijk met wat ander ingeladen worden.

