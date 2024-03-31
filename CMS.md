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

### Tien bekende websites gemaakt met Drupal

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
![Resultaat(3)](https://github.com/WardWielockx/IT-Landscape/assets/148940260/dd9a25e6-9b9d-4199-abda-b95d70c81765)
