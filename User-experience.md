# Doelgroep

De doelgroep van vervoerregio zijn de mensen die daar werken en een website moeten checken op de WCAG richtlijnen. Hun hebben hierdoor bijna altijd wel redelijken devices waardoor het bijvoorbeeld niet snel een probleem zou worden dat hun javascript uit zou vallen, wat met gatsby een groot ding is omdat hier de HTML met een return uit een javascript bestand komt. Dus als die weg zou vallen zou die pagina leeg terug komen, maar omdat dit hoogst waarschijnlijk bij vervoerregio niet zou gebeuren is dit niet een erg groot probleem.

# Tech stack

Om de user experience te testen heb ik meerdere testen gedaan zoals de lighthouse test en de performance test, hier heb ik genoteerd wat beter zou kunnen om de user experience te verbeteren en wat door gatsby zelf komt en dus een nadeel aan gatsby zou zijn.

## Lighthouse test
![](https://cdn.discordapp.com/attachments/793090681010257933/1169001393965760583/Schermafbeelding_2023-10-31_205220.png?ex=6553d063&is=65415b63&hm=3aa3c113fb12131a5a481ef4010bd82636854f8cc4efd711738acfae3eb090db&) <br>
Met de lighthouse test kwam ik erachter dat de performance van de website opzich al te doen was, een punt wat ik hieraan zou kunnen fixen is door de images een standaard width en height te geven, dit is dus iets wat ik zelf zou moeten verbeteren en heeft niks met gatsby te maken.

Een punt wat weer wat minder uit de lighthouse test komt is de accessibility, hier was het probleem dat ik geen lang attribute heb meegegeven wat weer onhandig is voor een screanreader, dit is dan weer een fout van mij en licht dus niet aan gatsby.

## Device test

Ik heb ook enkele device test uitgevoerd op mijn pagina om te kijken op welke devices hij te zien is. Ik heb hier gekeken naar desktop,mobile & tablet, de website zal nooit op mobiel bezocht worden maar hij is hier toch nog op te zien door de media query's waar ik gebruik van maak.