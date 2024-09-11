Welcome to the sarreraHariak wiki!

# Multiataza eta hariak Javaz (Thread & Runnable) 

Wiki honetan, Javako Threads edo hariekin lan egiteko moduak ikusiko ditugu. Adibide praktiko bezala aukerkeztuko da, programazio konkurrentea (_multiprogramazioa_) eta programazio paraleloa (_multiataza_) teorikoki argitu ostean egin ere. 

Funtsean, multiatazak hainbat prozesu aldi berean exekutatzeko aukera ematen digu; hau da, modu konkurrentean, eta, beraz, horrek aukera ematen digu denbora laburragoan exekutatzen diren eta eraginkorragoak diren programak egiteko. Ezin ditugu prozesu amaigabeak modu konkurrentean exekutatu, hardwareak bere mugak baititu, baina gaur egun nukleo bat baino gehiago dituzte ordenagailuak. Prozesadore bakoitzak prozesu bakarra hartu dezake. Beraz, bi nukleoko prozesadore batean bi prozesu batera exekutatu litezke. Programak kodetuko ditugu libutegi bereziekin ahalik eta etekin onena ateratzeko hardware baliabideeei. Azalpenak arintzearren irudietan dakusagu 4 prozesu exekutatu behar dituen programa sekuentzial bat dugula: eginbeharrak bata bestearen atzetik zerbitzatuko dira. Zeregin horietako bakoitzak denbora bat beharko duela aurreikusi daiteke: 

![](https://jarroba.com/wp-content/uploads/2014/05/Threads_Un_unico_hilo.png)


Sekuentzialki egin beharrean, 4 harirekin egingo bagenu, programak 20 segundo baino ez lituzke beharko exekutatzeko, hau da, prozesurik luzeena exekutatzeko beharko lukeen denbora. Hori litzateke ideala (jakina!) baina errealitatean kode guztia ez dago paralelizatzerik. Traba da baita ere modu eraginkorrean abiaraz ditzakegun paraleloko prozesuen kopuruaren muga. Ez dugu sarrera honetan jardungo horretaz helburua ez baita besterik ikustea baino  Java lengoian hariak martxan adibide argigarri batekin.

