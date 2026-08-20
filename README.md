# TaskFlow

Application web autonome de gestion de tâches, en français, exécutée entièrement dans le navigateur.

## Résumé Exécutif

TaskFlow fournit un tableau de bord léger pour créer, organiser et suivre des tâches. L'application permet de rechercher, filtrer, trier, modifier, dupliquer, supprimer, importer et exporter les tâches.

Le projet est un site statique monofichier. Il ne possède ni backend, ni API HTTP, ni base de données distante, ni authentification. Les données sont conservées dans le `localStorage` du navigateur courant.

## Contexte Métier

L'application répond à un besoin simple de suivi individuel ou local d'activités : visualiser les tâches à réaliser, leur priorité, leur échéance et leur état d'avancement.

Les utilisateurs cibles sont des personnes souhaitant gérer une liste de tâches sans compte, installation de dépendances ou service distant. Les exemples intégrés évoquent des activités de projet, de revue de code, de documentation, d'onboarding et de déploiement.

### Parties Prenantes

| Partie prenante | Intérêt dans le projet |
| --- | --- |
| Utilisateur final | Créer, suivre et sauvegarder localement ses tâches |
| Product Owner / métier | Vérifier la couverture du besoin de suivi de tâches |
| Développeur | Maintenir le fichier frontend autonome |
| QA | Vérifier les parcours fonctionnels dans un navigateur |
| Exploitation / DevOps | Publier l'artefact statique, sans backend à administrer |

Ces rôles sont une catégorisation documentaire ; aucun workflow d'équipe ni responsabilité nominative n'est défini dans le dépôt.

## Objectifs

- Centraliser une liste de tâches dans une interface lisible.
- Donner une vision immédiate de la charge et de l'avancement.
- Identifier les tâches dont l'échéance est dépassée.
- Permettre une sauvegarde manuelle par export JSON.
- Permettre un transfert manuel des données par import JSON.

## Fonctionnalités

### Fonctionnalités principales

- Création d'une tâche avec titre obligatoire, description facultative, priorité, échéance obligatoire et statut.
- Modification des propriétés d'une tâche.
- Suppression après confirmation.
- Duplication d'une tâche ; la copie reçoit un nouvel identifiant, le suffixe `(copie)` et le statut `À faire`.
- Changement direct du statut depuis une carte.

### Recherche, filtrage et tri

- Recherche insensible à la casse dans le titre et la description.
- Filtres par statut : `À faire`, `En cours`, `Terminée`.
- Filtre des tâches en retard.
- Filtres par priorité : basse, moyenne ou haute.
- Tri par création récente ou ancienne, échéance, priorité, statut ou ordre alphabétique.

### Tableau de bord

- Compteurs du total, des tâches à faire, en cours, terminées et en retard.
- Graphique Canvas de répartition des statuts.
- Pourcentage d'avancement global calculé à partir des tâches terminées.
- Affichage visuel des priorités et des tâches en retard.

### Import et export

- Export de toutes les tâches dans un fichier JSON nommé `taskflow-export-YYYY-MM-DD.json`.
- Import d'un tableau JSON depuis un fichier local.
- Normalisation des valeurs inconnues de priorité et de statut lors de l'import.
- Génération automatique d'un identifiant ou d'une date de création manquante lors de l'import.

### Parcours Utilisateurs

1. **Démarrage :** l'utilisateur ouvre l'application ; les données existantes sont relues ou six exemples sont créés au premier lancement.
2. **Planification :** l'utilisateur crée des tâches, renseigne leurs priorités et leurs échéances.
3. **Suivi :** il consulte les compteurs, recherche une tâche, applique un filtre ou modifie son statut.
4. **Maintenance :** il modifie, duplique ou supprime les tâches devenues obsolètes.
5. **Sauvegarde :** il exporte ponctuellement la liste au format JSON et peut la réimporter dans un autre profil navigateur.

## Cas d'Utilisation

### Créer une tâche

**Acteur :** utilisateur de l'application.

