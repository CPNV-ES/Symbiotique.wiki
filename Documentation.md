# Documentation technique

## PDF version

[pdf](./pdf/Documentation.pdf)

## Analyse

### Qu'est ce qu'est l'architecture microservices ?

![image](https://user-images.githubusercontent.com/47384840/161057052-f00ddfe6-9e2e-4deb-8979-31a09e348875.png)

### Qu'est ce qu'est MQTT ? 

![image](https://user-images.githubusercontent.com/47384840/161209881-89d59776-9193-4f13-b373-600a0da1f16c.png)

![image](https://user-images.githubusercontent.com/47384840/161210095-2a191913-deb4-4132-9954-298c5669d80c.png)

### L'architecture de Symbiotique

![architecture diagram](https://user-images.githubusercontent.com/47384840/161054095-52b87bbd-ebbd-4bb1-bdd0-afb14957e92e.png)


## Conception

### Outils

#### MQTT

MQTT est un protocole de communication étant utilisé dans ce projet pour la connexion avec les devices finaux 

<img src="./image/mqtt.jpg" alt="drawing" width="200"/>

#### Docker

Docker permet la contenerisation des différents microservices permettant une flexibilité dans les différentes technologies pour les différents environements

<img src="./image/docker.png" alt="drawing" width="200"/>

#### NestJS

NestJS est le framework javascript permettant 

<img src="./image/nestjs.png" alt="drawing" width="200"/>

#### Postgres

Postgres est une base de données d'objet et de relation.

<img src="./image/PostgreSQL.jpg" alt="drawing" width="200"/>


##### TimescaleDB

Permet de stocker des données sous forme de time-series. 
Il s'agit d'une extension de postgres

<img src="./image/timescale.png" alt="drawing" width="200"/>

### Structure du projet

Le projet est structuré en utilisant le mode "Monorepo" de NestJS.

```
.
├── apps
│   ├── auth
│   ├── broker
│   ├── devices
│   ├── devices-auth
│   ├── frontend
│   └── gateway
└── docs
```

## Déploiement 
### Environement de développement

#### Pré-requis

- [Docker](https://www.docker.com/)
- [Docker-compose](https://docs.docker.com/compose/install/)
- [NodeJS 16.14.2](https://nodejs.org/en/)
- [Yarn](https://classic.yarnpkg.com/lang/en/docs/install/)
- [NestCLI](https://docs.nestjs.com/cli/overview)

#### Installation

##### Téléchargement du repo
```sh
git clone git@github.com:CPNV-ES/Symbiotique.git
```

##### Installer les dépendances
```sh
cd Symbiotique
yarn
```

##### Mettre en ligne l'infrastructure
```sh
docker-compose up -d
```

##### Mettre hors ligne l'infrastructure
```sh
docker-compose down
```

