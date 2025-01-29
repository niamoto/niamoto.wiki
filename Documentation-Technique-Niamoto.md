# 1. Architecture Globale

## 1.1 Vue d'ensemble des composants

```mermaid
graph TB
    subgraph CLI
        MainCLI["Main CLI"]
        ExportCmd["Export Commands"]
        ImportCmd["Import Commands"]
        TransformCmd["Transform Commands"]
        DeployCmd["Deploy Commands"]
    end

    subgraph Config
        ConfigMain["Config"]
        ExportYml["export.yml"]
        ImportYml["import.yml"]
        TransformYml["transform.yml"]
    end

    subgraph "Core Services"
        ExporterService["Exporter Service"]
        ImporterService["Importer Service"]
        TransformerService["Transformer Service"]
    end

    subgraph Publishing
        PageGen["Page Generator"]
        APIGen["API Generator"]
    end

    subgraph "Data Import"
        TaxonImp["Taxon Importer"]
        PlotImp["Plot Importer"]
        ShapeImp["Shape Importer"]
        OccImp["Occurrence Importer"]
    end

    subgraph "Data Processing"
        TaxonTrans["Taxon Transformer"]
        PlotTrans["Plot Transformer"]
        ShapeTrans["Shape Transformer"]
        BaseTrans["Base Transformer"]
    end

    MainCLI --> ExportCmd
    MainCLI --> ImportCmd
    MainCLI --> TransformCmd
    MainCLI --> DeployCmd

    ConfigMain --> ExportYml
    ConfigMain --> ImportYml
    ConfigMain --> TransformYml

    ExportCmd --> ExporterService
    ImportCmd --> ImporterService
    TransformCmd --> TransformerService

    ExporterService --> PageGen
    ExporterService --> APIGen

    ImporterService --> TaxonImp
    ImporterService --> PlotImp
    ImporterService --> ShapeImp
    ImporterService --> OccImp

    TransformerService --> TaxonTrans
    TransformerService --> PlotTrans
    TransformerService --> ShapeTrans
    
    TaxonTrans --> BaseTrans
    PlotTrans --> BaseTrans
    ShapeTrans --> BaseTrans
```


## 1.2 Diagramme de séquence 

```mermaid

sequenceDiagram
    participant U as User
    participant CLI as CLI
    participant IS as ImportService
    participant TS as TransformerService
    participant ES as ExporterService
    participant DB as Database
    participant FS as FileSystem

    U->>CLI: niamoto init
    CLI->>FS: Create config structure
    CLI->>DB: Initialize database

    U->>CLI: niamoto import
    CLI->>IS: import_data()
    IS->>FS: Read config/import.yml
    IS->>FS: Load source files
    IS->>DB: Store processed data

    U->>CLI: niamoto transform
    CLI->>TS: transform_data()
    TS->>FS: Read config/transform.yml
    TS->>DB: Load raw data
    TS->>DB: Store transformed data

    U->>CLI: niamoto export
    CLI->>ES: export_data()
    ES->>FS: Read config/export.yml
    ES->>DB: Load transformed data
    ES->>FS: Generate static files

    U->>CLI: niamoto deploy
    CLI->>FS: Read static files
    CLI->>U: Deploy to target platform

```

## 1.3 Structure du projet

#### Organisation des Répertoires

L'application suit une architecture en couches avec une séparation claire des responsabilités. Voici la structure détaillée du projet :

```mermaid
graph TB
    subgraph "src/niamoto"
        subgraph "Interface CLI"
            cli[cli/]
            cli_cmd[cli/commands/]
            cli_utils[cli/utils/]
        end

        subgraph "Core"
            core[core/]
            components[core/components/]
            models[core/models/]
            repos[core/repositories/]
            services[core/services/]
        end

        subgraph "Services de Base"
            common[common/]
            utils[common/utils/]
            config[common/config.py]
            db[common/database.py]
            env[common/environment.py]
            exc[common/exceptions.py]
        end

        subgraph "Publication"
            publish[publish/]
            static[publish/assets/]
            gen[publish/templates/]
        end

        cli --> core
        core --> common
        core --> publish
    end

    classDef folder fill:#f9f,stroke:#333,stroke-width:2px;
    class cli,core,common,publish folder;
```

#### Couches Architecturales

L'architecture du projet suit un modèle en couches avec des responsabilités bien définies :

```mermaid
graph TB
    subgraph "Interface Utilisateur"
        CLI["CLI Layer
        (Gestion des commandes)"]
    end

    subgraph "Services"
        services["Service Layer
        (Logique métier)"]
    end

    subgraph "Core"
        components["Components Layer
        (Importers, Transformers, Exporters)"]
        models["Domain Models
        (Entities, Value Objects)"]
        repos["Repositories Layer
        (Data Access)"]
    end

    subgraph "Infrastructure"
        common["Common Layer
        (Configuration, Utils)"]
        publish["Publishing Layer
        (Assets + Templates)"]
        db["Database Layer
        (SQLite + SQLAlchemy)"]
    end

    CLI --> services
    services --> components
    components --> models
    components --> repos
    repos --> db
    components --> publish
    components --> common

    classDef layer fill:#f9f,stroke:#333,stroke-width:2px;
    class CLI,services,components,models,repos,common,publish,db layer;
```

