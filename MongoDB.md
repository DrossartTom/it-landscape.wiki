# MongoDB

We hebben tijdens onze lessen Databases al reeds gewerkt met microsoft SQL server management studio dus we kennen al iets van Databases.

In dit hoofdstuk gaan we aan de slag met een ander systeem genaamd MongoDB.

## Wat is MongoDB?

MongoDB is een populaire open-source, NoSQL database management systeem dat is ontworpen voor hoge beschikbaarheid, horizontale schaalbaarheid en gemak van ontwikkeling en schalen in moderne webapplicaties. Het slaat gegevens op in flexibele, JSON-achtige documenten, waardoor het een goede keuze is voor toepassingen met een evoluerend schema of complexe gegevensstructuren.

## Installatie met dockercompose

Opnieuw gaan we ons makkelijk houden en gaan we een nieuwe file maken in VS Code en we noemen dit: docker-compose.yml. 

Dit is de code:
```
# Use root/example as user/password credentials
version: '3.1'

services:

  mongo:
    image: mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: example
      ME_CONFIG_MONGODB_URL: mongodb://root:example@mongo:27017/
```
vervolgens in de terminal:
```
docker compose up -d
```



