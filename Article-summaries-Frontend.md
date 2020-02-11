# Aantekeningen van gelezen artikelen
## Artikel 1
### Javascript and the browser
Zonder browsers zou er geen Javascript zijn. 
Het internet verbind alle computers met elkaar en daardoor kun je vette dingen doen dit ontstond in de 1980s. De computer gebruikt het internet om bits naar andere computers te sturen. Deze communicatie verloopt goed omdat beide computers snapt hoe hij die bits moet lezen. 
Om deze communicatie goed te laten verlopen zijn er Netwerk protocollen die beschrijven hoe de communicatie in een netwerk moet gaan. Zo zijn er protocollen voor het versturen van een email en het delen van bestanden. 
VB: De  Hypertext Transfer Protocol (HTTP) dit is een protocol voor het ophalen van chunks of information zoals webpagina's of foto's. 

Het web
het World Wide Web is een set van protocollen en formats die er voor zorgen dat je web pagina's kan bezoeken in een browser. Web betekend dat je makkelijk kan linken tussen verschillende pagina's. Elke pagina op het web heeft een naam (Url, Uniform Resource Locator) en die bestaat uit een protocol (http://), een server (eloquentjavascript.net) en een path (op welke pagina je zit). 

## Artikel 2
### The document object model
Als je een webpagina in je browser opent word er een HTML bestand gelezen door je browser en wordt deze vertaald naar een pagina. Doormiddel van Javascript kan je live de data structuur veranderen. 

Document structuur:
Een HTML is een document waar verschillende tag's in andere tag's worden genest. bijvoorbeeld een h1,p,a in een body. Dat verschillende tag's in andere tag's genest zijn heet een DOM (Document Object Model) 
firstChild en lastChild kan je gebruiken om te navigeren door je dom. Ook previousSibling en nextSibling