#### Description des Composants

##### Interface CLI (cli/)
- `commands/`: Implémentation des commandes CLI
- `utils/`: Utilitaires pour la CLI (affichage console, gestion des erreurs)

##### Core (core/)
- `components/`: Logique métier spécifique
  - `imports/`: Importation des données (taxons, plots, occurrences)
  - `transforms/`: Transformations et calculs statistiques
  - `exports/`: Génération
- `models/`: Modèles de données SQLAlchemy
- `repositories/`: Accès aux données
- `services/`: Services orchestrant les opérations

##### Publication (publish/)
- `assets/`: Librairies javascript et css nécessaires aux pages statiques
- `templates/`: Template pour les pages statiques

##### Services de Base (common/)
- `config.py`: Gestion de la configuration
- `database.py`: Connexion et opérations base de données
- `environment.py`: Gestion de l'environnement
- `exceptions.py`: Exceptions personnalisées
- `utils/`: Utilitaires partagés



## 1.4 Architecture de déploiement

#### Vue d'Ensemble du Déploiement

L'architecture de déploiement de Niamoto est conçue pour générer et publier du contenu statique vers différentes plateformes. Voici le processus global :

```mermaid
flowchart TB
    subgraph "Sources de Données"
        csv["📄 Fichiers CSV
        - taxons
        - occurrences"]
        gpkg["📍 GéoDonnées
        - plots
        - shapes"]
        raster["🗺️ Rasters
        - elevation
        - forest_cover
        - rainfall"]
    end

    subgraph "Base de Données"
        db[(SQLite DB)]
        stats[(Tables Stats)]
    end

    subgraph "Contenu Généré"
        static["📁 Static/
        - HTML
        - CSS
        - JavaScript"]
        api["📁 API/
        - JSON"]
        assets["📁 Assets/
        - Images
        - Data"]
    end

    subgraph "Plateformes de Déploiement"
        github["GitHub Pages
        - Pages + API"]
        netlify["Netlify
        - Pages + API"]
    end

    csv --> db
    gpkg --> db
    raster --> db
    db --> stats
    stats --> static
    stats --> api
    static --> github
    static --> netlify
    api --> netlify
    assets --> github
    assets --> netlify

    style db fill:#f9f,stroke:#333
    style stats fill:#f9f,stroke:#333
```

#### Structure des Répertoires Générés

```mermaid
graph TB
    exports["exports/"]
    static["static/"]
    api["api/"]
    assets["assets/"]
    pages["pages/"]
    taxon["taxon/"]
    plot["plot/"]
    shape["shape/"]

    exports --> static
    exports --> api
    exports --> assets
    static --> pages
    pages --> taxon
    pages --> plot
    pages --> shape

    subgraph "Structure API"
        api --> |JSON| apitaxon["taxon/*.json"]
        api --> |JSON| apiplot["plot/*.json"]
        api --> |JSON| apishape["shape/*.json"]
    end

    subgraph "Structure Pages"
        taxon --> |HTML| taxonpages["*.html"]
        plot --> |HTML| plotpages["*.html"]
        shape --> |HTML| shapepages["*.html"]
    end

    subgraph "Structure Assets"
        assets --> |Images| img["img/"]
        assets --> |Data| data["data/"]
        assets --> |Scripts| js["js/"]
        assets --> |Styles| css["css/"]
    end
```

#### Processus de Déploiement

##### 1. Génération du Contenu

```mermaid
sequenceDiagram
    participant DB as Database
    participant Gen as Generator
    participant FS as FileSystem
    
    Note over DB,FS: Phase de Génération
    
    Gen->>DB: Charge les données
    DB-->>Gen: Retourne données et stats
    
    Gen->>FS: Génère pages HTML
    Gen->>FS: Génère fichiers JSON
    Gen->>FS: Copie assets statiques
    
    Note over DB,FS: Validation
    
    Gen->>FS: Vérifie liens
    Gen->>FS: Valide JSON
    Gen->>FS: Teste pages
```

##### 2. Déploiement vers les Plateformes

```mermaid
sequenceDiagram
    participant CLI as Niamoto CLI
    participant Build as Builder
    participant GH as GitHub
    participant NF as Netlify
    
    Note over CLI,NF: Phase de Déploiement
    
    CLI->>Build: Prépare déploiement
    Build->>Build: Optimise assets
    
    alt GitHub Pages
        Build->>GH: Push vers gh-pages
        GH-->>CLI: Status déploiement
    else Netlify
        Build->>NF: Deploy via API
        NF-->>CLI: Status déploiement
    end
```

