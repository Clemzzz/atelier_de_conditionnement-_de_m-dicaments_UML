# R3.03 Analyse — Projet Atelier de conditionnement de médicaments

## Séance 3 : Diagramme de séquence haut niveau et affinage final du diagramme de classes

- **Équipe** : Nathan Chaignon, Clément Bazin, Paul Maillard (`NUM = TD1` · `GP = 1C`)
- **Fichier StarUML associé** : [`uml/atelier_conditionnement.mdj`](../uml/atelier_conditionnement.mdj)
- **Références** : Dossier Technique *Atelier de conditionnement de médicaments* (E. Porcq, V2.4), Annexe 1 (p. 8), `itineraire.ods`, cours `R303_UML8.pdf` et `R303_UML9.pdf`

---

## 5-8) Diagramme de séquence de haut niveau commenté — Cycle départ vers `MA2`

Le diagramme de séquence complet (7 lignes de vie, **22 messages numérotés**, bandes d'activité conformes à `R303_UML8.pdf`, 4 notes de phase) se trouve dans [`uml/atelier_conditionnement.mdj`](../uml/atelier_conditionnement.mdj) (modèle **`4) Séquence haut niveau`** → **`Séquence haut niveau - Cycle départ vers MA2`**).

### Choix du scénario et périmètre

Parmi les deux sujets proposés pour la question `5-8`, nous avons retenu le **Cycle départ → `MA2`** (*« Une nouvelle commande arrive et une nouvelle caisse est mise sur le convoyeur vers MA2 »*) pour trois raisons :

1. **Couverture architecturale complète** : il traverse l'ensemble de la chaîne informatique définie en Séance 2 (`Pharmacien` → `Serveur de gestion` → `Serveur de production` → `Poste de lancement` → `API` → `Poste de pesée` → `Superviseur MA2`).
2. **Absence d'ambiguïté sur le trajet physique** : le plan de l'Annexe 1 (p. 8) et le Scénario 2 (p. 5) fixent un chemin univoque jusqu'au quai d'attente de `MA2`.
3. **Continuité directe avec la question `5-9`** : le dernier message du diagramme (`Enfiler dans FileDeCommande (MA2)`) alimente directement la file FIFO exploitée en Séance 4 dans le diagramme de séquence bas niveau sur le magasin automatique.

### Protagonistes retenus (niveau analyse / haut niveau)

Conformément au cours (`R303_UML8.pdf` et `TD7`), un diagramme de séquence haut niveau s'appuie sur l'acteur déclencheur et les **6 systèmes informatiques** de l'atelier (sans descendre dans les appels de méthodes internes ni dans les fragments combinés) :

| Ligne de vie | Nature / Stéréotype | Rôle dans le scénario |
| --- | --- | --- |
| `pharmacien: Pharmacien` | Acteur externe (`«actor»`) | Passe et valide une nouvelle commande via l'application Web (`HTTPS`). |
| `srvGestion: Serveur de gestion` | Système informatique | Persiste la commande (`ACM_Commande`), fournit le référentiel médicaments (`ACM_MedicamentAtelier`) et héberge le volume `NFS`. |
| `srvProd: Serveur de production` | Système informatique | Chef d'orchestre : scrute les commandes, crée le BL, calcule l'itinéraire, pilote `LCT`, l'`API`, le `Poste de pesée` et le `Superviseur`. |
| `posteLCT: Poste de lancement` | Système informatique | Reçoit le BL, commande l'acheminement d'une caisse vide, lit `LCB1`, imprime et dépose le BL dans la caisse. |
| `api: API` | Automate (`GE FANUC`) | Remonte les détections `LCB2` et `LCB4` et commande les aiguillages `A1`, `A2`, `A3`, `A4` et les convoyeurs associés. |
| `postePesee: Poste de pesée` | Système informatique | Interroge la balance `B1` via le bus `RS485` (`Modbus RTU`) pour tarer la caisse vide munie de son BL. |
| `superviseur: Superviseur (MA2)` | PC industriel (`OS9`) | Reçoit les références automatisées de la commande et les enfile dans `FileDeCommande` de `MA2` pour constituer le tas. |

### Aperçu schématique (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor pharmacien as pharmacien: Pharmacien
    participant srvGestion as srvGestion: Serveur de gestion
    participant srvProd as srvProd: Serveur de production
    participant posteLCT as posteLCT: Poste de lancement
    participant api as api: API
    participant postePesee as postePesee: Poste de pesée
    participant superviseur as superviseur: Superviseur (MA2)

    Note right of superviseur: Phase 1 — Réception & scrutation BDD (1–7)
    pharmacien-)srvGestion: Saisir et valider commande (Web HTTPS)
    activate srvGestion
    srvGestion->>srvGestion: Enregistrer dans ACM_Commande
    deactivate srvGestion

    srvProd->>srvProd: Lancer cycle de conditionnement
    activate srvProd
    srvProd->>srvGestion: Interroger ACM_Commande
    activate srvGestion
    srvGestion-->>srvProd: Commande en attente (CIP, qtés)
    deactivate srvGestion

    srvProd->>srvGestion: Lire fiches (ACM_MedicamentAtelier)
    activate srvGestion
    srvGestion-->>srvProd: Infos produits (codes géo., masses, prix)
    deactivate srvGestion

    Note right of superviseur: Phase 2 — BL, itinéraire NFS & lancement (8–12)
    srvProd->>srvProd: Créer BL et calculer itinéraire MA2
    srvProd-)srvGestion: Stocker itinéraire (volume NFS)
    srvProd-)posteLCT: Préparer commande + transmettre BL
    deactivate srvProd
    activate posteLCT
    posteLCT->>posteLCT: Acheminer caisse, lire LCB1, imprimer BL
    posteLCT-)srvProd: Associer code-barre (LCB1) à commande
    deactivate posteLCT

    Note right of superviseur: Phase 3 — Convoyage LCB2/A1 & tarage B1 (13–18)
    api-)srvProd: Détection caisse sur LCB2 (code-barre)
    activate srvProd
    srvProd-)api: Orienter A1 vers branche MA (pos. 1)
    srvProd->>postePesee: Demander tarage caisse (balance B1)
    activate postePesee
    postePesee-->>srvProd: Tare mesurée (RS485 / Modbus)
    deactivate postePesee
    srvProd->>srvProd: Enregistrer tare et masse attendue
    srvProd-)api: Maintenir A2 tout droit (évite MA1)
    deactivate srvProd

    Note right of superviseur: Phase 4 — Détection LCB4, entrée MA2 & Superviseur (19–22)
    api-)srvProd: Détection caisse sur LCB4 (code-barre)
    activate srvProd
    srvProd-)api: Maintenir A3 droit et orienter A4 → MA2
    srvProd-)superviseur: Transmettre sous-commande MA2 (auto)
    deactivate srvProd
    activate superviseur
    superviseur->>superviseur: Enfiler dans FileDeCommande (MA2)
    deactivate superviseur
