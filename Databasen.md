## Angående tolkningsdatabasen
Databasen och relationerna är inte strikta eller tvingande utan ger bara ett ramverk för hur hydrogeologiska förhållanden __kan__ beskrivas. Avsikten är att tolkningsmodellen ska användas för att beskriva ett specifikt grundvattenmagasin, till skillnad från beskrivning av grundvattenförhållanden inom någon särskild yta. 

![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/ER_diagram.png)

## Konceptuell modell
De centrala delarna i tolkningsdatabasen kan sägas motsvara ramverket för en konceptuell modell:
Grundvattenmagasin, tillrinningsområden och grundattendelare.  

### Grundvattenmagasin
>"En avgränsad del av en eller flera akviferer med en sammanhängande mättad zon."

>(Akvifer = "Geologisk formation som har tillräcklig vattengenomsläpplighet för att avge vatten i användbara mängder för konsumtion")

Följande magasinstyper och -delar kan anges (se zz_gvmag)

  * **huvudmagasinet** (zz_gvmag:typ='huvudmag') - Det grundvattenmagasin som tolkningsdatabasen avser beskriva
  * **magasin i jordlager** (zz_gvmag:typ='jordlager') - Något annat grundvattenmagasin i jordlager som _inte_ är huvudmagasinet.
  * **magasin i jordlager som överlagrar något annat magasin** (zz_gvmag:typ='överlagrande magasin') - Grundvattenmagasin i jordlager som _inte_ är huvudmagasinet och som _överlagrar_ något annat magasin (används ofta för att beskriva markera områden inom vilka en övre grundvattenyta har observerats)
  * **magasin i ytliga jordlager** (zz_gvmag:typ='ytliga jordlager') - Grundvattenmagasin i ytliga jordlager som _inte_ är huvudmagasinet
  * **magasin i berggrunden** (zz_gvmag:typ='berg') - Något grundvattenmagasin i berggrund
  * **annat magasin** (zz_gvmag:typ='annat') - Något vattenmagasin som av något skäl inte passar in i övriga kategorier (kan vara en sjö, ett vattendrag eller ett grundvattenmagasin i jord eller berg)
  * **ospecificerat** (zz_gvmag:typ='ospec') - Ospecificerat magasin
  * **centrala delarna av huvudmagasinet** (zz_gvmag:'centralt') - Detta är egentligen __inte__ ett separat magasin. Men som bekant är det inte enkelt att göra distinktionen mellan vad som är olika magasin och vad som är olika delar av magasin. Denna klass finns därför i databasen för att möjliggöra avgränsning av särskilt genomsläppliga eller på annat sätt särskilt viktiga centrala delar av huvudmagasinet. Kan t.ex. användas för att markera de delar av huvudmagasinet där huvuddelen av vattentransporten och -uttaget för vattenförsörjningen sker (eller kan göras).

### Tillrinningsområden
>Tillrinningsområdet till ett grundvattenmagasin är det område eller de områden varifrån vatten kan rinna mot och tillföras magasinet.

Kategorierna A, B och C kan anges (se zz_tillromr) och motsvarar begreppen primärt, sekundärt och tertiärt tillrinningsområde som används inom SGU grundvattenkartering:

 * **Typ A** (zz_tillromr:'a') är den del eller de delar av tillrinningsområdet där grundvattenmagasinet går i dagen och där hela eller den helt dominerande delen av den effektiva nederbörden tillförs grundvattenmagasinet.
 * **Typ B** (zz_tillromr:'b') är den del eller de delar av tillrinningsområdet där grundvattenmagasinet inte går i dagen och varifrån hela eller den helt dominerande delen av den effektiva nederbörden bedöms tillföras magasinet.
 * **Typ C** (zz_tillromr:'c') är den del eller de delar av tillrinningsområdet till ett grundvattenmagasin varifrån endast en del av den effektiva nederbörden tillförs magasinet. Till Typ C räknas t.ex. markområden ovan eller vid sidan 
av grundvattenmagasinet, varifrån läckage av vatten till magasinet sker eller bedöms kunna ske under särskilda 
betingelser (avsänkning av grundvattennivån eller punktering av tätande lager genom markarbeten eller dylikt)

### Grundvattendelare och andra gränser
>En tänkt linje från vilken grundvatten divergerar i skilda riktningar. 

I den aktuella tolkningsmodellen avgränsas grundvattendelare normalt sett endast inom de avgränsade grundvattenmagasinen men det finns inget som hindrar att grundvattendelare även markeras utanför grundvattenmagasinen. 