##### Configuration du Déploiement

Le déploiement est configuré dans `config.yml` :

```yaml
exports:
  web: "exports"          # Répertoire racine des exports
  api: "exports/api"      # Répertoire API
  assets: "exports/assets"  # Répertoire assets

deploy:
  github:
    branch: "gh-pages"    # Branche de déploiement
    clean: true          # Nettoyage avant déploiement
  
  netlify:
    site_id: ""          # ID du site Netlify
    prod: true           # Déploiement en production
```



# 2. Composants Principaux
## 2.1 Composant Import

Le composant Import est responsable de l'intégration des données brutes dans le système Niamoto. Il gère différents types de données (taxonomie, occurrences, plots, shapes) et assure leur validation et transformation avant stockage.

### 2.1.1 Architecture détaillée

```mermaid
classDiagram
    class ImporterService {
        +db: Database
        +config: Config
        +logger: Logger
        +import_taxonomy(file_path, ranks)
        +import_occurrences(csvfile, taxon_id, location)
        +import_plots(gpkg_path, identifier, location)
        +import_shapes(shapes_config)
        -_detect_separator()
        -_validate_csv_format()
    }

    class TaxonomyImporter {
        +db: Database
        +import_from_csv(file_path, ranks)
        -_prepare_dataframe()
        -_process_dataframe()
        -_create_or_update_taxon()
        -_update_nested_set_values()
    }

    class OccurrenceImporter {
        +db: Database
        +analyze_data()
        +import_occurrences()
        +import_valid_occurrences()
        -_create_table_structure()
        -_import_data()
    }

    class PlotImporter {
        +db: Database
        +import_from_gpkg()
        -_process_plots_data()
        -_import_plot()
        -validate_geometry()
    }

    class ShapeImporter {
        +db: Database
        +import_from_config()
        -_validate_config()
        -_process_shape_file()
        -_setup_transformer()
    }

    class Database {
        +execute_query()
        +execute_sql()
        +commit_session()
    }

    class Config {
        +imports: dict
        +get_import_config()
    }

    ImporterService --> TaxonomyImporter
    ImporterService --> OccurrenceImporter
    ImporterService --> PlotImporter
    ImporterService --> ShapeImporter
    ImporterService --> Database
    ImporterService --> Config

    TaxonomyImporter --> Database
    OccurrenceImporter --> Database
    PlotImporter --> Database
    ShapeImporter --> Database
```

### 2.1.2 Flux de données

```mermaid
flowchart TB
    subgraph Sources
        tax[("Taxonomie\nCSV")]
        occ[("Occurrences\nCSV")]
        plot[("Plots\nGeoPackage")]
        shp[("Shapes\nShapefile")]
    end

    subgraph "Étape 1: Validation"
        val_csv["Validation CSV"]
        val_geo["Validation Géométrie"]
        val_ref["Validation Références"]
        
        subgraph "Vérifications"
            check_fmt["Format"]
            check_cols["Colonnes"]
            check_types["Types"]
            check_refs["Références"]
        end
    end

    subgraph "Étape 2: Transformation"
        trans_tax["Transformation\nTaxonomie"]
        trans_occ["Transformation\nOccurrences"]
        trans_plot["Transformation\nPlots"]
        trans_shp["Transformation\nShapes"]
    end

    subgraph "Étape 3: Stockage"
        db[(Base de données)]
    end

    tax --> val_csv
    occ --> val_csv
    plot --> val_geo
    shp --> val_geo

    val_csv --> check_fmt
    val_csv --> check_cols
    val_csv --> check_types
    val_csv --> check_refs

    val_geo --> check_fmt
    val_geo --> check_refs

    check_fmt --> trans_tax
    check_fmt --> trans_occ
    check_fmt --> trans_plot
    check_fmt --> trans_shp

    trans_tax --> db
    trans_occ --> db
    trans_plot --> db
    trans_shp --> db
```

Le composant Import est structuré autour de plusieurs importateurs spécialisés, chacun gérant un type spécifique de données :

1. **TaxonomyImporter**
   - Gère l'importation des données taxonomiques
   - Maintient la hiérarchie taxonomique

2. **OccurrenceImporter**
   - Traite les données d'occurrence
   - Valide les références taxonomiques
   - Gère les données géographiques associées

3. **PlotImporter**
   - Importe les données de parcelles
   - Valide les géométries
   - Gère les métadonnées associées

4. **ShapeImporter**
   - Traite les fichiers de formes
   - Gère les transformations géométriques

### Processus d'Import

Le processus d'import suit plusieurs étapes :

1. **Validation Initiale**
   - Vérification du format des fichiers
   - Validation des colonnes requises
   - Contrôle des types de données

2. **Nettoyage des Données**
   - Conversion des types
   - Gestion des valeurs manquantes
   - Normalisation des données

3. **Validation des Références**
   - Vérification des clés étrangères
   - Validation des liens taxonomiques
   - Contrôle des références spatiales

