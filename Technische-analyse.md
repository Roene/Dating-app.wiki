In dit hoofdstuk is al mijn technisch onderzoek / analyse terug te vinden die ik gedaan heb tijdens dit project. 

# Inhoudsopgave
* [Terminal](https://github.com/Roene/Dating-app/wiki/Technische-analyse#Terminal)
* [Templating](https://github.com/Roene/Dating-app/wiki/Technische-analyse#Templating)
* [Editors](https://github.com/Roene/Dating-app/wiki/Technische-analyse#Editors)
* [GitHub](https://github.com/Roene/Dating-app/wiki/Technische-analyse#GitHub)
* [Linters](https://github.com/Roene/Dating-app/wiki/Technische-analyse#Linters)
* [Databases](https://github.com/Roene/Dating-app/wiki/Technische-analyse#Databases)
* [NPM](https://github.com/Roene/Dating-app/wiki/Technische-analyse#NPM)
* [Deployment](https://github.com/Roene/Dating-app/wiki/Technische-analyse#deployment)

# Terminal
Als developer werk je veel met de terminal. Aangezien ik met een Windows OS heb is aangeraden om Bash te gebruiken. Dit is eenvoudig te installeren via deze instructies [bash installatie](https://www.windowscentral.com/install-windows-subsystem-linux-windows-10). 

In de terminal kun zelf wat handige dingen instellen. Zo heb ik onder andere het weerbericht in mijn woonplaats als ik de terminal voor de eerste keer opstart. Dit kun je instellen in de `.bashrc`. Deze regel haalt het weerbericht voor mij op `curl wttr.in/Haarlem`.

Wat ook handig is in de terminal zijn **aliases**, deze kun je gebruiken zodat je niet constant door alle mappen hoeft te gaan maar zodat je met 1 command in de juiste map zit. Hier is een voorbeeld van mijn alias: 
`alias cdbackend='cd /mnt/d/school/herkansingen/backend'`. Voor Github kun je ook aliases gebruiken ` alias gs='git status'` mijn voorkeur gaat echter uit naar het volledig typen als ik iets met Git doe 👍 . 
![Terminal](https://i.imgur.com/xephP4G.png)                                                                                                         

# Templating
Je hebt 3 grote template engines die je zou kunnen gebruiken, dit zijn **pug**, **handlebars** en **ejs**. Om deze te gebruiken heb je sowieso NPM nodig om ze te installeren. In je express server geef je dan aan welke template engine je gebruikt. Dit doe je op de volgende manier 
```js
.set('view engine', 'ejs')
.set('views', 'views')
```
## Pug
Pug vind ik persoonlijk de minst handige om te gebruiken. Een voordeel van pug is wel dat je weinig code hoeft te schrijven. 
```js
-
var list = ["Uno", "Dos", "Tres", "Cuatro", "Cinco", "Seis"]
each item in list
  li= item
```
De code hierboven maakt een list item aan die in de browser gerenderd wordt.

## Handlebars 
Handlebars lijkt al iets meer op HTML en werkt op de volgende manier 
`<p>{{firstname}} {{lastname}}</p>`, dit stukje maakt als firsname en lastname bekend zijn een paragraph item aan die door de browser gerenderd wordt

## EJS 
EJS lijkt veel op html en de syntax ziet er zo uit 
```js
<h1><%=title%></h1>
<ul>
   <%for (var i=0;i<supplies.length; i++){%>
     <li>
         <a href='supplies/<%= supplies[i] %>'></a>
         <%=supplies[i]%>
     </li>
   <%}%>
</ul>
``` 
Het is misschien wat meer type werk maar doordat het veel op HTML lijkt vind ik het de fijnste template engine om te gebruiken voor dit project. Ook heb ik in eerdere projecten al ervaring op gedaan met EJS waardoor ik er er aan gewend ben geraakt om deze te gebruiken. 

# Editors
Als developer ga je veel met text editors werken. Iedereen heeft hierin zijn of haar eigen voorkeur. Toen ik begon met programmeren gebruikte ik **notepad++**, vervolgens ben ik overgestapt op **Sublime text editor 3** en sinds vorig jaar werk ik met **Visual studio code**. Elke text editor heeft zo zijn of haar voordelen. 

### Sublime
**Voordelen**
* Available for all Platforms.
* Outperforms every other editor. Unbelievable speed and performance.
* Takes only about 10 MB of space on your disk.
* Reliable.

**Nadelen**
* Takes some time to configure it, since you have to install a lot of plugins to really get everything out of it.
* Git integration isn’t the greatest.

### Atom ⚛
**Voordelen**
* Available for all platforms, even for Linux.
* It’s a Freebie!
* Amazing Git integration. But no wonder, since it comes from GitHub.
* A whole lot of users and tutorials on Medium.
* Best file-tree-view across all editors.
* Easy-to-use package-installer, and lots of packages and plugins available.
* Can be used as an IDE, not just for web development.

**Nadelen**
* Takes some time to get the right setup.
* Project manager possibilities are a bit limited but plugins can fix that
* It runs on Electron, so it is a bit slow and takes some time to respond, espacially with large repos.
* Don’t use large files, if you aren’t in love with laggs and bugs.

### Visual studio code 
**Voordelen**
* Available for all Platforms.
* It’s free.
* It’s fast.
* Git integration is good.
* Reliable and stable, doesn’t crash at all.

**Nadelen**
* No fancy features like a live-preview.
* I mean, it’s Microsoft …

Bron : [Comparison of the best text editors for web developers](https://medium.com/@m_ko/comparison-of-the-best-text-editors-for-web-developers-8562cc948a85)

## Mijn keuze
Ik vind visual code persoonlijk het fijnste werken. Je hebt een ingebouwde terminal die je zou kunnen gebruiken, de Git integratie vind ik makkelijk werken en er zijn veel extensies die je kan downloaden. Zo heb ik de extensie live share waarbij je met meerdere mensen tegelijk in hetzelfde bestand kan werken. Ook de optie live server is heel handig hoewel die voor dit project niet nodig is. Op aanraden van Andy een klasgenoot van mij heb ik ook nog een extensie gedownload die de icons van je bestanden duidelijker maakt. 
![Visual code](https://i.imgur.com/UT5pbRw.png)

# GitHub 
Binnen dit project gebruik ik GithHub om mijn code te delen. GitHub is een groot platform waarbij developers code online zetten. Op GitHub staat veel opensourcesoftware omdat de broncode door iedereen bekeken kan worden. GitHub ondersteund Git dat gebruikt wordt voor versiebeheer. Je hebt ook nog andere platformen zoals GitLab of Bitbucket waar je code op kan delen. 

## Hoe gebruik ik GitHub
Aangezien ik nu alleen werk werk ik vanuit de master branch. Ik maak geen gebruik van verschillende branches aangezien niemand anders de code aanpast. Wel probeer ik duidelijke commits te maken bij elke aanpassing die ik heb gedaan. Ook werk ik niet met verschillende branches omdat ik aan dezelfde feature werk. 

## Hoe GitHub te gebruiken in een team project
Het makkelijkste is om direct vanuit de master branch een development branch te maken. Vervolgens moet elk teamlid deze development branch lokaal hebben staan. Vanaf hier kun je dan per persoon verschillende feature branches gaan maken. Het beste is om de naamgeving hetzelfde te houden bijvoorbeeld `feature/<featurenaam>` maar dit zal je met je teamleden moeten overleggen. Als de feature klaar is kun je een pull request aanmaken zodat je de feature branch kan mergen met de development branch. Zo'n GitHub workflow kan er zo uit komen te zien :
![GitFlow](https://i.imgur.com/NLLooce.png)

# Linters
Code linters kun je gebruiken om je code aan standaard kwaliteitseisen te laten voldoen. Er zijn verschillende linters die voor verschillende talen werken. 

## JS Lint
**Pros**
* It comes pre-configured and is ready to go

**Cons**
* It is not user configurable
* It is not extensible — we cannot add custom rules
* It does not very good documentation
* Difficult to identify the rule which is failing
* No support for ES6 or React

## JS Hint
**Pros**
* It has very good community support
* Configurable — we can easily configure, enable/disable rules
* Has support for many libraries out of the box, like jQuery, QUnit, NodeJS, Mocha
* Supports basic ES6

**Cons**
* Difficult to know which rule is failing
* Not extensible — we cannot create custom rules
* Does not support React

**ES Lint**
**Pros**
* Completely configurable — we can configure/enable/disable any rule
* Extensible — We can create our own rules
* Has a rich set of existing rules as per best practices
* Completely supports ES6 and React
* Easy to understand output with rule names
* Rules are very well documented with examples
* Configured through a configuration file (json/yaml/js) — Easy to share configuration across team members
* Easy integration with IDE

**Cons**
* Needs initial configuration to get started
* A bit slow

Bron : [JavaScript Linting Tools Comparison](https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49)

## Mijn keuze
Ik heb gekozen voor ES Lint omdat dit de meest gangbare linter is. Ook heeft het support voor ES6 waarmee ik onder andere mee werk tijdens dit project. Ik heb ES Lint niet in mijn terminal geconfigureerd maar in mij editor. 
![ES Lint](https://i.imgur.com/RYbZgZM.png)

# Databases
## SQL vs NoSQL
Je hebt verschillende database types, SQL en NoSQL. SQL staat voor Structured Query Language. SQL wordt voornamelijk gebruikt voor het leggen van relaties binnen de database. In SQL wordt voornamelijk gepraat over tabellen. In deze tabellen kun je relaties leggen: 
* 1 op meer relatie.
* meer op 1 relatie.
* 1 op 1 relatie

In de SQL database heb je een primary key, deze is altijd uniek en vaak een integer. Ook is de SQL taal een aparte taal en kan een query er zo uit zien: 
```
connection.query('SELECT * FROM users WHERE username = ?', username, done)
```
Een SQL database zou er zo uit kunnen zien. 
![SQL database](https://i.stack.imgur.com/XZu6A.png)
Bron afbeelding : [SQL database afbeelding](https://stackoverflow.com/questions/57089768/sql-attendance-database-design)

NoSQL is een variant waarbij minder snel relaties worden gelegd dan een SQL database. Het voordeel van NoSQL is dat dat het geen eigen taal is. In dit project kan ik gewoon JavaScript gebruiken om data op te halen, dat zou er zo uit kunnen zien: 
```js 
const users = await User.find({ _id: {$ne: req.user._id} }).lean()
```
Bij NoSQL wordt vaak gepraat over collections in plaats van tabellen zoals bij SQL. Wat ook een voordeel is bij NoSQL is dat je verschillende documenten (data) naar de database kan sturen. Bij SQL zit je vast aan de structuur van je database. 

Ik had een lichte voorkeur voor SQL voor dit project maar nu ik bezig ben geweest met NoSQL zie ik daar ook de pluspunten van.

## MongoDB Atlas (DBaaS)
Tijdens dit project heb ik gekozen om met MongoDB Atlas te werken. Hierin kun je je eigen cluster aanmaken waarin jouw database draait. Dit heeft als voordeel dat je je database niet lokaal hoeft te draaien maar dat de database ergens anders draait. Een nadeel van een database op afstand is wel dat je altijd internet verbinding nodig hebt om deze te kunnen bereiken

# NPM
NPM maakt het leven van de developer een stuk makkelijker. NPM is Node Package Manager waarop developers hun code delen zodat andere developers het niet opnieuw hoeven schrijven maar dit kunnen hergebruiken. 

## Hoe te gebruiken
NPM packages kun je installeren door naar je terminal te gaan en `npm install --save <packageName>` in te voeren. Vervolgens kun je deze in je server file requiren 
```js 
const express = require('express')
```
De packages die je gebruikt binnen een project komen in je **package.json** te staan zodat je niet al je gebruikte packages hoeft te uploaden. Het enige wat je moet doen is als je iemands anders project opstart `npm install` te doen en alle gebruikte packeges worden geïnstalleerd voor je. Packages kun je ook global installeren door `npm install <packageName> -g` te doen, dit houd in dat deze package niet alleen voor dit project is maar globaal wordt geïnstalleerd. Als laatste heb je ook nog de **dev packages**, deze zijn voor de development. Een voorbeeld kan zijn **nodemon** die elke keer nadat je een file aanpast de server voor je restart. Een dev packages installeer je door middel van 
`npm install --save-dev <packageName>`

## Handige packages
Hieronder een aantal packages die ik gebruik binnen dit project. 

* [bcrypt](https://www.npmjs.com/package/bcrypt) voor het hashen van wachtwoorden in de database.
* [multer](https://www.npmjs.com/package/multer) voor het uploaden van files.
* [mongoose](https://www.npmjs.com/package/mongoose) voor het versturen van data naar de database. 
* [jwt](https://www.npmjs.com/package/jsonwebtoken) voor authenticatie van de gebruikers.

# Deployment
Als je applicatie klaar is voor gebruik kun je er voor kiezen om deze te deployen en om deze live te zetten voor andere mensen. Wel moet je opletten of je een static of dynamic website hebt om te hosten. 

## Static
Een static website / app hosten kun je doen bij GitHub. Dit is een voorbeeld van een static website die gehost wordt op GitHub pages. [Static-website](https://roene.github.io/frontend-data/datavis/)

## Dynamic
Om een dynamic website te hosten zijn er verschillende services. Een van de bekendere is [Heroku](https://dashboard.heroku.com/). Hier kun je een dynamic website hosten en bijvoorbeeld je GitHub koppelen zodat als je een commit maakt deze meteen op de live versie komt te staan. 

Hoe je precies moest deployen koste even wat tijd om uit te zoeken maar is uiteindelijk gelukt. Als eerste moet je een account aanmaken bij Heroku. Vervolgens moet je app aanmaken in Heroku, dat wijst zich stap voor stap. Daarna moet je de vertellen hoe je wilt deployen, het makkelijkste is om je GitHub repo te koppelen. Nu moet je nog **config vars** in gaan stellen bij het kopje *settings*. De config vars zijn hetzelfde als wat in je .env staan. De .env kan Heroku namelijk niet uitlezen en dan krijg je een error zoals deze. 
```
the `uri` parameter to `openUri()` must be a string, got "undefined". Make sure the first parameter to `mongoose.connect()` or `mongoose.createConnection()` is a string.',
``` 
Als je dit heb ingesteld moet je je server file nog aanpassen voor de port. Heroku voegt namelijk automatisch een port toe, zie [stackoverflow](https://stackoverflow.com/questions/15693192/heroku-node-js-error-web-process-failed-to-bind-to-port-within-60-seconds-of). Als alles gelukt is kun je deployen. 

Mijn live versie staat hier : [EreDate](https://eredate.herokuapp.com/). Let op mobile only 📱📱📱