Föjande typer kan anges (se zz_gvdel):

 * **fast** = Grundvattendelare vars läge ej påverkas av förändrade grundvattennivåer.
 * **rörlig** = En grundvattendelare vars läge kan påverkas av förändrade grundvattennivåer.

 * **annan** = En gräns mellan två områden med olika hydrauliska förutsättningar. Detta behöver inte vara en grundvattendelare utan kan t.ex. vara ett stalp (irreversibelt flöde), högt bergläge (kan utgöra grundvattendelare om grundvattennivån är låg) eller en gräns mellan två närliggande magasin där utbytet är mycket begränsat. 

## Kompletterande hydrogeologisk information i databasen
Databasen är förberedd för att dokumentera kompletterande hydrogeologiska bedömningar vilka dock inte självklart utgör en del av en konceptuell modell enligt ovan. Den kompletterande informationen är:

 * Grundvattenflöde - främst en kartografisk produkt för att illustrera specifika förhållanden
 * Strukturlinje - för markering av berggrundsstrukturer som bedöms vara av betydelse
 * Sprickzon - för markering av sprickzoner i berggrunden som bedöms vara av betydelse
 * Transporttid - möjliggör avgränsning av områden med varierande transporttid för vatten till grundvattenmagasinet
 * Omättad zon - kan användas för att markera mäktiga omättade zoner som kan vara av betydelse
 

### Grundvattenflöde
Grundvattenflöde är i första hand är en kartografisk enhet för att, på specifika kartor och i specifika skalor, markera grundvattenflöden som kan vara av betydelse för förståelsen av de hydrogeologiska förhållanden som den aktuella kartan ska illustrera. Pilarna för illustration av grundvattenflöde bör begränsas till att illustrera:

 * Grundvattenflödets generella riktning i ett grundvattenmagasin, på den punkt/plats där pilen är markerad (observera att detta blir kraftigt beroende av redovisningsskala)
 * Utbyte mellan magasin

Det rekommenderas i normalfallet inte att nyttja detta lager i databasen för att illustrera grundvattenflödets riktning utanför avgränsade grundvattenmagasin. I de fall ett sådant behov uppstår bör det eftersträvas att illustrera detta med hjälp av tillrinningsområde och eventuellt genom att avgränsa ytterligare ett grundvattenmagasin.

#### Grundvattenflödets generella rikning inom ett grundvattenmagasin

Fältet "typer" (se zz_gvflode) anger inom vilket grundvattenmagasin som grundvattenflödet sker. 

 * **i huvudmagasinet** (zz_gvflode:'huvudmag')
 * **i magasin i jordlager (inte huvudmagasinet)** (zz_gvflode:'jordlager')
 * **i överlagrande magasin** (zz_gvflode:'överlagrande magasin')
 * **i ytliga jordlager** (zz_gvflode:'ytliga jordlager')
 * **i bergrunden** (zz_gvflode:'berg')
 * **ospecificerat grundvattenflöde** (zz_gvflode:'ospec')

#### Utbyte mellan magasin

Fältet "intermag" _kan_ användas för att särskilt markera om grundvattenflödet sker till eller från något magasin (medför annan symbolik i kartlagret). I de fall grundvattenflödet sker mellan två grundvattenmagasin (t.ex. _magasin i jordlager_ till _huvudmagasinet_) kan man välja olika magasinstyp i fältet "intermag" beroende av vad man vill illustrera. 

### Strukturlinje
Fri kategorisering (se zz_strukturlinnje) efter SGU lokala berggrundskartering. 

### Transporttid
Lagret *trptid* innehåller en kvalitativ bedömning av transporttiden från markytan till grundvattenmagasinet (huvudmagasinet). Avsikten med lagret är inte att ange verkliga uppehållstiden utan att kategorisera områden i fem klasser från *mycket kort transporttid* till *mycket lång transporttid* (se zz_trptid).

### Omättad zon
Lagret *omättad zon* kan användas för att markera områden med en avsevärd omättad zon som har betydelse för vattenskyddet. Man ska i normalfallet ta hänsyn till den omättade zonen vid indelning i klasser för lagret *transporttid* men det kan ändå finnas skäl att markera särskilt var den omättade zonen är betydande. I grundutförande finns endast en klass (1 = mäktig omättad zon, se zz_omattad_zon) men fler kan läggas till vid behov.


### Sårbarhet
Det finns inget separat lager för sårbarhet. Det rekommenderas istället att man använder en kombination av tillromr (andel av gvbildn som når magasinet) och transporttid för att beskriva sårbarheten.   
