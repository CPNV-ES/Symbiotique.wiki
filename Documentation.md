# Documentation technique

- [Documentation technique](#documentation-technique)
  - [PDF version](#pdf-version)
  - [Analyse](#analyse)
    - [Qu'est ce qu'est l'architecture microservices ?](#quest-ce-quest-larchitecture-microservices-)
    - [Qu'est ce qu'est MQTT ?](#quest-ce-quest-mqtt-)
    - [L'architecture de Symbiotique](#larchitecture-de-symbiotique)
  - [Conception](#conception)
    - [Outils](#outils)
      - [MQTT](#mqtt)
      - [Docker](#docker)
      - [NestJS](#nestjs)
      - [Postgres](#postgres)
        - [TimescaleDB](#timescaledb)
    - [Structure du projet](#structure-du-projet)
  - [Déploiement](#déploiement)
    - [Environement de développement](#environement-de-développement)
      - [Pré-requis](#pré-requis)
      - [Installation](#installation)
        - [Téléchargement du repo](#téléchargement-du-repo)
        - [Installer les dépendances](#installer-les-dépendances)
        - [Mettre en ligne l'infrastructure](#mettre-en-ligne-linfrastructure)
        - [Mettre hors ligne l'infrastructure](#mettre-hors-ligne-linfrastructure)

## PDF version

[pdf](./pdf/Documentation.pdf)

\pagebreak
## Analyse

### Qu'est ce qu'est l'architecture microservices ?

<img src="https://user-images.githubusercontent.com/47384840/161057052-f00ddfe6-9e2e-4deb-8979-31a09e348875.png" alt="drawing" width="800"/>

### Qu'est ce qu'est MQTT ? 

<img src="https://user-images.githubusercontent.com/47384840/161209881-89d59776-9193-4f13-b373-600a0da1f16c.png" alt="drawing" />

<img src="https://user-images.githubusercontent.com/47384840/161210095-2a191913-deb4-4132-9954-298c5669d80c.png" alt="drawing" />

\pagebreak
### L'architecture de Symbiotique

![architecture diagram](https://user-images.githubusercontent.com/47384840/161054095-52b87bbd-ebbd-4bb1-bdd0-afb14957e92e.png)

\pagebreak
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
\pagebreak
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