4. **Transformation**
   - Conversion des formats
   - Calculs dérivés
   - Enrichissement des données

5. **Stockage**
   - Insertion dans la base de données
   - Mise à jour des index
   - Gestion des transactions

## 2.2 Composant Transform

### 2.2.1 Architecture détaillée

```mermaid
classDiagram
    class TransformerService {
        +db: Database
        +config: Config
        +import_data()
        +get_occurrences()
        +import_group_datas()
        -_load_occurrences_from_csv()
        -_load_occurrences_from_database()
    }

    class BaseTransformer {
        <<abstract>>
        #db: Database
        #occurrences: List
        #group_config: Dict
        +transform_group()*
        +initialize_group_table()
        +create_or_update_group_entry()
        #calculate_bins()
        #_process_histogram()
        #_process_min_mean_max()
    }

    class TaxonTransformer {
        +process_group_transformations()
        +process_group()
        -_process_collect_fields()
        -_process_coordinates()
        -_process_temporal_phenology()
        -get_taxon_occurrences()
    }

    class PlotTransformer {
        +process_group_transformations()
        +process_group()
        -_process_geometry()
        -_process_identity_value()
        -get_plot_occurrences()
    }

    class ShapeTransformer {
        +process_group_transformations()
        +process_group()
        -_process_forest_cover()
        -_process_elevation_distribution()
        -_simplify_with_utm()
    }

    TransformerService --> BaseTransformer
    BaseTransformer <|-- TaxonTransformer
    BaseTransformer <|-- PlotTransformer
    BaseTransformer <|-- ShapeTransformer

```

### 2.2.2 Flux de données pour les taxons

```mermaid
graph TB
    subgraph "Sources"
        tax[(Table taxon_ref)]
        occ[(Table occurrences)]
    end

    subgraph "Calculs Taxonomiques"
        hierarchy["Hiérarchie taxonomique"]
        descendants["Descendants"]
        metrics["Métriques de base"]
    end

    subgraph "Analyses"
        distribution["Distribution spatiale"]
        phenology["Phénologie"]
        traits["Traits fonctionnels"]
        dbh["Structure DBH"]
    end

    subgraph "Agrégations"
        stats["Statistiques globales"]
        summaries["Résumés"]
        indicators["Indicateurs"]
    end

    tax --> hierarchy
    hierarchy --> descendants
    descendants --> metrics

    occ --> distribution
    occ --> phenology
    occ --> traits
    occ --> dbh

    metrics --> stats
    distribution --> stats
    phenology --> summaries
    traits --> indicators
    dbh --> indicators

    stats --> taxon[(Table taxon)]
    summaries --> taxon
    indicators --> taxon
```

### 2.2.3 Flux de données pour les plots

```mermaid
graph TB
    subgraph "Sources"
        plots[(Table plot_ref)]
        occ[(Table Occurrences)]
        occ_plots[(Table occurrences_plots)]
    end

    subgraph "Analyses Spatiales"
        geom["Géométrie"]
        env["Variables environnementales"]
        substrate["Substrat"]
    end

    subgraph "Analyses Écologiques"
        div["Indices de diversité"]
        struct["Structure forestière"]
        comp["Composition"]
    end

    subgraph "Agrégations"
        rich["Richesse"]
        ba["Surface terrière"]
        biom["Biomasse"]
        strat["Stratification"]
    end

    plots --> geom
    plots --> env
    plots --> substrate

    occ --> div
    occ --> struct
    occ --> comp
    occ_plots --> div

    div --> rich
    struct --> ba
    struct --> biom
    struct --> strat

    rich --> plot[(Table plot)]
    ba --> plot
    biom --> plot
    strat --> plot
    geom --> plot
    env --> plot
```

### 2.2.4 Flux de données pour les shapes

```mermaid
graph TB
    subgraph "Sources"
        shapes[(Table shape_ref)]
        forest[("Couverture
        forestière")]
        dem[("Modèle
        numérique")]
        rain[("Données
        pluviométrie")]
    end

    subgraph "Analyses Géométriques"
        geom["Géométrie"]
        simpl["Simplification"]
        valid["Validation"]
        topo["TopoJSON"]
    end

    subgraph "Analyses Thématiques"
        cover["Couverture forestière"]
        elev["Distribution altitudinale"]
        rain_dist["Distribution pluviométrique"]
        frag["Fragmentation"]
    end

    subgraph "Métriques Paysagères"
        patch["Taille des patches"]
        connect["Connectivité"]
        meff["Taille effective de maille"]
    end

    shapes --> geom
    geom --> simpl
    simpl --> valid
    valid --> topo

    forest --> cover
    dem --> elev
    rain --> rain_dist

    cover --> patch
    cover --> connect
    cover --> meff

    topo --> shape[(Table shape)]
    cover --> shape
    elev --> shape
    rain_dist --> shape
    patch --> shape
    connect --> shape
    meff --> shape
```

