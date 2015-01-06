* Android-Lifecycle: Pause, resume etc (Robert)
* Popups mit libgdx: Pausemenü etc (Robert)
* Android Berechtigungen
* Animationen(Farid)
https://github.com/libgdx/libgdx/wiki/2D-Animation
* Lambdakram (Flo)
* json: Level, Profile, Sounds, Hintergrundbilder, Ordnerstruktur (Kay, Robert)
https://github.com/libgdx/libgdx/wiki/Reading-&-writing-JSON
* Hauptmenü (Kai)
* Profilauswahlmenü: Auswählen, erstellen, löschen, bearbeiten (Kai)
(Sprachen: https://github.com/libgdx/libgdx/wiki/Internationalization-and-Localization)
* Shop (Kay)
* Optionsmenü (Kai)
* Levelmenü (Kay)
* Achievementmenü
* Statistikmenü(Farid)
* Introduction

Generell: UML-Diagramme + Dokumentation + Entwurfsentscheidungen + Sequenzdiagramme falls nötig

UPDATE: Wenn etwas fertiggestellt ist oder derjenige denkt, es sei fertiggestellt, dann bitte ein "**done**" hintendrin
_______________________

- Undo-Button im Editor-Modus (latex)
- generateNewColor(in alpha conversion)
- Änderung Drag&Drop Funktionalität

_______________________
Frage: Wenn jetzt z.B. Profil oder Sprache geändert wird muss das (praktisch überall) geupdatet werden. Dann muss ich in den Klassen alle GUI-Elemente, die so verändert werden, als globale Variable hinschreiben (um sie in der update Methode noch ansprechbar zu machen)? Seh ich das so richtig?   
--- Sprache usw können eh nur geändert werden, wenn man sich ausloggt. D.h. dann könnte man bei jedem Einloggen die ViewController neu instanziieren oder eben ne extra updateLanguage Methode hinzufügen. Die normale update-Methode in den verschiedenen VCs war ja zum Übergang zwischen den VCs gedacht und ist garnicht static. D.h. man könnte auch bei jedem update-Aufruf schauen ob das Profil geändert wurde und dann entsprechend die GUI-Elemente anpassen.  
--- Ah, sorry. Ich hab normale Attribute gemeint nichts mit static und mit update meinte ich jetzt die notify Methoden. Dass dann praktisch jeder VC den ProfileModelObserver implementiert. Heißt z.B. der Settings-vc hat ne SettingsModel-Variable und die einzelnen Label und so. Beim changedProfile(p)-Aufruf würde es dann settings.removeObserver(this);settings=p.getSettings; settings.addObserver(this) aufrufen (und halt noch die Anzeige anpassen). Hab ich so gedacht.
Man könnte aber auch alles nochmal neu laden.(könnte evtl. zu lange dauern, da man ja praktisch das  komplette Spiel neu startet)  
--- Du meinst ProfileManagerObserver, oder? Sonst würde die Referenz in den VCs zum ProfileModel beim Profilwechsel verloren gehen. Dann passen wir noch alle VCs darauf an.  
--- Ja, meinte ich. Aber mit neu laden würde es halt auch gehen und würde uns Arbeit sparen, da man in den Diagrammen und so nicht alle Labels usw. angeben müsste. Und zu dem was du beim StatistikModel
zu globalen ansprechbar gesagt hast: Das würd ja dann wenns fertig ist auch eine Variable
im ProfileModel. Das würde man dann wohl auch (wo es häufig gebraucht wird) als Variable in die Klasse schreiben und bei changedProfile einfach durch das des neuen Profils ersetzten.
(Ach ja, soll man eigentlich bei den observer Methoden Parameter übergeben? z.B. bei changedProfile das neue Profil als Parameter. Macht es einfacher da man das ja sowieso haben will. Aber in MVC soll ja glaub das View die Sachen selbst anfordern)  
--- Jo es gibt aber auch verschiedene MVC Typen und der Betreuer meinte auch, dass MVC garnicht so genau definiert ist. Also ist es denke ich ok wenn wir das so machen.  
--- Äh.. ich glaub ich machs doch ohne die Parameter. Das ist ja nur eine Zeile mehr und z.B. changedProfile muss ja beim Settings-VC das SettingsModel nicht nur ersetzen, sondern halt auch noch die Anzeige updaten. Dafür könnte man dann die ObserverMethoden vom SettingsModel aufrufen, für die man dann wieder den Parameter selbst holen müsste. Ohne Parameter würde das wesentlich schöner gehen. Man könnte dann auch zum initialisieren des Ganzen im Konstruktor einfach changedProfile() verwenden. (und in dem Fall sogar Code-Zeilen sparen)

Und noch was: Methoden von Interfaces müssen ja nochmal in die implementierenden Klassen geschrieben werden(muss ich noch machen). Kann man davon ausgehen, dass alle eine leere default Implementierung haben, sodass man z.B. update-Methoden, die man nicht benötigt, nicht hinschreiben muss? Oder wie soll
ich das machen?   
--- Wenn du das so bei der Beschreibung im Entwurfsheft angibst, sollte das kein Problem sein. Ist auch in einigen Fällen so schon im Heft, also "In der Standard-Implementierung ...". Sonst kann man immernoch im UML-Diagramm ne Notiz hinzufügen, aber Notizen würde ich eher nur so wenige wie möglich machen.

_______________________

UPDATE  
LevelModel:
- Level.levels static, besser List als ArrayList, Elemente können nicht über [] operator erreicht werden
- Level Einschränkungen: mögliche Red Strategien, Anfangsterm usw
- levelinfo nicht als Array, sondern als Member-Variable im Level mit Typ einer Enumeration
- hints
- lieber eine eigene Methode zum Laden der Level (inklusive Progress?)
- braucht man currentLevel? wenn überhaupt static, dann ist aber ViewController.update Methode überflüssig

LevelViewController:
- braucht keine Referenz zu einem bestimmten LevelModel, weil alle Level global in Level.levels gespeichert werden
- wozu toMainmenu() methode? Funktionalität für ViewController-Wechsel geht über getGame().setScreen(neuer ViewController)
- levelinfo Parameter in update Methode überflüssig, weil levelinfo in jedem Level einzeln gespeichert werden
- startLevel Methode braucht als Parameter LevelModel und hat keinen Rückgabewert. ViewController-Wechsel s.o.
- sollte Unterklasse von Controller sein

ProfileModel:
- purchased: int[] noch mit Shop-Kram abstimmen, lieber über enum oä damit klar ist was gemeint ist
- musicOn im settingsmodel(wird aber nur vom Hauptmenü geändert. Ist so einfacher, kann man auch ändern)
- ProfileModelObserver dazu? und entsprechend ein ProfileView, welches genau ein Profil anzeigt
(für was den ProfileView?, habs jetzt ohne gemacht)  
--- Mach doch am besten ne eigene View Klasse, die genau ein Profil im ProfileSelection Menü anzeigt (vll inklusive Controller Zeugs). Das ist dann gut gekapselt und auch einfacher aufrufbar vom ProfileSelectionVC, da erstellst du nur mehrere dieser ProfileViewController und die regeln dann alles selber.

ProfileManager:
- Profil-Editierung muss nicht das gesamte Profil ersetzen, sondern braucht nur die konkreten Variablen im ProfilModel ändern welche dann übers Observable Muster an die View weitergegeben werden
(Wird nur beim Namen gemacht. Sorgt dafür das jedes Profil einen eindeutigen Namen hat)

ProfileSelection:
- muss die Profilidentifizierung über den Namen als string gehen? das geht besser über eine Referenz zu einer ProfileModel Klasse, da gibts pro Profil ja auch nur genau eine Klasse
(Kann ich ändern. Seh aber eigentlich keinen Grund dafür, außer vllt. dass es "schöner" aussieht)  
--- Also du müsstest dann halt die ganze Liste durchgehen und die Strings vergleichen, selbst mit ner Map muss der da evtl Vergleiche oder Berechnungen durchführen (ist zwar nicht viel, aber trotzdem nicht nötig). Wann braucht man getProfile(name: String) überhaupt? Wenn ich das richtig sehe läd doch jeder VC die Profil-Info, die es benötigt, über ProfileManager.getManager().getCurrentProfile().get...() selber, es interessiert ja nur das aktuelle Profil.

ProfilEdit:
(habs jetzt in 3 Teile gesplittet)

Item:
- gib dem mal einen genaueren Namen, z.B. ShopItem oder so, Sound sind eher Music, Image auch BackgroundImage
- und was du schon selber geschrieben hast. Laden halt ganz am Anfang während eine Progressbar abläuft. Und die vom Editor- und ReductionViewController aus muss es erreichbar sein

ShopModel:
- braucht noch aktuell aktivierte items
- List besser als ArrayList
- brauchst keine Assoziation wenn du schon die einzelnen Items als Member-Variablen in ner Liste hast

ShopViewController:
- update, toMainmenu s.o.
- wie ist gespeichert, welche Dropdown-Menüs geöffnet sind

StatistikModel:
- english(done)
- resetStatistic wird wo benötigt?(da war gedacht dass wir im Statistikmenü ein Button reset hinzufügen)  
--- Ok, das muss dann noch im entsprechenden Kapitel im Entwurfsheft angemerkt werden.
- auch List anstatt ArrayList(done)
- StatistikModel muss global verfügbar sein und einfach editierbar sein, z.B. playTime hinzufügen über nur eine Methode(alle statistiken sind über setMethoden editierbar)  
--- set Methoden braucht man doch garnicht, innerhalb des Spielablaufs werden solche Werte immer nur erhöht. Das Initialisieren der Werde passiert ja eh innerhalb der Klasse, da brauch man also auch keine setter. Es ist umständlich dann für eine Änderung zwei verschiedene Methoden aufrufen zu müssen. 
- es müssen auch alle Statistiken hier stehen, die wir haben wollen. Also z.B. verzauberte Lämmer usw. In der Implementierungsphase geht das nicht mehr(wozu braucht man Anzahl der verzauberten Lämmer ??? welche Statistiken fehlen noch ? )
- successRate kannst du nicht einfach so abspeichern, sondern #versuche insgesamt und #versuche bestanden. getSuccessRate gibt dann den quotienten wieder.(done)
- Liste von bestandenen Leveln ist überflüssig, da reicht ein einzelner Integer( done ,levelId verwendet anstatt level )
- Observable/ Observer Kram fehlt, StatistikViewController muss dass ja iwie anzeigen(in Bearbeitung)
- update/ toMainmenu s.o. (in Bearbeitung)

Generell:
- Zu jeder Unterklasse von Observable braucht es ein eigenes Observer-Interface, das entsprechende update-Methoden enthält. Das Observer-Interface ist dann der Generics-Typ im Observable. Bsp: ReductionModel kann überwacht werden mit einem Interface ReductionModelObserver, deshalb ist ReductionModel eine Unterklasse von Observable<'ReductionModelObserver>
- Wenn ihr mit Latex-Dokumentationen anfangt, dann auf alle möglichen Exceptions achten. Vll auch ne eigene Exception-Unterklasse erstellen wenn nötig.
- Kopiert einfach die Formatierung von der Latex-Dokumentation, die schon da ist, und passt das dann so an wie ihr es braucht, dann ist es einheitlich.