# Kubernetes - Déploiement d'une application

Nous allons construire une simple application frontend / backend et les conteneuriser.

### Backend

Commençons par un coeur de d'application, en utilisant [Flask](https://flask.palletsprojects.com/en/stable/quickstart/), qui va dans un premier temps réponde `Hello, World!` lors d'un appel sur la route `/`.

#### Prérequis

Si ce n'est pas déjà fait: 
1. Installer python3 et pip3
   ```shell
    sudo apt install python3
    sudo apt install python3-pip
   ```
2. Installer [Flask](https://flask.palletsprojects.com/en/stable/quickstart/), Flask est un framework web léger écrit en Python. Il permet de créer rapidement des applications web ou des API REST, un peu comme Express.js pour Node.js.

   ```shell
   pip3 install flask
   ```
3. Créer dans votre dépôt un dossier `backend` et un dossier `frontend`.


#### Implementation

Dans le dossier `backend`, créer un fichier `server.py` contenant l'implementation d'un serveur Flask (documentation: [Flask](https://flask.palletsprojects.com/en/stable/quickstart/)).

Vous devriez pouvoir exécuter le serveur avec la commande: `flask --app server.py run`

Accéder à votre serveur via votre navigateur à l'addresse http://localhost:5000. Vous venez de créer votre premier serveur 🚀

> [!tip]
> Si vous utilisez CodeSpace, suivez le lien qui s'affiche dans la pop-up en bas à droite.

Ajoutez des endpoints (route) supplémentaires: 
- La route `/` renverra désormais une chaine de caractère de votre choix (e.g. `Hello, ceci est un compteur` avec la liste des routes disponibles)
- La route `/cpt` renvoie la valeur d'un compteur stocké en variable locale.
- La route `/incr` incrémente du compteur stocké en variable locale.
- La route `/decr` decrémente du compteur stocké en variable locale.

Testez tous ces endpoints localement avec la commande: `flask run`.

#### Conteneurisation

Nous allons utiliser docker pour conteneuriser ce backend: [Les commmandes Docker](https://docs.docker.com/get-started/docker_cheatsheet.pdf)

Créez votre premier [Dockerfile](https://medium.com/@oap.py/dockerfile-cheat-sheet-4ad12569aa0b).

- Image de base pour l'environnement: `alpine:latest` (cf. [Docker Image](https://hub.docker.com/layers/library/alpine/3.22.2/images/sha256-9eec16c5eada75150a82666ba0ad6df76b164a6f8582ba5cb964c0813fa56625))
   > Le manager de packet de alpine est `apk`, ajouter des packets avec la commande `apk add flask`
- Copier le fichier `server.py` dans le conteneur.
- Le port d'exposition est le `5000`.
- La comande de lancement du conteneur devrait être : `flask run`

Testez le avec la commande `docker build .` ( l'option `-t backend` vous permettra de donner un nom à la machine et donc de la retrouver et l'utiliser plus facilement) 

> [!warning]
> Attention, nous construisons un environnement d'execution dédié, toutes les librairies installées locallement sont à ajouter au Dockerfile.

Executer le conteneur et verifier son fonctionnement.

### Frontend

Nous allons maintenant mettre en place un frontend qui va s'interfacer avec notre backend.

#### Implémentation

Nous allons l'implémenter via la stack HTML/CSS/JS.

1. Dans le dossier `frontend`, créez les fichiers suivants : `index.html`, `app.js`
2. Servez le dossier `frontend` en ouvrant le fichier `index.html` avec un navigateur ou avec l’extension **Live Server** de VS Code.
> Si rien ne se passe, accéder à la console de votre navigateur avec `F12`.

> [!note]
> Si vos requêtes `fetch` sont bloquées, verifiez que vous autorisez bien les CORS côté Flask (backend) :
> ```python
> # backend/server.py
> from flask_cors import CORS
> CORS(app)
> ```
> si nécessaire : Installez `flask-cors` via `pip install flask-cors`.

Le fichier `index.html` doit contenir une page avec :
- Un titre et un court texte rappelant les routes disponibles.
- Un bloc **Compteur** avec :
  - l’affichage de la valeur,
  - un bouton **+1** (incrément),
  - un bouton **−1** (décrément),
  - un bouton **Rafraîchir** (relecture depuis `/cpt`).
- Un espace **Status** pour afficher “Chargement…”, “OK”, ou un message d’erreur.

> [!tip]
> * Les fichiers `.html` peuvent être ouvert avec un navigateur web pour en voir le contenu.
> * L'URL pour atteindre le backend doit être passer en variable environnement (pour anticiper la partie Kubernetes)
> Vous pouvez prendre un peu de temps pour faire de la mise en forme via [CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/First_steps/Getting_started).

#### Conteneurisation

Conteneuriser le frontend and un conteneur serveur web simple. Dans un dossier `frontend`, exécuter les actions suivantes :

1. Nous allons utiliser `nginx` pour servir cette page. ( cf. [Liens utiles](#liens-utiles) ). <br> Créer un `Dockerfile` qui se base sur la dernière version de l'image `nginx`.
2. Ajouter les fichiers au conteneur via le paramêtre `COPY`.
   ```dockerfile
    COPY index.html /usr/share/nginx/html/
    # Si vous avez d'autres fichiers ou dossier, copier les également
    COPY ./img /usr/share/nginx/html
   ```

3. Préciser le port d'ouverture du conteneur via le paramètre `EXPOSE`, il s'agit du port servi par `nginx` ( `80` par défaut ).

**Quel est le point d'entrée de l'application ? Quelle commande va s'executer au démarrage du conteneur ?**

4. Nous avons décrit notre conteneur, construiser maintenant l'image de ce conteneur via la commande `docker build`.
5. Executer votre conteneur via `docker run`.

Via un navigateur, tester votre frontend conteneurisé 🚀

> [!tip]
> Des difficultés à y acceder ? vérifié que le conteneur en execution est bien associé à une port de votre machine. (cf. [Les commandes Docker](https://www.docker.com/resources/cli-cheat-sheet/))

---

> [!important]
> Le lancement de tous les conteneurs sur votre machine via `docker run` doit vous permettre d'utiliser le compteur dans votre navigateur.

---

## De Docker à Kubernetes

Nous allons déployer cette application sur le cluster Kubernetes mis à disposition lors du TD4.

### Mettre les images à disposition de l'environment K8S

Comme dans le [TD3 - Conteneurisation - Sauvegardons ce joli frontend](./3_conteneurisation.md#sauvegardons-ce-joli-frontend), 
pousser sur Artifact Registry les images du frontend et du backend du compteur sous les noms suivants. 

**frontend**
```text
europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/compteur-front:votre-nom
```
**backend**
```text
europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/compteur-back:votre-nom
```

> [!tip]
> Vous pouvez verifier que votre image est bien sur le registre avec la commande:
> ```shell
> gcloud artifacts docker images list europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/compteur-front --include-tags
> ```

### Utiliser les images

Voici une petite liste de course des instances de ressource K8S que vous devez déployer as code dans votre namespace pour déployer votre compteur:

* 1 replicaset pour déployer le frontend (`replicas: 1`).
* 1 replicaset pour déployer le backend (`replicas: 1`).
* 1 service `compteur-frontend` pour exposer les pods du replicaset du frontend.
* 1 service `compteur-backend` pour exposer les pods du replicaset du backend.

### Tester que ça fonctionne.

Une fois les pods déployer (`kubectl apply -f`) utiliser la commande `kubectl port-forward` pour connecter les pour `8080` et `5000` de votre machine au pods frontend(`80`) et backend(`5000`) dans deux terminaux différents:


**frontend**
```sh
kubectl port-forward <nom-pod-frontend> -p 8080:80
```
**backend**
```sh
kubectl port-forward <nom-pod-backend> -p 5000:5000
```

> [!note]
> Cette section est terminer quand vous pouvez accéder au compteur via les port-forward et il doit fonctionner lorsqu'utiliser via l'adresse `http://localhost:8080`.

### Rendre l'application publique.

Une [Gateway](https://kubernetes.io/docs/concepts/services-networking/gateway/) a été mise en place dans le cluster, créer un nom de domaine de pour votre application en ajoutant l'objet `HTTPRoute` à votre namespace comme suit.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: compteur-httproute
spec:
  parentRefs:
  - name: default-gateway
    namespace: gateway
  hostnames:
  - "compteur-<votrenom>.polytech-dijon.dev"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api
    backendRefs:
    - name: compteur-backend
      port: 5000
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: compteur-frontend
      port: 80
```

Une fois le fichier appliqué, faites moi signe 👋

```mermaid

flowchart LR
    U["👤 Utilisateur"]
    G["🌐 Gateway"]
    HR{"HTTPRoute"}

    F["Service Frontend"]
    B["Service Backend"]

    FP["Pod Frontend<br/>NGINX"]
    BP["Pod Backend<br/>API"]

    U -->|"Requête HTTP"| G
    G --> HR

    HR -->|"/"| F
    HR -->|"/api"| B

    F --> FP
    B --> BP

    subgraph K8S["Cluster Kubernetes"]
        G
        HR
        F
        B
        FP
        BP
    end

    classDef user fill:#334155,stroke:#64748b,color:#fff
    classDef gateway fill:#1d4ed8,stroke:#60a5fa,color:#fff
    classDef route fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef frontend fill:#047857,stroke:#6ee7b7,color:#fff
    classDef backend fill:#b45309,stroke:#fcd34d,color:#fff

    class U user
    class G gateway
    class HR route
    class F,FP frontend
    class B,BP backend

```

---

## [FACULTATIF] `docker-compose` - Accélerer le build et les tests en local 

Nous allons utiliser `docker-compose` pour unifié le déploiement d'une ensemble de conteneur sur votre machine.

Nous reprendrons les images exécutées dans le projet de l'exercice précédent pour déployer localement et en une commande l'architecture suivante :

```mermaid
graph LR
    F["Frontend
        API_URL='localhost:5000'"] --> B["API
                                        REDIS_URL='localhost'
                                        REDIS_PORT='6379'"]
    B --> R[(Redis DB)]
```

### Mise en place

Voici un template de fichier `compose.yaml` utilisé par la commande `docker compose up` :

```yaml
services:
  frontend:
    image: <image>
    ports:
      - "<port-hote>:<port-ctn>"
    environment:
      - <key>=<value>
    networks:
      - myapp-network

  backend:
    <to-do-for-backend>
  <other-services>
networks:
  # La présence de la ligne suivante suffit pour demander la création du réseau.
  myapp-network: {}
```

À partir du template ci-dessus et [de la documentation](https://docs.docker.com/compose/intro/compose-application-model/) :

1. Dans un dossier `td-conteneurisation`, créer un fichier `compose.yaml`.
2. Le parametre `image` correspond aux images suivi du tag (`image:tag`) que vous avez construit dans l'exercice précédent.
3. Définissez, pour chaque conteneur de l'architecture, un service dans le tableau `services`.
4. Validez le l'architecture en la démarrant localement avec la commande:

   ```shell
   docker compose up
   ```
   > Vous pouvez arrêter les différents conteneurs en une commande : `docker compose down`
5. Rendez-vous sur http://localhost:8080 👈

> [!note]
> Le réseau virtuel `myapp-network`, dans lequel vont s'incrire ces conteneurs, n'a pas besoin paramètre supplémentaire.

### Du build au déploiement

`docker-compose` permet également d'unifié le dévelopement des différents tiers de l'application.

1. Dans le dossier `td-conteneurisation`, créer un dossier `frontend` et `backend`.
2. Ajouter les codes et les Dockerfile du `frontend` et de l'API du projet Virtualization Cloud Computing dans ces dossiers.
3. Pour chacun des services définis dans le fichier `compose.yaml`, ajouter l'argument `build` qui permet de definir où se trouvent les fichiers sources des différents services de la composition.

    ```yaml
        # ...
        frontend:
          build:
            context: ./frontend/                      # Dossier d'exécution du `docker build`
            dockerfile: frontend/Dockerfile           # Dockerfile à utiliser pour l'exécution du `docker build`
        # ...
    ```

4. Contruiser tous les conteneurs en une seule fois en utilisant la commande :

    ```shell
        docker compose build
    ```

##### Liens utiles

* [Docker](https://docs.docker.com/get-started/docker_cheatsheet.pdf)
* [Dockerfile](https://kapeli.com/cheat_sheets/Dockerfile.docset/Contents/Resources/Documents/index)
* [NGINX](https://nginx.org/en/docs/)
* [RabbitMQ](https://www.rabbitmq.com/docs)


---

##### Liens utiles

* [Kubernetes](https://kubernetes.io/docs/home/)
* [Kubernetes Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
* [Kubernetes Service](https://kubernetes.io/fr/docs/concepts/services-networking/service/)
* [Kubernetes ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
* [Kubernetes Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
* [Kubernetes Liveness Probe](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
* [Kubernetes containers resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
* [kubectl Cheat Sheet](https://kubernetes.io/fr/docs/reference/kubectl/cheatsheet/)
* [Excalidraw](https://excalidraw.com/) & [Draw.io](https://draw.io/) pour les schémas. *(ou directement dans le readme via `mermaid` si vous êtes chaud)*