Le composant Transform utilise une architecture basée sur l'héritage avec une classe de base `BaseTransformer` qui définit l'interface commune et les méthodes utilitaires partagées. Les transformateurs spécialisés (`TaxonTransformer`, `PlotTransformer`, `ShapeTransformer`) héritent de cette base et implémentent les transformations spécifiques à leur type de données.

### Points clés de l'implémentation

1. **Architecture Extensible**
   - Pattern Template Method pour les transformations
   - Configuration flexible via transform.yml
   - Possibilité d'ajouter de nouveaux transformateurs

2. **Optimisation des Performances**
   - Traitement par lots
   - Mise en cache des résultats intermédiaires
   - Réutilisation des connexions DB

3. **Validation des Données**
   - Vérification des données d'entrée
   - Validation des calculs
   - Contrôle des résultats

4. **Gestion de la Mémoire**
   - Traitement incrémental
   - Nettoyage des objets temporaires
   - Optimisation des structures de données

### Configuration des Transformations

Les transformations sont configurées dans le fichier `transform.yml` :

```yaml
- group_by: taxon
  widgets_data:
    distribution_map:
      transformations:
        - name: coordinates
          source_field: geo_pt
    
    phenology_distribution:
      transformations:
        - name: temporal_phenology
          source_fields:
            fleur: flower
            fruit: fruit
          time_field: month_obs

# Autres configurations similaires pour plots et shapes
```

## 2.3 Composant Export

### 2.3.1 Architecture détaillée

```mermaid
classDiagram
    class ExporterService {
        +config: Config
        +page_generator: PageGenerator
        +api_generator: ApiGenerator
        +repository: NiamotoRepository
        +generate_content()
        -_generate_static_pages()
        -_generate_group_content()
        -_generate_additional_content()
    }

    class BaseGenerator {
        +config: Config
        +parse_json_field()
        +taxon_to_dict()
        +plot_to_dict()
        +shape_to_dict()
    }

    class PageGenerator {
        +templates_dir: Path
        +output_dir: Path
        +generate_page()
        +generate_taxon_page()
        +generate_plot_page()
        +generate_shape_page()
        -_create_context()
        -_render_template()
    }

    class ApiGenerator {
        +json_output_dir: Path
        +generate_taxon_json()
        +generate_plot_json()
        +generate_shape_json()
        +generate_all_taxa_json()
        +generate_all_plots_json()
        +generate_all_shapes_json()
    }

    class NiamotoRepository {
        +db: Database
        +session: Session
        +get_entities()
        +build_taxonomy_tree()
    }

    class TemplateEngine {
        <<interface>>
        +load_template()
        +render()
        +extend_context()
    }

    ExporterService --> PageGenerator
    ExporterService --> ApiGenerator
    ExporterService --> NiamotoRepository
    BaseGenerator <|-- PageGenerator
    BaseGenerator <|-- ApiGenerator
    PageGenerator --> TemplateEngine
```

### 2.3.2 Flux de génération

```mermaid
sequenceDiagram
    participant ES as ExporterService
    participant PG as PageGenerator
    participant AG as ApiGenerator
    participant DB as Database
    participant FS as FileSystem

    Note over ES: Début de la génération
    
    ES->>PG: Initialiser générateur de pages
    ES->>AG: Initialiser générateur d'API
    
    par Pages Statiques
        ES->>PG: Générer pages de base
        PG->>DB: Charger données
        DB-->>PG: Retourner données
        PG->>FS: Écrire fichiers HTML
    and API JSON
        ES->>AG: Générer endpoints
        AG->>DB: Charger données
        DB-->>AG: Retourner données
        AG->>FS: Écrire fichiers JSON
    end

    par Taxons
        ES->>PG: generate_taxon_pages()
        PG->>DB: get_taxon_data()
        DB-->>PG: taxon_data
        PG->>FS: write_taxon_pages()
        
        ES->>AG: generate_taxon_json()
        AG->>DB: get_taxon_data()
        DB-->>AG: taxon_data
        AG->>FS: write_taxon_json()
    and Plots
        ES->>PG: generate_plot_pages()
        PG->>DB: get_plot_data()
        DB-->>PG: plot_data
        PG->>FS: write_plot_pages()
        
        ES->>AG: generate_plot_json()
        AG->>DB: get_plot_data()
        DB-->>AG: plot_data
        AG->>FS: write_plot_json()
    and Shapes
        ES->>PG: generate_shape_pages()
        PG->>DB: get_shape_data()
        DB-->>PG: shape_data
        PG->>FS: write_shape_pages()
        
        ES->>AG: generate_shape_json()
        AG->>DB: get_shape_data()
        DB-->>AG: shape_data
        AG->>FS: write_shape_json()
    end

    Note over ES: Validation finale
    ES->>FS: Vérifier fichiers générés
    ES->>FS: Vérifier liens
```

