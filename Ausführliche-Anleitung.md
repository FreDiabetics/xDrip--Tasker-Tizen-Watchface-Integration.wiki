# Diese Anleitung führt dich Stück für Stück durch das Setup:

 **-[01.Apps installieren](#apps-installieren)**

 **-[02.Watchmaker Companion](#watchmaker-companion)**

 **-[03.Berechtigungen](#berechtigungen)**

 **-[04.Tasker](#tasker-projekt-importieren)**




# 01. Apps installieren

**Zuerst muss die aktuellste xDrip Nightly installiert werden die gibts [hier](https://github.com/NightscoutFoundation/xDrip/releases)**

Wenn die aktuellste xDrip nightly installiert ist und der lokale Broadcast nicht vorher schon aktiviert wurde,
machst du dies als erstes. Im Menü **Inter-App Einstellungen** aktivierst du den Schalter für **Lokaler Broadcast** und **xDrip Web-Dienst**
Ausserdem setzt du Haken bei **Sende den angezeigten Glukosewert** und **Kompatible Broadcasts** 
Jetzt muss Tasker noch als Reciever eingetragen werden, sofern dies nicht nach dem xDrip Update schon geschehen ist.
Dazu klickst du auf **Identifiziere Empfänger** und trägst hier folgendes ein: _achte genau auf die schreibweise jedes Zeichen muss exakt kopiert werden ansonsten bekommt Tasker keine werte, trenne die beiden reciever mit einem Leerzeichen nicht mit der Return-Taste_

`net.dinglisch.android.tasker` und `net.dinglisch.android.taskerm`

Wenn du gar keine Ahnung hast wie das alles aussehen muss dann [´Guckst du hier](https://imgur.com/gallery/Se9Psgp)

**Der lokale Broadcast ist nun aktiviert und xDrip sendet Werte an Tasker die Tasker nun empfangen kann.**




[hier](https://imgur.com/gallery/Se9Psgp) ist zu sehen wie das geht.


## Apps aus dem Playstore 


**Bitte alle herunterladen und installieren**

-    [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm&hl=de) ~ 3.59€ **einmalig**

-    [AutoApps](https://play.google.com/store/apps/details?id=com.joaomgcd.autoappshub)

-    [AutoTools](https://play.google.com/store/apps/details?id=com.joaomgcd.autotools) (Nur über die App AutoApps zu kaufen, muss gekauft werden) ~ 2,79€ **einmalig**

-    [Watchmaker](https://play.google.com/store/apps/details?id=slide.watchFrenzy)

-    [Watchmaker Premium](https://play.google.com/store/apps/details?id=slide.watchFrenzy.premium) ~ 6.99€ **einmalig**


Nachdem alle Apps gedownloadet sind, muss Auto Apps geöffnet werden, um die premium lizenz von AutoTools zu erwerben. 


     
### 02.Watchmaker Companion 


Damit das Watchface auf deiner Samsung Uhr angezeigt werden kann muss der Watchmaker Companion installiert werden.
Dieser Companion ist nichts anderes als ein Watchface welches nach dem insztallieren ausgewählt wird um dann 
die Watchfaces zu synchronisieren. Du kannst es ganz einfach über die Watchface Übersicht auf deiner Galaxy Watch auswählen
Wichtig ist das es die aktuellste Version ist Watchmaker Companion V5.9.0 
[Hier](https://watchmaker.haz.wiki/get_on_watch) findest du Infos über die Funktionen des Watchmaker Companions

Den Watchmaker Companion findest du im Galaxy Store

-  [Watchmaker Companion](http://apps.samsung.com/gear/appDetail.as?appId=slide.watchFrenzyw): 2.99€ **einmalig**








## 03. Berechtigungen


Nachdem alle Apps nun erfolgreich installiert wurden müssen diese
noch die notwendigen Berechigungen bekommen um alles von A nach B 
zu transportieren.

Das geht hier:
Einstellungen >Apps > Spezieller Zugriff.
Hier sind mehrere Menüpunkte zu beachten.

Wichtig sind folgende Punkte:
- Akku-Verbrauch optimieren       **-_Schalter für AutoTools, Watchmaker, Tasker deaktivieren_**
- Geräteadministrator-Apps         **-_Schalter für Tasker aktivieren und bestätigen_**
- Am-Anfang anzeigen                **-_Schalter für AutoTools, Tasker aktivieren_**
- Systemeinstellungen ändern         **-_Schalter für AutoTools, Tasker aktivieren_**
- Apps beim Datensparen zulassen      **-_Schalter für AutoTools, Watchmaker, Tasker aktivieren_**
- Zugriff auf Nutzungsdaten            **-_Schalter für AutoTools, Tasker aktivieren_**

Anschliessend muss Tasker noch als Eingabehilfe aktiviert werden.
Das geht hier Einstellungen/Eingabehilfe/Installierte Dienste
Hier muss Tasker aktiviert werden.

Nun fehlen noch die App spezifischen Berechtigungen

Dien findest du Einstellungen/Apps
Hier einfach die zuvor installierten Apps suchen,
anklicken und anschliessend **Berechtigungen** auswählen. 
Hier müssen alle Schalter aktiviert werden. 
Für folgende Apps 

**- AutoTools**
**- Tasker
**- Watchmaker



Alle benötigten Apps sind nun installiert und alle Einstellungen und Berechtigungen sind ebenfalls aktiviert.


 ## 04. Tasker Projekt importieren

Unter der Beschreibung befindet sich ein grüner Button "Import" den drückt ihr, anschließend 
öffnet sich Tasker und es erscheinen nacheinander 2-3 Meldungen die ihr mit "Yes/Ja" bestätigt.
Nun erscheint unten neben dem kleinen Häuschen ein xDrip Icon. Das ist das Zeichen dafür das alles hingehauen hat. 

Hier seht ihr wo wie ihr den Lokalen Broadcast aktiviert damit xDrip die Werte für Tasker verfügbar macht, sehr wichtig!! sonst läuft nix!
xDrip local Broadcast: 

    https://imgur.com/gallery/Se9Psgp  

Am Ende müsst ihr noch die EInstellungen im Watchmaker Watchface einstellen. dazu tippt ihr zweimal schnell auf das watchface es öffnet sich die watchmaker watchface Übersicht, links und rechts am Bildschirmrand erscheinen Pfeil mit denen ihr navigieren könnt. drück nach Links um die Einstellungen zu erreichen. Die einstellungen "Update Heart rate" und "Update Steps" stellt ihr bitte auf "On every Watch wake up" dann stellt ihr die Einstellungen "Enable Transisitions", "Enable Shaders" und "Enable Text Effects" auf ENABLE.

Wenn das erledigt ist seit ihr fertig und ihr könnt nun das Watchface entweder [hier direkt downloaden](https://github.com/wagnefrede/xDrip--Tasker-Tizen-Watchface-Integration/tree/master/Watchfaces)

Oder ihr sucht es in meinem Watchmaker Profil. Alle bisher erstellten Watchfaces werden in den nächsten Monaten auf dieses Anleitung angepasst. Das heisst es werden am Ende alle bisher veröffentlichten Watchfaces aus meinem Watchmaker Profil mit dieser Anleitung zu benutzen

 





# English



    **Please install the latest xdrip nightly from [here](https://github.com/NightscoutFoundation/xDrip/releases)** 
    
    
Then you have to activate the local broadcast. This is done in the settings in the "Inter-App Settings" menu.
here you see exactly what you have to do so that xDrip makes the values available for Tasker, very important !! otherwise nothing works!
xDrip local broadcast: 

    


### Apps from the playstore ~ 


 **Please download and install them all.**

-    [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm&hl=de) ~ 3.59€ **one-time payment**

-    [AutoApps](https://play.google.com/store/apps/details?id=com.joaomgcd.autoappshub)

-    [AutoTools](https://play.google.com/store/apps/details?id=com.joaomgcd.autotools) (Buy Premium only in AutoApps) ~ 2,79€ **one-time payment**

-    [Watchmaker](https://play.google.com/store/apps/details?id=slide.watchFrenzy)

-    [Watchmaker Premium](https://play.google.com/store/apps/details?id=slide.watchFrenzy.premium) ~ 6.99€ **one-time payment**

After you have downloaded all the apps, the first thing you do is open AutoApps. This app is there to purchase the full versions of Tasker’s plugins. You can now run the AutoTools license for € 1.79. If the purchase has been successfully completed, you can tell that the AutoTools is no longer grayed out but is now shown in color.

Open Tasker and AutoTools once and please confirm all permissions you are asking for. A request to switch off the battery optimization is also displayed, but usually only when you exit the app with the Back button.
No matter if you have a Samsung Smartwatch with Tizen OS or a Wear OS by Google Smartwatch. You definitely need the apps from the Playstore. All prices are only payable once. NO SUBSCRIPTION!

If you use a Samsung smartwatch, you also need one of these two apps from the Galaxy Store.
For the Samsung watch models GearS2, Gear S3 and Galaxy Watch (all versions) after installing you can find and select the Watchmaker Watchface like all other watch faces in the watch face overview on the watch or in the Galaxy Wearable app:
    
    **-Watchmaker Companion Legacy 2.49 € http://apps.samsung.com/gear/appDetail.as?appId=slide.watchFrenzy**

For the new Galaxy Active and Galaxy Active 2 models:

    **-Watchmaker Companion 2.99 € http://apps.samsung.com/gear/appDetail.as?appId=slide.watchFrenzyw**

For the Wear OS by Google Smartwatches you open after installing the Watchmaker app on the smartphone, you scroll down the Playstore on your Smartwatch there. Here you will find the Watchmaker Watchface installs it, then you can find and select it as usual directly from the watch in the Watchface overview or of course also from the Wear app on the smartphone.
ALL PRICES ARE FROM 03/17/2020 THESE PRICES WERE NOT COLLECTED BY ME
If you have installed all apps, you basically only have to grant the permissions for Tasker and AutoTools.

To do this, go to Settings, Settings> Apps> Special Access on your smartphone.
Here you will now see several menu items.

Starts at the first, goes through all menu items that I have marked yellow in this picture

    https://imgur.com/a/IiniWvW


Then you have to activate the app specific permissions.

You can do this under Settings / Apps there you will find all installed apps
Finds the previously installed apps from the list and then goes to Permissions. There you activate all switches.
You do that
-AutoTools
-Tasker
-Watchmaker

Now open AutoTools and Tasker once and confirm all questions about permissions that are displayed, you should also accept the notification in do not disturb mode, otherwise neither Tasker, AutoTools or Watchmaker can work properly if you have activated it.
You have already activated all permissions in advance, it may still be that the messages are displayed to you.

The apps are now all installed and you can import the Tasker project from me.

Click on the following link, you will be redirected to the Taskernet page in your browser.

       https://taskernet.com/shares/?user=AS35m8mlt5xx0ME%2BtNTXK6rFnQPs1RUb38m9tui3GLZpydqGl3C7iL1YYOsaI8lQbmAxMf%2B4&id=Project%3AxDrip%2B+Watchmaker+Project

Under the description there is a green button "Import" which you press, then Tasker opens and 2-3 messages appear one after the other which you confirm with "Yes".
Now an xDrip icon appears next to the little house. This is the sign that everything has worked.

At the end you have to adjust the settings in the Watchmaker Watchface. To do this, quickly tap the watchface twice. The watchmaker watchface overview opens, and arrows appear on the left and right of the screen with which you can navigate. press left to reach the settings. Please set the settings "Update Heart rate" and "Update Steps" to "On every Watch wake up" then you set the settings "Enable Transisitions", "Enable Shaders" and "Enable Text Effects" to ENABLE.

When this is done you are ready and you can now download the watchface [here directly](https://github.com/wagnefrede/xDrip--Tasker-Tizen-Watchface-Integration/tree/master/Watchfaces)

Or you look for it in my Watchmaker profile. All watch faces created so far will be adapted to this manual in the next few months. That means in the end all watch faces published from my Watchmaker profile will be used with these instructions



-    **-*Galaxy Gear 2, 3, 3Frontier, Galaxy Watch 42mm/46mm, Galaxy Watch Active, Galaxy Watch Active 2 *² For Android Wear Information please visit the Watchmaker Wiki [here](https://watchmaker.haz.wiki/get_on_watch)**
