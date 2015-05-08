# Nepal Erdbeben / HOT / Anleitung für JOSM

Ich (johnjohndoe) habe mich ein wenig bei [HOT](http://tasks.hotosm.org) nützlich gemacht.
Leider bin ich zu unerfahren, um mit JOSM zu arbeiten. Ich denke mal, dass einige Arbeiten dort besser funktionieren.  
Ich habe es geschafft, den Satelliten-Layer für Kathmandu zu laden. Beispielsweise würde ich gerne nur die [spontane Zeltplätze](http://tasks.hotosm.org/project/1008) einblenden, um diese zu kontrollieren und ggf. zu ergänzen. Leider komme ich hier schon nicht weiter.

Deshalb fange ich hier mal mit einer Anleitung an (mit Ergänzungen von Gomobu67):

### Vorbemerkung für das Editieren dieses Dokuments (von Gomobu67):

 Um hier in das GitHub Dokument Bilder einfügen zu können, muss deren URL bekannt sein. Um eine solche URL zu erzeugen, kann man sein Bild (jpg.) vom PC z.B. auf diese Webseite laden:
http://s14.postimg.org/7kk7zda0x/Task1024_12.jpg

Dort auf "Neues Bild hochladen" klicken, dann auf "Suche".
Das sieht dann so aus:

![Postimage](http://s30.postimg.org/4vhc0ifc1/Task1024_16.jpg)


Jetzt das Bild auf dem PC auswählen und nach Postimage hoch laden. Dazu auf "Bild speichern" klicken.

http://s29.postimg.org/b6th1dj5j/Task1024_12.jpg

Nun erscheint ganz unten eine Tabelle mit verschiedenen URLs. Dort die URL kopieren, die in dem Feld "Direkter Link" angezeigt wird. 

![URL-Link](http://s9.postimg.org/dbo4olsdr/Task1024_13.jpg)

Dann im Editor von GitHub oben auf den Image Button klicken:

![Beispiel](http://s30.postimg.org/l6q64xpnl/Task1024_14.jpg)

Dann in dem Popup-Fenster die URL des Bildes und einen beschreibenden Text eingeben und auf OK klicken:

![Image-Beispiel](http://s7.postimg.org/60rak3lrv/Task1024_15.jpg)

# ## Nun zu den OSM-Aufgaben im Katastropengebiet:

## Vorbemerkung (von Gomobu67) für das Bearbeiten von OSM-Karten im Katastropengebiet:

Um die nachfolgende Beschreibung verstehen zu können, sind Basiskenntnisse im Umgang mit dem JOSM Editor unerlässlich!

## Schritt 1: Eine Aufgabe finden, deren Bearbeitung im Krisengebiet vom HOT-Team angefordert wurde:
http://tasks.hotosm.org/

## Schritt 2: Dort eine Task anklicken, z.B. Task #1024 Informal Camps Gorkha 

![Aufgabe](http://s24.postimg.org/biwlzuanp/Task1024_01.jpg)

## Schritt 3: Die Adresse zum Satelliten-Layer

Dort auf den Reiter "Anweisungen" klicken. Falls in der Beschreibung der Aufgabe eine tms-Adresse angegeben ist für ein Satellitenbild-Overlay, dann unter JOSM (NICHT unter ID-Editor) eine tms-URL auswählen und kopieren (dabei NICHT das Wort "tms" mit kopieren).

![tms-Auswahl](http://s13.postimg.org/qxu30jrt3/Task1024_02.jpg)


## Schritt 4: Satelliten-Layer in JOSM

In JOSM öffne den Reiter Imagery / Imagery Preferences (Hintergrundbild / Hintergrundbildeinstellungen). Dort kannst du im unteren Teil eine tms-Adresse hinzufügen, indem du rechts auf das Symbol +tms klickst.

![Satelliten-Layer in JOSM](http://s24.postimg.org/5ml68jaat/imagery.png)

In dem Popup, das sich öffnet, in die obere Zeile die URL der tms-Adresse hineinkopieren. Dort für x, y und Zoom KEINE Werte eintragen!: 

![tmspopup01](http://s14.postimg.org/t4pgnshkx/Task1024_03.jpg)

Dann die Eingabetaste drücken. Nun springt die eingegebene tms-URL automatisch in die Zeile 3. Falls das nicht der Fall ist, lief etwas falsch. In Zeile 4 dem neuen Satelliten-Hintergrundbild noch einen selbst ausgedachten Namen (hier "Nordnepal") verpassen und auf OK klicken:

![tmspopup02](http://s21.postimg.org/tqptcuqxz/Task1024_04.jpg)

Nun siehst du am unteren Rand den neuen tms-Eintrag Nordnepal und klickst unten auf OK:

![tmsclose](http://s9.postimg.org/m31l23wtr/Task1024_05.jpg)

## Schritt 5: Navigation in das Zielgebiet in Nepal

Markiere in JOSM das Zielgebiet, welches du bearbeiten möchtest und klicke auf den Button "Daten herunterladen":

![Ziel](http://s8.postimg.org/43tewwhsl/Task1024_06.jpg)

Jetzt siehst du die bereits vorhandenen OSM Rohdaten in dem ausgewählten Gebiet. Nun holst Du das vorhin adressierte Hintergrundbild hinzu, indem du oben auf den Reiter "Hintergrundbild" und dann auf den Eintrag "Nordnepal" klickst:

![HGrund01](http://s21.postimg.org/nkfmxzz6v/Task1024_07.jpg)

Nun erscheint das Satelliten-Image als Overlay zu den vorhandenen OSM-Daten:

![Wolken01](http://s2.postimg.org/ys0vvhu6x/Task1024_08.jpg)

Falls das nicht der Fall ist, ist der verwendete tms-Eintrag für das Gebiet, das du bearbeiten möchtest, nicht geeignet. Dann kannst du dir hier ein geeignetes Satelliten-Hintergrundbild auswählen: 
[CRT-Tabelle](https://wiki.openstreetmap.org/wiki/Nepal_imagery_hosted_by_Google_Crisis_Response)

Das sieht dann derzeit z.B. für Nepal so aus: 

![tms-Tabelle](http://s11.postimg.org/7reg9rf37/Task1024_09b.jpg)

Aus der Tabelle kannst du nun die tatsächlich benötigte tsm-Adresse kopieren und wie oben beschrieben in JOSM als neues Hintergrundbild einpflegen.

Wegen der Wolken ist ein Teil des Gebiets leider nicht bearbeitbar. 
Wenn du das Satellitenbild heranzoomst, erkennst du z.B. dass sich der in OSM vorhandene grüne Pfad von rechts auf dem Satellitenbild in der Mitte nach oben fortsetzt (weißer Pfeil). Diesen auf dem Satellitenbild ganz schlecht sichtbaren Pfad könntest du also mit JOSM Mitteln vervollständigen und damit diesen OSM-Kartenabschnitt für Nepal updaten. 

![Pfad](http://s15.postimg.org/xhv7hb9d7/Task1024_17.jpg)

**Ehe du solche Änderungen auf der OSM Karte durchführst, aber bitte unbedingt erst Schritt 6 erledigen: **

## Schritt 6: Reservieren des Aufgabengebiets für die exklusive Bearbeitung durch dich

Auf der rechten Seite der Anweisungen für die Task #1024 siehst du das Gebiet, für das deine Tätigkeit erbeten wird. Das Gebiet ist in lauter Planquadrate aufgeteilt. Grüne Quadrate wurden bereits bearbeitet und geprüft. Orange Quadrate wurden bereits bearbeitet aber noch nicht geprüft. Graue Quadrate mit einem orangen Rand werden gerade von jemandem bearbeitet (hier im Beispiel gibt es die nicht). Graue Quadrate mit grauem Rand können von dir bearbeitet werden. Klicke eines davon an, um es für die Bearbeitung durch dich zu sperren:

![Planquadrat01](http://s16.postimg.org/mp46ymxx1/Task1024_10.jpg)

Nun wird der Reiter "Mitmachen" blau und links siehst du die Historie der Personen, die bereits an diesem Planquadrat gearbeitet haben. Diese Unteraufgabe der Aufgabe #1024 hat hier im Beispiel die Nummer #109. Wenn du nun auf den grünen Button "Mit dem Mappen beginnen" klickst, wird das Planquadrat 109 für dich gesperrt. Bitte nach dem Bearbeiten der Aufgabe wieder entsperren, damit auch andere dort mit helfen können. 
 
![Untertask109](http://s12.postimg.org/czu6t9o7x/Task1024_11.jpg)

## Schritt 7: Laden bestimmter OSM-Objekte

bspw. idp:camp_site=spontaneous_camp

Hier müsste ein Kundiger weiter schreiben. 