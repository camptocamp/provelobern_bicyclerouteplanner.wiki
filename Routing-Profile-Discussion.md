# Q+A

## weight and speed

Q: Du hast in deinem Mail geschrieben, dass es sich um eine Gewichtung handelt. Allerdings heisst nach meinem Verständnis höhere "Geschwindigkeit" auf höhere Präferenz. Könntest du dies nochmals klarstellen (z.B. bekommen Steps den Wert = 2, default-speed ist aber 15).

A: the values indicated are speed, not weight. weight might be available in the future: https://github.com/Project-OSRM/osrm-backend/issues/77

## Big roads

Q: Gewichtung von Velostreifen auf höher eingestuften Strassen: I.d.R. wollen wir ja nicht auf "grossen" Strassen fahren. Wenn aber gute Velostreifen vorhanden sind (ab einer gewissen Breite), kann diese doch einen besseren Wert in der Gewichtung bekommen. Wie kann das ins Routing integriert werden (irgendwie ein +1 oder +2 zum Speed der jeweiligen Kategorie?)

A: We can set a lower speed for 
  * ["primary"] = default_speed,
  * ["primary_link"] = default_speed,

and maybe also for
  * ["secondary"] = default_speed,
  * ["secondary_link"] = default_speed,

## Berechnung der Fahrzeit

Q: Wie wird am Schluss die Fahrzeit berechnet? Die wird ja zur Route angezeigt (gem. Mockups).

A: Die Fahrzeit wird mit speed*distanz berechnet. Dabei wird der Speed gesetzt, welcher zuletzt in der Liste auf dem Wiki vorkommt.

## "good cycle routes"

Q: Die Auswahl der grünen Linien ist natürlich aufgrund subjektiver Kriterien von Velofahrenden erfolgt. Wir sollten dieses Dokument als Anhaltspunkt für unser Routing verwenden.

A: Die Auswahl im Routingengine basiert auf einer Prioritätenlogik. OSM hat meines wissens keinen "good for bicycling" tag, der so etwas wiederspiegeln könnte. Vielmehr wird auf eine Kombination von verschiedenen "harten" Faktoren gesetzt. Die implementierte Logik im OSRM Routing Engin basiert auf so einer (auf ibikecph bewährten) Kombination.

## One Way

Q:

A: the following tags / values are respected:


* oneway:bicycle=no [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L194) and [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L304)

* cycleway=opposite https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L310
* cycleway=opposite_lane is also found by the [string.find function](http://lua-users.org/wiki/StringLibraryTutorial) above 

* bicycle=yes (by the [access tag whitelist](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L6))
* bicycle=designated (by the [access tag whitelist](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L6))

not treated:
* bicycle:backward=yes -> used 4 times in whole Switzerland. Integration will be costly for very few output. Use (and instruct your users) to tag rather oneway:bicycle=no

## Anzahl Kreuzungen:

Q: Kreuzungen ohne Vortritt in Fahrtrichtung stellen eine Komforteinbusse dar. Besonders wenn kein Vortritt besteht (wieder auf Quartierstrassen). Eine Route mit möglichst wenig Kreuzungen ist einer mit vielen Kreuzungen zu bevorzugen.
Eine Überlegung ist, dass solche Kreuzungen ein „Penalty“ bekommen, d.h. eine 300m lange Strasse ohne Kreuzungen durchfährt man schneller als eine gleich lange Strasse mit z.B. 3 gleichberechtigten Kreuzungen.
Im Routing bekommen einzig die Ampeln ein "Zeit-Penalty".

A: Anzahl Kreuzungen / Grösse der Kreuzung ist nicht bekannt in OSM.
highway:give_way could be flagged as traffic light, but it depends also on the street size etc.



