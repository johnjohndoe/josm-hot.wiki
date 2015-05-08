# Nepal Erdbeben / HOT / Anleitung für JOSM

Ich habe mich ein wenig bei [HOT](http://tasks.hotosm.org) nützlich gemacht.
Leider bin ich zu unerfahren, um mit JOSM zu arbeiten. Ich denke mal, dass einige Arbeiten dort besser funktionieren.  
Ich habe es geschafft, den Satelliten-Layer für Kathmandu zu laden. Beispielsweise würde ich gerne nur die [spontane Zeltplätze](http://tasks.hotosm.org/project/1008) einblenden, um diese zu kontrollieren und ggf. zu ergänzen. Leider komme ich hier schon nicht weiter.

Deshalb fange ich hier mal mit einer Anleitung an (mit Ergänzungen von Gomobu67):

## Schritt 1: Eine Aufgabe finden, die im Krisengebiet vom HOT-Team benötigt wird:
http://tasks.hotosm.org/

## Schritt 2: Dort eine Task anklicken, z.B. Task #1024 Informal Camps Gorkha 

![Aufgabe](http://s24.postimg.org/biwlzuanp/Task1024_01.jpg)

## Schritt 3: Die Adresse zum Satelliten-Layer

Dort auf den Reiter "Anweisungen" klicken. Falls in der Beschreibung der Aufgabe eine tms-Adresse angegeben ist für ein Satellitenbild-Overlay, dann unter JOSM (NICHT unter ID-Editor) eine tms-URL auswählen und kopieren (dabei NICHT das Wort "tms" mit kopieren).

![tms-Auswahl](http://s13.postimg.org/qxu30jrt3/Task1024_02.jpg)



Wenn in der Beschreibung der Aufgabe eine tms-Adresse für einen TileLayer angegeben ist, kopiere diese ...

![Satelliten-Layer](http://s23.postimg.org/r2vhrwfyz/hotosm.png)

## Schritt 4: Satelliten-Layer in JOSM

In JOSM öffne den Reiter Imagery / Imagery Preferences (Hintergrundbild / Hintergrundbildeinstellungen). Dort kannst du im unteren Teil eine tms-Adresse hinzufügen, indem du rechts auf das Symbol +tms klickst.

![Satelliten-Layer in JOSM](http://s24.postimg.org/5ml68jaat/imagery.png)

## Schritt 5: Navigation nach Kathmandu, Nepal

Da der Satellitenausschnitt auf Kathmandu begrenzt ist, lade zusätzlich einen Layer mit globalen Daten, bspw. OpenStreetMap (Mapnik).
Damit kannst du ins Zielgebiet navigieren.

Im Screenshot habe ich den Layer für Kathmandu absichtlich transparent geschaltet, damit der darunter liegenden OpenStreetMap (Mapnik) Layer durchscheint.
Das soll nur an dieser Stelle nützlich sein ...

![Navigation nach Kathmandu](http://s24.postimg.org/400k11nmt/layer.png)

## Schritt 4: Laden bestimmter OSM-Objekte

bspw. idp:camp_site=spontaneous_camp