**Préconditions :** l'application est ouverte dans un navigateur et le stockage local est disponible.

**Scénario principal :**

1. L'utilisateur sélectionne **Nouvelle tâche**.
2. Il saisit un titre et une date d'échéance.
3. Il renseigne éventuellement la description, la priorité et le statut.
4. Il sélectionne **Enregistrer**.
5. L'application valide les champs obligatoires, ajoute la tâche, la sauvegarde dans `localStorage` et actualise le tableau de bord.

**Résultat :** la nouvelle tâche apparaît dans la liste et les statistiques sont recalculées.

**Exceptions :** si le titre ou l'échéance est absent, l'enregistrement est refusé et un message d'erreur est affiché.

### Modifier ou changer le statut

**Acteur :** utilisateur de l'application.

**Préconditions :** la tâche existe dans la liste.

**Scénario principal :** l'utilisateur ouvre **Modifier** et enregistre les changements, ou sélectionne directement un nouveau statut sur la carte.

**Résultat :** la tâche est mise à jour, persistée et les indicateurs sont recalculés.

**Exceptions :** une tâche introuvable n'est pas modifiée ; aucun appel réseau n'est effectué.

### Rechercher, filtrer et trier

**Acteur :** utilisateur de l'application.

**Préconditions :** l'application est ouverte.

**Scénario principal :** l'utilisateur saisit une recherche ou choisit un filtre et un mode de tri.

**Résultat :** seule la liste visible est recalculée ; les données persistées ne sont pas modifiées.

**Exceptions :** si aucun résultat ne correspond, un état vide est affiché.

### Supprimer une tâche

**Acteur :** utilisateur de l'application.

**Préconditions :** la tâche existe dans la liste.

**Scénario principal :** l'utilisateur sélectionne **Supprimer**, confirme dans la boîte de dialogue, puis l'application retire la tâche et sauvegarde la liste.

**Résultat :** la tâche n'est plus affichée ni conservée dans `localStorage`.

**Exceptions :** l'annulation de la confirmation ne modifie pas les données.

### Importer ou exporter les données

**Acteur :** utilisateur de l'application.

**Préconditions :** un fichier JSON local est disponible pour l'import ; aucun prérequis supplémentaire n'est nécessaire pour l'export.

**Scénario principal :** l'utilisateur sélectionne **Export JSON** pour télécharger la liste, ou **Import JSON** puis choisit un fichier.

**Résultat :** l'export télécharge les données courantes. L'import remplace la liste courante par le contenu validé du fichier.

**Exceptions :** un JSON invalide, un contenu qui n'est pas un tableau ou une entrée sans `title`, `priority` ou `status` provoque une notification d'erreur et ne remplace pas la liste.

## Architecture Technique

### Type d'architecture

Architecture frontend statique, monolithique et autonome. La structure, les styles et la logique sont regroupés dans `index.html` et exécutés côté client.

### Composants

| Composant | Responsabilité | Implémentation |
| --- | --- | --- |
| Interface | Tableau de bord, cartes, formulaires et modales | HTML5 |
| Présentation | Mise en page responsive, états visuels et animations | CSS3 intégré |
| État applicatif | Liste des tâches, statistiques et rendu | JavaScript natif |
| Visualisation | Répartition des statuts | Canvas 2D |
| Persistance | Lecture et écriture locales | `localStorage` |
| Fichiers | Import et export de JSON | `FileReader`, `Blob`, URL de téléchargement |

### Diagramme d'Architecture

```mermaid
flowchart LR
    U[Utilisateur] --> B[Navigateur]
    B --> UI[Interface HTML/CSS]
    UI --> JS[JavaScript natif]
    JS --> R[Rendu des tâches et statistiques]
    JS --> LS[(localStorage : taskflow_tasks)]
    JS --> F[Fichiers JSON locaux]
    JS --> C[Canvas 2D]
```

Il n'existe pas de composant API, service métier distant, repository serveur, cache, broker de messages ou base de données réseau.

