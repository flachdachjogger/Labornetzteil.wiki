# Cisco (34-1535-01) als Labornetzteil 
***
![](https://imgur.com/0cbwrIY)

...Zu Twitterpost: [Twitter](https://twitter.com/_dritter/status/1081385050330091520)


In meinem Fall gekaufte Hardware:

* 2x DPS5020    
Bezugsquelle: direkt beim Hersteller per Alibaba
Kosten: ca.40$ /Stk mit Bluetooth und USB
[rdTech](https://rdtech.en.alibaba.com/?spm=a2700.details.cordpanyb.1.6f8a1446L4ZRKb) Schnittstellen wie USB oder Bluetooth geht nicht auf einmal. Man muss sich entscheiden was man davon nutzen möchte, entweder Bluetooth oder USB.
Open DPS bei bedarf: [OpenDPS](https://johan.kanflo.com/category/opendps/)

* 1xVPE (8 Stk.) Packung Gummifüße Schraubbar
Bezugsquelle: Amazon
Kosten: 8€
[Gummifüße](https://www.amazon.de/Adam-Hall-Hardware-4909-M8/dp/B00SJFDVEU/ref=pd_lpo_sbs_60_t_2/259-6431045-7866615?_encoding=UTF8&psc=1&refRID=X9FBZG7PT4HE3YPGZSMA)

* 1x Leergehäuse
Bezugsquelle: Reichelt
Kosten:10€
Habe mich für dieses Gehäuse entschieden weil es ganz gute Maße hat um das Rückteil des Cisco Netzteils abzudecken. Bezugsquelle muss nicht Reichelt sein, Hab es nur dort bestellt weil ich noch was anderen von dort gebraucht habe.
[Gehäuse](https://www.reichelt.de/universalgehaeuse-serie-1591-113-x-193-x-61-mm-schwarz-1591xxebk-p221302.html?&trstct=pos_0)

* 2x Bananenbuchsen
Bezugsquelle: Amazon
Kosten: 3,19€
Sind nicht die selben wei bei mir aber die Dinger haben nen 19mm Abstand IIRC Standart dass das Stecken von BNC Adaptern beispielsweiße ermöglicht.
[Bananenbuchsen](https://www.amazon.de/MagiDeal-Bananenstecker-Lautsprecher-Bananen-Buchse-40x32x12mm-wie-beschrieben/dp/B078VZSH6S/ref=sr_1_cc_1?s=aps&ie=UTF8&qid=1546806991&sr=1-1-catcorr&keywords=19mm+bananenbuchsen)

* Schrauben. (M5)
Dazu wurden keine bestimmten Schrauben benötigt. Hatte die Schrauben rum liegen, für gut befunden und verbaut. Es gehen genauso M4 Schrauben.
Die dienen nur dazu das Leergehäuse für die DPS5020 an das Cisco Gehäuse zu schrauben.

* Kabel 2,5qmm ² Länge ca. 0,75m
Die Kabel dienen dazu die Kabel vom Cisco Netzteil zu verlängern damit sie in das Leergehäuse reichen und die DPS Module an die Bananenbuchsen zu verbinden.
Die Kabel hab ich dazu nicht extra bestellt sondern hatte ich noch rum liegen.

* Festwiderstand 100kohm (leistung egal, sollte jedenfalls kleine baugröße haben 1/4 W oder kleiner) und einen [Trimmpoti](https://www.amazon.de/Hrph-Sortiment-Multiturn-Widerstand-Potentiometer/dp/B07195TGNT/ref=sr_1_1?s=ce-de&ie=UTF8&qid=1546809731&sr=1-1&keywords=trimmpoti) mit 200Kohm.
Die Widerstaände werden in Reihe geschalten und ermöglicht das feintrimmen und manipulieren der Cisco Netztelspannung.
Default sind es 42VDC, mit den Trimmer ist es möglich die Spannung auf ca.50V hoch zu schrauben.

