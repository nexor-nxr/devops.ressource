# 🚀 Questions d'Entretien DevOps

> Un guide complet pour préparer vos entretiens DevOps — en français.

---

## 📌 À propos

Ce dépôt contient plus de **350 questions d'entretien** couvrant les principaux sujets du monde DevOps.

> ⚠️ **Important** : Vous n'avez pas besoin de connaître toutes les réponses. Le DevOps, c'est un état d'esprit, pas une liste exhaustive de connaissances !

> 📄 Chaque recruteur est différent : certains se concentrent sur votre CV, d'autres sur des questions techniques précises ou des scénarios pratiques. Ce dépôt couvre ces trois aspects.

> ✏️ Vous pouvez contribuer en soumettant une Pull Request !

---

## 🗂️ Table des matières

| Sujet | Débutant | Avancé |
|-------|----------|--------|
| [DevOps](#-devops) | ✅ | ✅ |
| [Jenkins](#-jenkins) | ✅ | ✅ |
| [Git](#-git) | ✅ | ✅ |
| [Linux](#-linux) | ✅ | ✅ |
| [Réseau](#-réseau) | ✅ | ✅ |
| [Ansible](#-ansible) | ✅ | ✅ |
| [Terraform](#-terraform) | ✅ | ✅ |
| [Docker](#-docker) | ✅ | - |
| [Python](#-python) | ✅ | ✅ |
| [Go](#-go) | ✅ | - |
| [Shell Scripting](#-shell-scripting) | ✅ | ✅ |
| [Kubernetes](#-kubernetes) | ✅ | - |
| [Prometheus](#-prometheus) | ✅ | - |
| [MongoDB](#-mongodb) | ✅ | - |
| [SQL](#-sql) | ✅ | ✅ |
| [AWS](#-aws) | ✅ | - |
| [Azure](#-azure) | ✅ | - |
| [OpenStack](#-openstack) | ✅ | - |
| [Sécurité](#-sécurité) | ✅ | - |
| [Puppet](#-puppet) | ✅ | ✅ |
| [Scénarios pratiques](#-scénarios-pratiques) | — | — |

---

## 🔧 DevOps

### 🐣 Débutant

<details>
<summary>Qu'est-ce que le DevOps ? À quoi sert-il ?</summary>
<br>

Le DevOps est une approche qui réunit les équipes de **développement (Dev)** et d'**opérations (Ops)** pour améliorer la collaboration et la livraison de logiciels. Il repose sur des principes d'automatisation, d'intégration continue, de déploiement continu et de feedback rapide.

**Objectifs principaux :**
- Réduire le temps de mise sur le marché
- Améliorer la qualité du logiciel
- Favoriser la collaboration entre équipes
- Automatiser les processus répétitifs

</details>

<details>
<summary>Qu'est-ce que l'Intégration Continue (CI) ?</summary>
<br>

L'**Intégration Continue** est une pratique de développement où les développeurs intègrent fréquemment leur code dans un dépôt partagé — parfois plusieurs fois par jour.

Chaque changement est automatiquement vérifié via des tests (unitaires, fonctionnels, etc.) pour s'assurer qu'il ne casse rien. Cela permet de détecter les erreurs tôt et de réduire les conflits d'intégration.

**Outils courants :** Jenkins, GitHub Actions, GitLab CI, CircleCI

</details>

<details>
<summary>Qu'est-ce que le Déploiement Continu (CD) ?</summary>
<br>

Le **Déploiement Continu** pousse l'intégration continue encore plus loin : chaque changement validé par les tests est automatiquement déployé en production, sans intervention humaine.

**Différence avec la Livraison Continue :**
- *Livraison Continue* → le déploiement est prêt mais déclenché manuellement
- *Déploiement Continu* → le déploiement se fait automatiquement

</details>

<details>
<summary>Quelles sont les bonnes pratiques CI/CD ?</summary>
<br>

- Automatiser tous les tests (unitaires, intégration, end-to-end)
- Utiliser des environnements identiques (dev, staging, prod)
- Faire des petits commits fréquents
- Surveiller les pipelines et alerter en cas d'échec
- Utiliser des feature flags pour les déploiements progressifs
- Garder le pipeline rapide (moins de 10 minutes idéalement)

</details>

<details>
<summary>Quels sont les anti-patterns du DevOps ?</summary>
<br>

- Garder des silos entre Dev et Ops
- Ne pas automatiser les tests
- Déployer rarement et en gros lots
- Ignorer le monitoring en production
- Gérer la configuration manuellement (ClickOps)
- Ne pas avoir de rollback plan

</details>

<details>
<summary>Quels outils utilisez-vous pour les tâches suivantes ?</summary>
<br>

| Tâche | Outils courants |
|-------|----------------|
| CI/CD | Jenkins, GitHub Actions, CircleCI, Travis CI |
| Infrastructure | Terraform, CloudFormation, Pulumi |
| Configuration | Ansible, Puppet, Chef, SaltStack |
| Monitoring | Prometheus, Nagios, Datadog, Grafana |
| Logs | Logstash, Fluentd, Graylog, ELK Stack |
| Code review | GitHub PR, Gerrit, Review Board |
| Couverture de code | Cobertura, JaCoCo, Clover |
| Tests | Robot Framework, Serenity, Gauge |

</details>

<details>
<summary>Quels critères prenez-vous en compte pour choisir un outil ?</summary>
<br>

- **Maturité vs. innovation** : outil stable ou à la pointe ?
- **Taille de la communauté** : support actif, documentation riche ?
- **Architecture** : avec ou sans agent, avec ou sans master ?
- **Coût** : open source ou licence commerciale ?
- **Intégration** : compatibilité avec l'existant ?

</details>

<details>
<summary>Quelle est la différence entre VPN et VPS ?</summary>
<br>

- **VPN (Virtual Private Network)** : réseau privé virtuel qui chiffre votre connexion internet. Utilisé pour sécuriser les communications et contourner les restrictions géographiques.
- **VPS (Virtual Private Server)** : serveur virtuel hébergé dans le cloud, sur lequel vous pouvez déployer des applications. C'est de l'infrastructure, pas du réseau.

</details>

<details>
<summary>Expliquez l'infrastructure mutable vs immuable</summary>
<br>

**Infrastructure mutable :** on modifie les serveurs existants (mises à jour, patches). L'état du serveur évolue avec le temps → difficile à reproduire.
*Exemples : Ansible, Puppet, Chef*

**Infrastructure immuable :** tout changement crée une nouvelle instance. On ne modifie jamais un serveur en production, on le remplace.
*Exemples : Terraform, images Docker*

L'approche immuable est préférable pour la fiabilité et la reproductibilité.

</details>

<details>
<summary>Quels moyens connaissez-vous pour livrer un logiciel ?</summary>
<br>

- **Archive** : empaqueter tous les fichiers dans une archive (`.tar`, `.zip`) et la livrer.
- **Package** : utiliser le système de paquets de l'OS (`.rpm` pour RedHat, `.deb` pour Debian) pour installer/désinstaller proprement.
- **Image** : image VM ou image conteneur (Docker) contenant tout ce qu'il faut pour que l'application tourne.

</details>

<details>
<summary>Qu'est-ce que le cache ? Comment ça marche ? Pourquoi c'est important ?</summary>
<br>

Le **cache** est un stockage temporaire de données fréquemment utilisées pour éviter de les recalculer ou de les refetcher.

**Comment ça marche :** quand une donnée est demandée, on vérifie d'abord le cache. Si elle y est (cache hit), on la retourne directement. Sinon (cache miss), on la récupère depuis la source et on la stocke en cache.

**Pourquoi c'est important :** réduit la latence, diminue la charge sur les bases de données et améliore les performances globales.

</details>

<details>
<summary>Expliquez stateless vs stateful</summary>
<br>

- **Stateless (sans état)** : chaque requête est indépendante, le serveur ne retient aucune information entre deux requêtes. Facile à scaler horizontalement. *Exemple : API REST*
- **Stateful (avec état)** : le serveur conserve des informations sur les interactions précédentes. Plus complexe à scaler. *Exemple : session utilisateur, connexion TCP*

</details>

<details>
<summary>Qu'est-ce que HTTP et comment ça fonctionne ?</summary>
<br>

**HTTP (HyperText Transfer Protocol)** est le protocole de communication entre un client (navigateur) et un serveur web.

**Fonctionnement :**
1. Le client envoie une requête HTTP (GET, POST, PUT, DELETE…)
2. Le serveur traite la requête
3. Le serveur renvoie une réponse avec un code de statut (200, 404, 500…) et le contenu

**HTTPS** = HTTP + chiffrement TLS/SSL

</details>

<details>
<summary>Qu'est-ce que le monitoring ? Pourquoi est-ce important ?</summary>
<br>

Le **monitoring** consiste à surveiller en temps réel l'état des systèmes, applications et infrastructure pour détecter les anomalies, alerter les équipes et garantir la disponibilité.

**Pourquoi c'est essentiel :**
- Détecter les pannes avant qu'elles impactent les utilisateurs
- Analyser les performances et anticiper les goulots d'étranglement
- Disposer de données pour les post-mortems
- Respecter les SLAs (accords de niveau de service)

</details>

### ⭐ Avancé

<details>
<summary>Comment planifiez-vous la capacité pour vos ressources CI/CD ?</summary>
<br>

- Analyser les pics d'utilisation (nombre de builds simultanés)
- Monitorer CPU, RAM, stockage des agents
- Utiliser l'autoscaling (agents éphémères dans le cloud)
- Prévoir une marge de 20-30% au-dessus du besoin moyen
- Archiver et purger régulièrement les anciens builds

</details>

<details>
<summary>Comment gérez-vous les dépendances entre applications dans un pipeline CD ?</summary>
<br>

- Utiliser un graphe de dépendances pour définir l'ordre de déploiement
- Mettre en place des health checks entre services
- Utiliser des versions sémantiques et des contrats d'API
- Déployer via des pipelines orchestrés (ex : pipeline parent/enfant dans Jenkins)
- Utiliser des feature flags pour activer progressivement les fonctionnalités

</details>

---

## 🔨 Jenkins

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Jenkins ?</summary>
<br>

**Jenkins** est un serveur d'automatisation open source utilisé pour l'intégration et la livraison continues. Il permet de créer des pipelines qui compilent, testent et déploient automatiquement le code.

</details>

<details>
<summary>Qu'est-ce qu'un pipeline Jenkins ?</summary>
<br>

Un **pipeline Jenkins** est une suite d'étapes automatisées définies dans un fichier `Jenkinsfile`. Il peut être déclaratif ou scripté.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Deploy') {
            steps {
                sh './deploy.sh'
            }
        }
    }
}
```

</details>

<details>
<summary>Quelle est la différence entre un pipeline déclaratif et scripté ?</summary>
<br>

| Pipeline déclaratif | Pipeline scripté |
|--------------------|-----------------|
| Syntaxe plus simple | Syntaxe Groovy complète |
| Validé avant exécution | Plus flexible |
| Recommandé pour débuter | Pour les cas complexes |
| Commence par `pipeline {}` | Commence par `node {}` |

</details>

<details>
<summary>Qu'est-ce qu'un agent Jenkins ?</summary>
<br>

Un **agent** (anciennement "slave") est une machine qui exécute les tâches définies dans un pipeline, selon les instructions du contrôleur (master). Les agents peuvent être des VMs, des conteneurs Docker ou des pods Kubernetes.

</details>

### ⭐ Avancé

<details>
<summary>Comment sécuriser Jenkins ?</summary>
<br>

- Activer l'authentification (LDAP, SSO, Matrix-based)
- Utiliser HTTPS
- Gérer les secrets avec les Credentials de Jenkins ou Vault
- Limiter les permissions par rôle (Role Strategy Plugin)
- Désactiver les scripts Groovy non approuvés
- Mettre à jour régulièrement Jenkins et ses plugins
- Isoler les agents dans des conteneurs

</details>

---

## 📦 Git

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Git ?</summary>
<br>

**Git** est un système de contrôle de version distribué. Il permet de suivre les modifications du code source, de collaborer à plusieurs et de revenir à des versions antérieures.

</details>

<details>
<summary>Quelle est la différence entre `git pull` et `git fetch` ?</summary>
<br>

- `git fetch` : récupère les modifications du dépôt distant **sans** les fusionner dans la branche locale.
- `git pull` : récupère ET fusionne automatiquement (`fetch` + `merge`).

> Bonne pratique : préférer `git fetch` puis inspecter avant de merger.

</details>

<details>
<summary>Expliquez ce qu'est un conflit Git et comment le résoudre</summary>
<br>

Un **conflit** survient quand deux personnes modifient le même fichier au même endroit. Git ne peut pas décider automatiquement quelle version garder.

**Résolution :**
1. `git status` → voir les fichiers en conflit
2. Ouvrir le fichier et choisir entre `<<<< HEAD`, `====` et `>>>> branch`
3. Supprimer les marqueurs de conflit
4. `git add fichier` puis `git commit`

</details>

<details>
<summary>Quelle est la différence entre `git merge` et `git rebase` ?</summary>
<br>

- `git merge` : fusionne deux branches en créant un commit de merge. Préserve l'historique complet.
- `git rebase` : rejoue les commits d'une branche au-dessus d'une autre. Donne un historique linéaire et propre.

> ⚠️ Ne jamais rebase une branche publique partagée.

</details>

### ⭐ Avancé

<details>
<summary>Qu'est-ce que Git hooks ?</summary>
<br>

Les **Git hooks** sont des scripts automatiquement déclenchés avant ou après certaines actions Git (commit, push, merge…).

**Exemples courants :**
- `pre-commit` : linter le code avant de committer
- `commit-msg` : valider le format du message de commit
- `pre-push` : lancer les tests avant de pousser

Ils se trouvent dans `.git/hooks/`.

</details>

---

## 🐧 Linux

### 🐣 Débutant

<details>
<summary>Quelles sont les commandes Linux essentielles ?</summary>
<br>

| Commande | Description |
|----------|-------------|
| `ls -la` | Lister les fichiers avec détails |
| `cd`, `pwd` | Naviguer / afficher le répertoire courant |
| `cp`, `mv`, `rm` | Copier, déplacer, supprimer |
| `grep` | Rechercher dans le contenu des fichiers |
| `find` | Rechercher des fichiers |
| `chmod`, `chown` | Gérer les permissions |
| `ps aux` | Lister les processus |
| `top` / `htop` | Monitorer les ressources |
| `df -h` | Espace disque disponible |
| `netstat` / `ss` | Connexions réseau |

</details>

<details>
<summary>Quelle est la différence entre un processus et un thread ?</summary>
<br>

- **Processus** : programme en cours d'exécution, avec son propre espace mémoire isolé.
- **Thread** : unité d'exécution au sein d'un processus, partageant la mémoire du processus parent.

Les threads sont plus légers à créer et permettent la parallélisation au sein d'un même processus.

</details>

<details>
<summary>Qu'est-ce qu'un inode ?</summary>
<br>

Un **inode** est une structure de données dans un système de fichiers Linux qui stocke les métadonnées d'un fichier (permissions, propriétaire, taille, timestamps) mais **pas son nom ni son contenu**.

Commande utile : `ls -i` pour voir le numéro d'inode.

</details>

### ⭐ Avancé

<details>
<summary>Qu'arrive-t-il quand vous tapez une URL dans votre navigateur ?</summary>
<br>

1. Résolution DNS (URL → adresse IP)
2. Établissement d'une connexion TCP (3-way handshake)
3. Négociation TLS si HTTPS
4. Envoi de la requête HTTP
5. Le serveur traite et renvoie la réponse
6. Le navigateur interprète le HTML/CSS/JS et affiche la page

</details>

---

## 🌐 Réseau

### 🐣 Débutant

<details>
<summary>Quelle est la différence entre TCP et UDP ?</summary>
<br>

| TCP | UDP |
|-----|-----|
| Orienté connexion | Sans connexion |
| Livraison garantie | Pas de garantie |
| Plus lent | Plus rapide |
| HTTP, SSH, FTP | DNS, streaming, jeux |

</details>

<details>
<summary>Qu'est-ce que le DNS ?</summary>
<br>

Le **DNS (Domain Name System)** est le "annuaire" d'Internet : il traduit les noms de domaine (ex: `google.com`) en adresses IP (ex: `142.250.74.46`).

**Types d'enregistrements :**
- `A` : nom → IPv4
- `AAAA` : nom → IPv6
- `CNAME` : alias vers un autre nom
- `MX` : serveur mail
- `TXT` : informations texte (SPF, DKIM…)

</details>

<details>
<summary>Qu'est-ce qu'un load balancer ?</summary>
<br>

Un **load balancer** (équilibreur de charge) distribue le trafic entrant entre plusieurs serveurs pour éviter la surcharge d'un seul serveur et garantir la haute disponibilité.

**Algorithmes courants :** Round Robin, Least Connections, IP Hash.

</details>

---

## ⚙️ Ansible

### 🐣 Débutant

<details>
<summary>Qu'est-ce qu'Ansible ?</summary>
<br>

**Ansible** est un outil open source de gestion de configuration et d'automatisation. Il est **agentless** (sans agent) : il se connecte aux machines via SSH et exécute des tâches définies en YAML (les *playbooks*).

</details>

<details>
<summary>Qu'est-ce qu'un playbook Ansible ?</summary>
<br>

Un **playbook** est un fichier YAML décrivant une série de tâches à exécuter sur des hôtes cibles.

```yaml
- name: Installer Nginx
  hosts: webservers
  become: yes
  tasks:
    - name: Installer nginx
      apt:
        name: nginx
        state: present
    - name: Démarrer nginx
      service:
        name: nginx
        state: started
```

</details>

<details>
<summary>Quelle est la différence entre un rôle et un playbook ?</summary>
<br>

- **Playbook** : fichier qui orchestre des tâches pour un objectif précis.
- **Rôle** : structure organisée et réutilisable regroupant tâches, variables, templates, handlers. Un playbook peut appeler plusieurs rôles.

</details>

### ⭐ Avancé

<details>
<summary>Comment gérez-vous les secrets dans Ansible ?</summary>
<br>

Avec **Ansible Vault** : permet de chiffrer des fichiers ou des variables sensibles (mots de passe, clés API).

```bash
# Chiffrer un fichier
ansible-vault encrypt secrets.yml

# Exécuter un playbook avec vault
ansible-playbook site.yml --ask-vault-pass
```

</details>

---

## 🏗️ Terraform

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Terraform ?</summary>
<br>

**Terraform** est un outil d'Infrastructure as Code (IaC) développé par HashiCorp. Il permet de décrire et provisionner l'infrastructure cloud (AWS, GCP, Azure…) via des fichiers de configuration déclaratifs en HCL.

</details>

<details>
<summary>Expliquez les commandes Terraform essentielles</summary>
<br>

| Commande | Description |
|----------|-------------|
| `terraform init` | Initialiser le répertoire de travail |
| `terraform plan` | Prévisualiser les changements |
| `terraform apply` | Appliquer les changements |
| `terraform destroy` | Supprimer l'infrastructure |
| `terraform fmt` | Formater le code HCL |
| `terraform validate` | Valider la configuration |

</details>

<details>
<summary>Qu'est-ce que le state Terraform ?</summary>
<br>

Le **state** (`terraform.tfstate`) est un fichier JSON qui mappe les ressources définies dans le code aux ressources réelles dans le cloud. Il est essentiel pour que Terraform sache ce qui existe déjà.

**Bonne pratique :** stocker le state dans un backend distant (S3 + DynamoDB pour AWS) pour le partage en équipe et le locking.

</details>

---

## 🐳 Docker

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Docker ?</summary>
<br>

**Docker** est une plateforme de conteneurisation qui permet d'empaqueter une application et toutes ses dépendances dans un conteneur portable et isolé. "Ça marche sur ma machine" n'est plus une excuse !

</details>

<details>
<summary>Quelle est la différence entre une image et un conteneur Docker ?</summary>
<br>

- **Image** : modèle immuable (blueprint) contenant le code, les dépendances et la configuration. C'est comme une classe en POO.
- **Conteneur** : instance en cours d'exécution d'une image. C'est comme un objet instancié.

</details>

<details>
<summary>Qu'est-ce qu'un Dockerfile ?</summary>
<br>

Un **Dockerfile** est un fichier texte contenant les instructions pour construire une image Docker.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

</details>

<details>
<summary>Expliquez la différence entre `CMD` et `ENTRYPOINT`</summary>
<br>

- `CMD` : commande par défaut, **remplaçable** au lancement (`docker run image ma-commande`)
- `ENTRYPOINT` : commande principale, **non remplaçable** facilement. Les arguments de `docker run` s'y ajoutent.

Combinaison courante : `ENTRYPOINT` pour l'exécutable, `CMD` pour les arguments par défaut.

</details>

---

## ☸️ Kubernetes

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Kubernetes ?</summary>
<br>

**Kubernetes (K8s)** est une plateforme open source d'orchestration de conteneurs. Il automatise le déploiement, la mise à l'échelle et la gestion des applications conteneurisées.

</details>

<details>
<summary>Quels sont les composants principaux de Kubernetes ?</summary>
<br>

**Plan de contrôle (Control Plane) :**
- `kube-apiserver` : point d'entrée de toutes les requêtes
- `etcd` : base de données de l'état du cluster
- `kube-scheduler` : planifie les pods sur les nœuds
- `kube-controller-manager` : gère les contrôleurs (ReplicaSet, etc.)

**Nœuds workers :**
- `kubelet` : agent sur chaque nœud
- `kube-proxy` : gestion du réseau
- Container runtime (Docker, containerd…)

</details>

<details>
<summary>Qu'est-ce qu'un Pod ?</summary>
<br>

Un **Pod** est la plus petite unité déployable dans Kubernetes. Il contient un ou plusieurs conteneurs partageant le même réseau et le même stockage.

</details>

<details>
<summary>Quelle est la différence entre un Deployment et un StatefulSet ?</summary>
<br>

- **Deployment** : pour les applications **stateless**. Les pods sont interchangeables.
- **StatefulSet** : pour les applications **stateful** (bases de données). Chaque pod a une identité stable et un stockage persistant dédié.

</details>

---

## 🐍 Python

### 🐣 Débutant

<details>
<summary>Quels sont les types de données en Python ?</summary>
<br>

- **Scalaires** : `int`, `float`, `str`, `bool`, `None`
- **Collections** : `list`, `tuple`, `dict`, `set`

</details>

<details>
<summary>Quelle est la différence entre une liste et un tuple ?</summary>
<br>

- **Liste** (`[]`) : mutable, modifiable après création
- **Tuple** (`()`) : immuable, non modifiable — plus performant pour les données constantes

</details>

### ⭐ Avancé

<details>
<summary>Qu'est-ce qu'un décorateur en Python ?</summary>
<br>

Un **décorateur** est une fonction qui enveloppe une autre fonction pour modifier son comportement sans changer son code.

```python
def log(func):
    def wrapper(*args, **kwargs):
        print(f"Appel de {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log
def dire_bonjour():
    print("Bonjour !")

dire_bonjour()
# Appel de dire_bonjour
# Bonjour !
```

</details>

---

## 💻 Shell Scripting

### 🐣 Débutant

<details>
<summary>Comment créer et exécuter un script Bash ?</summary>
<br>

```bash
#!/bin/bash
# Créer le fichier
echo "echo 'Bonjour !'" > mon_script.sh

# Rendre exécutable
chmod +x mon_script.sh

# Exécuter
./mon_script.sh
```

La première ligne `#!/bin/bash` est appelée **shebang** : elle indique quel interpréteur utiliser.

</details>

<details>
<summary>Comment passer des arguments à un script Bash ?</summary>
<br>

```bash
#!/bin/bash
echo "Premier argument : $1"
echo "Deuxième argument : $2"
echo "Tous les arguments : $@"
echo "Nombre d'arguments : $#"
```

</details>

### ⭐ Avancé

<details>
<summary>Comment déboguer un script Bash ?</summary>
<br>

```bash
# Mode debug complet
bash -x mon_script.sh

# Dans le script
set -x   # Activer le mode debug
set +x   # Désactiver

# Options utiles
set -e   # Quitter si une commande échoue
set -u   # Erreur si variable non définie
set -o pipefail   # Erreur si une commande dans un pipe échoue
```

</details>

---

## 📊 Prometheus

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Prometheus ?</summary>
<br>

**Prometheus** est un système open source de monitoring et d'alerting. Il collecte des métriques via un modèle de **pull** (scraping HTTP), les stocke dans une base de données time-series et permet de les requêter via **PromQL**.

Il est souvent associé à **Grafana** pour la visualisation.

</details>

<details>
<summary>Quels types de métriques Prometheus supporte-t-il ?</summary>
<br>

- **Counter** : valeur qui ne fait qu'augmenter (nombre de requêtes)
- **Gauge** : valeur qui peut monter et descendre (utilisation CPU)
- **Histogram** : distribution de valeurs (latences)
- **Summary** : similaire à histogram, calcule des quantiles côté client

</details>

---

## 🗄️ SQL

### 🐣 Débutant

<details>
<summary>Quelle est la différence entre INNER JOIN et LEFT JOIN ?</summary>
<br>

- **INNER JOIN** : retourne uniquement les lignes qui ont une correspondance dans les deux tables.
- **LEFT JOIN** : retourne toutes les lignes de la table de gauche, et les correspondances de la droite (NULL si pas de correspondance).

```sql
-- Tous les clients avec leurs commandes (LEFT JOIN inclut les clients sans commande)
SELECT c.nom, o.article
FROM clients c
LEFT JOIN commandes o ON c.id = o.client_id;
```

</details>

<details>
<summary>Qu'est-ce qu'un index en SQL ?</summary>
<br>

Un **index** est une structure de données qui accélère les recherches dans une table, au prix d'un espace de stockage supplémentaire et d'un ralentissement des écritures.

```sql
CREATE INDEX idx_nom ON clients(nom);
```

</details>

### ⭐ Avancé

<details>
<summary>Expliquez l'utilisation d'une clause WITH (CTE)</summary>
<br>

Une **CTE (Common Table Expression)** crée une table temporaire virtuelle pour simplifier les requêtes complexes.

```sql
WITH achats_croquettes AS (
    SELECT client_id, SUM(prix) AS total
    FROM commandes
    WHERE article LIKE '%Croquettes%'
    GROUP BY client_id
)
SELECT c.nom, a.total
FROM clients c
INNER JOIN achats_croquettes a ON c.id = a.client_id;
```

</details>

---

## ☁️ AWS

### 🐣 Débutant

<details>
<summary>Quels sont les principaux services AWS ?</summary>
<br>

| Catégorie | Service | Description |
|-----------|---------|-------------|
| Calcul | EC2 | Serveurs virtuels |
| Calcul | Lambda | Fonctions serverless |
| Stockage | S3 | Stockage objet |
| Base de données | RDS | Bases relationnelles managées |
| Réseau | VPC | Réseau privé virtuel |
| Containers | ECS / EKS | Orchestration de conteneurs |
| CI/CD | CodePipeline | Pipelines DevOps |

</details>

<details>
<summary>Qu'est-ce qu'un VPC AWS ?</summary>
<br>

Un **VPC (Virtual Private Cloud)** est un réseau virtuel isolé dans AWS. Il vous permet de lancer des ressources dans un réseau que vous contrôlez entièrement (plages IP, sous-réseaux, tables de routage, passerelles).

</details>

---

## 🔵 Azure

### 🐣 Débutant

<details>
<summary>Qu'est-ce qu'un Availability Set et une Availability Zone dans Azure ?</summary>
<br>

- **Availability Set** : groupe de VMs réparties sur des racks physiques différents dans un même datacenter. Protège contre les pannes matérielles locales.
- **Availability Zone** : VMs réparties dans des datacenters physiquement séparés dans une région Azure. Protège contre les pannes de datacenter entier.

</details>

<details>
<summary>Qu'est-ce qu'Azure Resource Manager (ARM) ?</summary>
<br>

**ARM** est la couche de gestion d'Azure. Toutes les ressources sont déployées, gérées et supprimées via ARM. Les **templates ARM** sont des fichiers JSON décrivant l'infrastructure à déployer (équivalent de Terraform pour Azure).

</details>

---

## 🔒 Sécurité

### 🐣 Débutant

<details>
<summary>Quels sont les principes du DevSecOps ?</summary>
<br>

- **Shift Left** : intégrer la sécurité dès le début du développement, pas en fin de cycle
- **Automatisation** : scanner le code et les dépendances dans le pipeline CI/CD
- **Moindre privilège** : donner le minimum d'accès nécessaire
- **Secrets management** : ne jamais stocker de secrets en dur dans le code
- **Audit continu** : logger et monitorer tous les accès

</details>

<details>
<summary>Comment gérez-vous les mots de passe et secrets ?</summary>
<br>

- **Ne jamais les mettre dans le code** (ni dans Git !)
- Utiliser des gestionnaires de secrets : HashiCorp Vault, AWS Secrets Manager, Azure Key Vault
- Injecter les secrets via des variables d'environnement au runtime
- Faire tourner (rotate) les secrets régulièrement
- Scanner le code avec des outils comme `git-secrets` ou `truffleHog`

</details>

<details>
<summary>Comment identifiez-vous et gérez-vous les vulnérabilités ?</summary>
<br>

- **SAST** (Static Application Security Testing) : analyse du code source
- **DAST** (Dynamic Analysis) : tests en conditions réelles
- **Dependency scanning** : vérifier les dépendances (Snyk, Dependabot)
- **CVE monitoring** : suivre les nouvelles vulnérabilités connues
- **Patch management** : appliquer rapidement les correctifs critiques

</details>

---

## 🎭 Puppet

### 🐣 Débutant

<details>
<summary>Qu'est-ce que Puppet ?</summary>
<br>

**Puppet** est un outil de gestion de configuration qui automatise la configuration et la maintenance des serveurs. Il utilise un modèle **master/agent** et un langage déclaratif propre (Puppet DSL).

</details>

<details>
<summary>Expliquez l'architecture de Puppet</summary>
<br>

1. Le **Puppet Master** stocke les configurations (manifests, modules)
2. Les **agents** Puppet s'exécutent sur chaque nœud géré
3. Les agents envoient des **facts** (informations sur le système) au master
4. Le master compile un **catalog** personnalisé pour chaque nœud
5. L'agent applique le catalog et rapporte le résultat

</details>

<details>
<summary>Expliquez : Module, Manifest, Node</summary>
<br>

- **Manifest** : fichier `.pp` contenant du code Puppet (ressources, classes)
- **Module** : ensemble structuré de manifests, templates et fichiers pour gérer un service spécifique (ex: module nginx)
- **Node** : définition de la configuration à appliquer à une machine précise

</details>

### ⭐ Avancé

<details>
<summary>Qu'est-ce que Hiera dans Puppet ?</summary>
<br>

**Hiera** est le système de lookup de données de Puppet. Il permet de séparer les données de configuration du code Puppet, en les organisant de manière hiérarchique (par environnement, rôle, nœud…).

</details>

---

## 🎯 Scénarios Pratiques

Les scénarios sont des exercices pratiques qui combinent plusieurs sujets. Ils sont souvent donnés comme **exercices à la maison** lors des entretiens.

---

### 📋 Scénario 1 — Elasticsearch & Kibana sur AWS

**Objectif :** Construire un cluster Elasticsearch avec un dashboard Kibana sur un cloud public (AWS, GCP, Azure ou OpenStack).

**Questions à répondre :**
- Comment faire monter/descendre en charge le cluster ?
- Comment provisionner le cluster en moins de 20 minutes ?
- Comment appliquer les politiques de sécurité et contrôle d'accès ?
- Comment transférer les logs depuis les applications vers ELK ?
- Comment gérer plusieurs applications dans différentes régions ?

**Solution proposée :**

<details>
<summary>Voir la solution (AWS)</summary>
<br>

1. **Réseau** : Créer un VPC avec des sous-réseaux privés pour isoler les nœuds Elasticsearch. Configurer NAT si accès public requis.

2. **Accès** : Créer des rôles IAM pour accès cluster et accès admin séparés.

3. **Provisioning rapide** : Utiliser le service managé **Amazon OpenSearch Service** (anciennement Elasticsearch Service) pour un déploiement multi-AZ en quelques minutes. Authentification via Amazon Cognito ou LDAP de l'organisation.

4. **Transfert de logs** : Installer un agent **Logstash** sur chaque instance applicative. L'agent pousse les données vers Elasticsearch.

5. **Monitoring** :
   - CloudWatch pour surveiller l'utilisation des ressources du cluster
   - Dashboard CloudWatch Metrics

6. **Multi-régions** : Consolider les données dans un bucket **S3** pour y accéder depuis n'importe quelle région et centraliser dans un seul dashboard Kibana.

</details>

---

### 📋 Scénario 2 — Ansible, Minikube et Docker

**Objectif :** Déployer une application conteneurisée sur Kubernetes (Minikube) via Ansible.

**Étapes :**

1. Écrire un programme simple dans le langage de votre choix qui affiche : `Je suis sur <HOSTNAME>`
2. Écrire un `Dockerfile` pour conteneuriser cette application
3. Créer les fichiers YAML Kubernetes nécessaires (Deployment, Service)
4. Écrire et exécuter un playbook Ansible qui :
   - Installe Docker, Minikube et kubectl
   - Crée un déploiement dans Minikube avec votre application

---

### 📋 Scénario 3 — Bot Slack de gestion Cloud

**Objectif :** Créer un bot Slack pour gérer des instances cloud (AWS, GCP, Azure ou OpenStack).

**Fonctionnalités requises :**
- ☁️ Créer de nouvelles instances
- 🗑️ Supprimer des instances existantes
- ▶️ Démarrer une instance
- ⏹️ Arrêter une instance
- 📊 Afficher le statut d'une instance
- 📋 Lister toutes les instances disponibles
- ❓ Afficher un message d'aide

**Livrables attendus :**
- Instructions d'utilisation
- Code source du bot
- Script de déploiement ou bot en fonctionnement pour démonstration

---

### 📋 Scénario 4 — Scripts Jenkins (Groovy)

**Objectif :** Écrire des scripts Groovy pour la maintenance Jenkins.

**Tâche 1 :** Supprimer tous les jobs dont le nom contient la chaîne `"REMOVE_ME"`

```groovy
import jenkins.model.*

Jenkins.instance.items.findAll {
    it.name.contains("REMOVE_ME")
}.each {
    println "Suppression du job : ${it.name}"
    it.delete()
}
```

**Tâche 2 :** Supprimer les builds de plus de 14 jours

```groovy
import jenkins.model.*
import java.util.Calendar

def limite = Calendar.getInstance()
limite.add(Calendar.DAY_OF_YEAR, -14)

Jenkins.instance.items.each { job ->
    job.builds.findAll {
        it.getTime().before(limite.getTime())
    }.each {
        println "Suppression build #${it.number} du job ${job.name}"
        it.delete()
    }
}
```

---

### 📋 Scénario 5 — Pipelines Jenkins

**Objectif :** Créer des pipelines Jenkins fonctionnels.

**Pipeline 1 :** Lancer les tests unitaires à chaque `git push`

```groovy
pipeline {
    agent any
    triggers {
        githubPush()
    }
    stages {
        stage('Tests unitaires') {
            steps {
                sh 'mvn test'
            }
        }
    }
    post {
        failure {
            mail to: 'equipe@exemple.com',
                 subject: "❌ Tests échoués : ${env.JOB_NAME}",
                 body: "Voir les détails : ${env.BUILD_URL}"
        }
    }
}
```

**Pipeline 2 :** Provisionner, configurer et déployer

```groovy
pipeline {
    agent any
    stages {
        stage('Provisionner') {
            steps {
                sh 'terraform apply -auto-approve'
            }
        }
        stage('Configurer Apache') {
            steps {
                sh 'ansible-playbook -i inventaire setup_apache.yml'
            }
        }
        stage('Déployer l\'application') {
            steps {
                sh 'ansible-playbook -i inventaire deploy_app.yml'
            }
        }
    }
}
```

---

## 🤝 Contribuer

Les contributions sont les bienvenues !

1. Forkez ce dépôt
2. Créez une branche : `git checkout -b ajout-question-docker`
3. Committez vos changements : `git commit -m "Ajout question sur les volumes Docker"`
4. Poussez : `git push origin ajout-question-docker`
5. Ouvrez une Pull Request

---

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

<p align="center">
  Fait avec ❤️ pour la communauté DevOps SÉNÈGALAISE par DJIBRIL
</p>
