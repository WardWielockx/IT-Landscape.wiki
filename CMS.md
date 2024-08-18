# Inleiding tot jouw gekozen CMS:
## Korte uitleg over welk CMS je gekozen hebt, en waarom.
Ik heb gekozen voor Drupal. Dit is een CMS ontwikkeld door een Belg, Dries Buytaert. Drupal is een flexibel en krachtig management systeem voor de ontwikkeling van websites. Verder zal ik de concepten verder toelichten die dit bevestigen. Hiernaast zal mijn stage ook gaan over webdeveloping met Drupal, dus deze opfrissing en verdieping is zeer handig.

## Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.
### *  Security
Het eerste concept dat ik ga uitleggen is security. Drupal voorziet de ontwikkelaar van een duidelijk overzicht van alle rollen van de gebruikers van de website met hun bijhorende rechten. De ontwikkelaar kan aanvinken wat welke rol kan zien, aanpassen, toevoegen...
![Security](https://github.com/WardWielockx/IT-Landscape/assets/148940260/d64859be-f782-44a9-bafd-e589f956fdc5)

### * Content Type
Het is mogelijk om een blauwdruk te maken van een webpagina die meermaals gebruikt wordt. Hierin kan de compositie van de content beschreven worden.
![ContentType](https://github.com/WardWielockx/IT-Landscape/assets/148940260/1ab946a9-d072-419b-8d27-def3f6f58b50)

### * Taxonomieën 
Door gebruik te maken van relevante termen die verschillende content types of pagina's aan elkaar linken kan je een taxonomie opstellen. Dit kan later gebruikt worden voor menu's (hoofdmenu of zijbalk) die zorgen voor een handige en vlotte user experience en navigatie van de website.

### * Views
Simpelweg een lijst van content types. Deze kunnen op verschillende manieren worden getoond.

### * Compositie
Misschien niet de officiële term voor dit concept, maar dit puntje slaat op de menu's en blocks van de pagina. Het is mogelijk om de display van de webpagina's te organiseren. De menu's kunnen gevormd worden door middel van de hierboven vermeldde taxonomieën. Blocks zijn kleine velden van de pagina die verschillende soorten content kunnen tonen. Samen vormen ze de inhoud van de pagina.

### * Modules
Dit is een belangrijk concept. Drupal voorziet zelf een 'basis' pakket aan functionaliteiten en features. Je kan je pagina uitbreiden door modules te downloaden. Deze zijn gemaakt door andere ontwikkelaars, waaronder zelfstandigen. Zo zijn er modules waarmee je een webshop kan maken, cookies kan toevoegen. Of heb je nog een privacy verklaring nodig? Er zijn genoeg modules die dit voorzien. De mogelijkheden zijn zeer gevarieerd. Door gebruik te maken van modules kan je van je website iets uniek maken en een eigen richting ingaan.

### * Themes
Wanneer je website voorzien is van features, ziet hij er op vlak van styling nog steeds hetzelfde uit. Net zoals de modules kan je een theme downloaden gemaakt door een andere ontwikkelaar. Als je nog specifiekere aanpassingen wil maken - want soms kan een stylingkeuze in de theme ervoor zorgen dat een block niet of slecht in beeld komt, of is er gewoon iets wat je nog net iets anders wil - kan je zelf in de code duiken en de aanpassingen maken. De website is geschreven met PHP. 

### Voor- en nadelen
Drupal is open-source. Dit brengt op zich al verschillende voor- en nadelen met zich mee. Zo is er een enorme community gebouwd door vrijwilligers en ontwikkelaars van modules, maar dit betekent ook dat alle informatie niet altijd even relevant of waardevol is. Hiernaast is er ook geen garantie dat er voor een bug in een module altijd een oplossing is, of zal komen. Dit komt omdat veel modules niet altijd onderhouden worden of out dated zijn. 

Als tweede heeft Drupal een zeer steile leercurve wanneer men in de code duikt. Dit heeft te maken met de manier waarop Drupal zelf in elkaar zit. Heel veel moeilijkheden zijn eigen aan Drupal. Als voorbeeld: wanneer je een eigen custom form pagina wil maken, zijn er specifieke manier voorzien om de velden af te handelen en de data in de velden die ingediend dienen te worden in te lezen en op te vragen. Omdat programmeurs best dependency injection toepassen en dus een servicelaag toevoegen voor de module, is het belangrijk om het verschil te kennen tussen een configuratieform (een form enkel toegankelijk voor de admin) en een openbare form voor elke gebruiker. Bij het eerste moet je gebruik maken van een specifieke werkwijze om de service laag toe te voegen. Dit is een enorm specifiek probleem, maar dat is nu ook net mijn punt: Drupal kent zeer veel moeilijkheden die enkel bij Drupal van toepassing zijn, en dan heb ik het nog niet over theming gehad. De werking van theming leg ik hieronder uit. 

Een derde punt is dat Drupal, zoals andere CMS'en, steeds updateten, waardoor het na elke grote update aanvoelt alsof je steeds moet bijleren om mee te zijn. Ja, de IT wereld is nu eenmaal een wereld die beweegt en waar je steeds in moet bijleren, maar vaak voelt het bij Drupal alsof er bij elke nieuwe versie ook wat kennis 'verloren' gaat omdat je nu veel opnieuw moet leren.

### Vijf bekende websites gemaakt met Drupal

NASA, Entertainment Tonight, Emmy Awards, The Austrailian Government, Tesla.

# Opstart-instructies:
Er zijn enkele installaties nodig voor de opstart van de CMS. Hieronder is een handleiding:
- installeer Docker
-Open Cmd/Powershell in administrator en download WSL2 en Ubuntu:
wsl –-install -d ubuntu
- Kies een gebruikersnaam en wachtwoord (het is normaal dat er niets verschijnt als je het wachtwoord typt)
- Open een nieuwe Cmd/Powershell window in administrator en voer het volgende uit:
wsl --setdefault Ubuntu
- Sluit alle Cmd/Powershell windows en open Docker Desktop
- Ga naar Instellingen (gear icon) > Resources > WSL integration en volg image 1.
- Sluit Docker Desktop, zoek voor Ubuntu en start dit in administrator (image 2)
- Maak een projects folder en ga hierin (Je kan pasten in de Ubuntu terminal met right-click):
-volgende code in de terminal:
`mkdir projects
cd projects`
Download Lando:
`wget https://github.com/lando/lando/releases/download/v3.20.4/lando-x64-v3.20.4.deb`
Installeer Lando (je moet je vooraf aangemaakte wachtwoord invoeren):
`sudo dpkg -i --ignore-depends=docker-ce lando-x64-v3.20.4.deb`

Maak je Drupal folder aan:
`mkdir my-first-drupal9-app \
&& cd my-first-drupal9-app \
&& lando init \
--source cwd \
--recipe drupal9 \
--webroot web \
--name CV-APP`

- Installeer de Drupal codebase:
`lando composer create-project drupal/recommended-project:9.x tmp && cp -r tmp/. . && rm -rf tmp
Start Lando:
lando start
Installeer Drush:
lando composer require drush/drush
Installeer Drupal:
lando drush site:install --db-url=mysql://drupal9:drupal9@database/drupal9 -y`

### Bron voor hulp
[Drupal website](https://www.drupal.org/documentation/customization/tutorials)

# Jouw cv pagina:

Ik heb aan de hand van blocks de verschillende rubrieken van mijn cv gemaakt. 
Ik heb gekozen om mijn algemene informatie, mijn opleidingen en mijn werkervaring te tonen. 

Hieronder het overzicht van alle blocks:
Je kan de volgorde van de blocks hier bepalen, zodat de volgorde logisch is.
![Overzicht BLocks](https://github.com/WardWielockx/IT-Landscape/assets/148940260/b5913c47-8546-4515-88c0-b9069ee1398f)

Hieronder het template voor de creatie van een block (ingevuld):

![TemplateBlocks](https://github.com/WardWielockx/IT-Landscape/assets/148940260/610c19fa-555c-4ab5-a8a8-0d3663ac5bde)

Hieronder het resultaat:
![Resultaat(1)](https://github.com/WardWielockx/IT-Landscape/assets/148940260/1f6e6083-c168-4f09-9417-37cd6176b812)
![Resultaat(2)](https://github.com/WardWielockx/IT-Landscape/assets/148940260/d2e4094a-4cd7-4ba8-80b0-26326c1008fe)
![Resultaat(3)](https://github.com/WardWielockx/
![download](https://github.com/user-attachments/assets/2b0c9473-b353-43dc-b98d-ec28f2f7897e)
IT-Landscape/assets/148940260/dd9a25e6-9b9d-4199-abda-b95d70c81765)

# Custom theming en custom styling

Voor de theming werkt Drupal ook op een eigen manier. Hieronder leg ik uit hoe alles werkt, beginnend bij theming. 

## Theming
### Twig
In Drupal wordt de layout beschreven in .twig files. Hierin worden alle divs, containers, regio's... benoemd en aangesproken. Om te weten welke benaming elk element krijgt, kan men dit element opzoeken door de webpagina te inspecteren. Hieronder is een voorbeeld van hoe dit eruit ziet.
![download](https://github.com/user-attachments/assets/2b0c9473-b353-43dc-b98d-ec28f2f7897e)
IT-Landscape/assets/148940260/dd9a25e6-9b9d-4199-abda-b95d70c81765)

De .twig file waar dit element naar luistert, staat in in de regel die begint met BEGIN OUTPUT, in de comments. 

Hieronder staat een afbeelding van hoe een twig file eruit kan zien.

<img width="450" alt="Scherm_afbeelding 2024-05-31 om 16 02 08" src="https://github.com/user-attachments/assets/b615b7e5-6b11-4488-864e-a295a652dcea">

### Files
Vooraleer je kan beginnen met stylen heb je een aantal files nodig om je theme the configureren. 

De info.yml file

![Schermafbeelding 2024-08-18 212516](https://github.com/user-attachments/assets/1aa452be-a6a1-4d06-92eb-f9ce458dfee5)

Van boven naar onder:
- de naam van je theme
- type bestand, uiteraard een theme, zodat het ook als een theme wordt erkend. 
- beschrijving van de theme
- de versie van drupal die op zijn minst nodig is
- het thema waarop de jouwe gebaseerd is, het is belangrijk om te weten dat elk custom thema dat je maakt een override is van een bestaand thema. Wanneer je een volledig eigen theme wil maken van scratch, heeft Drupal een blanco thema voorzien genaamd stable9
- package, de package waarin je theme zich bevindt
- de regio's van je thema 
- libraries, waar al je css in terug te vinden is

.libraries.yml file

![Schermafbeelding 2024-08-18 212948](https://github.com/user-attachments/assets/6401c376-23e6-4b3f-8af8-19da933a6819)

Hierin staan alle libraries die jouw theme gebruikt in beschreven. Beide javascript als css. Alle tabs in de file zijn van crusiaal belang om de file te laten werken en alle definiëringen te laten kloppen.

### Styling
Nu alle files juist staan en beschreven zijn, kan je beginnen met de styling. Het belangrijke is dat je nu de juiste klassenamen en filenames gebruikt zodat de elementen herkent worden door Drupal. Gelukkig zijn deze filenames zelf gegeven door Drupal in de debugging van je website. In de twig debugging die ik hierboven heb laten zien, staan ook enkele 'filename suggestions'. Dit zijn .twig-filenames die je kan gebruiken om dit element in aan te spreken. Je kan nu dit element in die file een classname geven en in een css, of scss, file de styling doen onder die classname.


## Custom module
info.yml file

![Schermafbeelding 2024-08-18 213143](https://github.com/user-attachments/assets/78819f62-8cd9-4c49-b885-4f62b23be454)

Opnieuw is het nodig om de algemene informatie van je module te definiëren in een bestand. Het principe blijft hetzelde, je geeft een naam, het type, package naam en de nodige versies.

service.yml file

![Schermafbeelding 2024-08-18 213716](https://github.com/user-attachments/assets/0bb25b65-8d20-4307-901c-593142246b3f)

Indien je module gebruik maakt van een (zelfgemaakte) service, moet deze ook geconfigureerd worden. De locatie naar je service wordt hierin gegeven.

## Theming en module inladen

Zodra je info.yml files juist zijn geconfigureerd, kan je beide al inladen in je Drupal project. Zo kan je alle aanpassingen meteen uittesten. De theming en modules inladen kan eenvoudig met je admin toolbar.

Handige links:

- [Theming ](https://www.drupal.org/docs/develop/theming-drupal) stappenplan
- [Module](https://www.drupal.org/docs/develop/creating-modules) stappenplan