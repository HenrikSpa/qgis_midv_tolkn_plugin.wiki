Welcome to the qgis_midv_tolkn_plugin wiki!

The wiki describes the plugin version 0.6.2. Version 1.0.0 contains updates of the database schema and styles. 

## Introduktion
  1. Detta plugin installeras i samma meny som Midvatten-plugin en undermeny "Tolkningar":
![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/meny.png)

  2. När man laddar tolkningslager får man följande lager och symbolik (OBSERVERA att befintlig grupp "Midvatten_TolkningsDB" kommer att tas bort från ditt QGIS-projek, inklusive alla i gruppen ingående lager):
![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/lager_o_styles.png)

  3. Notera att samtliga de spatiella lagren har ett fält "typ" som kopplas med "Value Relation" till motsvarande zz-tabeller, se:
![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/VR_typ.png)

  4. Lagret "gvflode" har även en koppling för fältet "intermag" till "zz_gvmag"."typ" (se figur)
![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/VR_intermag.png)

Ovanstående kopplingar ("Value Relations") motiveras av en inbyggd begränsning i databasen som gör att fälten "typ", och "gvflode"."intermag" inte får innehålla några andra värden än dem som förekommer i kopplade tabeller zz_...  Användaren kan däremot själv lägga till fler värden i zz_tabellerna.

Det finns även ett flertal inbyggda funktioner, bland annat:
* kolumnen "updated" innehåller alltid datum och klockslag för när det aktuella objektet senast redigerades
* area ("area_km2") och grundvvattenbildning i L/s (flode_lPs) beräknas automatiskt i attributtabellen för tillrinningsområde (tillromr) så snart tillräckliga underlagsdata finns
* "tillromr"."andel_t_mag_proc" kommer automatiskt att sättas till 100% om "tillromr"."typ" = 'a' eller 'b'  
* tabellen "tillromr_summaflode" redovisar summan av uppskattad grundvattenbildning för tillrinningsområdena (förutsatt att "gvbildn_mm" och "andel_t_mag_proc" anges), grupperat för varje unikt namn i lagret "tillrinningsområden" ("tillromr")
