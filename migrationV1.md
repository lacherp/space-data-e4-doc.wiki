
## Gestion du répertoire racine des dépôts ( modèle EMF)
Objet: Gestion du répertoire racine pour les dépots des modeles .srdb .catalog .program

- besoins : RAS

- Plug-ins impactés :
  - com.tas.space.data.infra.e4.project
  - com.tas.space.data.e4.app

- Proposition:
   - (RECOM : o.provoust ) ajout de la gestion d'un répertoire externe (configurable) au workspace pour les dépôts  gits data modèle
   - ajout d'un nom par défaut pour le répertoire racine des différents modèles emf  contenant par défaut
   - test 

- Propositions par Etapes :
   - définition d'une variable d'environnement (va) pour le répertoire racine des modèles (dépôts git)
   - définition d'un préfix pour le répertoire racine des modèles :  .@repogits_
   - définition d'un nom par défaut du répertoire racine : proposition : préfix + "datamodels"
   - contrôle du répertoire racine
   - création du répertoire racine par défaut
   - tests

## Script java Migration ancien modèle srdb -> json modèle

Objet: Exporter les données emf de l'ancien modèle vers le format emf/json

- besoins : RAS

- Plug-ins impactés :
  - com.thalesaleniaspace.srdb.model     => ok
  - com.thalesaleniaspace.srdbcore.model => ok
  - com.tas.space.data.external.jackson  => ok
  - com.tas.space.data.migration.srdb.model

- Proposition:
  - cf etapes 

- Propositions par Etapes :
    - définition du format json de l'arbre program
    - Step0 modification : génération de l'arbre des programmes au format json  *.header.withpos.json
    - identification des buildingblock de type box
    - définition du format json d'extraction des buildingblock box
    - génération du fichier json : *.box.extract.json
    - modification Step 2: identifications des items du générique + modification format json *.sys.ov.json
    - extraction des items de types ItemInstance/buildingblocks au format json *.iteminstance.json
    - mise à jour du reporting
    - Tests a faire sur SBNEO par rapport au modifiacation ci-dessus et Tests complet a faire sur program SES17


## Intégration des données json modèle -> nouveau modèle srdb
 
- Objet:
    Intégrer les données json via les modules program/srdb-data

* Développé: intégration des items
             
* A faire au préalable:
  * Modification du module de migration
  * Chargement du modèle EMF par niveau
  * Gestion des alias et descriptions au format json sur les modèle de niveau supérieur à zéro ( override )
  * Gestion des Items du bb générique : stratégie à définir et à valider
  * Gestion du masterId : stratégie à définir et à valider
  * Gestion de la namingconvention : stratégie à définir et à valider
  * Gestion des items HardawreSoftWare mapping: stratégie a définir et à valider
  * Intégration des overrides systemElements : stratégie à définir et à valider
  * Intégration des overrides positions : stratégie à définir et à valider
  * Intégration des itemsInstance => stratégie à definir et à valider
  * Gestion de la visibilité lié buildingblock selectionner ( Attention cette étape peut impacté le chargement)
  * Gestion des items des buildingblock instance
  * Permettre l'affichage des attributs d'un item comme étant overwrité



### Modification du module de migration

- Objet:
  le module de migration permet de gérer étape par étape les différentes opérations de migrations
  Aujourd'hui ce module embarque le démarrage de l'application éclipse en mode console.
  Il permet a l'aide d'un mécanisme allégé de pouvoir exécuter des commandes directement sur un module
  et de traiter la réponse de celui.
  les étapes actuellements définis sont :
  - Step0 : création du model .catalog selon le fichier de configuration migrationConfig_step0.json
  - Step1 : insertion des items + alias et description dans les fichiers respectif *.spdb *.desc *.alias ...catalog selon le fichier de configuration migrationConfig_step1.json


- Plug-in impacté :
  - com.tas.space.data.module.migration
  

