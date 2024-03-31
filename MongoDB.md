# Initialiseren van DB
`docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=admin -p 27017:27017 mongo:7.0`

#Toevoegen van Volumes
`-v mongo-demo:/data/db`

# Verbinden met VSCode
1. Toevoegen van MongoDBLeaf for VSCode (extensie)
2. Deze extensie vraagt het volgende: hostnaam, poort, authenticatie (ik heb gekozen voor username/password en heb de bovenstaande gegevens gebruikt)
3. Beheren van de database:
In VSCode, onder connecties, zie je dat je verbonden bent met de db. Nu kan je met JavaScript commando's uitvoeren voor het beheren van je db.
![Commando's](https://github.com/WardWielockx/IT-Landscape/assets/148940260/ef202c08-47ad-4f60-ae3d-bed110704c20)
4. Docker Compose
op deze manier kan je meerdere containers gebruiken. Je kan al je configuraties in 1 file zetten. Dit bevat alles wat we in de docker run command staken. 

Dit zit allemaal in een docker-compose.yml file. 
![Commando's](https://github.com/WardWielockx/IT-Landscape/assets/148940260/8c853de9-f7e7-44e4-bd13-d3b4b80bd215)

Het laatste dat nodig is is volgende commando's:
`cd jouwFile`
`ls`
`docker composer up -d`