# Initialiseren van DB
## Met Docker Run
Open een terminal, het maakt niet uit in welke folder je je bevindt. Hieronder is een breakdown van de commando's. Het is belangrijk dat je de commando' samen op het einde pas laat runnen. 

Nu kan je de volgende commando's noteren in de terminal:
`docker run -d --name mongo-demo` 
'-d' staat voor detatched mode

Hierna hebben wij enkele omgevingsfactoren nodig, namelijk de username en password
`-e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=admin`

Hierop volgt de poortmapping van de image, dit is de default poort
`-p 27017:27017`

Dit is de bepaling van de versie van de mongoDb
`mongo:7.0`
Pas nu kan je alle commando's laten runnen

Wanneer je hierna nu `docker ps` runt, krijg je de runnende container te zien en kan je de database gebruiken. Pas nu kan je alle commando's laten runnen. Wat je terugkrijgt is de identifier van je docker container.

#Toevoegen van Volumes
Het is belangrijk om te weten dat als je alle data die je nu toevoegt gewoon zal verdwijnen. Dit gebeurt omdat MongoDb de containers gebruikt om alle data op te halen. Dus als je je container delete en opnieuw opstart, alle data erin ook zal verdwijnen. Wat we nu nodig hebben is een Volume om de data te persisten. Zo wordt de data op de lokale computer opgeslagen en laat MongoDb er toegang tot hebben. Om de volume toe te voegen moet je volgende commando toevoegen achter de regel die de poort bepaalt. De locatie moet (data/db) is de default locatie waar MongoDb de databases in opslaat.
`-v mongo-demo:/data/db`

Deze volume is nu terug te vinden in de Docker Desktop onder 'volumes'.

Wat je terugkrijgt is de identifier van je docker container.
# Verbinden met VSCode
1. Toevoegen van MongoDBLeaf for VSCode (extensie)
2. Onder connection type, kies voor 'standalone'
3. Deze extensie vraagt het volgende: hostnaam, poort, authenticatie (ik heb gekozen voor username/password en heb de bovenstaande gegevens gebruikt)
4. Beheren van de database:
In VSCode, onder connecties, zie je dat je verbonden bent met de db. Nu kan je met JavaScript commando's uitvoeren voor het beheren van je db.
![Commando's](https://github.com/WardWielockx/IT-Landscape/assets/148940260/ef202c08-47ad-4f60-ae3d-bed110704c20)

4. Docker Compose
op deze manier kan je gelijktijdig meerdere containers gebruiken. Je kan al je configuraties in 1 file zetten. Dit bevat alles wat we in de docker run command staken, maar dan met een Docker Compose up commando. 

Deze yml file plaats je naar je project.
![yml](https://github.com/WardWielockx/IT-Landscape/assets/148940260/1af0e19f-d5b4-4a2f-b0f1-a0d9c2ca01ca)
Dit zit allemaal in een docker-compose.yml file:
eerst bepaal je de versie voor docker compose
daarna de services, alles wat hierin staat zal worden uitgevoerd in de container wanneer je docker compose up runt, in dit geval mongo. Hierin staan alle properties van de mongodb container, in geen bepaalde volgorde
Als laatste moeten de volumes gegeven worden die de data bevatten. Het eerste wat daaronder staat is de naam en daarin driver: local
Nu moet deze net vernoemde volume aangesproken worden onder services, zodat deze ook effectief gebruikt wordt. Dus deze moet onder de properties van mongo geplaatst worden. Het is belangrijk dat de twee namen matchen en hetzelfde pad naar de db (data/db)


Het laatste dat nodig is is volgende commando's:
`cd jouwFile`
`ls`
`docker composer up -d`