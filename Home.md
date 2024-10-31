Die SVDRP App ermöglicht die Kontrolle eines VDR mit einem Android-Gerät über das SVDRP. Voraussetzung ist lediglich, daß andere Hosts auf den VDR zugreifen dürfen. Mehr dazu in der Dokumentation zu *svdrphosts.conf*

Voraussetzung für die App sind:
1. **VDR mit Version 2.4 oder höher:** Die App verläßt sich auf die internen id-Nummern der verschiedenen Einträge von Timern, Aufnahmen usw. Solange der VDR nicht neu gestartet wurde, bleiben die ids erhalten. Bei einem Neustart vom VDR ändern sie sich normalerweise. In so einem Fall sollte man mindestens die Timer aktualisieren. Wurden Kanäle außerhalb der App geändert, startet man am besten die App neu.
2. Das **Plugin epgsearch** ist erforderlich: Diese Plugin bietet einfach so viele Möglichkeiten zur Suche im EPG und zum Anlegen von Timern. 

Alle Programmteile holen sich nach jedem Aufruf die Daten erneut vom VDR. Öffnet man z.B. die Suchtimerseite nochmal, werden erneut alle Suchtimer vom VDR geholt. Eine Zwischenspeicherung findet nicht statt. Eine Ausnahme bilden die Timer. Da sie in mehreren Bereichen vorkommen (Programm, Timer, Suche) wurde darauf verzichtet, sie jedesmal abzurufen. Sie können allerdings über die [Timerliste](Timer) aktualisiert werden.

Die folgenden Seiten in diesem Wiki sind nur dazu gedacht, einige Besonderheiten zu beschreiben und die antippbaren Felder zu kennzeichnen. Die Bedienung und vorkommende Felder wurden so nah wie möglich an das OSD vom VDR angelehnt, so daß eine detaillierte Beschreibung nicht notwendig erscheint.