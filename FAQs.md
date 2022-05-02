## What's 123Solar requirements ?
It just need a web server and PHP, no databases are needed. The calendar, json and curl extensions have to be enable in php. Your webserver must allow HTTP authentication

## Will 123Solar work with Windows ?
Not right now. The code will certainly need some minors tweaks to make it work. <br>
Still, the code will work on any unix-like. All you need is a communication application and a webserver with PHP.

## Which inverters does 123Solar support ?
For Aurora Power One, 123Solar rely on the communication application from Curtronics.com.<br>
For SMA, it rely on 485solar-get. For SMA over bluetooth, on SBF-spot.<br>
But there is also support for Danfoss, Delta, Effekta/Enersolis, Fronius, Omnik, Piko, JFY inverters, Voltronics Infinisolar 10k, ....

## Is it open-source ?
Yes, it is released under the GNU GPLv3 license (General Public License)

## So, it's free ?
Yes but Highcharts, the javascript charting library bundled in this package is free for non-commercial use only.

## Did i plan to use a database like MySQL or SQLlite ?
No. Database have pros and cons: They are useful when there's a need to search complex queries but we mainly need to read sequencials datas.<br> dB are also great to deal high loads of requests but here, there is no need to modify nor to cache lots of datas: it is a personal logger.<br>
123Solar put variables in shared memory as a cache. A dB will increase the RAM usage, 123solar can run smoothly on really low-powered devices. Over all, with a dB, the performance gain will not be significant or could even be worst.<br>
Plus: Damaged database may affect the rest of the application. Plain flat files eases importation/exportation, since you can edit files with an editor. It's easier to develop (at least for me). And finally, it is lightweight.

## Is a 5 minutes logging enough ?
A 5 min logging is more than enough to have relevant data.<br>
Still, the pooling of gauges and live data updates as much as possible !<br>
Can i run 123Solar once in a day to retrieve datas, start it later on or stop it earlier ?<br>
No, it's a logger. It should run continously or at least before down and after the sunset to get precise production datas.<br>
Also, a serious monitoring needs to run continuously.

## Is it multilingual ?
Yes, it is

## Is it support several inverters ?
Yes, there is systems with 9 inverters. Also, some use it with Power-one/SMA hybrid systems.

## Does it support triphased ?
Yes and it can be extended to 4 arrays (MPPT)

## Does it monitor an irradiation sensor ?
It can

## Can 123Solar send alarms and warning messages ?
Yes, it monitor inverter alarms and warnings as well as Grid Voltage, Riso and i Leak. 123Solar can send you an email and also use the Pushover service or Telegram to received instant notification on your mobile.

## Can 123Solar live feed PVoutput.org ?
Sure, check the [123solar team](https://pvoutput.org/listteam.jsp?tid=317)

## Can it feed PVoutput.org with consumption ?
Yes, there is 'wrapper'. Check the into config/pvoutput/consumption/ meterN household example

## Can i change the send PVoutput.org temperature ?
Check config/pvoutput/temperature/ and create your own

## Can i submit code or participate to the project ?
Sure, the code and the UI should respect the principle : Simple while powerfull.<br>
That mean simple to admin and to use, light-weight, fast, clean UI, less is more, etc..