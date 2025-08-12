#Färgskala för Sårbarhet

Lagrena trptid och tillromr kan användas för uppskattning av grundvattenmagasinets sårbarhet. Av stor betydelse för sårbarhet är bla andelen av grundvattenvbildningen som bedöms komma grundvattenmagasinet tillgodo (*andel_t_mag_proc*), vilket kan beskrivas i lager tillromr. Färgskalan för *tillromr*-*andel_t_mag_proc* och *trptid*-*typ* är anpassad i syfte att illustrera detta. 

Färgskalan baseras på [HSV color model](https://en.wikipedia.org/wiki/HSL_and_HSV):
![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/H_scale_HSV.png)
Färgerna använder full mättnad och högsta värde (S=100% och V=100%) medan variabeln Hue varieras 0-240grader. Sambandet för färgerna Röd-Gul-Grön-Cyan-Blå inom intervallet H=0-240 grader kan även illustreras med [denna färgkon](http://infohost.nmt.edu/tcc/help/pubs/colortheory/img/cone.png).

Färgvalet motiveras av att röd färg (H=0grader) indikerar ett förhållande som kan medföra hög sårbarhet och blå färg (H=240grader) indikerar förhållanden som medför minst sårbarhet inom det beskrivna området.

##trptid
Här används fem klasser för att beskriva transporttider:

  * {mkt kort tid : {Röd: H=0grader}}
  * {kort tid : {Gul: H=60grader}}
  * {genomsnittlig tid : {Grön: H=120grader}} 
  * {lång tid : {Cyan: H=180grader}}
  * {mkt lång tid : {Blå: H=240grader}}

![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/trptid_color_scale.png)

##tillromr - andel av grundvattenbildningen som når huvudmagasinet
Här tillåts färgen variera linjärt med H så att:

  * {andel_t_mag_proc=100% : {Röd: H=0grader}}
  * {andel_t_mag_proc=0% : {Blå: H=240grader}}

**OBSERVERA** att vilket värde som helst mellan 0 och 100% kan anges för andelen av grundvattenbildningen som når huvudmagasinet. 

Legenden (lager-symboliken) visar däremot endast fem klasser (100%, 75%, 50%, 25%, 0%) så som i figuren nedan. Dessa klasser är dock bara ett stöd för att visa färgskalan och används inte för representation av lagret på kartan. Färgsättningen på kartan är istället ett linjärt beroende mellan andel i % och H-värdet i en HSV-färg (men detta kan inte enkelt illustreras i en legend, därav klasserna.

![img](https://github.com/henrikspa/qgis_midv_tolkn_plugin/wiki/images/tillromr_andel_color_scale.png)