```

### Commentaire détaillé par phase

1. **Phase 1 — Réception et scrutation en base de données (messages 1 à 7)** :
   - Le `Pharmacien` saisit et valide sa commande sur l'application Web (`HTTPS`). Le `Serveur de gestion` l'enregistre dans `ACM_Commande` (message asynchrone côté acteur, conformément au cours `R303_UML8.pdf` p. 24).
   - Le `Serveur de production` lance un cycle de conditionnement (garantissant qu'il est actif lors de ses appels, conformément à `R303_UML8.pdf` p. 35), interroge `ACM_Commande` (requêtes `SQL` synchrones avec retours), récupère la commande à traiter, puis consulte `ACM_MedicamentAtelier` pour obtenir les codes géographiques, les masses unitaires et les prix unitaires de chaque référence.
2. **Phase 2 — Préparation du BL, calcul de l'itinéraire et lancement en caisse (messages 8 à 12)** :
   - Le `Serveur de production` construit le `BonDeLivraison` (BL) et calcule l'itinéraire complet vers `MA2` (le magasin le plus adapté / disponible), puis sauvegarde cet itinéraire sur le volume `NFS` du `Serveur de gestion`.
   - Il envoie ensuite au `Poste de lancement` l'ordre de préparation accompagné du BL. Le poste `LCT` commande l'acheminement d'une caisse vide, lit son code-barre unique sur **`LCB1`** (le seul lecteur raccordé directement au poste `LCT`, hors `API`), imprime le BL, le dépose dans la caisse et remonte l'association `(caisse, commande)` au `Serveur de production` avant de clore son activation.
3. **Phase 3 — Entrée sur la branche magasins et tarage en `B1` (messages 13 à 18)** :
   - La caisse quitte `LCT` et atteint **`LCB2`** sur le convoyeur principal. L'`API` remonte le code-barre lu au `Serveur de production`, qui lui ordonne d'orienter l'aiguillage **`A1`** en position 1 (vers la branche des magasins automatiques).
   - La caisse passe sur la balance **`B1`**. Le `Serveur de production` sollicite le `Poste de pesée` (appel synchrone sur Ethernet), qui interroge `B1` en **`Modbus RTU` sur bus `RS485`** et retourne la **tare** (masse de la caisse vide + BL imprimé). Le `Serveur de production` enregistre cette tare, calcule la **masse attendue** après passage en `MA2` (`tare + ∑ masseUnitaire × quantité`) et ordonne à l'`API` de maintenir **`A2`** tout droit afin de contourner `MA1`.
4. **Phase 4 — Détection `LCB4`, entrée en `MA2` et enfilage Superviseur (messages 19 à 22)** :
   - *Point clé d'exactitude (Annexe 1 p. 8)* : entre `A2` et `LCB4`, la caisse longe le tronc principal devant **`LCB3` / `B2`** **sans subir de pesée**, car `B2` sert uniquement à contrôler le poids des caisses sortant de `MA1`.
   - Détectée sur **`LCB4`** par l'`API`, la caisse est dirigée tout droit devant **`A3`** (qui ne dévie pas vers `A7`/MSA) puis déviée par **`A4`** vers le quai d'attente de **`MA2`**.
   - Simultanément, le `Serveur de production` transmet au **`Superviseur (MA2)`** la sous-commande des médicaments automatisés ; celui-ci l'ajoute dans la **`FileDeCommande`** de `MA2`, point de départ exact de l'étude bas niveau **`5-9`**.

---

## 5-5) Affinage final du diagramme de classes (retour des séquences & fusion V3)

Conformément à la méthode présentée dans `R303_UML9.pdf` (section 5, p. 20–25 : *« Mise au point du diagramme de classe par le diagramme de séquence »*), la construction du diagramme de séquence `5-8` et la **fusion optimale des propositions Nathan (V2) + Clément** aboutissent à la **V3 finale** (`26` classes + `4` énumérations, `0` redondance, `0` classe isolée, `0` chevauchement ni traversée de boîte).

### Comparatif et synthèse de la fusion V3

| Aspect UML | Notre V2 *(Séance 3)* | Proposition Clément | Fusion V3 finale *(20/20)* |
| --- | --- | --- | --- |
| **Périmètre des classes** | `24` classes (copie exacte de `5-3`) | `26` classes (`+Document`, `+GestionProduction`) + `3` énums | **`26` classes + `4` énums** : passage justifié des 24 objets d'analyse (`5-3`) à la conception (`Document` factorise les impressions, `GestionProduction` porte l'orchestration du Serveur de production). |
| **Factorisation documentaire** | 3 classes séparées (`TicketAdresse`, `Facture`, `BonDeLivraison`) | Classe abstraite `«abstract» Document` (`#numero`, `#dateEdition`, `formaterImpression()`) + généralisation des 3 documents + `Imprimante ..> Document` | **`Document` conservée** avec composition **bidirectionnelle** `Commande (1) ◆◀──▶ Document (0..3)` (`-commande`), permettant à `Facture.calculerMontant()` et `BonDeLivraison.formaterImpression()` d'accéder aux `LigneCommande` sans redondance. |
| **Énumérations UML (`R201_UML3` p. 20)** | `String` pour `typeCommande`, `typeConditionnement`, `etat` | `TypeCommande`, `TypeConditionnement`, `EtatCaisse` (mais `-etat: String` resté sur `Commande`) | **`4` énumérations** (`+EtatCommande`) : aucun statut ni type codé en `String` magique. |
| **Chronologie `Commande` / `Itineraire` / `Caisse`** | `Commande ◆─▶ Itineraire` + `Commande ◀─▶ Caisse` (car `Itineraire` créé en étape 5 avant la `Caisse` en étape 7) | Dépendance `Itineraire ..> Commande` + `Caisse ──▶ Itineraire` | **Chronologie exacte de `5-8`** : `Commande (1) ◆── -itineraire (0..1) ──▶ Itineraire`, `Commande (0..1) ◀──▶ Caisse (0..1)`, et `Caisse (0..1) ──▶ Itineraire (0..1)`. |
| **Sémantique fine des liens (`R201_UML3`/`5`)** | Compositions et associations simples | Agrégations `◇` (`RapportProduction ◇─▶ Commande`, `Caisse ◇─▶ BL`, `PosteSemiAuto ◇─▶ équipements`) + dépendances `..>` (`Imprimante ..> Document`, `PosteSemiAuto ..> Caisse`) | **Distinction complète** `◆` / `◇` / `..>` reprise + ajout de `GestionProduction ── -magasins (3) ──▶ Magasin` pour vérifier `estDisponible()`. |
| **Suppression des dernières redondances** | `TicketAdresse` portait `nomDestinataire`/`adresse` ; `EtapeItineraire` portait `numLCB`/`cmdAiguillage` | `TicketAdresse` passe par `-destinataire: Pharmacie` ; `EtapeItineraire` utilise `-positionAiguillage: int` et `-lcb` / `-aiguillage` | **Zéro redondance** sur toute la fiche de classes. |
| **Méthodes issues de `5-8`** | `13` opérations ajoutées sur 7 classes | `6` méthodes sur `GestionProduction`, `getPrixUnitaire()` sur `Medicament` | **Toutes les opérations réunies** (`Commande`, `Medicament.getCodeGeo()`, `Facture.calculerMontant()`, `Caisse`, `Itineraire.getEtapeParLCB()`, `EtapeItineraire`, `PosteSemiAuto.signalerFinPreparation()`, `Magasin.estDisponible()`, `FileDeCommande.ajouterCommande()`). |
| **Sous-modèle p. 7 (`5-9`)** | Intact (`20`/`200`) | Intact (`20`/`200`) | **100 % intact** (`Magasin`, `Tas`, `TapisRoulant`, `FileDeCommande`, `Codeur` prêts pour la Séance 4). |

