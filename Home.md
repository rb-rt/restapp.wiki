Die SVDRP App ermöglicht die Kontrolle eines VDR mit einem Android-Gerät über SVDRP. Voraussetzung ist lediglich, daß andere Hosts auf den VDR zugreifen dürfen. Mehr dazu in der Dokumentation zu *svdrphosts.conf*

Voraussetzung für die App sind:
1. **VDR mit Version 2.4 oder höher:** Die App verläßt sich auf die internen id-Nummern der verschiedenen Einträge von Timern, Aufnahmen usw. Solange der VDR nicht neu gestartet wurde, bleiben die ids erhalten. Bei einem Neustart vom VDR ändern sie sich normalerweise. In so einem Fall sollte man mindestens die Timer aktualisieren. Wurden Kanäle außerhalb der App geändert, sollte auch die Kanalliste aktualisiert werden.
2. Das **Plugin epgsearch** ist erforderlich, muss aber nicht aktiv genutzt werden. Die App funktioniert auch ohne Suchtimer, benutzt aber z.B. die bereitgestellte Verzeichnisliste.
3. **Optional: Plugin streamdev-server**: Nur notwendig, wenn auch auf dem Androidgerät das TV-Programm oder Aufnahmen angeschaut werden sollen. In den Einstellungen muß dazu der benutzte Port vom Plugin eingetragen werden, sonst sind die Abspielfunktionen nicht aktiv.

Alle Programmteile holen sich nach jedem Aufruf die Daten erneut vom VDR. Öffnet man z.B. die Suchtimerseite nochmal, werden erneut alle Suchtimer vom VDR geholt. Eine Zwischenspeicherung findet nicht statt. Eine Ausnahme bilden die Timer. Da sie in mehreren Bereichen vorkommen (Programm, Timer, Suche) wurde darauf verzichtet, sie jedesmal abzurufen. Sie können allerdings über die [Timerliste](Timer) aktualisiert werden.

Die folgenden Seiten in diesem Wiki sind nur dazu gedacht, einige Besonderheiten zu beschreiben und die antippbaren Felder zu kennzeichnen. Die Bedienung und vorkommende Felder wurden so nah wie möglich an das OSD vom VDR angelehnt.