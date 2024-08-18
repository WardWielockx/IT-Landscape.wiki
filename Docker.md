# Inleiding tot Docker:

Docker Desktop is een tool om toepassingen te maken, verpakken en implementeren door middel van containers. De desktop maakt het beheren van deze projecten in de containers zeer eenvoudig. Omdat het een platform is deze containers host, is Docker een 'platform as a service'. Deze service is gratis, maar men kan als gebruiker ook verdiepen met verschillende abonnementen. Het maakt het mogelijk om deze projecten te ontwikkelen op jouw toestel zonder zorgen te maken over nodige hardware, configuratieproblemen of compatibiliteitsproblemen. Op deze manier is de configuratie en opzet van een project vereenvoudigd en kan de developer zich meer focussen op het coderen. Docker werd in 2013 uitgebracht door Docker Inc. met Scott Johnston als CEO.  

## Installatie Windows
### Met de Wizard 

Na download van de installer op de [docker website](https://docs.docker.com/desktop/install/windows-install/) helpt de installatiewizard je door de eerste stappen.

### Installatie met de command line

Met PowerShell
Gebruik volgende command: `Start-Process 'Docker Desktop Installer.exe' -Wait install`

Met Windows Command Promt:
`start /w "" "Docker Desktop Installer.exe" install`
Nadat de installatie voltooid is, kan je Docker opstarten. Dit doe je best als administrator.

### Opstarten van Docker Desktop
Na te navigeren in de lokale bestanden naar 'Docker Desktop', kan je deze openen. Zoals eerder gezegd is Docker Desktop gratis te gebruiken. Alleen moeten de voorwaarden geaccepteerd worden.

[Klik](https://docs.docker.com/desktop/install/windows-install/) hier voor meer informatie over installatie van docker op Windows, Linux of IOS.

[Klik](https://docs.docker.com/desktop/faqs/general/) hier voor de FAQ.

## Installatie Mac
### Installatie met de wizard

Download de installer op de website. 

Open de Docker.dmg om de installer te openen. 

Sleep het Docker icoontje naar Applications folder. 

Open Docker.app in Application folder om Docker te starten.

Accepteer de Subscription Service Agreement.

In de installatiewizard kan je kiezen tussen de recommended settings en de advanced settings. De keuze is aan jou.

Klik op finish 

### Installatie met command line
Na installatie kan je de volgende commando's uitvoeren in een wizard. 
`sudo hdiutil attach Docker.dmg
sudo /Volumes/Docker/Docker.app/Contents/MacOS/install
sudo hdiutil detach /Volumes/Docker`

## Linux
De volgende platformen ondersteunen de installatie van Docker op Linux: Ubuntu, Debian, Red Hat Enterprise Linux (RHEL) en Fedora. Voor deze gids gaan we dieper ingaan op Ubuntu.

Installeer de apt repository met Dockers GPG key
`# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update`

Installeer de laatste Codker packages
`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

Download de nieuwste [DEB package](https://desktop.docker.com/linux/main/amd64/docker-desktop-amd64.deb?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-linux-amd64)

installeer de package met apt
`sudo apt-get update
sudo apt-get install ./docker-desktop-<arch>.deb`

Open Applications en zoek Docker Desktop
Open Docker Desktop 
Accepteer de terms of conditions

Ten slotte voer je de volgende commando uit:
`systemctl --user start docker-desktop`

## Containers 
Zoals hierboven gezegd worden projecten in 'containers' opgeslagen. Hierbij worden alle instellingen, veiligheid, configuratie, software, bibliotheken, dependencies... in opgeslagen in een geïsoleerde ruimte. De insteek van dit principe is het feit dat veel projecten niet van nul beginnen, maar wanneer je je bijdrage levert aan een project, je al een bestaand project voorgelegd krijgt met een vooraf bepaald besturingssysteem, bibliotheken, drivers, plug-ins, runtime-omgevingen. Door gebruik te maken van containers. Op deze manier worden heel wat moeilijkheden omzeild: 
1. Installatie van infrastructuur niet meer nodig bij het overzetten van het project op een andere toestel. Omdat alles al gedefinieerd is in de container. 
2. Risico op fouten wordt zo verkleind: je hoeft geen zorgen te maken om versies van projecten of programma's. Stel dat je een project hebt in Drupal 8. 
## Images
Een read-only bestand gemaakt bij een docker file of gedowload van Docker Hub
Het is een pakket met alle nodige code, bibliotheken... om een applicatie te doen draaien in een container. Een Docker Image is een zeer lightweight bestand met alle nodige configuratie van het project. 'Leightweight' is hier echt het sleutelwoord.
3. Alle projecten zijn een autonoom en geïsoleerde omgevingen die gewoon opgestart dienen te worden. 

Je kan het container principe vergelijken met een Virtual Machine(VM). Alleen is een container een virtualisatie van het bestuurssysteem in plaats van de hardware. Hiernaast zijn containers een abstractie van de app laag dat alle code en dependencies samenbrengt. Verschillende containers kunnen tegelijkertijd draaien in een eigen omgeving.

## Dockerfile
een tekstbestand waarin de stappen worden beschreven die docker moet uitvoeren voor het maken van een image. Het wordt gezien als de blauwdruk van je container. Het kan een verschillende commando's bevatten voor de beschrijving van het project. Het sleutelwoord hierbij is 'lightweight'. Het grote voordeel van deze soort bestanden is de kleine schaal ervan. 

* ADD: toevoegen van een lokale of een extern bestand en directories
* ARG: gebruik van build-time variabelen
* CMD: beschrijving van default commands
* COPY: kopiëren van bestanden en directories
* ENTRYPOINT: specifiëren van default executables
* ENV: omgevingsvariabelen bepalen
* EXPOSE: beschrijving van de poort dat de applicatie gebruikt
* FROM: maakt een nieuw build stage obv een basis image
* HEALTHCHECK: checkt de health van een container bij de startup
* LABEL: metadata toevoegen aan de image
* MAINTAINER: de auteur van de image definiëren
* ONBUILD: specifiëren van de instructies voor wanneer de image in gebruik is van een build
* RUN: build commando's uitvoeren
* SHELL: de default shell bepalen van de image
* STOPSIGNAL: de system call van voor het verlaten van de container bepalen
* USER: user en group ID bepalen
* VOLUME: volumes maken
* WORKID: directory veranderen

## Docker Hub
De cloud waarin Docker-Images opgeslagen worden. Het is de grootste repository voor container images. De Docker Hub is een community voor developers om open source informatie te vinden. Hiernaast kan je hier ook admin taken uitvoeren en je docker instellingen en subscripties aanpassen en beheren. 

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