# InfoDisplay flygklubb
Ett projekt byggt med Lovable. Detta är den kompilerade versionen som inte kräver att man bygger projektet själv.

<img width="949" height="542" alt="image" src="https://github.com/user-attachments/assets/cc012b4e-278a-4cef-b325-0e16ef10a698" />

## Version 2.3 nyheter ##
- Korrigerar tidsvisning genom att läsa av tidszon från config-filen
- Möjliggör filtrerad inläsning av flygplan från myWebLog (tidigare enbart objekt med SE-registrering)

## Version 2.2 nyheter ##
- Uppdatering för myWebLog API version 5. Se myWebLogs dokumentation. Avkommentera V4 om du använder denna
- Korrigerat soltiderna så att de följer sommar/vintertid
- Möjlighet att visa variabel vindinfallsvinkel mot banan. Aktiveras med WIND_VARIATION_ENABLED i config.
- Om NOTAM-panelen används och det är fler NOTAM än vad som ryms i textrutan delas de upp i flera fönster som alternerar
- I övrigt buggfixar och lite kodstädning.
  
## Version 2.1 nyheter ##
- Möjlighet att ange antal uppdateringar av METAR/TAF. Då CheckWX inför begränsat antal anrop per dygn till max 200 kan man nu ange hur ofta data hämtas. Standardvärdena är TAF var 60 minut och METAR var 15 minut
- Konfigurerbart att hämta väder från en flygplats och NOTAM från en annan. Lämpligt för mindre flygplatser utan "eget väder"
- Om man enbart vill visa bokningar men inte METAR/TAF kan man inaktivera väderpanelen i config.php
- Allmänt småfix

## Version 2 nyheter ##
Denna version är ordentligt uppdaterad med flera efterfrågade funktioner:
- Valbart tema för dag/natt eller auto (växlar vid solnedgång)
- Välj mellan format 4:3, 16:9 eller stående 9:16
- I format 16:9 tillkommer en 3e panel "radar" med konfigurerbar visning av exempelvis flygradar eller windy
- Möjlighet att växla vy mellan flera olika sidor (karusell)
- Möjlighet att växla radarvy på huvudsidan (panelkarusell)
- Banriktning konfigurerbar visas i vindcirkeln
- Diverse förbättringar i avkodning av METAR, från CheckWX API v2
- NOTAM från AutoRouter, experimentell funktion

## Beskrivning
Detta är en webbaserad informationspanel för en flygklubb som hämtar bokningar från <a href="https://myweblog.se">klubbens myWebLog</a>, METAR/TAF för närmaste flygplats från <a href="https://checkwxapi.com">checkwx.com</a> och NOTAM från [Autorouter](https://www.autorouter.aero/). Alla tjänster kräver att man har API-tillgång. **Nycklar från myWebLog måste vara myweblog api v4 eller V5**. 

Informationspanelen är en webbsida med möjlighet till konfiguration. Den går att sätta upp på ett webhotell (testat) och säkert direkt på en lokal server såsom en Rbpi (ej testat). Lämpligt att sätta upp i kiosk-läge i klubbstugan. Data hämtas regelbundet från båda källor, METAR avkodas och visas grafiskt. Baserat på positionsangivelse visas soltider nederst på skärmen.

## Installation
- Ladda upp i ditt webbhotells public_html-mapp. Filerna måste ligga i roten (.../public_html/index.html respektive /api /assets). De flesta webhotell gör det enkelt att skapa en underdomän där man kan lägga filerna (exempelvis *infodisplay.flygklubb.nu*)
- Lägg till API-nycklar för myweblog (api v4 eller V5), checkwx och autorouter (valbart) i config.php
- Ange ICAO för närmaste flygplats samt koordinater (ex. 55.92) i config.php
- Konfigurera övriga parametrar enligt önskemål i config.php

### Parametrar i config.php
Se även kommentarer i filen.
- **Object filter**: Som standard läses bara flygplan med SE-registrering in från myWebLog. Om andra registreringar ska läsas in behöver det anges här. Formatet är REGISTRERING (exv. LN), BOKSTAVSOMFÅNG (bör alltid vara A-Z), ANTAL TECKEN (3 för svenska mfl, 5 för N-registring). I exemplet i koden anges norsk registrering LN-[A-Z]{3}
- **Display title**: skriv in vad som ska stå överst till vänster, till exempel flygklubbens namn.
- **Runway settings**: Ange banriktning i grader, till exempel 10 för bana 01. Detta ritar upp en bana i önskad riktning för att illustrera vindinfallsvinkeln. 
- **Display settings**: Ange om skärmen är 4:3 ("tjocktv"), 16:9 ("widescreen") eller stående 9:16. Vid formaten 16:9 och 9:16 läggs en tredje del av skärmen till som kan konfigureras att visa väderradar eller flygradar eller något annat. Ange i parametern RADAR_URL vad som ska visas här. Hemma kör vi den lokala FR24-mottagarens radarbild eller snarare tar1090.
- **Panel carousel**: Vill du visa växelvis flera tjänster på informationssidan lägger du till ytterligare URL:er här. [Windy har en embed-funktion](https://embed.windy.com/config/map) där du kan ta fram en lokal väderradar att lägga in. Flera adresser separeras med kommatecken. Det är bara tjänster utöver den du angav i RADAR_URL som du lägger till här.
- **Carousel settings**: Om du vill att det ska visas fler sidor på skärmen än bara flyginformationssidan kan du lägga till dem här. Carousel enabled behöver sättas till *true*. Ställ in intervall mellan byten i sekunder. Lägg till vilka sidor som ska hämtas (url:er kommaseparerade) i den ordning som de ska visas.
- **NOTAM Panel**: Aktivera (true) eller avaktivera (false) visning av NOTAM. Data hämtas för värdet i ICAO_CODE under Airport/Location settings.
- **WIND_VARIATION_ENABLED**: Utöver pilen som visar vindriktning visas även infallsvinkel för variabel vind, om detta värde finns med i METAR.

## Begränsningar
- Koden filtrerar flygplan med SE-registrering, om inte andra registreringar möjliggörs i config.
- Vid skolning med elev visas den som har gjort bokningen, inte elevens namn.

Boka & flyg! :-)