Le composant Export est structuré autour de plusieurs éléments clés :

### Générateurs Spécialisés

1. **PageGenerator**
   - Génère les pages HTML statiques
   - Utilise des templates Jinja
   - Gère le contexte et les widgets
   - Produit une structure de navigation

2. **ApiGenerator**
   - Génère les endpoints JSON
   - Structure les données
   - Optimise les réponses
   - Assure la cohérence des données

3. **BaseGenerator**
   - Fournit des fonctionnalités communes
   - Gère la conversion des données
   - Assure la validation

### Structure des Fichiers Générés

```plaintext
exports/
├── static/
│   ├── taxon/
│   │   ├── index.html
│   │   └── [id].html
│   ├── plot/
│   │   ├── index.html
│   │   └── [id].html
│   └── shape/
│       ├── index.html
│       └── [id].html
├── api/
│   ├── taxon/
│   │   └── [id].json
│   ├── plot/
│   │   └── [id].json
│   └── shape/
│       └── [id].json
└── assets/
    ├── js/
    ├── css/
    └── img/
```

### Processus de Génération

1. **Initialisation**
   - Création des répertoires
   - Chargement des configurations
   - Préparation des templates

2. **Génération Parallèle**
   - Pages statiques HTML
   - Endpoints API JSON
   - Assets statiques

3. **Post-traitement**
   - Optimisation des assets
   - Génération des index
   - Validation des liens

4. **Validation**
   - Vérification des fichiers
   - Test des liens internes
   - Validation du JSON

### Configuration de l'Export

Le comportement du composant Export est configuré dans `export.yml` :

```yaml
exports:
  static:
    template_dir: "templates"
    output_dir: "exports/static"
    
  api:
    version: "v1"
    output_dir: "exports/api"
    
  assets:
    optimize: true
    output_dir: "exports/assets"
```

# 3. Patterns de Conception

## 3.1 Template Method Pattern

```mermaid
classDiagram
    class BaseTransformer {
        <<abstract>>
        +transform_group()*
        +initialize_group_table()
        +create_or_update_group_entry()
        #calculate_bins()
        #_process_histogram()
        #_process_min_mean_max()
        #_process_temporal_phenology()
    }

    class TaxonTransformer {
        +transform_group()
        -_process_collect_fields()
        -_process_coordinates()
        -get_taxon_occurrences()
    }

    class PlotTransformer {
        +transform_group()
        -_process_geometry()
        -_process_identity_value()
        -get_plot_occurrences()
    }

    class ShapeTransformer {
        +transform_group()
        -_process_forest_cover()
        -_process_elevation_distribution()
        -get_shape_occurrences()
    }

    BaseTransformer <|-- TaxonTransformer
    BaseTransformer <|-- PlotTransformer
    BaseTransformer <|-- ShapeTransformer

    note for BaseTransformer "Définit la structure\ndu processus de transformation"
```

### Utilisation dans Niamoto
Le Template Method Pattern est utilisé dans le système de transformation pour définir un squelette d'algorithme commun tout en permettant aux sous-classes de redéfinir certaines étapes. Exemple d'implémentation :

```python
class BaseTransformer:
    def transform_group(self, group_id: int, group_occurrences: List[Dict]) -> Dict[str, Any]:
        """Template method définissant le processus de transformation"""
        try:
            # 1. Initialisation commune
            stats = {}
            df_occurrences = pd.DataFrame(group_occurrences)

            # 2. Traitement spécifique par les sous-classes
            for widget_name, widget_config in self.widgets_data.items():
                stats[widget_name] = self._process_widget(
                    df_occurrences, widget_config
                )

            # 3. Post-traitement commun
            self.create_or_update_group_entry(group_id, stats)
            return stats

        except Exception as e:
            raise ProcessError(f"Failed to transform group {group_id}")

    def _process_widget(self, df: pd.DataFrame, config: Dict) -> Dict:
        """Hook method à implémenter par les sous-classes"""
        raise NotImplementedError
```

## 3.2 Factory Method Pattern

```mermaid
classDiagram
    class TransformerService {
        +create_transformer(group_type: str)
        +calculate_group_statistics()
    }

    class BaseTransformer {
        <<abstract>>
        +transform_group()*
    }

    class TaxonTransformer {
        +transform_group()
    }

    class PlotTransformer {
        +transform_group()
    }

    class ShapeTransformer {
        +transform_group()
    }

    TransformerService --> BaseTransformer : crée
    BaseTransformer <|-- TaxonTransformer
    BaseTransformer <|-- PlotTransformer
    BaseTransformer <|-- ShapeTransformer

    note for TransformerService "Crée le transformateur approprié\nselon le type de groupe"
```

### Utilisation dans Niamoto
Le Factory Method Pattern est utilisé pour créer les instances appropriées des transformateurs selon le type de données à traiter. Exemple d'implémentation :

