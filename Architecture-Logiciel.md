# UML
Unified Modeling Language:  Ensemble de type de diagramme utiliser en ingénierie logiciel pour représenter des logiciels. Pas très utiliser dans 90% des cas dans la "vrai vie" mais super pratique quand on commence a faire du system design pour mettre des illustrations sur nos idées (avis personnel)

Le but final étant d'atteindre un diagramme de classe que les développeurs vont utiliser pour commencer l'implémentation d'une application / projet, on doit passé par plusieurs diagrammes en fonction des besoins pour atteindre cet objectif. Voici une liste du premier au dernière diagramme qu'on devrait faire lors de la conception d'un nouveau logiciel que je juge concrete lors de l'utilisation de ces concepts.

Outil utiliser pour la génération des diagrammes :
- [PlantUML](https://www.plantuml.com/plantuml/uml/)
- [drawio](https://app.diagrams.net/)
## Use case diagram (Diagramme de cas d'utilisation)
Objectif : exprimer les fonctionnalités principal de l'application et identifié les systèmes internes et externes

![](https://github.com/richmartins/ads/blob/main/img/usecase_diagrame_example.png)

## Data flow diagram(Diagramme de flux de donnée)
Objectif  : exprimer comment les données vont transité à travers les différentes entités

![](https://github.com/richmartins/ads/blob/main/img/dataflow_diagrame_example.png)

## Swimlane diagram (Diagramme swimlane)
Objectif : exprimer les interactions entre les systèmes et les entités

![](https://github.com/richmartins/ads/blob/main/img/swimlane_diagrame_example.png)

## Sequence diagram (Diagramme de séquence)
Objectif : exprimer de manière détaillé les différentes routes ainsi que les cas alternatives que les données vont prendre à travers les interactions entre les entités / systèmes

![](https://github.com/richmartins/ads/blob/main/img/sequence_diagrame_example%201.png)

## Component Diagram (Diagramme de composants)
Objectif : exprimer une vue global de l'application ainsi que les points d'interconnexion entre les entités / systèmes

![](https://github.com/richmartins/ads/blob/main/img/component_diagrame_example.png)

# Bonne pratique

L'abstractions et la modularisation sont bonnes pratiques en architecture logiciel car elles facilitent les aspects suivants :
- Flexibilité
- Maintenabilité
- Intégration
- Lisibilité
Même si ces concepts sont particulièrement utile dans la conception de projet complexe et de grande envergure, les appliquées le plus tôt possible va faire gagner beaucoup de temps, car en simplifiant le code de cette manière on évitera des effets de bord inattendu ainsi.

Abstraite signifie qu'entre chaque interaction entre les différents composants de notre code, chaque composant n'a pas besoin de savoir comment fonction l'autre et vice-versa.

Modularisé signifie séparé le code par fonctionnalité au lieu de tout avoir dans une classe ou fonction.

Une phrase qui revient souvent est : "Divisé pour mieux régner".

## Inversion Of Control (IoC)

Inversion Of Control est un principe logiciel qui dit qu'un composants qui a besoin d'un notre composant ne s'occupe pas de l'appel ou de le créer mais va plutôt le recevoir par le composants dédié a la gestion de la création de tout les composants. On évite comme ça la création de même composant à plusieurs reprise et facilite la ré-utilisation.

## Principes SOLID

les principes SOLID est l'acronyme de 5 principes de programmation orienté objet qui vont garantir les bonnes pratiques en début de la section. ces principes sont bien expliqué sur ce [lien](https://www.geeksforgeeks.org/solid-principle-in-programming-understand-with-real-life-examples/)

## DRY

Do not Repeat Yourself : consiste a faire en sorte que chaque partie / fonction / méthode / classe du code n'a qu'une seul et unique fonctionnalité.
## Domain Driven Design
Domain Driven Design (DDD) est une approche de conception logicielle qui consiste à structurer l’architecture d’une application en fonction du domaine métier qu’elle sert. Elle repose sur une collaboration étroite entre les développeurs et les experts métier pour construire une solution cohérente, compréhensible et évolutive.

Pour cela, il faut comprendre les concepts suivants :
- **Ubiquitous Language** (Langage omniprésent) :  
  Il s'agit d'un **vocabulaire commun** partagé entre développeurs et experts métier. Tous les termes utilisés dans le code, la documentation et les échanges doivent être **alignés avec les concepts métier**. Cela évite les ambiguïtés et facilite la communication.
- **Bounded Context** (Contexte borné) :  
  Une application peut couvrir plusieurs sous-domaines (ex. : facturation, gestion de stock, RH). Un **bounded context** définit une **limite claire** à l’intérieur de laquelle un modèle spécifique s’applique. Chaque contexte peut avoir sa propre implémentation et son propre langage.
- **Entities** (Entités) :  
  Ce sont des objets métier **identifiés de manière unique** et qui **évoluent dans le temps**. Ex. : un utilisateur, une commande. Leur identité est plus importante que leurs attributs.
- **Value Objects** (Objets de valeur) :  
  Ce sont des objets **sans identité propre**, souvent immuables, qui représentent une **valeur pure**. Ex. : une adresse, une date de naissance, une devise.
- **Aggregates** (Agrégats) :  
  Ce sont des **groupes cohérents d'entités et de value objects** qui forment une unité transactionnelle. Chaque agrégat a une **racine (aggregate root)** par laquelle toutes les opérations doivent passer.
- **Domain Events** :  
  Ce sont des objets qui **représentent quelque chose qui s’est produit** dans le domaine (ex. : `CommandePassée`, `PaiementEffectué`). Ils permettent de découpler les actions et de propager les changements à d'autres parties du système.
- **Repositories** :  
  Ce sont des **interfaces** pour accéder aux agrégats depuis une source de données (base de données, API…). Ils permettent de **séparer le domaine de la persistance**.
- **Services de domaine** :  
  Lorsque une logique métier **ne correspond pas naturellement à une entité ou un objet de valeur**, elle peut être encapsulée dans un service. Ce sont des **opérations métier pures**.
DDD est particulièrement utile dans les systèmes complexes où la logique métier est au cœur des préoccupations. Il encourage un **code aligné sur la réalité métier** et facilite l’évolution du logiciel à long terme.

Ceci étant dit, les besoins du client doivent toujours se placer au centre des décisions, et évaluer si l'on doit incorporer totalement ce genre de doctrine ou uniquement en retenir l'essentiel devrait toujours se faire en fonction du contexte, des priorités métier et des ressources disponibles.  
L'objectif n'est pas d'appliquer une méthode "parfaitement", mais de trouver un équilibre pragmatique entre qualité, clarté du modèle et efficacité de mise en œuvre et ressource disponible.
## Design patterns
Design patterns est un ensemble de patron d'implémentation d'abstractions entre classe et interface qui implémente les concepts décris précédemment. Ceci viennent du fameux livre :  [Design Patterns: Elements of Reusable Object-Oriented Software](https://en.wikipedia.org/wiki/Design_Patterns).

Sur ce [lien](https://refactoring.guru/design-patterns/csharp) on retrouve un ensemble non exhaustif des patrons qui sont important de connaitre.

# System Design
Quand on parle de design de système en architecture logiciel, on sépare chaque partie applicative en "Service" et chaque service a une fonctionnalité bien distincte par exemple, Une application web qui comporte :
- Frontend : qui va s'occuper des interactions de l'utilisateur sur un navigateur web  
- Backend : qui va s'occuper de traiter les différentes requêtes venu du Frontend
- Base de donnée : qui va s'occuper de rendre persistantes les données qu'on a besoin de stocker
![](https://github.com/richmartins/ads/blob/main/img/Pasted%20image%2020250513133519.png)
## Type de systems
Ces services peuvent encore sous-divisé en autre service ou globalisé dans un "super service" et retrouvent ensuite les 3 types de système principaux

### Système Monolithique
Une architecture monolithique, comme son nom l'indique, est une **application structurée comme un seul bloc indivisible**. Tous les composants (frontend, backend, logique métier, accès aux données) sont **regroupés dans un seul projet, un seul déploiement**.

C’est un modèle souvent utilisé au début d’un projet car il est :
- Plus simple à développer et à déployer
- Facile à comprendre pour une petite équipe
- Adapté aux MVP ou aux petites applications

Cependant, il peut poser des limites en termes de scalabilité, maintenabilité et **évolutivité** lorsque l’application devient plus complexe ou doit évoluer rapidement.

![](https://github.com/richmartins/ads/blob/main/img/Pasted%20image%2020250513134217.png)

### Système en couche
Une **architecture en couches** consiste à structurer une application en différentes **couches logiques**, chaque couche ayant un rôle bien défini et communiquant uniquement avec les couches adjacentes.

C’est un des modèles les plus classiques et pédagogiques. On y retrouve généralement les couches suivantes :
- **Présentation (UI)** : Interagit avec l’utilisateur (ex. : site web, app mobile)
- **Application** : Orchestration des cas d’usage (ex. : logique métier sans traitement lourd)
- **Domaine** : Contient les règles métier, entités, services métiers (souvent influencée par DDD)
- **Infrastructure** : Accès aux bases de données, services externes, système de fichiers, etc.

| Avantages                                                                | Limites                                                                               |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Facile à comprendre et à structurer                                      | Peut devenir rigide avec le temps si les couches sont trop fortement couplées         |
| Favorise la séparation des responsabilités (SoC: Separation of Concerns) | Risque de "contournement" de couches si les règles ne sont pas strictement respectées |
| Adapté à des projets de taille moyenne                                   |                                                                                    |

![](https://github.com/richmartins/ads/blob/main/img/2010s-layered-architecture.webp)
### Système Micro-Services
L’architecture **microservices** est une approche qui consiste à **découper une application en plusieurs petits services indépendants**, chacun ayant une responsabilité métier bien définie.
Chaque microservice :
- Est **autonome** : il peut être développé, déployé et mis à jour indépendamment
- Communique avec les autres via des **API** (souvent REST ou gRPC)
- Possède sa propre **base de données** (dans les architectures strictes)
- Peut être développé dans un **langage différent** ou avec un **stack différent**

Cette approche est souvent utilisée dans des systèmes complexes à grande échelle où les besoins d’**évolutivité**, de **résilience** et d’**agilité** sont critiques.

| Avantages | Limites |
|----------|---------|
| Permet un **développement indépendant** par équipe | Complexité accrue (déploiement, communication, debug) |
| **Évolutivité fine** : chaque service peut scaler séparément | Coût plus élevé en infrastructure et en orchestration |
| **Résilience** accrue : un service en panne n'affecte pas tout le système | Problèmes de **consistance des données** (transactions distribuées) |
| **Technologies hétérogènes** possibles selon les besoins | Nécessite une gouvernance technique stricte |
| **Déploiement continu** facilité à l’échelle du service | Observabilité et traçabilité plus difficiles à mettre en place |
| Alignement fort avec **l’organisation produit** (ex. : une équipe = un service) | Risque de duplication de logique métier entre services |
Cas d’usage typique

- Plateformes e-commerce : paiement, panier, gestion d’articles, notifications = services séparés
- Applications SaaS multi-tenant
- Projets nécessitant des **fréquences de déploiement élevées**
- Environnements **cloud-native** utilisant des orchestrateurs comme Kubernetes
Bonnes pratiques
- Définir des **interfaces contractuelles stables** (API bien documentée)
- Implémenter une **communication asynchrone** (ex. : via des messages, events, Kafka…)
- Intégrer une **observabilité avancée** (logs centralisés, traces, métriques)
- Utiliser un **service discovery** ou un **API Gateway**
- Automatiser les déploiements et tests via CI/CD

![](https://github.com/richmartins/ads/blob/main/img/1_Jn_OZgq9dAG854kLEvG_-Q.png)
# DevOps
DevOps est la pratique d'automisté l'intégration (construction et tests) et le déploiement des nos applications. C'est aussi un encouragement pour amener les équipes de développeur et d'opérations a plus collaboré. En pratique les développeurs vont souvent s'occuper de cette automatisation en plus du développement...
Néanmoins, en suivant ces principes on assure les aspects suivants :
- Reproductibilité
- Maintenabilité
- **Fiabilité** : les erreurs sont détectées tôt grâce aux tests automatisés et à l’intégration continue
- **Rapidité** : les déploiements peuvent être faits plus fréquemment avec moins de risques
- **Collaboration** : meilleure communication entre les équipes développement et exploitation
Pour ce faire on va utiliser les pratiques suivantes :
- **CI/CD (Continuous Integration / Continuous Deployment)** : automatisation de la chaîne de build, tests et déploiements
- **Infrastructure as Code (IaC)** : définition de l'infrastructure (VM, réseaux, services) via du code versionné (ex. : Terraform, Ansible)
- **Monitoring & Observabilité** : détection proactive des anomalies après mise en production
- **Gestion des environnements** : homogénéité entre dev, test, staging, prod
- **Rollback rapide** : capacité de revenir à une version stable en cas d’échec
Voici une liste des outils fréquemment utiliser :
- **CI/CD** : GitHub Actions, GitLab CI, Jenkins, CircleCI
- **IaC** : Terraform, Ansible, Pulumi
- **Containers & orchestration** : Docker, Kubernetes, Helm
- **Monitoring** : Prometheus, Grafana, Datadog
- **Logs & traces** : ELK Stack, Loki, OpenTelemetry
DevOps n’est pas qu’un ensemble d’outils, c’est surtout une culture de collaboration entre les développeurs et les opérations pour livrer plus vite, plus sûr, et plus souvent.

On retrouve souvent le diagramme ci-dessous qui illustre les étapes crucial des pratiques DevOps

![](https://github.com/richmartins/ads/blob/main/img/Pasted%20image%2020250513140921.png)
Source : [atlassian.com](https://www.atlassian.com/fr/devops#:~:text=DevOps%20est%20un%20ensemble%20de,ainsi%20que%20l'automatisation%20technologique.&text=Le%20mouvement%20DevOps%20a%20d%C3%A9but%C3%A9,disciplines%20en%20un%20processus%20continu.)