**Input:**

Gruppen:
``` 
[ 
 {
    "groupName": "Gruppe1",
    "choosenDate": [
			{
				"dateTime": "01/02/2017 14:30",
				"priority": "1"
			},{
				"dateTime": "01/02/2017 14:15",
				"priority": "2"
			},{
				"dateTime": "01/02/2017 14:00",
				"priority": "3"
			}
		]
  }
]
```
Daten: 
``` 
[
       {
		"dateToCheck":"01/02/2017 14:00"
       }
]
``` 
**Aufbau:**

Gruppen:
``` 
    "groupName" : itemOfGroup.groupName,
    "choosenDate" : itemOfGroup.choosenDate,
    "assignedFlag" : 0,
    "assignedDate" : "",
    "saveFlag" : 0,
    "saveDate" : "",
    "activeFlagPrioOne" : 1,
    "activeFlagPrioTwo" : 1,
    "activeFlagPrioThree" : 1
``` 
Daten: 
``` 
    "dateAvail" : dateAvailable.dateToCheck,
    "dateAlreadyAssigned" : 0
``` 

**Output:**

Gruppen:
``` 
    "groupName" : itemOfGroup.groupName,
    "givenDate" : itemOfGroup.choosenDate
``` 

**Bedeutungen:**

_saveFlag_: 1 -> Gruppe hat eine Prio auf einem Termin alleine ( nur prio 3 )

_saveDate_-> Das Datum auf welchem die Gruppe mit Prio 3 alleine ist

_assignedFlag_: 1 -> Gruppe hat schon einen Termin bekommen 

_assignedDate_-> Das Datum welches die Gruppe bekommen hat.

_activeFlagPrio_ 1/2/3 : Sollte eine prio(Datum) vergeben sein wird der aktivFlag auf 0 gesetzt

**Auswahl:**

Bei der Auswahl spielen Priorität, Anzahl der offenen Termine und sichere Termine eine Rolle. 
Ein sicherer Termin wird erst ab nur noch zwei offenen Terminen berücksichtigt.

Durchlauf: (Der Durchlauf geschieht so lange bis jeder Termin einmal „Start Termin“ war. Am Ende wird das Ergebnis mit den am meisten zugelosten Gruppen genommen)

Alle Termine durchlaufen und an jedem Termin auf dem nur eine Gruppe sitzt einen saveFlag mit 1 setzten.
Alle mit Prio 1 und 2, die alleine auf einem Termin sitzen bekommen sofort den Termin und die assignedFlag wird auf 1 gesetzt.

Begin bei erstem Termin (oder Termine auf denen noch nicht gesucht wurde). Wenn mehrere Einser zur verfügbar sind, Verlosung unter diesen. Gewinner wird auf vergebenFlag:1 gesetzt. Alle anderen activeFlagPrio von den anderen Gruppen, zu diesem Termin, die verloren haben werden auf 0 gesetzt. 

Dann nächster Termin: Gruppen mit, nur noch einem aktiven Termin, haben höchste Priorität. Aus diesen Gruppen wird nach der höchsten Priorität gesucht und diese gewinnt (Die anderen bekommen eine Email um sich einen neuen Termin zu suchen). Gibt es keine, nur mit einem Termin, dann wird nach Gruppen mit nur noch zwei Terminen gesucht. Sollte es welche geben konkurrieren diese mit den Prio 1 Gruppen, auf diesem Termin, die noch drei Termine haben. Sollte es unter den Gruppen mit nur zwei Terminen einen mit Prio 1, auf diesem Termin, geben bekommt diese den Termin. Bei zwei Gruppen mit jeweils noch zwei offenen Terminen wird der Gewinner nach der höheren Priorität vergeben, sonst Verlosung. Gewinner wird auf vergebenFlag:1 gesetzt. Alle anderen Prio‘s von den anderen Gruppen, zu diesem Termin, die verloren haben werden auf inaktiv gesetzt.

**Sonderregeln:**

-Gibt es eine Gruppe mit nur noch zwei/einen Termin/en und hat diese auch noch einen sicheren Termin und konkurriert diese mit einer anderen Gruppe auch mit zwei/einen Termin/en, aber ohne sicheren Termin, muss die Gruppe mit sicherem Termin ihren Termin nehmen und die andere Gruppe bekommt den aktuellen Termin. Gewinner wird auf vergebenFlag:1 gesetzt. Alle anderen Prio‘s von den anderen Gruppen, zu diesem Termin, die verloren haben werden auf inaktiv gesetzt.

-Sollte eine Gruppe mit noch drei offenen Terminen auf ein Datum treffen, welches sie mit prio 3 angegeben hat, aber keine anderen Gruppen mehr vorhanden sein, wird dieser Termin als saveDate abgespeichert.