```python
class TransformerService:
    def create_transformer(  
        self,  
        group_type: str,  
        occurrences: List[Dict[Hashable, Any]],  
        group_config: Dict[str, Any]  
) -> Union[TaxonTransformer, PlotTransformer, ShapeTransformer]:  
    """Factory method pour créer le bon type de transformateur."""  
    transformers = {  
        "taxon": TaxonTransformer,  
        "plot": PlotTransformer,  
        "shape": ShapeTransformer  
    }  
  
    transformer_class = transformers.get(group_type)  
    if not transformer_class:  
        raise ValidationError(  
            "group_type",  
            f"Type de transformateur invalide : {group_type}",  
            details={"types_valides": list(transformers.keys())}  
        )  
    return transformer_class(self.db, occurrences, group_config)
```

## 3.3 Builder Pattern

```mermaid
classDiagram
    class BaseGenerator {
        +build_content()
        #build_metadata()*
        #build_body()*
        #build_widgets()*
    }

    class PageGenerator {
        -template_engine: TemplateEngine
        +build_metadata()
        +build_body()
        +build_widgets()
        -create_context()
    }

    class ApiGenerator {
        +build_metadata()
        +build_body()
        +build_widgets()
        -format_json()
    }

    class Content {
        +metadata: Dict
        +body: str
        +widgets: List
    }

    BaseGenerator <|-- PageGenerator
    BaseGenerator <|-- ApiGenerator
    BaseGenerator ..> Content : construit

    note for BaseGenerator "Définit le processus\nde construction du contenu"
```

### Utilisation dans Niamoto
Le Builder Pattern est utilisé pour construire progressivement le contenu généré, que ce soit des pages HTML ou des endpoints API. Exemple d'implémentation :

```python
class BaseGenerator:
    def build_content(self, entity: Any, stats: Dict) -> Content:
        """Processus de construction du contenu"""
        content = Content()
        
        # Construction étape par étape
        content.metadata = self.build_metadata(entity)
        content.body = self.build_body(entity, stats)
        content.widgets = self.build_widgets(stats)
        
        return content

class PageGenerator(BaseGenerator):
    def build_metadata(self, entity: Any) -> Dict:
        """Construction des métadonnées pour une page"""
        return {
            "title": entity.title,
            "description": entity.description,
            "type": entity.__class__.__name__
        }

    def build_widgets(self, stats: Dict) -> List:
        """Construction des widgets pour une page"""
        return [
            self._create_widget(name, config, stats)
            for name, config in self.widgets_config.items()
        ]
```

## 3.4 Observer Pattern

```mermaid
classDiagram
    class LoggerAdapter {
        +process()
        +error()
        +warning()
        +info()
    }

    class ConsoleHandler {
        +handle_progress()
        +handle_completion()
        +handle_error()
    }

    class FileHandler {
        +handle_progress()
        +handle_completion()
        +handle_error()
    }

    class JsonHandler {
        +handle_progress()
        +handle_completion()
        +handle_error()
    }

    class BaseService {
        +logger: LoggerAdapter
        +notify_progress()
        +notify_completion()
    }

    LoggerAdapter <|-- ConsoleHandler
    LoggerAdapter <|-- FileHandler
    LoggerAdapter <|-- JsonHandler
    BaseService --> LoggerAdapter

    note for LoggerAdapter "Définit l'interface d'observation\npour les différents handlers"
```

### Utilisation dans Niamoto
L'Observer Pattern est utilisé pour le système de logging et de monitoring, permettant à différents handlers de réagir aux événements du système. Exemple d'implémentation :

```python
class LoggerAdapter:
    def __init__(self, name: str, handlers: List[Handler] = None):
        self.name = name
        self.handlers = handlers or []

    def process(self, msg: str, kwargs: Dict[str, Any]) -> None:
        """Notifie tous les handlers"""
        for handler in self.handlers:
            handler.handle(msg, kwargs)

class ConsoleHandler:
    def handle(self, msg: str, kwargs: Dict[str, Any]) -> None:
        """Affiche les messages dans la console"""
        console = Console()
        if "error" in kwargs:
            console.print(f"[red]{msg}[/red]")
        else:
            console.print(msg)

class BaseService:
    def __init__(self):
        self.logger = LoggerAdapter(
            self.__class__.__name__,
            handlers=[
                ConsoleHandler(),
                FileHandler(),
                JsonHandler()
            ]
        )

    def notify_progress(self, message: str) -> None:
        """Notifie les observateurs de l'avancement"""
        self.logger.process(message, {"type": "progress"})
```

### Avantages des Patterns Utilisés

1. **Template Method**
   - Réutilisation du code commun
   - Extension facile pour nouveaux types
   - Cohérence des processus

2. **Factory Method**
   - Encapsulation de la création
   - Flexibilité pour nouveaux types
   - Configuration centralisée

3. **Builder**
   - Construction progressive
   - Séparation des préoccupations
   - Réutilisation des étapes

