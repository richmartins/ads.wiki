# Notion et Jargon

Triade CIA :
- Confidentialité
- Intégrité
- Accessibilité

La sécurité informatique sert que ces 3 objectif soit en tout temps atteint en ce qui concerne les données dans les systèmes d'information.


| Termes | Définition                                                                                                                                                                                                                                                                                                                                             |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| CVE    | Common Vulnerabilities and Exposures (CVE) : méthode de référencement des vuln. publiques ainsi que de leur exposition                                                                                                                                                                                                                                 |
| CVSS   | Common Vulnerability Scoring System est un standard ouvert évaluant la gravité des vuln.                                                                                                                                                                                                                                                               |
| IOC    | Indicator Of Compromise :  sont des indices et des preuves d’une [fuite de données](https://www.proofpoint.com/fr/threat-reference/data-leak "Fuite de données"). Ces miettes numériques peuvent révéler non seulement qu’une attaque a eu lieu, mais aussi la plupart du temps quels outils ont été utilisés dans l’attaque et qui est derrière elle. |

# Sauvegardes
Les **sauvegardes** (ou *backups*) sont un pilier fondamental de la **continuité d’activité** et de la **sécurité des données**. Elles permettent de restaurer un système ou des données après :
- Une panne matérielle
- Une erreur humaine
- Un ransomware ou une cyberattaque
- Un incendie, un vol ou une catastrophe naturelle

**Objectif :** Reprendre l’activité rapidement et avec un minimum de perte de données.

## Notions clés : RTO et RPO

| Terme                                | Définition                                                | Objectif                       |
| ------------------------------------ | --------------------------------------------------------- | ------------------------------ |
| **RTO** (*Recovery Time Objective*)  | Temps maximal pour restaurer un système après un incident | Limiter l’interruption         |
| **RPO** (*Recovery Point Objective*) | Durée maximale de perte de données tolérée                | Réduire la perte d’information |

> Exemple : Un RTO de 2h et un RPO de 1h signifient que l’entreprise doit pouvoir se remettre en service en moins de 2h avec une perte de données de maximum 1h.

## Techniques de sauvegarde

| Technique          | Description                                                                                      | Avantages                                  |
| ------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| **Complète**       | Toutes les données sont sauvegardées à chaque fois                                               | Facile à restaurer                         |
| **Incrémentielle** | Sauvegarde uniquement les changements depuis la dernière sauvegarde (complète ou incrémentielle) | Économie d’espace                          |
| **Différentielle** | Sauvegarde des changements depuis la dernière sauvegarde complète                                | Restauration plus rapide qu’incrémentielle |

## Technologies de sauvegarde
- **NAS / SAN** : Sauvegarde sur stockage en réseau local
- **Bandes magnétiques** (*tapes*) : Sauvegarde durable, souvent hors ligne (*air gap*)
- **Cloud Backup** : Externalisation (ex. : AWS, Azure, Swisscom Cloud)
- **Images système / snapshots** : Copie exacte d’un système
- **Site secondaire / mirroring** : Réplication des données à distance

## Méthodes pour identifier ce qu’il faut sauvegarder

**Analyse de risques**
- Identifier les **menaces** : cyberattaque, panne, erreur humaine, etc.
- Évaluer les **impacts** sur l’activité
- Déterminer la **criticité des systèmes** : ex. ERP, bases de données clients

**Classification des données**

| Niveau      | Exemples                       | Sauvegarde recommandée              |
| ----------- | ------------------------------ | ----------------------------------- |
| Critiques   | Base clients, facturation, ERP | Sauvegarde fréquente + externalisée |
| Importantes | Rapports, documents internes   | Sauvegarde régulière                |
| Accessoires | Temporaire, logs anciens       | Sauvegarde occasionnelle ou pas     |

## Tester ses sauvegardes (Restore)

Sauvegarder **ne suffit pas** : il faut tester les **restaurations** régulièrement !
- S’assurer que les temps de restauration respectent le **RTO** - Former les équipes aux procédures de **disaster recovery**

## Méthode des 3-2-1

La **règle des 3-2-1** est une stratégie simple et efficace pour une sauvegarde fiable :
- **3 copies** des données (1 originale + 2 sauvegardes)
- **2 types de supports différents** (disque, cloud, bande, etc.)
- **1 copie hors site** (autre bâtiment, cloud, coffre)

> Cette approche augmente significativement la **résilience** face aux sinistres locaux ou attaques.

## Bonnes pratiques de sauvegarde

- Identifier les systèmes critiques via une **analyse de risques**
- Définir un **RTO / RPO** pour chaque service
- Automatiser et **surveiller** les sauvegardes
- Sauvegarder **sur plusieurs supports** et lieux
- **Tester régulièrement** les restaurations
- Documenter une **stratégie de sauvegarde claire**

# Monitoring

vue sur :
-> Bon fonctionnement
-> L'utilisation
d'un service

Doit s'adapter aux besoins du client

## Points importants
- **Monitoring d'infra** : collecte à l'aide de capteur et de sondes les paramètres en lien avec le stockage, CPU, Mémoire, température etc...
- **Collecte et archivage des données** : Essentiel afin d'avoir une vue d'ensemble et tendances afin d'être représentatif des pics de connexion et/d'utilisations des services
- **Supervision proactive et alarmes** : est la finalité d'un outil de monitoring ; le but et de permettre a l'IT d'anticiper les problèmes et d'être alerté en cas d'incident

## **Holy trinity of monitoring**

!()[https://github.com/richmartins/ads/blob/main/img/Screenshot%202025-02-24%20at%2018.59.12.jpg]

## **Enjeux actuels**
- Plusieurs type d'environnement -> On-prem, hybride, full cloud, différentes technologies => important de bien définir les périmètre d'action et comment interagir avec les éléments externes
- Optimisation des ressources -> Réduire les coûts de l'exploitation des services en allouant les quantités réellement nécessaires au moment opportun

## Technologies et méthodologies de monitoring

**Technologies courantes**

- **Prometheus** : Système de monitoring open-source orienté métriques, avec un langage de requêtes puissant (PromQL).
- **Grafana** : Interface de visualisation de données permettant de créer des dashboards à partir de différentes sources (Prometheus, InfluxDB, Loki...).
- **Zabbix** : Outil complet de monitoring réseau, serveur, application, avec alertes configurables.
- **ELK Stack** (Elasticsearch, Logstash, Kibana) : Utilisé pour la collecte, l’indexation et la visualisation de logs.
- **Datadog** : Solution SaaS intégrée pour logs, métriques, traces, et alerting.
- **Nagios** : Ancien mais toujours utilisé pour surveiller l’infrastructure via des checks actifs/passifs.
- **Sensu, Icinga** : Alternatives modernes à Nagios avec plus de flexibilité.
- **OpenTelemetry** : Standard émergent pour la collecte unifiée de logs, métriques et traces (observabilité).
- **Node Exporter / Telegraf / Collectd** : Agents de collecte de métriques système.

**Méthodologies recommandées**

- **Définir les KPIs et SLOs** (Service Level Objectives) : Identifier les indicateurs clés à surveiller selon les besoins métier et les engagements de service.
- **Mettre en place des seuils dynamiques** : Ne pas se contenter de seuils statiques ; utiliser des seuils basés sur l’historique et les tendances.
- **Instrumenter les applications** : Ajouter des points de mesure dans le code ou utiliser des SDKs comme ceux d’OpenTelemetry.
- **Intégrer le monitoring dès la conception (Shift Left)** : Penser aux métriques, logs et traces dès la phase de développement.
- **Supervision orientée utilisateurs** : Compléter la supervision technique par des tests synthétiques (simulations de parcours utilisateur).
- **Automatiser les alertes intelligentes** : Éviter le bruit en regroupant et corrélant les événements, via des outils comme Alertmanager, PagerDuty, OpsGenie.
- **Analyser les incidents post-mortem** : Utiliser les logs/metrics/traces pour tirer des leçons des incidents (blameless postmortem).
- **Documenter et versionner la configuration de monitoring** : Utiliser GitOps ou Infrastructure as Code pour suivre l’évolution du système de supervision.

**Bonnes pratiques**

- Aligner le monitoring sur les **besoins du client** et non uniquement sur des métriques techniques.
- S’assurer de la **résilience** des systèmes de monitoring eux-mêmes (redondance, haute disponibilité).
- Mettre en place une **veille continue** sur les nouveaux outils et tendances en observabilité.
**Ressource**
- https://sre.google/sre-book/monitoring-distributed-systems/

# Contrôle d'accès

## Fondamentaux

Le contrôle d'accès regroupe les mécanismes permettant de **déterminer qui peut accéder à quoi, quand et comment**.

| Étape                | Exemples                                 | Description                                        |
| -------------------- | ---------------------------------------- | -------------------------------------------------- |
| **Identification**   | Adresse mail, nom d’utilisateur, badge   | Déclaration d’identité de l’utilisateur            |
| **Authentification** | Mot de passe, certificat, SMS, biométrie | Vérification de cette identité                     |
| **Autorisation**     | Accès physique, droits SMB, droits NFS   | Attribution des droits selon le rôle ou l'identité |

## Types de contrôle d’accès

| Type              | Description                                                                  |
| ----------------- | ---------------------------------------------------------------------------- |
| **Physique**      | Accès aux bâtiments ou équipements (badge, tourniquet, CCTV, sas)            |
| **Logique**       | Accès aux ressources numériques (base de données, API, systèmes de stockage) |
| **Administratif** | Règles et procédures (gestion des rôles, approbations, audits, révocations)  |

## Méthodes d’authentification

| Méthode                                                     | Avantages                               | Inconvénients                                            |
| ----------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------- |
| **Quelque chose que l’on connaît** <br> (mot de passe, PIN) | Simple, répandu                         | Vulnérable (phishing, vol, bruteforce), mémoire          |
| **Quelque chose que l’on possède** <br> (token, smartphone) | Plus sûr, unique, résistant au phishing | Perte, coût matériel, interopérabilité                   |
| **Quelque chose que l’on est** <br> (biométrie)             | Toujours disponible, unique             | Données sensibles, non modifiables, parfois falsifiables |

> Un bon système combine plusieurs facteurs (**MFA**).

## Gestion des privilèges

- **Principe du moindre privilège** : donner à chaque utilisateur uniquement les accès nécessaires
- **PAM (Privileged Access Management)** : gestion spécifique des comptes à privilèges
- **Séparation des rôles** : éviter la concentration de pouvoirs critiques

| Modèle d’accès                              | Description                                                    |
| ------------------------------------------- | -------------------------------------------------------------- |
| **AD Tier Model (on-premise)**              | Séparation des accès selon la criticité de l'infrastructure    |
| **Privileged Access Model (hybride/cloud)** | Isolation des rôles d'administration sur les plateformes cloud |

## Mise en œuvre technique

### Normes d'annuaires

| Norme / protocole | Usage                                 |
| ----------------- | ------------------------------------- |
| **X.500 / LDAP**  | Normes pour les services d'annuaires  |
| **LDAP**          | Utilisé pour interroger les annuaires |

### Protocoles AAA

| Protocole    | Remarques                                        |
| ------------ | ------------------------------------------------ |
| **RADIUS**   | Authentification réseau courante                 |
| **DIAMETER** | Évolution de RADIUS, orienté services IP         |
| **TACACS+**  | Authentification centralisée, souvent côté Cisco |

### Autres protocoles

| Protocole    | Usage                             |
| ------------ | --------------------------------- |
| **NTLM**     | Auth. propriétaire Microsoft      |
| **Kerberos** | Auth. sécurisée basée sur tickets |

## Bonnes pratiques et normes

| Recommandation                      | Description                                        |
| ----------------------------------- | -------------------------------------------------- |
| **Revue des accès à privilèges**    | Vérification régulière des accès critiques         |
| **MFA (authentification multiple)** | Combiner plusieurs facteurs pour sécuriser l'accès |
| **Normes à suivre**                 | ISO 27001/27002, NIST, OWASP, 18 CSC               |

## Défis et tendances actuelles

| Tendance         | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| **Zero Trust**   | Ne jamais faire confiance, toujours vérifier (même en interne)      |
| **Passwordless** | Éliminer les mots de passe, remplacer par des méthodes plus sûres   |
| **Passkey**      | Méthode d’authentification avec clé publique/privée, conforme FIDO2 |

# Ressources
- https://owasp.org/www-project-top-ten/
- https://otx.alienvault.com
- https://kb.cert.org
- https://cve.mitre.org
- https://www.debian.org/security
- https://portal.msrc.microsoft.com/en-us/security-guidance
- https://tenable.com/cve/newest