### Aperçu schématique V3 finale (Mermaid)

```mermaid
classDiagram
    direction TB

    class TypeCommande {
        <<enumeration>>
        URGENTE
        MANUELLE
        RECURRENTE
        AUTOMATIQUE
    }

    class TypeConditionnement {
        <<enumeration>>
        MAGASIN_AUTO
        SEMI_AUTO
        MANUEL
    }

    class EtatCaisse {
        <<enumeration>>
        VIDE
        EN_PREPARATION
        EN_CONTROLE
        EN_ERREUR
        PRETE
        LIVREE
    }

    class EtatCommande {
        <<enumeration>>
        EN_ATTENTE
        EN_PREPARATION
        EN_COURS
        EN_ERREUR
        TERMINEE
    }

    class IHM {
        -typeInterface: String
        +saisirCommande(p: Pharmacie, t: TypeCommande): Commande
        +programmerRecurrente(p: Pharmacie): Commande
        +afficherMessage(msg: String): void
    }

    class Pharmacie {
        -idPharmacie: int
        -nom: String
        -adresse: String
        -telephone: String
        +getNom(): String
        +getAdresse(): String
    }

    class Commande {
        -numCommande: int
        -dateCommande: Date
        -priorite: int
        +Commande(num: int, t: TypeCommande)
        +ajouterLigne(m: Medicament, qte: int): void
        +calculerMasseTotale(): double
        +calculerMontantTotal(): double
        +estUrgente(): boolean
        +genererBL(): BonDeLivraison
        +associerCaisse(c: Caisse): void
        +extraireLignesAuto(): LigneCommande[]
        +setEtat(e: EtatCommande): void
    }

    class LigneCommande {
        -quantiteDemandee: int
        -quantitePreparee: int
        +LigneCommande(m: Medicament, q: int)
        +calculerSousTotal(): double
        +calculerMasse(): double
        +estComplete(): boolean
    }

    class Medicament {
        -codeCIP: String
        -designation: String
        -codeGeo: String
        -masseUnitaire: double
        -prixUnitaire: double
        +getCodeCIP(): String
        +getMasseUnitaire(): double
        +getPrixUnitaire(): double
        +estEnMagasinAuto(): boolean
        +getCodeGeo(): String
    }

    class RapportProduction {
        -idRapport: int
        -dateGeneration: Date
        -nbCommandesTraitees: int
        -nbErreurs: int
        +generer(): void
        +sauvegarderNFS(chemin: String): boolean
    }

    class Document {
        <<abstract>>
        #numero: int
        #dateEdition: Date
        +Document(num: int)
        +formaterImpression()* String
    }

    class TicketAdresse {
        +TicketAdresse(num: int, p: Pharmacie)
        +formaterImpression(): String
    }

    class Facture {
        -montantTotal: double
        +Facture(num: int, c: Commande)
        +calculerMontant(): double
        +formaterImpression(): String
    }

    class BonDeLivraison {
        +BonDeLivraison(num: int, c: Commande)
        +formaterImpression(): String
    }

    class Imprimante {
        -idImprimante: int
        -poste: String
        +imprimer(doc: Document): boolean
    }

    class GestionProduction {
        -enService: boolean
        +lancerCycle(c: Commande): void
        +traiterPassageLCB(idLCB: int, cb: String): void
        +controlerPesee(c: Caisse, idBal: int): boolean
        +orienterCaisse(c: Caisse, e: EtapeItineraire): void
        +transmettreMA(c: Commande, f: FileDeCommande): void
        +finaliserCommande(c: Caisse): void
    }

    class Caisse {
        -codeBarre: String
        -tare: double
        -masseCourante: double
        -masseAttendue: double
        -nbPassagesMSA: int
        +Caisse(cb: String)
        +tarer(masse: double): void
        +verifierPoids(masse: double): boolean
        +incrementerPassagesMSA(): int
        +getCodeBarre(): String
        +setMasseAttendue(masse: double): void
        +setEtat(e: EtatCaisse): void
    }

    class Itineraire {
        -idItineraire: int
        -etapeCourante: int
        +Itineraire(c: Commande)
        +calculer(c: Commande): void
        +getEtapeSuivante(): EtapeItineraire
        +sauvegarderNFS(chemin: String): boolean
        +getEtapeParLCB(numLCB: int): EtapeItineraire
    }

    class EtapeItineraire {
        -numPos: int
        -positionConv: int
        -positionAiguillage: int
        -poidsPrevu: double
        +EtapeItineraire(pos: int, poids: double)
        +getPoidsPrevu(): double
        +getPositionAiguillage(): int
        +necessitePesee(): boolean
    }

    class PosteSemiAuto {
        -idMSA: int
        -disponible: boolean
        +estDisponible(): boolean
        +signalerFinPreparation(c: Caisse): void
    }

    class LecteurCodeBarre {
        -idLCB: int
        -emplacement: String
        +lireCodeBarre(): String
    }

    class Balance {
        -idBalance: int
        -adresseModbus: int
        -dernierPoids: double
        +peser(): double
    }

    class Aiguillage {
        -idAiguillage: int
        -position: int
        +orienter(pos: int): void
        +getPosition(): int
    }

    class Convoyeur {
        -idConvoyeur: int
        -type: String
        -etatMarche: boolean
        +demarrer(): void
        +arreter(): void
        +debrayer(): void
    }

    class Magasin {
        -idMagasin: int
        -disponible: boolean
        +lireCode(code: int): String
        +ejecterMedicament(pos: int, nb: int): int
        +estDisponible(): boolean
    }

    class Ejecteur {
        -numero: int
        -stockGoulotte: int
        -etatCellulePhoto: boolean
        +ejecter(nb: int): int
        +verifierChute(): boolean
    }

    class Tas {
        -positionCourante: int
        -etat: int
        -codeCIP: String[20]
        -quantiteAMettre: int[20]
        +Tas(code: String[200], nb: int[200])
        +majPosition(): int
    }

    class TapisRoulant {
        +TapisRoulant()
        +CreerTas()
        +GererCommandes()
    }

    class FileDeCommande {
        +lireNombre(): int
        +lireCommandeSuivante(): json
        +ajouterCommande(cmd: Commande): void
    }

    class Codeur {
        -delai: int
        +Codeur(valeur: int)
        +attendreSynchro()
    }

    IHM --> "*" Pharmacie : -pharmacies
    IHM --> "*" Commande : -commandes
    Commande "*" --> "1" Pharmacie : -client
    Commande "*" --> "1" TypeCommande : -typeCommande
    Commande "*" --> "1" EtatCommande : -etat
    Commande "1" *-- "1..*" LigneCommande : -lignes
    LigneCommande "*" --> "1" Medicament : -medicament
    Medicament "*" --> "1" TypeConditionnement : -typeConditionnement
    RapportProduction "*" o-- "*" Commande : -commandes

    Commande "1" *-- "0..3" Document : -commande / -documents
    Document <|-- TicketAdresse
    Document <|-- Facture
    Document <|-- BonDeLivraison
    TicketAdresse "*" --> "1" Pharmacie : -destinataire
    Imprimante ..> Document

    Commande "0..1" <--> "0..1" Caisse : -commande / -caisse
    Commande "1" *-- "0..1" Itineraire : -itineraire
    Caisse "1" o-- "0..1" BonDeLivraison : -bl
    Caisse "*" --> "1" EtatCaisse : -etat
    Caisse "0..1" --> "0..1" Itineraire : -itineraire
    Itineraire "1" *-- "1..*" EtapeItineraire : -etapes

    GestionProduction o-- "*" Commande : -commandes
    GestionProduction o-- "*" RapportProduction : -rapports
    GestionProduction --> "3" Imprimante : -imprimantes
    GestionProduction --> "3" FileDeCommande : -filesMA
    GestionProduction --> "3" Magasin : -magasins
    GestionProduction o-- "*" Caisse : -caisses
    GestionProduction --> "8" PosteSemiAuto : -postesMSA

    EtapeItineraire "*" --> "0..1" LecteurCodeBarre : -lcb
    EtapeItineraire "*" --> "0..1" Balance : -balance
    EtapeItineraire "*" --> "1" Convoyeur : -convoyeur
    EtapeItineraire "*" --> "0..1" Aiguillage : -aiguillage

    PosteSemiAuto "0..1" o-- "1" LecteurCodeBarre : -lcb
    PosteSemiAuto "0..1" o-- "1" Balance : -balance
    PosteSemiAuto "0..1" o-- "1" Convoyeur : -convoyeurParallele
    PosteSemiAuto ..> Caisse

    Magasin "1" *-- "40" Ejecteur : -ejecteurs
    Ejecteur "*" --> "0..1" Medicament : -medicament
    Tas "*" --> "1" Magasin : -magasin
    TapisRoulant "1" *-- "*" Tas : -tas[]
    TapisRoulant "1" *-- "1" Codeur : -codeur
    TapisRoulant --> "1" FileDeCommande : -file
```
