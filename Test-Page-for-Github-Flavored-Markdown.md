---
layout: project
title:  "Food Rescue App"
image: /path/to/$Hauptbild
video:
tags:
authors: Matthias Ansorg
summary: Mit der Food Rescue App (vormals RealMHD-App) kannst Du herausfinden, ob Lebensmittel noch genießbar sind, indem Du deren Barcodes scannst. Hier erfährst Du die Entstehungsgeschichte und die Vision für die Zukunft dieser App. Außerdem berechnen wir mit einem neuen Ansatz, welchen Anteil an der Klimakatastrophe die Nahrungsmittelverschwendung hat.
---


# Ein wenig Geschichte

Ob Menschen wohl für eine bestimmte Rolle geboren oder genetisch prädisponiert sind? Ich habe es schon immer gehasst zu sehen, wie brauchbare Dinge weggeworfen werden. Als ich drei oder vier Jahre alt war, sah ich zum ersten Mal wie ein Sperrmüllauto mit seiner hydraulischen Presse Möbel zertrümmerte. Ich weinte. Und jetzt schreibe ich Software gegen Lebensmittel-Verschwendung. Man kann da einen Zusammenhang sehen …

<figure>
  <img src="honig.jpg" alt="ein Glas Honig von 1983"/>
  <figcaption>Bevor es die Food Rescue App gab, fand ich Honig von 1983 in einem verlassenen Haus. Und nun?</figcaption>
</figure>

Meine Erfahrungen mit der Rettung von Lebensmitteln begannen allerdings eher zufällig. In einem Festivalcamp in der Nähe von Kassel lernte ich zwei Wochen lang, vom Containern zu leben. Ich erntete wilde Kirschen und Pflaumen. Und dann aß ich mich durch 40-50 Gläser alten Rotkohl und war fertig, als die letzten Gläser 7,5 Jahre abgelaufen waren. Keines davon war schlecht geworden, und ich werde auch wieder lange abgelaufene Lebensmittel essen (zur Abwechslung aber bitte keinen Rotkohl mehr …). Nicht alles ging glatt beim Lebensmittel retten. Einmal habe ich etwas zu spät gelernt, dass eingelegte Heringsfilets verdorben sind wenn sie anfangen, wie Sprudelwasser zu schmecken. Ein andermal habe ich gelernt, dass eine größere abgelaufenes Menge Vollkorn-Dinkel-Knäckebrot dazu führt, dass mir eine Nacht lang schlecht ist. Ein Freund musste sich davon übergeben; wir haben dann recherchiert und Berichte gefunden, dass sogar einem Hund davon schlecht wurde.

<figure>
  <img src="rotkohl.jpg" alt="ein Gericht mit Rotkohl"/>
  <figcaption>Eines meiner vielen Gerichte mit gerettetem Rotkohl.</figcaption>
</figure>

