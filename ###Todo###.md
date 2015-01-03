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
* Optionsmenü (Kai) (hab Aktionen auf z.B. Button als private Methode in die Klasse geschrieben.
Keine Ahnung, ob es stimmt. Wüsste nicht wo ich es sonst hintun soll.)
* Levelmenü (Kay)
* Achievementmenü
* Statistikmenü(Farid)
* Introduction

Generell: UML-Diagramme + Dokumentation + Entwurfsentscheidungen + Sequenzdiagramme falls nötig

UPDATE: Wenn etwas fertiggestellt ist oder derjenige denkt, es sei fertiggestellt, dann bitte ein "**done**" hintendrin
_______________________

- Undo-Button im Editor-Modus (latex)
- Wurzel des Lambda-Terms immer LambdaAbstraction?
- Visibility von Methoden im Interface (Observer, Visitor)?
- List of all used colors in a term + generateNewColor(in alpha conversion)
- Änderung Drag&Drop Funktionalität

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

Profile:
- nenn es vll ProfileModel
- purchased: int[] noch mit Shop-Kram abstimmen, lieber über enum oä damit klar ist was gemeint ist
- musicOn im settingsmodel
- wozu notify methode? ist bereits im Observable vorgegeben und wird nur bei set-Methoden aufgerufen
- ProfileModelObserver dazu? und entsprechend ein ProfileView, welches genau ein Profil anzeigt

ProfileManager:
- notify s.o.
- Observable: Welcher generics typ?
- Profil-Editierung muss nicht das gesamte Profil ersetzen, sondern braucht nur die konkreten Variablen im ProfilModel ändern welche dann übers Observable Muster an die View weitergegeben werden

ProfileSelection:
- Observer ist kein eigener Typ, du brauchst wenn dann einen ProfileManagerObserver
- ne leere update() Methode brauchst du nicht, die dient ja nur dazu Argumente zu übergeben, weil das nicht über setScreen passieren kann
- muss die Profilidentifizierung über den Namen als string gehen? das geht besser über eine Referenz zu einer ProfileModel Klasse, da gibts pro Profil ja auch nur genau eine Klasse

ProfilEdit:
- muss speichern, in welchem der 3 Zustände er sich befindet. Am besten mit 3 verschiedenen Views als Unterklasse einer "ProfileEditViewController" Klasse oder so ähnlich
- changeLanguage passiert doch in back()/ forth() je nachdem an welchem Punkt er ist. Geht auch besser über eine ProfileEditViewController Klasse, damit du switch-case vermeidest
- was fürn Observer ist gemeint? Da fehlt evtl eine entsprechende Observer Klasse

SettingsModel:
- notify s.o.
- zum Observable fehlt ein Observer

SettingsViewController:
- notify, observer, update s.o.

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
- auch List anstatt ArrayList(done)
- StatistikModel muss global verfügbar sein und einfach editierbar sein, z.B. playTime hinzufügen über nur eine Methode(alle statistiken sind über setMethoden editierbar)
- es müssen auch alle Statistiken hier stehen, die wir haben wollen. Also z.B. verzauberte Lämmer usw. In der Implementierungsphase geht das nicht mehr(wozu braucht man Anzahl der verzauberten Lämmer ??? welche Statistiken fehlen noch ? )
- successRate kannst du nicht einfach so abspeichern, sondern #versuche insgesamt und #versuche bestanden. getSuccessRate gibt dann den quotienten wieder.(done)
- Liste von bestandenen Leveln ist überflüssig, da reicht ein einzelner Integer( done ,levelId verwendet anstatt level )
- Observable/ Observer Kram fehlt, StatistikViewController muss dass ja iwie anzeigen(in Bearbeitung)
- update/ toMainmenu s.o. (in Bearbeitung)

Generell:
- Zu jeder Unterklasse von Observable braucht es ein eigenes Observer-Interface, das entsprechende update-Methoden enthält. Das Observer-Interface ist dann der Generics-Typ im Observable. Bsp: ReductionModel kann überwacht werden mit einem Interface ReductionModelObserver, deshalb ist ReductionModel eine Unterklasse von Observable<'ReductionModelObserver>
- Wenn ihr mit Latex-Dokumentationen anfangt, dann auf alle möglichen Exceptions achten. Vll auch ne eigene Exception-Unterklasse erstellen wenn nötig.
- Kopiert einfach die Formatierung von der Latex-Dokumentation, die schon da ist, und passt das dann so an wie ihr es braucht, dann ist es einheitlich.