4. **Observer**
   - Découplage des composants
   - Extension facile du monitoring
   - Flexibilité des notifications

# 4. Configuration et Traçabilité

## 4.1 Cycle de vie des données

```mermaid
stateDiagram-v2
    [*] --> RAW: Import
    
    state "RAW" as RAW {
        [*] --> Validation
        Validation --> Cleaning
        Cleaning --> Storing
    }
    
    state "PROCESSED" as PROCESSED {
        [*] --> Loading
        Loading --> Transforming
        Transforming --> Aggregating
        Aggregating --> Saving
    }
    
    state "PUBLISHED" as PUBLISHED {
        [*] --> Generating
        Generating --> Validating
        Validating --> Deploying
    }
    
    RAW --> PROCESSED: Transform
    PROCESSED --> PUBLISHED: Export
    PUBLISHED --> [*]

    note right of RAW
        État initial des données
        - Validation format
        - Nettoyage
        - Stockage DB
    end note

    note right of PROCESSED
        Données transformées
        - Calculs statistiques
        - Agrégations
        - Métriques
    end note

    note right of PUBLISHED
        Contenu final
        - Pages statiques
        - API JSON
        - Assets
    end note
```

## 4.2 Matrice de traçabilité

```mermaid
graph TB
    subgraph "Fichiers de Configuration"
        config[config.yml]
        import[import.yml]
        transform[transform.yml]
        export[export.yml]
    end

    subgraph "Fonctionnalités"
        init[Initialisation]
        db[Base de données]
        imp[Import données]
        trans[Transformations]
        stats[Statistiques]
        pages[Pages statiques]
        api[API JSON]
        widgets[Widgets]
        deploy[Déploiement]
    end

    config --> init
    config --> db
    config --> deploy

    import --> imp
    import --> trans
    
    transform --> trans
    transform --> stats

    export --> pages
    export --> api
    export --> widgets

    style config fill:#f9f,stroke:#333
    style import fill:#f9f,stroke:#333
    style transform fill:#f9f,stroke:#333
    style export fill:#f9f,stroke:#333
```

## 4.3 Structure des fichiers de configuration

### config.yml
```yaml
# Configuration globale de l'environnement
database:
  path: "db/niamoto.db"  # Chemin de la base de données SQLite

logs:
  path: "logs"           # Répertoire des logs
  level: "INFO"         # Niveau de logging

exports:
  web: "exports"        # Répertoire de sortie web
  api: "exports/api"    # Répertoire de sortie API
  files: "exports/files" # Répertoire des fichiers statiques
```

### import.yml
```yaml
# Configuration des sources de données
taxonomy:
  type: "csv"
  path: "imports/taxonomy.csv"
  ranks: "id_famille,id_genre,id_espèce,id_sous-espèce"

plots:
  type: "vector"
  format: "geopackage"
  path: "imports/plots.gpkg"
  identifier: "id_locality"
  location_field: "geometry"

occurrences:
  type: "csv"
  path: "imports/occurrences.csv"
  identifier: "id_taxonref"
  location_field: "geo_pt"

shapes:
  - category: "provinces"
    type: "vector"
    path: "imports/shapes/provinces"
    name_field: "nom"
    label: "Provinces"
```

### transform.yml
```yaml
# Configuration des transformations
- group_by: "taxon"
  identifier: "id_taxonref"
  widgets_data:
    general_info:
      transformations:
        - name: "collect_fields"
          items:
            - source: "taxonomy"
              field: "full_name"
              key: "name"
            - source: "occurrences"
              transformation: "count"
              key: "occurrences_count"

    distribution_map:
      transformations:
        - name: "coordinates"
          source_field: "geo_pt"

    dbh_distribution:
      transformations:
        - name: "histogram"
          source_field: "dbh"
          bins: [10, 20, 30, 40, 50, 75, 100]
```

### export.yml
```yaml
# Configuration de la génération de contenu
- group_by: "taxon"
  widgets:
    general_info:
      type: "info_panel"
      title: "Informations générales"
      layout: "grid"
      fields:
        - source: "rank"
          label: "Rang"
        - source: "occurrences_count"
          label: "Nombre d'occurrences"

    distribution_map:
      type: "map_panel"
      title: "Distribution géographique"
      source: "distribution_map"
      layout: "full_width"
      layers:
        - id: "occurrences"
          source: "coordinates"
          style:
            color: "#1fb99d"
            weight: 1
            fillOpacity: 0.5
```

### Points clés de la configuration

1. **Modularité**
   - Configuration séparée par responsabilité
   - Facile à maintenir et à modifier
   - Extensions possibles

2. **Validation**
   - Schémas de validation pour chaque fichier
   - Vérification des dépendances
   - Messages d'erreur clairs

3. **Traçabilité**
   - Logging des opérations
   - Historique des transformations
   - Suivi des erreurs

4. **Flexibilité**
   - Configuration des sources de données
   - Paramétrage des transformations
   - Personnalisation des widgets




