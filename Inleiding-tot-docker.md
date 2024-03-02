# Docker inleiding

## Wat is docker?


Docker is een platform voor het ontwikkelen, verzenden en uitvoeren van applicaties binnen containers. 

Containers zijn lichtgewicht en draagbare virtuele omgevingen die alle benodigde software en instellingen bevatten om een ​​applicatie uit te voeren. Docker wordt gebruikt om applicaties te isoleren, zodat ze consistent kunnen werken in verschillende omgevingen, van de ontwikkeling tot productie.

### Voorbeeld:

Een concreet voorbeeld van het gebruik van Docker is het draaien van een webapplicatie, zoals een eenvoudige blog, met behulp van Docker-containers. Stel je voor dat je een blogplatform hebt ontwikkeld met een frontend geschreven in React.js en een backend geschreven in Node.js met een MongoDB-database.

Met Docker kun je deze applicatie eenvoudig in containers draaien, waardoor het gemakkelijker wordt om de ontwikkeling, het testen en de implementatie te beheren.

## Waarom Docker gebruiken?
Er zijn verschillende redenen waarom je Docker zou kunnen gebruiken:

Portabiliteit: Met Docker kunnen applicaties worden verpakt in containers, die op vrijwel elk platform kunnen worden uitgevoerd, van lokale ontwikkelomgevingen tot cloudomgevingen. Dit zorgt voor consistentie en portabiliteit, wat betekent dat je dezelfde container kunt gebruiken tijdens ontwikkeling, testen en implementatie.

Isolatie: Docker-containers bieden een geïsoleerde omgeving voor het uitvoeren van applicaties. Hierdoor kunnen applicaties onafhankelijk van elkaar worden uitgevoerd zonder dat ze elkaar beïnvloeden of conflicteren met de onderliggende infrastructuur. Dit helpt bij het voorkomen van compatibiliteitsproblemen en het minimaliseren van 'dependency hell'.

Schaalbaarheid: Docker maakt het gemakkelijk om applicaties op te schalen door simpelweg meer instanties van een container te starten. Dit kan handmatig worden gedaan of geautomatiseerd worden met tools zoals Docker Swarm of Kubernetes.

Efficiënt resourcegebruik: Containers delen het besturingssysteemkernel van de host, waardoor ze minder resources verbruiken dan traditionele virtuele machines. Dit maakt het mogelijk om meer applicaties op dezelfde hardware te draaien, waardoor de kosten worden verlaagd en de efficiëntie wordt verhoogd.

Snelle implementatie: Docker maakt gebruik van images en containers, die snel kunnen worden gemaakt, gedistribueerd en gestart. Hierdoor kunnen ontwikkelaars en operators snel nieuwe versies van applicaties implementeren en updates doorvoeren zonder lange downtijden.

DevOps-integratie: Docker past goed bij DevOps-praktijken vanwege de mogelijkheid om de ontwikkeling, tests en implementatie van applicaties te automatiseren. Dit helpt bij het creëren van een consistente en betrouwbare software-leveringspijplijn.

Kortom, Docker biedt een gestandaardiseerde en geïsoleerde manier om applicaties te ontwikkelen, te testen en te implementeren, wat leidt tot verbeterde portabiliteit, efficiëntie en schaalbaarheid van softwaretoepassingen.


## Belangrijkste concepten van Docker:

* **Containers**: Geïsoleerde omgevingen waarin applicaties kunnen worden uitgevoerd.

* **Images**: Statische snapshots van containers. Een image bevat alle benodigde bestanden en instellingen om een container te maken.

* **Dockerfile**: Een tekstbestand met instructies om een Docker-image te maken.

* **Docker Hub**: Een cloudgebaseerd platform voor het delen van Docker-images.

![](https://www.edureka.co/blog/wp-content/uploads/2018/11/1.png)
