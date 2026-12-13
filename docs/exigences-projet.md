# Exigences pour le projet

Ce projet à rendre au plus tard le `31 Janvier 2027 à 23h59`.

> [!WARNING]
> À partir de cette date, aucune modification de votre dépôt ou de son code ne sera prise en compte.

Le projet se réalise en binôme ou en monôme.

## GitHub

Vous rendrez votre code via un dépôt GitHub, auquel vous m’aurez ajouté en tant que collaborateur.

* L’historique des changements sur le dépôt devra montrer la collaboration entre les membres du groupe ( changement de sources différentes sur les fichiers du projet ).
* Le dépôt devra être documenté de 3 READMEs :
  * un pour la configuration Kubernetes: contenant les spécificités de votre implémentation et le résultat de la commande suivant au sein de votre namespace:
    ```shell
    kubectl get httproute,deploy,pod,svc,cm,secret,rs
    ```
  * un pour l'application microservice: contenant les informations sur l'application (répartition des fonctionnalités, schéma de données, interconnection). 
  * un global à la racine du dépôt: contenant **au minimum** les noms des **membres du groupe**, des détails sur le **déroulé du projet** et ce qui a été implémenté ainsi que des **schémas de votre infrastructure et architecture globale**.

Vous rendrez votre code via un dépôt GitHub, auquel vous m’aurez ajouté en tant que collaborateur.

> [!important]
> Vos READMEs jouent le rôle de **rapport de projet**, ajoutez y toutes les informations possibles sur celui-ci (détails d'implémentation, difficultés rencontrées, point à amélioré (application, infrastructure) & schémas additionnel).

## Kubernetes

* Le dossier `kubernetes` doit contenir les manifestes `.yaml` permettant la déclaration de la configuration de votre environnement.
* Vos manifestes doivent être déployés sans erreur sur le cluster de rendu.
* Un schema descriptif des configuration doit être présent dans le `README.md` du dossier `kubernetes`.

## Application

### Docker

* Avoir dossier pour chacun des microservices de l'application.
* Dans chacun de ces dossier, avoir un Dockerfile pour construire l'image du microservice.

> [!TIP]
> Si vous utilisez du `HTML/CSS/JS` pour le frontend utilisez un Dockerfile `nginx`.

### Stockage

* Décrire dans le **README de l'application** les structures de données utilisées.

### Interface utilisateur

* L'interface utilisateur doit permettre de réaliser toutes les actions énoncées dans le sujet.

### APIs 

* Les microservices de type API (hors frontend) devront être des [API REST](https://www.redhat.com/fr/topics/api/what-is-a-rest-api).
* Les endpoints disponible sur chacunes des APIs devra l'être via un ou plusieurs fichiers swagger (voir [Swagger Editor](https://editor.swagger.io/)).
* Les microservices doivent pouvoir fonctionner au sein de l'environment Kubernetes.
