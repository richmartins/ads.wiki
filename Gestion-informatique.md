# Gestion informatique

## Gestion de projet

#### Matrice de risque
Pour faire simple, en temps que chef de projet, on devrait faire cette matrice pour toutes prises de décision afin d'évaluer les risques et surtout les périmètres des actions qu'on vaudra entreprendre dans un projet.

![](https://github.com/richmartins/ads/blob/main/img/Pasted%20image%2020250512150128.png)
#### Analyse de partie prenante & besoins / exigences
Méthodes pour définir les bons parties prenantes :

| Méthode              | Objectif                      |
| -------------------- | ----------------------------- |
| Stakeholder Analysis | Identification + priorisation |
| Matrice de Mendelow  | Visualiser influence/intérêt  |
| Entretiens/ateliers  | Identifier les non-visibles   |
| Analyse documentaire | Repérage organisationnel      |
| RACI                 | Définition des rôles          |

Stakeholder Analysis :

- **Identification** : Dressez une liste complète de toutes les personnes, groupes ou organisations qui peuvent influencer ou être influencés par le projet.
- **Catégorisation** : Classez-les par type (ex. : client, utilisateur final, sponsor, fournisseur, direction, législateur…).
- **Priorisation** : Utilisez une matrice **pouvoir/intérêt** pour hiérarchiser les parties prenantes.

Matrice de Mendelow
![](https://github.com/richmartins/ads/blob/main/img/Pasted%20image%2020250512145703.png)

RACI :

R = Responsible (qui fait ?)
A = Accountable (qui rend des comptes ?)
C = Consulted (qui est consulté ?)
I = Informed (qui est informé ?)

Méthodes pour priorisé la liste des besoins / exigence:
- MoSCow
    - Must
    - Should
    - Could
    - Won’t
- Matrice deux à deux
- Matrice des préférence
- Méthode des 100 points
- Matrice de Wiegers
#### Analyse d'opportunité
L’analyse d’opportunité consiste à évaluer si une idée, un projet ou une amélioration potentielle mérite d’être poursuivie, en prenant en compte à la fois les bénéfices attendus, les ressources nécessaires, les risques associés et la cohérence stratégique.

Deux outils très utilisés dans cette phase sont l’analyse **SWOT** et la **Balanced Scorecard (BSC)**.

**Analyse SWOT**
L’analyse SWOT (Strengths, Weaknesses, Opportunities, Threats) permet d’établir une vue synthétique **interne et externe** d’un projet ou d’une organisation. Elle est particulièrement utile pour cadrer un projet, identifier ses leviers de réussite ou ses fragilités.

| Interne                                                                                                  | Externe                                                                                                               |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Forces (Strengths)** : atouts internes du projet (ex. : équipe expérimentée, technologie maîtrisée)    | **Opportunités (Opportunities)** : éléments extérieurs favorables (ex. : marché en croissance, subventions possibles) |
| **Faiblesses (Weaknesses)** : limitations internes (ex. : manque de budget, dépendance à un fournisseur) | **Menaces (Threats)** : risques externes (ex. : concurrence accrue, évolution réglementaire)                          |

> Une bonne analyse SWOT permet de guider les premières décisions stratégiques en hiérarchisant les priorités.

**Tableau de bord (Balanced Scorecard - BSC)**
La **Balanced Scorecard** est une méthode de pilotage stratégique développée par Kaplan et Norton. Elle permet d’analyser une opportunité ou un projet selon **quatre axes complémentaires**, assurant une vision globale et équilibrée.

| Axe                            | Objectif                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| **Financier**                  | Quel est l’impact économique ? Coût, retour sur investissement, gains à long terme ?                                      |
| **Clients**                    | Quel est l’apport pour les utilisateurs ou les clients ? Satisfaction, fidélisation, valeur ajoutée ?                     |
| **Processus internes**         | L’opportunité améliore-t-elle l’efficacité interne ? Automatise-t-elle des tâches ?                                       |
| **Apprentissage / Innovation** | Favorise-t-elle l’acquisition de nouvelles compétences ou technologies ? Encourage-t-elle l’évolution de l’organisation ? |

> Le BSC est un excellent outil pour **justifier une décision** face à la direction ou un comité de validation, en montrant que l’analyse ne se limite pas aux chiffres.

L’analyse d’opportunité, bien menée, permet de **transformer une idée en projet structuré**, avec des arguments clairs, des indicateurs mesurables, et une vision stratégique cohérente.

#### Agile

[agile manifesto](https://agilemanifesto.org/)

- Individuals and interactions: over processes and tools
- Working software: over comprehensive documentation
- Customer collaboration: over contract negotiation
- Responding to change: over following a plan

##### Scrum

![](https://www.tuleap.org/wp-content/uploads/2020/06/Scrum-process-schema-FR.png)

## Testing

### Fondamental (théorique)
Notion principal : Shift left -> prendre en considération les tests dès le début

Méthode général

- Comprendre le besoin (contexte - domaine - exigences - risques)
- Fixer les objectifs (critères Qualité - Objectifs de test - objets à tester)
- Définir l'approche de test (Niveau de Test - techniques / types de test)
- Organiser (planning - priorités - critères départ / arrêt - défauts - com.)
- Conception des tests (procédures - Scénarios / cas de Test - données)
- Exécution des tests et documentation des résultats des tests (journal)
- Evaluation (analyse  métriques - Rapport de test - informer ajuster)
- Clôture (actions sur incidents - documenter acception - archiver - REX)

**Techniques :**

Les techniques de test sont choisies par rapport à deux critères principaux : 

**L'objet et la phase**

- L'objet : document, logiciel, matériel
- la phase : conception réalisation acception
**En fonction de l'objet à tester, le test pourra être dynamique ou statique**
-> test unitaire : test des petits bout de code des fonctionnalité 
-> test composants : tests des modules d'unité mis
-> test d'intégration : tests que les composants fonctionnent bien ensemble
-> test d'intégration système : tests les module (objet, hardware) dans l'environment où il sera
-> test structurelle : technique / validation de l'objet
-> test acception : valide si l'objet répond aux exigences

Modèle en V

![V&V – Blogging4TEC](https://media.geeksforgeeks.org/wp-content/uploads/20190417134655/3332.jpg)

**Autre types de tests** 

**Test de non-régression**

Exécuté tout au long du cycle de vie d'un système, il contrôle suite à une modification du système en cours d'exploitation

"... si ce qui marchait avant marche toujours!"

Le plus souvent ce sont des tests de boite noire, ils répètent des tests déjà effectués pour vérifier que leur résultat demeure identique. Ils sont par conséquent assez facilement automatisables par logiciels de tests (robots)
Pour un gain de temps, les prévoir lors des premiers tests

**Smoke test (Sanity check)**

Les préliminaires. Ils consistent à chercher rapidement des anomalies critiques. Pas besoin de poursuivre les tests si ces étapes ne sont pas concluantes.

**Evolution et correction**
Permet de valider de nouvelles fonctionnalités ou des corrections
* End-to-End testing
Consiste à simuler des tests à plus grande échelle, en intégrant un nombre important d'éléments, de systèmes différents pour valider l'alimentation successive de bout en bout

**+Test Exploratoires : au bol / un peu organiser, tester à gauche à droite en ayant un périmètre**

Scénarios de test (exemple) :
- Besoin métier : les collaborateurs doivent s'authentifier quand ils ouvrent l'application
- Exigences : 
	- Gestions des droits d'accès
	- Gestion des utilisateurs
- Scénarios :
	- Créer (User / Access)
	- Modifier (User / Access)
	- Chercher (User / Access)
	- Suppression (User / Access)
	- Authentification
		- Erreur (Mot de passe faux)
		- Mot de passe oublier
		- Correct
		- Deja connecter
		- Logout
* Cas de tests :
	* test si authentification fonctionne
		* test si l'utilisateur existe
	* test la création de l'utilisateur
	* test la suppression de l'utilisateur
	* test la mise à jour de l'utilisateur
	* test la suppression d'un utilisateur qui n'existe pas
	* test la mise à jour d'un utilisateur qui n'existe pas
	* test la déconnexion

### Applicative (Dev)

TDD : Le développement piloté par les tests (TDD) est crucial car il :

- Améliore la qualité du code,
- Facilite la maintenance,
- Aide à la conception,
- Sert de documentation
- Protège contre les régressions.

![Screenshot 2024-01-29 at 18.43.10.jpg](https://github.com/richmartins/ads/blob/main/img/Screenshot%202024-01-29%20at%2018.43.10.jpg)]

TDD vs autres méthodologies de test:

- BDD : Développement piloté par le comportement.
- ATDD : Développement piloté par les tests d’acceptation.
- Test de charge : pratique consistant à simuler l'utilisation ou la charge.

## Mise en production

Lorsqu'on parle de mise en production, **la qualité devient un enjeu central**. Cela implique souvent l’intervention d’une équipe dédiée à la **garantie qualité (QA)**, chargée de s'assurer, de manière structurée et méthodique, que les changements apportés lors des mises à jour ont **le moins d’impact négatif possible** sur l’infrastructure et les utilisateurs.

Dans un monde où l’IT est devenu critique pour le bon fonctionnement des entreprises, ces méthodes permettent d’assurer des **transitions maîtrisées**, fiables et sans interruption majeure des services.

Que signifie "mise en production" ? Une mise en production peut prendre plusieurs formes, selon le contexte :

- Mise à jour d’une application interne (ex. : ERP, CRM, outil métier)
- Mise à jour d’un service tiers (ex. : Microsoft 365, messagerie, outil SaaS)
- Mise à jour matérielle (ex. : remplacement de serveurs, de commutateurs réseau, d'onduleurs)

Chacune de ces opérations peut impacter un grand nombre d’utilisateurs et nécessite donc une analyse des risques et une planification rigoureuse.

Dans les grandes structures, on utilise souvent des formulaires de type "Request For Change" (RFC). Ces formulaires servent de checklist normalisée, forçant l’acteur du changement à analyser en profondeur les conséquences de l’intervention prévue.

Voici les principaux points que l’on retrouve généralement dans une RFC :

| Élément                   | Description                                                                                                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Disponibilité**         | Le service sera-t-il indisponible pendant la mise à jour ? Si oui, combien de temps ?                                                                                       |
| **Impact utilisateur**    | Qui sera affecté ? Faut-il prévoir un accompagnement ou une formation ? Le changement a-t-il été communiqué en amont ?                                                      |
| **Analyse de l’existant** | Quelles sont les versions actuelles ? Y a-t-il des dépendances techniques ou organisationnelles à prendre en compte ?                                                       |
| **Ressources**            | Les personnes, outils, accès et fenêtres de maintenance nécessaires sont-ils bien planifiés ?                                                                               |
| **Tests**                 | La mise à jour a-t-elle été testée dans un environnement de préproduction ? Dispose-t-on d’un **plan de test** validé ou de 
**spécifications** attestant de la conformité ? |

Le but de ces processus n’est pas de freiner l’innovation, mais de permettre une mise en production fiable, où les impacts sont anticipés, les risques contrôlés, et les utilisateurs bien informés. C’est un pilier essentiel de la gestion du cycle de vie des services IT, notamment dans des cadres comme ITIL ou des organisations DevOps matures.

## Data management

## Droit
