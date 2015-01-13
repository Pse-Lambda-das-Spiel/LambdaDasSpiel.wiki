![WORK HARD](http://fc06.deviantart.net/fs71/i/2013/047/8/2/work_hard___black_edition_by_thebinarybee-d5v3zhf.jpg)

1. Einleitung: Robert (bitte Korrekturlesen, wer grad Zeit hat)
2. Grobentwurf: Jeder seine Sachen einbringen inkl. Entwurfsentscheidungen etc.
3. Feinentwurf: Jeder seins fertig machen, aber nicht zu lange damit aufhalten!
4. Datenstrukturen: Robert Vorarbeit, Absprache mit Kay (Skype)
5. Dynamische Modelle: Florian sein Sequenzdiagramm (für Präsentation), weitere?!?  

-Ich mach noch mind. 1 für Profilerstellung/bearbeitung.
update: Hab jetzt eins so simple wie möglich gemacht. Ich kann noch mehr machen, aber allein
eine Sache am Profil zu bearbeiten artet so aus, dass ich bestimmt die Zeit irgendwo anderst besser investieren könnte.

6. Gloassar: UML, LibGDX, Klassendiagramm, Entwurfsmuster, ID...(Farid)
7. Anhang: Diagramme nach Package sortiert

x. gestrichene Wunschkriterien? (ACHTUNG: Punkt 6. wurde entfernt und war vorher Implementierungsplan, wenn also die Wunschkriterien etc. noch erwähnt werden, bitte diesen Punkt vor Glossar stellen)

zu 3.) 

- packt euer Zeug rein, Kay ordnet danach alles mit Struktur hin.

- Alle Klassen, welche Actor als Superklasse haben implementieren draw()

- PopUpDialogViewController mit Attribut List<String> fehlt noch.

- Im AssetModel alles byID abrufen können

- AssetViewController (Ladebildschirm)

- ALLE ViewController, die Daten zum Profil halten implementieren ProfileManagerObserver UND Methode changeProfile()

_________
von Observable muss man erben. Hab ich anscheinend bei meinem Zeug falsch gecopy-pasted.(Falls es jemand wiederrum von mir kopiert hat)

Und im design steht auch das:
"LambdaRoot extends LambdaTerm implements Observable<LambdaTermObserver>"
Wenn man von Observable erben muss geht das ja nicht, oder vllt. kapier ich auch irgendwas nicht