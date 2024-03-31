# Inleiding tot Docker:

Docker Desktop is een tool waarmee ontwikkelaars toepassingen kunnen bouwen, verpakken en implementeren met behulp van containers. Het biedt een handige manier om containerized omgevingen rechtstreeks op je desktop of laptop te maken en te beheren. Met Docker Desktop kun je toepassingen ontwikkelen in geïsoleerde omgevingen zonder je zorgen te hoeven maken over compatibiliteitsproblemen met je lokale machine. Het ondersteunt zowel Windows als macOS besturingssystemen. Docker Desktop bevat Docker Engine, Docker CLI, Docker Compose en Docker App en biedt een uitgebreide reeks tools voor containergerelateerde taken. Het vereenvoudigt het proces van het opzetten en configureren van containerized ontwikkelomgevingen, waardoor ontwikkelaars zich meer kunnen concentreren op coderen en minder op omgevingsinstellingen. Docker Desktop maakt gebruik van virtualisatietechnologie om containers efficiënt op je systeem uit te voeren. Het biedt naadloze integratie met populaire ontwikkeltools en IDE's, waardoor de productiviteit van ontwikkelaars wordt verbeterd. Docker Desktop bevat ook functies zoals Kubernetes-integratie voor de orchestratie van containerized toepassingen. Over het algemeen is Docker Desktop een waardevolle tool om de ontwikkelworkflow te stroomlijnen en de beste praktijken in containerized applicatieontwikkeling te bevorderen.

## Containers 
Geïsoleerde ruimtes waarin applicaties runnen, het kunnen ook bibliotheken, databases enz. zijn.

## Images
Een read-only bestand gemaakt bij een docker file of gedowload van Docker Hub
Het is een pakket met alle nodige code, bibliotheken... om een applicatie te doen draaien in een container. 

## Dockerfile
een tekstbestand waarin de stappen worden beschreven die docker moet uitvoeren voor het maken van een image.

## Docker Hub
De cloud waarin Docker-Images opgeslagen worden.

# Commando's
## docker run

om een container te maken en uit te voeren obv een docker image, hier wordt meestal een poort aan meegegeven

vb 
`docker run -p 8080:80 nginx`

## docker build

om een image te maken obv een dockerfile

vb
`docker build -t mijnapp`
de image wordt gemaakt met de tag "mijnapp" obv de dockerfile in de directory die opgegeven is in de terminal

## docker ps
vraagt alle runnende containers op 

## docker images 
vraagt alle docker-images op die gedownload of gebouwd zijn

# Dockerfile
Een tekstbestand die de stappen beschrijfr die Docker moet volgen om een een docker image te maken. 

vb
`FROM nginx COPY index.html /usr/share/nginx/html EXPOSE 80`

verklaring:
we gebruiken een nginx image als basis voor de docker image. De COPY kopieert het bestand van host naar de directory. Zo vervangt de index.html pagina de nginx image. EXPOSE zegt gewoonweg welke poort gebruikt wordt.

Om deze Dockerfile te gebruiken moet je die opslaan met de naam 'Dockerfile' in de root van de project driectory. Daarna kan je commando's uitvoeren in de terminal.

vb 
`docker build -t mijn-webserver .`

# Docker Compose
een tool die meerdere Dockercontainers definieert en beheert in een enkele applicatie.
De configuratie hiervoor wordt beschreven in een .yml file. Hier wordt onder meer volumes, environments en ports beschreven. 

een vb van zo een yaml file:
![yml](https://github.com/WardWielockx/IT-Landscape/assets/148940260/86d85083-52d0-41a7-b504-66a891d521c5)

### verklaring:
* version: de versie van de Docker Composeconfiguratie. 
* services: definiëring van de services die deel uitmaken van de applicatie (vb web en db)  

om deze te gebruiken moet je weer deze opslaan in de root van de directory project.