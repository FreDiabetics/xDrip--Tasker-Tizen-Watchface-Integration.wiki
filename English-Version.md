# These instructions will guide you through the setup step by step:

 **-[01.Install Apps](#install-apps)**

 **-[02.Watchmaker Companion](#watchmaker-companion)**

 **-[03.Permissions](#Permissions)**

 **-[04.Tasker](#import-tasker-project)**

 

# 01. Install Apps

**First the latest xDrip Nightly must be installed from [here] (https://github.com/NightscoutFoundation/xDrip/releases)** 
    
    
If the latest xDrip+nightly is installed and the local broadcast has not been activated before, you do this first. 
In the **Inter-App Settings** menu, activate the switch for **Local Broadcast** and **xDrip Web Service**
You also have to tick the boxes for **Send the displayed glucose value** and **Compatible Broadcasts**
Now Tasker must still be entered as a receiver, unless this has already happened after the xDrip update.
To do this, click on **Identify Reciever** and enter the following. _-pay close attention to the spelling of each character, everything must be copied exactly, otherwise Tasker will not get any values, separate the two recipients with a space not with the return key_

`net.dinglisch.android.tasker` and `net.dinglisch.android.taskerm`  

**The local broadcast is now activated and xDrip sends values to Tasker which Tasker can now receive.**





### Apps from the PlayStore 


**Please download and install them all**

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