- Proposition de refactoring :
  - Objectif : rendre maintenable le module de migration et avoir la possibilité d'exécuter un module quelconque pour tester ces commandes ( ce qui facilite et accélère le développement d'un module sans avoir à implémenter la définition des commandes de la couche core)

- Propositions par Etapes :
    - déplacer le plugin migration module dans le repertoire ./tools
    - création du plugin com.tas.space.data.standalone.app ./tools( nb: ce plugin pourra servir dans le cadre de l'exécution des modules dans le cloud )
    - externalisation de la partie démarrage de l'application du module migration dans le plugin com.tas.space.data.standalone.app
    - création du plugin com.tas.space.data.standalone.core.command ./tools
    - externalisation de la partie  core.command du module migration dans le plugin  com.tas.space.data.standalone.core.command


- Propositions par Etapes :
    Les étapes pouvant être réalisées ( si validation de la stratégie des overrides )

    - Step2 : ajout par références des ressources des buildingblocks du modèle de niveau n dans un modele de niveau n+1 par fichier de configuration migrationConfig_step2.json
        - création du service MigrationServiceStepTwo
        - définition et gestion des paramètres de configuration au format json
        - appel des commandes vers le module program et srdb-data
 

    - Step3 : création de l'arborescence des buildingblocks dans le modèle .program par fichier de configuration migrationConfig_step3.json
        - création du service de MigrationServiceStepThree
        - définition et gestion des paramètres de configuration au format json
        - appel des commandes vers le module program

    - 1. migration d'un model program SES17 ( obtention de données sur 3 niveau)

- besoins: : chargement du modèle et tout types overwrite  

  Proposition des étapes futures  ( après implémentations de la gestion des overrides et de sa validation)
  - Step4 : insertion des overrides de position en overwrite dans la ressource local du buildingblock   
  - Step5 : insertion des overrides issues du systemElements
  - Step6 : insertion des items instances
  - Step7 : creation des buildingblocks instances
  - Step9 : creation des items pour les buildingblocks instances  
  - StepN : TBD

 

### Chargement du modèle EMF ( coté module uniquement) :

- Objet : chargement du model sur plusieurs niveau

- besoins: RAS

- Plug-ins impactés :
  - com.tas.space.data.module.program
  - com.tas.space.data.module.program.model
  - com.tas.space.data.module.common.buildingblock.model
  - nouveau: com.tas.space.data.module.common.buildingblock.generator
  - com.tas.space.data.module.common.srdb.model
  - com.tas.space.data.module.common.srdb.generator
  - com.tas.space.data.module.srdb.data


- Propositions par Etapes ( indispensable pour démarrer la gestions des overrides):
  - 1. création du module .generator com.tas.space.data.module.common.buildingblock.generator
  - 2. réfactoring du model ecore com.tas.space.data.module.common.buildingblock
  - 3. chargement des ressources par niveau
  - 4. gestion des ressources pour les buildingblocs référencés
  - 5. création d'une commande permettant d'obtenir simultanément le chargement du catalog et de ces données ( implémentation réaliser coté migration absent coté module program)
  - 6. modification de la commande de chargement  
 

### Gestion des alias et description au format json sur les modèles de niveau supérieur à zéro ( si validation de la stratégie des overrides )

Objet: permettre la modification des alias et description d'un niveau n-1

- besoins dev:
  - Chargement du modèle multi niveau validé et développé
  - stratégie : gestion de la visibilité des alias et descriptions items de niveau 0 lors d'un chargement de niveau supérieur
  - risque d'impact de performance lors du chargement du modèle
 

- Plug-ins impactés :
  - com.tas.space.data.module.program.model
  - com.tas.space.data.module.common.buildingblock.model
  - com.tas.space.data.module.common.srdb.model
  - com.tas.space.data.module.common.srdb.generator
  - com.tas.space.data.module.srdb.data


- Proposition:
  - TBD : rendre invisible les alias & description de n=0 sur chargement du modèle n > 0 ?
  - lors de la modification d'un alias ou d'une description de niveau n-1 dupliquer l'objet json du niveau n-1 vers la ressource local de niveau n
  - gestion de l'affichage pour les éditeurs des overwrite sur les attributs alias et description ( Cf mail olivier 30102020 ) 
   

- Propositions par Etapes :
  - 1. analyse du model srdb.ecore pour afin d'établir une liste précise des EOBject à tester
  - 3. elaboration du solution sous forme de plugin de demonstration
  - 2. creation d'un plugin  de test de validation & performance
  - 3. analyse code space-data-e4-app
  - 4. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  
  

### Gestion des Items du bb généric : stratégie à définir et à valider

- Objet:
  - les overrides des EObject du générique été en parti stocké dans le systèmeElement dans l'ancien modèle srdb
 
- besoins: 
  
- Plug-ins impactés :

- Proposition:
    - création des ressources local par niveau pour chaque niveau strictement supérieur au niveau
   zéro et duplication par copie de l'item avec l'id de l'item référencé
   TBD: contrainte sur la gestion des overwrite à valider si nécessaire avec les utilisateur pour le générique

- Propositions par Etapes :
  - 1. modification du plugin de demonstration et elaboration d'une solution 
  - 2. creation d'un plugin  de test de validation & performance
  - 3. analyse code space-data-e4-app
  - 4. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  - 6. modification du module de migration



### Gestion du masterId : stratégie à définir et à valider
Objet: generation du code du masterId sue les items du modèles

- besoins : Recueil formel et écrit du besoin ustilisateur sur l'utilisation du masterID + Gestion de la naminconvention

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :
  - 1. Analyse du plugin de la namingconvetion
  - 2. modification du plugin de demonstration et elaboration d'une solution 
  - 3. creation d'un plugin  de test 
  - 4. analyse code space-data-e4-app
  - 5. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  


### Gestion de la namingconvention : stratégie à définir et à valider 
Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :
  - 1. Analyse du plugin de la namingconvetion
  - 2. modification du plugin de demonstration et elaboration d'une solution 
  - 3. creation d'un plugin  de test 
  - 4. analyse code space-data-e4-app
  - 5. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  


### Intégration des overrides system elements : stratégie à définir et à valider
Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :
  - 1. Analyse du srdb.ecore sur les types d'override SystemElem => liste EObject de Tests
  - 2. modification du plugin de demonstration et elaboration d'une solution 
  - 3. creation d'un plugin  de test 
  - 4. analyse code space-data-e4-app
  - 5. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  - 6. modification du module de migration
 

### Intégration des overrides positions : stratégie à définir et à valider
Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :
  - 1. Analyse du srdb.ecore sur les types d'override position => liste EObject de Tests
  - 2. modification du plugin de demonstration et elaboration d'une solution 
  - 3. creation d'un plugin  de test 
  - 4. analyse code space-data-e4-app
  - 5. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  - 6. modification du module de migration
 

### Intégration des itemsInstance => stratégie à définir et à valider :
Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :
  - 1. modification du plugin de demonstration et elaboration d'une solution 
  - 2. creation d'un plugin  de test 
  - 3. analyse code space-data-e4-app
  - 4. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  - 5. modification du module de migration
 

### Gestion de la visibilité lié buildingblock sélectionner
Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :
  - 1. modification du plugin de demonstration et elaboration d'une solution 
  - 2. creation d'un plugin  de test 
  - 3. analyse code space-data-e4-app
  - 4. elaboraton des tâches jira pour l'integration dans space-data-e4-app
  - 5. modification du module de migration

 

### Migration des items des buildingblock instance

Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :


 

### Permettre l'affichage des attributs d'un item comme étant overwrite

Objet: TBD

- besoins : TBD

- Plug-ins impactés :
  - TBD

- Proposition:
  - TBD 

- Propositions par Etapes :


## Validation

    - stratégie à définir TBD

 
 