### Diagramme de Séquence : création d'une tâche

```mermaid
sequenceDiagram
    actor Utilisateur
    participant UI as Interface navigateur
    participant JS as JavaScript
    participant Stockage as localStorage

    Utilisateur->>UI: Ouvre Nouvelle tâche
    Utilisateur->>UI: Saisit les champs et enregistre
    UI->>JS: Soumet le formulaire
    JS->>JS: Valide titre et échéance
    JS->>Stockage: Sauvegarde le tableau JSON
    JS->>UI: Recalcule et affiche liste/statistiques
    UI-->>Utilisateur: Confirmation visuelle
```

## Flux Applicatif

Au chargement, `init()` lit `taskflow_tasks`. Si aucune donnée valide n'est disponible, six tâches d'exemple sont générées puis enregistrées. Les événements de recherche et de sélection recalculent uniquement la vue visible. Les opérations de création, modification, suppression, duplication, changement de statut et import mettent à jour l'état puis réécrivent le stockage local.

Une tâche est considérée comme en retard si elle n'est pas terminée et si sa date d'échéance est antérieure à la date courante calculée par l'application.

## APIs

Aucune API HTTP, aucun endpoint et aucune méthode réseau (`fetch` ou équivalent) n'est présent dans le dépôt.

Les interfaces techniques locales sont :

| Interface | Usage |
| --- | --- |
| `localStorage` | Persistance de la liste sous la clé `taskflow_tasks` |
| `FileReader` | Lecture d'un fichier JSON importé |
| `Blob` et URL objet | Génération du fichier JSON exporté |
| Canvas 2D | Dessin du graphique des statuts |

## Modèle de Données

### Entité `Task`

| Champ | Type | Obligatoire à la création | Valeurs / description |
| --- | --- | --- | --- |
| `id` | chaîne | Oui, généré automatiquement | Identifiant local unique |
| `title` | chaîne | Oui | Maximum 120 caractères dans le formulaire |
| `description` | chaîne | Non | Maximum 500 caractères dans le formulaire |
| `priority` | chaîne | Non | `basse`, `moyenne`, `haute` |
| `dueDate` | chaîne | Oui dans le formulaire | Format `YYYY-MM-DD` |
| `status` | chaîne | Non | `a-faire`, `en-cours`, `terminee` |
| `createdAt` | nombre | Oui, généré automatiquement | Horodatage Unix en millisecondes |

Le stockage est un tableau JSON sans relations entre entités. Il n'y a ni schéma SQL, ni contrainte serveur, ni migration.

## Sécurité

### Authentification et autorisation

Aucun mécanisme d'authentification ou d'autorisation n'est implémenté. Toute personne ayant accès à l'application dans le navigateur peut consulter et modifier les données du profil local.

### Données et secrets

Aucun secret, token, variable d'environnement ou service de coffre-fort n'est utilisé. Les données restent dans le stockage local du navigateur, mais leur confidentialité dépend entièrement de l'accès à ce profil navigateur et à la machine.

Le rendu échappe les titres et descriptions avant insertion dans les cartes. L'import JSON est contrôlé sur sa structure minimale, mais il ne constitue pas un contrôle de sécurité serveur.

## Stack Technique

| Domaine | Technologie détectée |
| --- | --- |
| Langages | HTML, CSS, JavaScript |
| Runtime | Navigateur web moderne |
| Visualisation | API Canvas 2D |
| Stockage | Web Storage API |
| Dépendances | Aucune dépendance externe |

| Couche | État constaté |
| --- | --- |
| Frontend | Présent, intégré dans `index.html` |
| Backend | Non présent |
| Base de données | Non présente ; stockage `localStorage` uniquement |
| Cloud | Aucun fournisseur ou service Cloud détecté |
| CI/CD | Aucun pipeline détecté |

## Structure du Projet

```text
.
├── index.html                    # Application complète : HTML, CSS et JavaScript
├── README.md                     # Documentation fonctionnelle et technique
└── .github/
    ├── generate-doc.md           # Prompt de génération de README
    └── prompts/
        └── generate-spec.md     # Prompt de génération de spécification
```

