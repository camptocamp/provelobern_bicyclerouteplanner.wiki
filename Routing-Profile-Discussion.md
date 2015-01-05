# Q+A

## weight and speed

Q: Du hast in deinem Mail geschrieben, dass es sich um eine Gewichtung handelt. Allerdings heisst nach meinem Verständnis höhere "Geschwindigkeit" auf höhere Präferenz. Könntest du dies nochmals klarstellen (z.B. bekommen Steps den Wert = 2, default-speed ist aber 15).

A: the values indicated are speed, not weight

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

