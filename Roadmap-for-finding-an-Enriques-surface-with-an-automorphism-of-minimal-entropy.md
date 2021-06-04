Motivation sind die Resultate in [1]: Gesucht war eine K3-Flaeche X
zusammen mit einem Automorphismus l mit "minimaler Entropie", dessen
Existenz von McMullen bewiesen wurde [1, Theorem 1.1]. Bekannt war das
zugehoerige Gitter L von X, zusammen mit der durch l induzierten
Isometrie. Die Existenzaussage fuer X und l war abstrakt und gefunden
wurde am Ende eine explizite Weierstrassgleichung zusammen mit einem
explizit angegebenen l in diesen Koordinaten [1, Theorem 1.2].

## Zusammenfassung von [1] 

Die Flaeche X wurde wie folgt gefunden. Ausgangspunkt war eine Familie
von Flaechen aus [AST09](https://arxiv.org/abs/0903.3481), siehe Seite 13. Die Wahl fuer diese spezielle
Familie ergibt sich aus gittertheoretischen Ueberlegungen zu "maximalen
Familien mit Automorphismus g mit Primordnung". Es kann bewiesen werden, 
dass die gesuchte Flaeche in dieser Familie zu finden ist.
Die Familie S haengt von einem komplexen Parameter
a ab, bzw. in anderer Darstellung von drei Parametern a,b und c.
Abhaengig von diesen Parametern wird nun das (Neron-Severi-)Gitter der
Fasern bestimmt und nach dem von McMullen angegebenen Gitter gesucht --
zunaechst ueber der Reduktion modulo 29.

Das Neron-Severi-Gitter der gesuchten Faser in der betrachteten Familie
spaltet sich in den trivialen Teil (bzgl. der Projektion der
elliptischen Faserung) und das Mordell-Weil-Gitter (MWL). Fuer letzteres
ist auf der Gitterseite bekannt, dass es einen Schnitt C der elliptischen
Faserung gibt, so dass der Orbit g^n*C das gesamte MWL aufspannt. Auf der Seite der 
Gleichungen gilt es zunaechst, diese Schnitte zu konstruieren.

Es beginnt die Suche nach diesem Schnitt (x(t),y(t)) in Abhaengigkeit
von den Parametern (a,b,c), [1, Seite 13/14], zunaechst modulo 29 und
dann in [1, Abschnitt 4] ueber IQ. Dieser Teil ist Brute-Force case
checking.
Anmerkung: In [1, Remark 4.1] ist ein Beispiel angegeben, wo die Loesung modulo p zwar 
gefunden wurde, das Liften nach Charakteristic 0 aber nicht geklappt hat.
Das zugehoerige Gitter der gefundenen Flaeche stimmt mit dem von McMullen ueberein und es bleibt
nun die explizite Form des Automorphismus l von X zu bestimmen.

Dazu wird zunaechst in [1, Abschnitt 5] eine explizite elliptische
Faserung bestimmt. In [1, Abschnitt 6] wird dann zunaechst eine
explizite Basis fuer NS(X) angegeben, fuer die die darstellende Matrix
von l bekannt ist. Jetzt wird das "fibration hopping" aus [1, Abschnitt
2.4] angewandt, bis tatsaechlich ein Automorphismus mit entsprechender
Gittertransformation gefunden wurde (dieses Fibration hopping sollte bei
Gelegenheit noch wesentlich detaillierter ausgefuehrt werden).

## Das neue Projekt

Ogiso hat (wieder abstrakt) bewiesen, dass es eine Enriques-Flaeche X'
und einen Automorphismus f : X' -> X' mit minimaler Entropie gibt. Zu
jeder solchen Enriques-Flaeche X' gehoert eine K3-Flaeche X, die aus X'
durch als die universelle Ueberlagerung p : X -> X' gewonnen werden
kann. Zufaellig hat Simon schon eine Weierstrass-Gleichung fuer diese
zugehoerige K3-Flaeche X gefunden. Es ist aber ein offenes Problem, die
Involution I : X -> X und den Automorphismus f in diesem
Weierstrass-Modell explizit zu beschreiben.

Die Hoffnung ist, dass sich auch dieses Problem einfach durch gezieltes
Ausprobieren loesen laesst. Die groesste Huerde sind dabei also die
expliziten Berechnungen. Ein fuer OSCAR erarbeitetes Framework sollte
dazu die notwendigen Routinen bereit stellen, so dass man moeglichst
einfach (und dann hoffentlich auch erfolgreich) experimentieren kann.


## Benoetigte Werkzeuge

* Datentyp fuer Flaechen. In diesem Fall koennen wir z.B. im gewichtet
projektiven Raum arbeiten. Allerdings muessen auch noch Aufloesungen von
Singularitaeten dazugenommen werden, was bereits ein Rechnen in Karten
notwendig erscheinen laesst.

* Datentypen fuer Morphismen von Varietaeten. Einmal fuer die
Elliptische Faserung und dann aber vor allem auch fuer die Aufloesung
von Singularitaeten.

* Datentypen fuer birationale Abbildungen. Die genauen Anforderungen 
muessen noch ausformuliert werden (@Simon). 

* Darstellen und Rechnen mit Divisoren auf Flaechen, Schnittformen und
das Neron-Severi-Gitter. Dies ist integraler Bestandteil mehrerer
Schritte in [1] und wird sicherlich auch im neuen Projekt wieder
benoetigt werden. Wir brauchen Methoden, die uns fuer eine gegebene
Flaeche direkt die Schnittmatrix ausrechnen (und ggf. in Normalenform
bringen).

* Reduktion modulo p und Hensel-Lifting; allgemeiner: Base change. Alle Datentypen muessen so
angelegt sein, dass reduziert werden kann. Das muss insbesondere ueber
algebraischen Erweiterungen von IQ moeglich sein.

* Elliptische Kurven ueber Funktionenkoerpern: 
Gruppenstruktur, height pairing, Tate's algorithm fuer die Berechnung des minimalen Modells, Weierstrass Automorphismen, Suche nach Punkten mit kleiner Hoehe

* Aufloesung von ADE-Singularitaeten/Tate's Algorithmus. 


## Fragen 

* Was davon haben wir schon? (Bitte nach Moeglichkeit verlinken)
 Zum Beispiel zu Divisoren und deren Schnitt
wurde doch schon was gemacht, oder? Koennen wir das intern irgendwie
zugaenglich machen?

Die Erfassung der genauen Anforderungen sollte noch weiter
praezisiert werden. 


## Quellen: 

[[1](https://arxiv.org/abs/2103.15101)]