## Installation

Aucune installation de dépendance n'est nécessaire.

1. Télécharger ou cloner le dépôt.
2. Ouvrir `index.html` dans un navigateur moderne.

Pour utiliser un serveur HTTP local avec Python :

```powershell
python -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

## Configuration

Aucune variable d'environnement ni fichier de configuration applicatif n'est utilisé.

| Paramètre | Valeur | Rôle |
| --- | --- | --- |
| Clé `localStorage` | `taskflow_tasks` | Tableau JSON des tâches |

## Variables d'Environnement

Aucune variable d'environnement n'est lue par l'application.

## Exécution Locale

L'ouverture directe du fichier suffit. Un serveur HTTP local peut toutefois être utile pour reproduire un hébergement statique :

```powershell
python -m http.server 8000
```

L'application est ensuite accessible à l'adresse <http://localhost:8000>.

## Construction

Aucune commande de compilation, bundling, transpilation ou génération d'artefact n'est définie. `index.html` est l'artefact directement déployable.

## Tests

Aucun test automatisé, framework de test, outil de couverture ou outil de linting n'est présent dans le dépôt.

### Vérification manuelle recommandée

- Charger les données d'exemple au premier démarrage.
- Créer une tâche avec et sans les champs obligatoires.
- Modifier, dupliquer, changer le statut et supprimer une tâche.
- Vérifier la recherche, chaque filtre et chaque mode de tri.
- Vérifier le compteur des tâches en retard avec une échéance passée.
- Exporter puis importer un fichier JSON valide.
- Importer un JSON invalide et vérifier l'affichage de l'erreur.
- Recharger la page et vérifier la persistance locale.

La couverture, les rapports QA, SonarQube et les contrôles de qualité automatisés ne sont pas configurés dans le dépôt.

## Gestion des Erreurs

| Situation | Comportement observé |
| --- | --- |
| Titre ou échéance absent lors de la création | Champ marqué en erreur, toast d'erreur, sauvegarde refusée |
| JSON invalide ou structure incorrecte | Toast d'erreur, liste courante conservée |
| Erreur de lecture du fichier | Toast d'erreur de lecture |
| Liste vide ou recherche sans résultat | État vide affiché dans la grille |
| `localStorage` absent ou illisible au chargement | Données d'exemple recréées puis sauvegardées |

## Déploiement

Le projet peut être déployé sur tout hébergement de fichiers statiques en publiant `index.html`. Aucun Dockerfile, manifeste d'infrastructure, pipeline CI/CD ou procédure d'environnement DEV/TEST/UAT/PROD n'est présent.

Le déploiement ne fournit pas de stockage partagé : chaque utilisateur et chaque profil navigateur possède son propre état local.

## Monitoring

Aucun outil de monitoring, métrique distante, health check, alerte ou tableau de supervision n'est configuré. L'observation disponible est limitée aux compteurs et notifications affichés dans l'interface.

## Journalisation

Aucun système de journalisation applicative persistant n'est implémenté. Les erreurs d'import et les validations sont signalées par des notifications toast dans l'interface.

## Dépannage

### Les tâches ont disparu

Les tâches sont stockées dans le `localStorage` du navigateur. Vérifier que le stockage local est autorisé et que le même navigateur et le même profil sont utilisés.

### Transférer les tâches vers un autre navigateur

Utiliser **Export JSON** dans le navigateur source, puis **Import JSON** dans le navigateur cible.

### L'import est refusé

Le fichier doit contenir un tableau JSON. Chaque entrée doit au minimum contenir `title`, `priority` et `status` sous forme de chaînes. Les valeurs de priorité et de statut inconnues sont normalisées.

### L'application ne se charge pas correctement

Utiliser un navigateur moderne avec JavaScript, Canvas et `localStorage` activés. Un serveur HTTP local peut être utilisé si le contexte de sécurité du navigateur bloque l'ouverture directe du fichier.

## Hypothèses

- Le nom de projet `TaskFlow` est déduit du titre HTML et de l'identité visuelle.
- Le besoin métier est interprété comme un suivi local de tâches, car aucun cahier des charges métier ni rôle utilisateur détaillé n'est présent.
- Le déploiement statique est une possibilité technique, pas un pipeline effectivement configuré.
- La documentation décrit le code au moment de son analyse ; aucune API ou infrastructure absente du dépôt n'est supposée.

## Limitations

- Les données ne sont ni partagées, ni synchronisées entre utilisateurs ou appareils.
- La suppression est irréversible après confirmation.
- Il n'existe ni compte utilisateur, ni authentification, ni contrôle d'accès.
- Il n'existe pas de backend, d'API distante ou de base de données centralisée.
- La perte ou l'effacement du `localStorage` peut supprimer les données non exportées.
- La qualité et la sécurité des données importées reposent sur le fichier fourni par l'utilisateur.
- Aucun test automatisé ne protège actuellement les évolutions.

## Évolutions Futures

Ces éléments ne sont pas implémentés ; ils constituent uniquement des pistes déduites des limitations observées :

- Ajouter une persistance serveur et une synchronisation multi-appareils.
- Ajouter l'authentification et des droits d'accès.
- Ajouter des tests unitaires et End-to-End.
- Ajouter une validation de schéma JSON plus stricte.
- Ajouter un mécanisme de sauvegarde et de restauration versionnées.
- Ajouter une chaîne CI/CD et un hébergement statique automatisé.

## Roadmap

La roadmap suivante est indicative et n'est pas issue d'un backlog ou d'un ticket de planification :

| Priorité | Évolution | Justification |
| --- | --- | --- |
| Haute | Ajouter des tests automatisés | Réduire le risque de régression sur les parcours principaux |
| Haute | Ajouter une persistance serveur et l'authentification | Permettre le partage et la synchronisation des tâches |
| Moyenne | Formaliser un schéma JSON et des versions d'export | Fiabiliser les échanges de données |
| Moyenne | Ajouter une CI/CD statique | Automatiser les contrôles et la publication |
| Basse | Ajouter monitoring et journalisation distants | Faciliter le support d'un déploiement partagé |

## Contribution

Aucune procédure de contribution spécifique n'est définie dans le dépôt. Pour contribuer :

1. Créer une branche dédiée.
2. Effectuer une modification ciblée.
3. Vérifier le comportement dans un navigateur moderne.
4. Décrire les changements et les vérifications réalisées dans la revue de code.

## Licence

Aucun fichier de licence ni aucune information de licence n'a été trouvé dans le dépôt. Les conditions de réutilisation doivent donc être définies par les responsables du projet avant toute distribution publique.

## Annexes Techniques

### Contrat JSON d'export

L'export est un tableau JSON. Exemple minimal compatible avec l'import :

```json
[
    {
        "id": "t-exemple",
        "title": "Préparer la revue",
        "description": "Finaliser les éléments de présentation.",
        "priority": "haute",
        "dueDate": "2026-08-25",
        "status": "en-cours",
        "createdAt": 1787683200000
    }
]
```

L'import exige que `title`, `priority` et `status` soient présents et de type chaîne. Les champs absents `id`, `description`, `dueDate` et `createdAt` reçoivent une valeur par défaut. Les priorités inconnues deviennent `moyenne` et les statuts inconnus deviennent `a-faire`.

### Conventions de statut et priorité

| Domaine | Valeurs internes |
| --- | --- |
| Statut | `a-faire`, `en-cours`, `terminee` |
| Priorité | `basse`, `moyenne`, `haute` |
| Retard | Échéance passée et statut différent de `terminee` |

### Éléments non détectés

L'analyse du dépôt ne révèle aucun fichier de configuration, manifeste de dépendances, endpoint HTTP, table relationnelle, migration, infrastructure as code, conteneur, pipeline CI/CD, système de logs distant ou fournisseur Cloud.