Vielleicht lag es an dieser Erfahrung mit fragwürdigem Dinkel-Knäckebrot oder einfach an der Verschwendung in unserem Nahrungsmittelsystem allgemein – eines Morgens wachte dieser Freund mit der Idee auf, dass es eine App geben sollte um herauszufunden ob Lebensmittel noch genießbar sind. Diese App sollte so funktionieren, dass man sein Smartphone auf die allgegenwärtigen Strichcodes auf Lebensmittelverpackungen hält. Das war die Idee für [Food Rescue App](https://fairdirect.org/realmhd-app) (ursprünglich RealMHD-App genannt). Der Prototype Fund half uns dann, dies Wirklichkeit werden zu lassen.

Mit der Food Rescue App wollen wir unseren Mitmenschen ein Werkzeug an die Hand geben, das sie zu Experten und Expertinnenn für Lebensmittelabfälle macht. Sie sollen schnell und sicher beurteilen können, ob und wie sie ein fragwürdiges Lebensmittel noch verwerten können. Und wir wollen mit dieser App auch zu einem umfassenderen Sinneswandel beitragen, so dass Bürger anfangen, eine sachkundige Genügsamkeit dem übermäßigen Konsum vorzuziehen.

Was ich mir allerdings zu Beginn der Arbeit an Food Rescue App nicht vorstellen konnte, ist der oft so unklare Wissensstand zum Thema Lebensmittel retten. Es gibt sehr viele unterschiedliche Meinungen, sowohl übervorsichtige als auch unbedachte. Ich habe mein Möglichstes getan, all diese Inhalte in eine zugängliche Form mit verständlichen Erklärungen und leicht überprüfbaren Quellen zu bringen. Du kannst nun beurteilen, ob und inwieweit mir das gelungen ist; denn die Food Rescue App ist nun bereit zum Einsatz.


# Essen, Umwelt, Klima

Machen wir die Rechnung: Wie würden Umwelt und Klima profitieren wenn Lebensmittelabfälle in all ihren Formen vermieden würden? Im Jahr 2013 produzierte die Landwirtschaft im globalen Durchschnitt 9747 kcal pro Person, von denen 2353 kcal für den menschlichen Verzehr notwendig waren.<a id="cite_ref-1-1" href="#1"><sup>[1]</sup></a> Das bedeutet, dass (9747 kcal - 2353 kcal) / 9747 kcal = 75,9% aller Kalorien für etwas anderes als menschliche Ernährung verbraucht wurden (vgl. Grafik unten). Nahrungsmittelproduktion ist laut einer Studie (mit Daten von 2010) für 26% der globalen Treibhausgasemissionen verantwortlich.<a id="cite_ref-2" href="#2"><sup>[2]</sup></a> Zusammengenommen sind Lebensmittelabfälle also für 26% × 75,9% = 19,7% der globalen Treibhausgasemissionen verantwortlich.

Diese Zahl berücksichtigt noch nicht die Treibhausgasemissionen aus Landnutzungsänderungen, da diese schwer zu messen sind (und eine Quelle endloser Streiterein darstellen). Mit Landnutzungsänderungen sind beispielsweise die erhöhten Nettoemissionen aus der Landschaft gemeint, wenn ein Wald abgeholzt und in landwirtschaftliche Nutzfläche umgewandelt wird. Die FAO, eine Organisation der Vereinten Nationen, schätzt dass "wenn Landnutzungsänderungen berücksichtigt würden \[…\] wären die globalen Treibhausgasemissionen für die Phase der Nahrungsmittelproduktion mindestens 25 Prozent höher \[…\] und potenziell 40 Prozent höher".<a id="cite_ref-3" href="#3"><sup>[3]</sup></a> Geht man von einem Mittelwert von (40% + 25%)/2 = 32,5% aus, so erhöht dies den Anteil der Lebensmittelabfälle an den globalen Treibhausgasemissionen auf 19,7% + (19,7% × 32,5%) = 26,1%!

<figure>
  <img src="diagram.jpg" alt="Diagramm zur Verwendung Energie in Nahrungsmitteln"/>
  <figcaption>Globaler Nahrungsmittel-Energiefluss in kcal/Person/Jahr.<br/>
  (Quelle: Berners-Lee et al. 2018<a id="cite_ref-1-2" href="#1"><sup>[1]</sup></a>, verwendet unter CC-BY-4.0)</figcaption>
</figure>

Insgesamt kann also ein Viertel aller Treibhausgasemissionen vermieden werden, wenn wir Lebensmittel nicht länger verschwenden. Zum Vergleich: Die verbrauchsbasierten Treibhausgasemissionen der Volksrepublik China, des weltweit größten Emittenten, lagen bei 17,9%.<a id="cite_ref-4" href="#4"><sup>[4]</sup></a> Es mag unrealistisch hoch klingen, 26,1% für Lebensmittelabfälle zu veranschlagen. Und in der Tat werden wir diesen Wert nie auf Null bringen können, da es immer einige Abfälle bei Transport und Handhabung geben wird, und da Menschen stets zumindest einige tierische Produkte essen werden. Andere Studien schätzen den Beitrag von Lebensmittelabfällen zu den Treibhausgasemissionen auf 6%,<a id="cite_ref-5" href="#5"><sup>[5]</sup></a> oder bei Einbezug der Landnutzungsänderungen dann 6% + (6% × 32,5%) = 7,95%. Dieser niedrigere Wert berücksichtigt dann nur den Verlust von Nahrungsmitteln, die bereits für den menschlichen Verzehr bestimmt waren. Der höhere Wert von 26.1% berücksichtigt auch die Verluste in landwirtschaftlichen Betrieben, die Biokraftstoffproduktion, die Kalorienverluste durch die Fütterung von Vieh und durch Überkonsum. Ob 8% oder 26%, es ist es ein lohnendes, einfaches Ziel für den Klimaschutz, die Lebensmittelabfälle zu minimieren.

Aber selbst unser extremer Wert von 26% der Treibhausgasemissionen ist noch nicht die ganze Geschichte. Denn wir gehen davon aus, dass die Vermeidung von Lebensmittelabfällen kein neues Verhalten und keine wesentliche Verhaltensänderung fordern sollte, abgesehen von pflanzlicher Ernährung und dem Verzicht auf Biokraftstroffe aus Feldfrüchten. Wenn wir aber mehr Verhaltensänderungen akzeptieren, können wir auch die Möglichkeiten nutzen, die sich durch vermiedene Lebensmittelabfälle neu auftun. Die Auswirkungen auf die Treibhausgasemissionen sind dann noch größer. Zum Beispiel können neue Wälder auf Flächen angebaut werden, die nicht mehr für die Nahrungsmittelproduktion benötigt werden; in diesen neuen Wälder kann herumliegendes Totholz regelmäßig vergraben werden um so der Athmosphäre Kohlenstoff zu entziehen;<a id="cite_ref-6" href="#6"><sup>[6]</sup></a> auch können Verbraucher auf weniger klimaschädliche Lebensmittel umstellen, zum Beispiel Bohnen statt Reis; und schließlich können Stadtbäume durch Obstbäume und Vorgärten durch Hausgärten ersetzt werden.

Die Auswirkungen auf die Treibhausgasemissionen sind auch nicht der einzige Vorteil von weniger Lebensmittelabfällen. Es wird auch einfacher, Hunger und Unterernährung zu bekämpfen. Und wenn wir die nun brachliegenden Anbauflächen wieder in einen naturnahen Zustand versetzen, können Artensterben und Grundwasser-Knappheit in vielen Gebieten beendet werden.

Lebensmittelabfälle zu minimieren ist, wie jede Abfallvermeidung, eine sehr erschwingliche Intervention. Es braucht dazu keine neue Technologie oder Infrastruktur, sondern "nur" Wissen. Das ist eine gute Gelegenheit für Innovationen aus der Open-Source-Bewegung. Ein Ergebnis davon ist nun die Food Rescue App, die wir im Folgenden im Detail vorstellen.


# Die Food Rescue App im August 2020

Diese erste Version der Food Rescue App enthält Open-Source-Inhalte zur Lebensmittelrettung und eine Datenbank, in der Lebensmittel-Produkte mit Kategorien verknüpft sind. Wer den Barcode eines Lebensmittelprodukts scannt oder nach einer Lebensmittelkategorie sucht, erfährt aus der Anwendung dann alles, was diese zur Rettung dieser Lebensmittel weiß. Die Innovation ist hier, einen Barcode-Scanner mit Informationen zur Lebensmittelrettung zu kombinieren. Dies macht die Informationen leichter und schneller zugänglich als in jeder mir bekannten existierenden Lösung.

Unabhängig von der aktuellen Funktionalität habe ich eine Architektur gewählt, die eine zukünftige globale Nutzung der Food Rescue App ermöglicht. Das verlangsamte die Entwicklung zwar zuerst, aber diese Investition wird sich hoffentlich auszahlen. Konkret ermöglicht die gewählte Architektur die folgenden Funktionen und Anwendungsfälle:

* **Offline-Nutzung.** Die Anwendung bezieht alle Daten aus einer geräteinternen SQLite3-Datenbank. Du kannst die Anwendung daher ohne Internet nutzen, sei es in einem Supermarkt mit schwachem Mobilfunksignal, auf einem Segeltörn mit zu viel frisch gefangenem Fisch, oder wenn Du in einem dünn besiedelten Gebiet wohnst oder reist, in dem der Internetzugang teuer oder unzuverlässig ist. Die Datenbank ist mit 27 MiB relativ kompakt, so dass es (noch) nicht notwendig ist, sie nach Weltregionen aufzuteilen. Zur Zeit enthält die Datenbank 448 224 Lebensmittel-Produkte, 9818 Lebensmittelkategorien und 674 021 Zuordnungen von Kategorien zu Produkten. Das sind alle relevanten Inhalte aus dem Open Data Projekt [Open Food Facts](https://world.openfoodfacts.org/), das uns als Datenquelle dient. Die Download-Größe der Datenbank beträgt 10,6 MiB – so groß wie 3-4 Fotos.

* **Mehrsprachiger Gebrauch.** Die Benutzeroberfläche und die Inhalte der Anwendung sind auf Deutsch und Englisch verfügbar, und weitere Sprachen können einfach hinzugefügt werden. Die Namen der Lebensmittelkategorien sind ebenfalls mehrsprachig vorhanden; sie sind in den sieben Sprachen mit mehr als 1000 Einrägen bereits praktisch einsetzbar, nämlich auf Deutsch, Englisch, Französisch, Niederländisch, Spanisch, Italienisch und Finnisch.

* **Mobile und Desktop-Nutzung.** Ohne Änderungen am Quellcode ist die Anwendung sowohl eine echte Desktop-Anwendung als auch eine echte mobile Anwendung. Ermöglicht wird dies durch das Open-Source-Framework [KDE Kirigami](https://kde.org/products/kirigami/) zur Erstellung von Benutzeroberflächen auf der Basis des plattformübergreifenden Frameworks [Qt](https://www.qt.io/). Kirigami ist im Moment noch eine Nischentechnologie und wird von den Entwicklern nicht besonders beworben, aber es funktioniert gut und ermöglicht echtes "write once, run everywhere". Wenn Du Kirigami ausprobieren möchtest, findest Du meine [Installationsanleitung](https://github.com/fairdirect/foodrescue-app#5-development-guide) vermutlich nützlich.

* **Plattformübergreifender Einsatz.** Bisher wurde die Food Rescue App sowohl unter Android als auch unter Linux getestet. Sie unterstützt aber alle Plattformen, auf denen Qt verfügbar ist. Dazu gehören die [offiziell unterstützten Plattformen](https://doc.qt.io/qt-5/supported-platforms.html) Linux, macOS, Windows, Android, iOS und UWP ("Windows Mobile"). Darüber hinaus ist es möglich, ohne größeren Aufwand auch die kleineren mobilen Plattformen [Ubuntu Touch](https://en.wikipedia.org/wiki/Ubuntu_Touch), [Sailfish OS](https://en.wikipedia.org/wiki/Sailfish_OS) und [LineageOS](https://lineageos.org/) zu unterstützen. Dies ist für Qt-basierte Anwendungen eine gute Möglichkeit, die Vorherrschaft der beiden großen, von der Industrie dominierten mobilen Plattformen aufzubrechen.

* **Einsatz auf alter oder langsamer Hardware.** Die Anwendung ist so konzipiert, dass sie auch auf ressourcenschwacher Hardware verwendet werden kann. Dies können ältere Geräte sein, oder auch einfache Android-Geräte wie sie zum Beispiel in Indien verbreitet sind. Ermöglicht wird dies durch kompilierten C++-Code. Die native Performance auf allen Plattformen ist insbesondere für die Barcode-Scanner-Funktion relevant. Sie übertrifft die von Barcode-Scannern in JavaScript und Java; letztere sind sonst die am meisten verbreitete Option für Android-Anwendungen.

Diese Architektur ist noch nicht perfekt. Aufgrund von Qt QML – der Technologie, die auf der Kirigami basiert – enthält die Anwendung etwas JavaScript-Code und eine virtuelle JavaScript-Maschine. Diese bietet keine native Performance, wird aber auch nicht für performance-kritischen Code verwendet. Diese Situation wird bei Erscheinen von Qt 6 gelöst, denn dann wird es möglich, QML zu echtem C++-Code umzuwandeln.<a id="cite_ref-7" href="#7"><sup>[7]</sup></a> Eine weitere Herausforderung besteht darin, dass auf Systemen ohne einen geeigneten Paketmanager die Qt-Bibliotheken bei der Verteilung der Anwendung mitgeliefert werden müssen. Dadurch erhöht sich die installierte Größe von 400 kiB (unter Linux) auf 37 MiB (unter Android). Qt muss aber bei weitem nicht so groß sein; es hat sich bloß bisher niemand um dieses Problem unter Android und iOS gekümmert. Ich habe Techniken entdeckt, um diese Größe in einer zukünftigen Version um mindestens 75% zu reduzieren ([Details](https://dynalist.io/d/To5BNup9nYdPq7QQ3KlYa-mA#z=dI8VwnzUsz7jXpZFlJJPQUaR)).


# Vision

Wir haben gesehen, was die Food Rescue App bisher kann – noch nicht besonders viel, aber es ist ein Anfang. Was aber steckt noch drin in dieser Idee? Was ist das volle Potenzial einer kleinen Anwendung wie dieser für die großen Ziele Klimaschutz, des Artenschutz und Nahrungsmittelsicherheit für alle?

Kollektive Lebensstil-Änderungen können enorme Auswirkungen haben und sind sofort umsetzbar. Dies wird in der Studie "1.5 Degree Lifestyles" skizziert<a id="cite_ref-8" href="#8"><sup>[8]</sup></a> und durch die COVID-19-Pandemie veranschaulicht. Zwei Szenarien sind realistisch, um kollektive Lebensstil-Änderungen zu erreicen: entweder ein politischer Wandel, der dem Klimaschutz Vorrang gibt und viel radikaler eingreift, zum Beispiel mit nationaler Kalorienrationierung; oder ein gigantischer Kulturwandel hin zu Genügsamkeit und einem Leben innerhalb unserer ökologischen Grenzen.

Was auch immer uns letztendlich bewegt, unseren Lebensstil zu ändern: sobald jemand aktiv versucht, Lebensmittelabfälle zu vermeiden, kann eine Anwendung wie Food Rescue App erstaunlich viel helfen. Denn ich habe während der Entwicklungsphase entdeckt, dass es bei der Vermeidung von Lebensmittelabfällen um viel mehr geht als um "Kann ich das noch essen?" oder "Wie kann ich diese Lebensmittel nächstes Mal besser lagern?” Hier sind meine Szenarien für alle Möglichkeiten, wie Food Rescue App in einer zukünftigen Version helfen kann, Lebensmittelabfälle zu vermeiden:

* **Ökologisch schädliche Lebensmittel vermeiden.** Lebensmittel unterscheiden sich je nach Art und Produktionsmethode stark in ihren ökologischen Auswirkungen. Tierfutter und Biokraftstoffe sind zum Beispiel die Hauptquellen für Lebensmittelverluste, wie oben gezeigt. Food Rescue App würde dann etwa von tierischen Produkten abraten, die Verfüttern von Mais usw. hergestellt wurden, und würde auf die enthaltene Lebensmittelverschwendung hinweisen.

    Es gibt bereits Labels zu einzelnen ökologischen Aspekten der Nahrungsmittelpoduktion, wie z.B. "vogelfreundlicher Kaffee". Es gibt aber bisher keinen Ansatz, die gesamte ökologische Auswirkung eines Lebensmittels zu berechnen. Mit genügend Daten könnte ein solches kombiniertes Label unabhängig vom Hersteller berechnet und von der beratenden Anwendung dargestellt werden. Zu den zu berücksichtigenden Auswirkungen würden der Schutz von Regenwäldern, Insekten, Bienen und Grundwasser gehören, aber auch Beschäftigungs- und Handelsethik, Tierschutz, Intensität der Treibhausgasemissionen, Energieverbrauch beim Transport usw..

* **Richtige Lagerung.** Dies gehört zu den Grundlagen und ist zu einem guten Teil schon in Food Rescue App enthalten. Es geht darum, wie man Lebensmittel in der Speisekammer, im Kühlschrank, in der Tiefkühltruhe so lagert, dass sie nicht verderben. Dazu gibt es etliche Details zu beachten, vor allem wenn es un schwierige Bedingungen geht wie z.B. um eine Familie in den Tropen, die sich keinen Gefrierschrank leisten kann.

* **Anleitungen zur Konservierung.** Es gibt viele Möglichkeiten, Lebensmittel im Haushalt zu konservieren. Das hilft vor allem dann, wenn die Standard-Lagermöglichkeiten (Kühlschrank und Gefrierschrank) nicht anwendbar oder verfügbar sind. In westlichen Gesellschaften ging viel von diesem Wissen verloren, aber es kann wiederbelebt werden.

* **Restentleeren von Verpackungen usw..** Lebensmittelreste in Verpackungen, Töpfen und Pfannen sind auch Lebensmittelabfälle. Die Beratungs-Anwendung würde passende Tipps sammeln und präsentieren, um Abfälle hier zu vermeiden.

* **Alterungs- und Verderbssymptome von Lebensmitteln.** Der Verzehr fragwürdiger Lebensmittel ist Vertrauenssache, und manche möchten dazu gerne erst alle Details verstehen. Dazu ist es hilfreich, die Prozesse und Symptome des Alterns und Verderbens von Lebensmitteln detailliert zu erklären. Als Beispiele: Die weiße Proteinkristallisation bei Kapern und die weiße Fettblüte bei gealterter Schokolade sind völlig harmlose Veränderungen.

* **Retten von verdorbenen Lebensmitteln.** Nicht alle verdorbenen Lebensmittel sind völlig ungenießbar. Es gibt zum Beispiel Möglichkeiten, gekeimte Kartoffeln zuzubereiten, saure Milch zu verwenden und überreife Früchte für alkoholische Getränke zu verwenden. Und bei einigen wenigen Kategorien von verschimmelten Lebensmitteln ist der Verzehr unbedenklich, nachdem der Schimmel großzügig entfernt wurde.

* **Wild wachsende Nahrungsmittel und Nachernte.** Einige Projekte wie [Mundraub](https://mundraub.org/) veröffentlichen Standorte von wild wachsenden Früchten und auch von Früchten, die deren Besitzer "öffentlich zugänglich" gemacht haben. Andere Projekte wie das [Gleaning Network](https://en.wikipedia.org/wiki/Gleaning_Network) fördern das Sammeln von nicht geernteten landwirtschaftlichen Erzeugnissen. Food Rescue App kann dazu beitragen, zur richtigen Zeit die notwendigen Arbeitskräfte für diese Projekte zu gewinnen, indem die nächstgelegenen Standorte und Ereignisse zur Erntezeit dargestellt werden.

* **Überschüssige Nahrungsmittel spenden.** Manchmal gibt es von geretteten Lebensmitteln einfach zu viel, um sie zu essen oder zu verarbeiten, bevor sie verderben. Eine schnelle Information darüber, wie und wo man sie vor Ort spenden kann, würde dazu beitragen, alle diese Lebensmittel sinnvoll zu verwenden.

* **Essbare Bestandteile.** Von vielen Pflanzen ist deutlich mehr essbar als wir traditionell essen. Zum Beispiel können die Stängel von Brokkoli, die Samen von Jackfruits und die Samen von Mangos zubereitet und gegessen werden. Ebenso ist in etwa die Hälfte der nach dem Filletieren übrig bleibenden Fischreste noch essbar.<a id="cite_ref-9" href="#9"><sup>[9]</sup></a>

* **Vermeidung von Verpackungsabfällen.** Neben den Lebensmitteln selbst enthält deren Verpackung ebenfalls Ressourcenverschwendung. Wenn also Food Rescue App den Verbrauchern alternative Produkte aus demselben Geschäft empfiehlt, die weniger verschwenderisch verpackt sind, könnte das die Hersteller allmählich zu nachhaltigeren Verpackungen bewegen.

* **Wiederverwendung und Recycling.** Selbst wenn Lebensmittel verderben, ist das Wegwerfen nicht die einzige Option. Das Gleiche gilt für nicht essbare Teile von Lebensmitteln. Jede zusätzliche Verwendung vor dem endgültigen Wegwerfen ist Abfallvermeidung und Ressourcenschutz. So ist z.B. verbrauchter Kaffeesatz ein stickstoffreicher Dünger, verbrauchte Zitronenhälften können beim Geschirrspülen anstelle von Waschmittel verwendet werden, und vor allem ländliche Haushalte können davon profitieren, mit selbst produziertem Biogas aus Küchenabfällen zu kochen.

* **Förderung der Kompostierung und des Gartenbaus zu Hause.** Die ultimative Abfallvermeidung ist, alle anfallenden Bioabfälle wiederzuverwerten. Hauskompostierung und Gartenbau sind Möglichkeiten dazu, und mit den richtigen Ideen ist dies sogar auf dem Balkon einer Stadtwohnung möglich. Hausgärtnerei hat etliche ökologische Vorteile. Dazu gehören die Produktion von frischen Kräutern, Obst und Gemüse; die Lösung des Frischhalte-Problems indem man die Ernte einfach ein wenig hinauszögert; und die Tatsache, dass die Gartenarbeit im Hinterhof und auf dem Balkon keinen ökologisch wertvollen Platz verbraucht. Food Rescue App kann Tipps für den Hausgarten mit anderen Inhalten gemischt präsentieren. Wenn ein Anwender zum Beispiel die Haltbarkeit von getrocknetem Basilikum nachschlägt, würde das die Anwendung auch anmerken: Wussten Sie, dass Sie frisches Basilikum auf dem Fensterbrett anbauen können und dass es viel besser schmeckt als getrocknet?

Über die Vermeidung von Lebensmittelabfällen hinaus dieselbe Anwendung auch zum Thema Ressourcen-Effizien allgemein beraten. Dazu gehört Strom sparen, Frischwasser und Heizöl sparen, Müllvermeidung und die Vermeidung von Autofahrten. Persönlich wohne ich die meiste Zeit in einem umgebauten Oldtimer-LKW und kann aus dieser Erfahrung sagen, dass es recht einfach ist, den durchschnittlichen mitteleuropäischen Ressourcenverbrauch in all diesen Bereichen um mehr als 80% zu senken. Ich hoffe, dass wir ein solches Maß an Genügsamkeit nicht kollektiv praktizieren müssen, um unsere Zivilisation vor einer Klimakatastrophe und dem ökologischen Kollaps zu retten. Aber wenn doch, dann will ich, dass wir alle wissen, wie das geht.


----

# Fußnoten

1. <a id="1"/> Berners-Lee, M., Kennelly, C., Watson, R. und Hewitt, C.N., 2018. [Current global food production is sufficient to meet human nutritional needs in 2050 provided there is radical societal adaptation](http://doi.org/10.1525/elementa.310). Elem Sci Anth, 6(1), S.52. Auszüge werden unter einer Creative-Commons-Attribution-4.0-Lizenz verwendet. [↩](#cite_ref-1-1) [↩](#cite_ref-1-2)

2. <a id="2"/> Poore, J., Nemecek, T., 2018. [Reducing food’s environmental impacts through producers and consumers](https://science.sciencemag.org/content/360/6392/987). Science, 360(6392), S. 987-992. [↩](#cite_ref-2)

3. <a id="3"/> FAO: [Food wastage footprint: Impacts on natural resources](http://www.fao.org/3/i3347e/i3347e.pdf). S. 16. [↩](#cite_ref-3)

4. <a id="4"/> Die Daten in der von uns verwendeten Studie über Verluste im Nahrungsmittelsystem (siehe Poore und Nemecek, 2018) stammen aus dem Jahr 2010. Zur Vergleichbarkeit verwenden wir für China die Emissionszahlen von 2010. Laut dem CAIT Climate Data Explorer des World Resource Institute emittierte China im Jahr 2010 9,8 GtCO2eq oder 21% der weltweiten Emissionen. Ihre handelsbereinigten bzw. verbrauchsbasierten Emissionen waren 2010 laut "“Our World in Data: CO2 and Greenhouse Gas Emissions: [Consumption-based (trade-adjusted) CO2 emissions](https://ourworldindata.org/co2-and-other-greenhouse-gas-emissions#consumption-based-trade-adjusted-co2-emissions)” um 14,59% niedriger. Daraus ergeben sich 9,8 GtCO2eq × (1 - 0,1459) = 8,37 GtCO2eq-Emissionen bzw. 21% × (1 - 0,1459) = 17,94% der globalen Emissionen nach Bereinigung um die exportierten Emissionen. [↩](#cite_ref-4)

5. <a id="5"/> Our World in Data: [Food waste is responsible for 6% of global greenhouse gas emissions](https://ourworldindata.org/food-waste-emissions). [↩](#cite_ref-5)

6. <a id="6"/> Zeng, N. 2008. [Carbon sequestration via wood buria](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2266747/). In: Carbon Balance and Management, Jahrgang 3 (2008). DOI: [10.1186/1750-0680-3-1](https://dx.doi.org/10.1186%2F1750-0680-3-1) [↩](#cite_ref-6)

7. <a id="7"/> Einzelheiten finden Sie in [meiner Antwort auf Stack Overflow](https://stackoverflow.com/a/62393490) auf die Frage "Wird QML zur Kompilierungszeit in nativen Code übersetzt oder wird es zur Laufzeit so interpretiert, wie JavaScript in Webbrowsern ausgeführt wird?" [↩](#cite_ref-7)

8. <a id="8"/> Aalto University Department of Design: [1.5 Degree Lifestyles](https://www.aalto.fi/en/department-of-design/15-degree-lifestyles). [↩](#cite_ref-8)

9. <a id="9"/> Für ein ziemlich drastisches Experiment, das diese Zahlen illustriert, [vergleiche das Video](https://youtu.be/f1x8b4rifAc?t=695) des YouTube-Segelkanals "Sailing into Freedom". [↩](#cite_ref-9)
