# R3.03 Analyse — Projet Atelier de conditionnement de médicaments

## Séance 3 : Diagramme de séquence haut niveau et affinage final du diagramme de classes

- **Équipe** : Nathan Chaignon, Clément Bazin, Paul Maillard (`NUM = TD1` · `GP = 1C`)
- **Fichier StarUML associé** : [`uml/atelier_conditionnement.mdj`](../uml/atelier_conditionnement.mdj)
- **Références** : Dossier Technique *Atelier de conditionnement de médicaments* (E. Porcq, V2.4), Annexe 1 (p. 8), `itineraire.ods`, cours `R303_UML8.pdf` et `R303_UML9.pdf`

---

## 5-8) Diagramme de séquence de haut niveau commenté — Cycle départ vers `MA2`

Le diagramme de séquence complet (7 lignes de vie, 21 messages, 4 notes de phase) se trouve dans [`uml/atelier_conditionnement.mdj`](../uml/atelier_conditionnement.mdj) (modèle **`4) Séquence haut niveau`** → **`Séquence haut niveau - Cycle départ vers MA2`**).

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

    Note right of superviseur: Phase 1 — Réception & scrutation BDD (1–6)
    pharmacien-)srvGestion: Saisir et valider commande (Web HTTPS)
    activate srvGestion
    srvGestion->>srvGestion: Enregistrer dans ACM_Commande
    deactivate srvGestion

    srvProd->>srvGestion: Interroger ACM_Commande (commande en attente ?)
    activate srvGestion
    srvGestion-->>srvProd: Commande à traiter (liste CIP, quantités)
    deactivate srvGestion

    srvProd->>srvGestion: Lire fiches médicaments (ACM_MedicamentAtelier)
    activate srvGestion
    srvGestion-->>srvProd: Infos produits (codes géo., masses, prix)
    deactivate srvGestion

    Note right of superviseur: Phase 2 — BL, itinéraire NFS & lancement (7–11)
    srvProd->>srvProd: Créer BL et calculer itinéraire vers MA2
    srvProd-)srvGestion: Stocker itinéraire (volume NFS)
    srvProd-)posteLCT: Préparer nouvelle commande + transmettre BL
    activate posteLCT
    posteLCT->>posteLCT: Acheminer caisse vide, lire LCB1, imprimer et déposer BL
    posteLCT-)srvProd: Associer code-barre caisse (LCB1) à la commande
    deactivate posteLCT

    Note right of superviseur: Phase 3 — Convoyage LCB2/A1 & tarage B1 (12–16)
    api-)srvProd: Détection caisse sur LCB2 (code-barre)
    srvProd-)api: Orienter A1 vers branche MA (pos. 1)
    srvProd->>postePesee: Demander tarage caisse sur balance B1
    activate postePesee
    postePesee-->>srvProd: Tare mesurée (caisse vide + BL, via RS485/Modbus)
    deactivate postePesee
    srvProd->>srvProd: Enregistrer tare et calculer masse attendue

    Note right of superviseur: Phase 4 — Contournement MA1 & entrée MA2 (17–21)
    srvProd-)api: Maintenir A2 tout droit (contournement MA1)
    api-)srvProd: Détection caisse sur LCB4 (code-barre)
    srvProd-)api: Maintenir A3 tout droit et orienter A4 vers MA2
    srvProd-)superviseur: Transmettre sous-commande MA2 (liste médicaments auto)
    activate superviseur
    superviseur->>superviseur: Enfiler dans FileDeCommande (MA2) pour constituer le tas
    deactivate superviseur
```

### Commentaire détaillé par phase

1. **Phase 1 — Réception et scrutation en base de données (messages 1 à 6)** :
   - Le `Pharmacien` saisit et valide sa commande sur l'application Web (`HTTPS`). Le `Serveur de gestion` l'enregistre dans `ACM_Commande` (message asynchrone côté acteur, conformément au cours `R303_UML8.pdf` p. 24).
   - Le `Serveur de production` interroge `ACM_Commande` (requêtes `SQL` sur le LAN virtualisé), récupère la commande à traiter, puis consulte `ACM_MedicamentAtelier` pour obtenir les codes géographiques, les masses unitaires et les prix unitaires de chaque référence.
2. **Phase 2 — Préparation du BL, calcul de l'itinéraire et lancement en caisse (messages 7 à 11)** :
   - Le `Serveur de production` construit le `BonDeLivraison` (BL) et calcule l'itinéraire complet vers `MA2` (le magasin le plus adapté / disponible), puis sauvegarde cet itinéraire sur le volume `NFS` du `Serveur de gestion`.
   - Il envoie ensuite au `Poste de lancement` l'ordre de préparation accompagné du BL. Le poste `LCT` commande l'acheminement d'une caisse vide, lit son code-barre unique sur **`LCB1`** (le seul lecteur raccordé directement au poste `LCT`, hors `API`), imprime le BL, le dépose dans la caisse et remonte l'association `(caisse, commande)` au `Serveur de production`.
3. **Phase 3 — Entrée sur la branche magasins et tarage en `B1` (messages 12 à 16)** :
   - La caisse quitte `LCT` et atteint **`LCB2`** sur le convoyeur principal. L'`API` remonte le code-barre lu au `Serveur de production`, qui lui ordonne d'orienter l'aiguillage **`A1`** en position 1 (vers la branche des magasins automatiques).
   - La caisse passe sur la balance **`B1`**. Le `Serveur de production` sollicite le `Poste de pesée` (Ethernet), qui interroge `B1` en **`Modbus RTU` sur bus `RS485`** et retourne la **tare** (masse de la caisse vide + BL imprimé). Le `Serveur de production` enregistre cette tare et calcule la **masse attendue** après passage en `MA2` (`tare + ∑ masseUnitaire × quantité`).
4. **Phase 4 — Contournement de `MA1` et mise en attente devant `MA2` (messages 17 à 21)** :
   - L'aiguillage **`A2`** est maintenu tout droit afin que la caisse contourne `MA1`.
   - *Point clé d'exactitude (Annexe 1 p. 8)* : entre `A2` et `LCB4`, la caisse longe le tronc principal devant **`LCB3` / `B2`** **sans subir de pesée**, car `B2` sert uniquement à contrôler le poids des caisses sortant de `MA1`.
   - Détectée sur **`LCB4`** par l'`API`, la caisse est dirigée tout droit devant **`A3`** (qui ne dévie pas vers `A7`/MSA) puis déviée par **`A4`** vers le quai d'attente de **`MA2`**.
   - Simultanément, le `Serveur de production` transmet au **`Superviseur (MA2)`** la sous-commande des médicaments automatisés ; celui-ci l'ajoute dans la **`FileDeCommande`** de `MA2`, point de départ exact de l'étude bas niveau **`5-9`**.

---

## 5-5) Affinage final du diagramme de classes (retour des séquences)

Conformément à la méthode présentée dans `R303_UML9.pdf` (section 5, p. 20–25 : *« Mise au point du diagramme de classe par le diagramme de séquence »*), la construction du diagramme de séquence `5-8` permet de **valider, compléter et corriger** la V1 du diagramme de classes issue de la Séance 2.

### Évolutions V1 → V2 finale justifiées par le scénario `5-8`

#### 1. Ajouts d'opérations métier (+13 opérations sur 7 classes)

| Classe | Opération ajoutée | Justification par les messages de `5-8` |
| --- | --- | --- |
| `Commande` | `+genererBL(): BonDeLivraison` | Matérialise la création du BL par le serveur de production (message 7). |
| `Commande` | `+associerCaisse(c: Caisse): void` | Enregistre le couplage entre la commande et la caisse identifiée sur `LCB1` (message 11). |
| `Commande` | `+extraireLignesAuto(): LigneCommande[]` | Filtre les lignes dont `Medicament.estEnMagasinAuto()` est vrai pour les transmettre à `MA2` (message 20). |
| `Commande` | `+setEtat(etat: String): void` | Fait évoluer le cycle de vie (`EnAttente` → `EnCours` → `EnMA2`, messages 3, 11, 20). |
| `Medicament` | `+getCodeGeo(): String` | Expose l'emplacement en atelier issu de `ACM_MedicamentAtelier` pour le BL et l'itinéraire (messages 5–7). |
| `Medicament` | `+getPrixUnitaire(): double` | Fournit le prix unitaire requis dans le BL (§3.1 étape 4) et pour la future facturation (message 6). |
| `Caisse` | `+getCodeBarre(): String` | Permet l'identification lors des lectures `LCB1`, `LCB2`, `LCB4` (messages 10, 12, 18). |
| `Caisse` | `+setMasseAttendue(masse: double): void` | Stocke la masse cible calculée juste après le tarage en `B1` (`tare + masse produits`, message 16). |
| `Itineraire` | `+getEtapeParLCB(numLCB: int): EtapeItineraire` | Retrouve instantanément l'étape correspondant à un lecteur donné (`LCB2`, `LCB4`) lors des remontées `API` (messages 12, 18). |
| `EtapeItineraire` | `+getCmdAiguillage(): String` | Retourne la commande à transmettre à l'`API` pour `A1`, `A2`, `A3`, `A4` (messages 13, 17, 19). |
| `EtapeItineraire` | `+necessitePesee(): boolean` | Indique si une balance doit être sollicitée à cette étape (`B1` oui, passage devant `B2` non ; messages 14, 17). |
| `Magasin` | `+estDisponible(): boolean` | Permet de sélectionner `MA2` lors du calcul d'itinéraire en fonction de sa disponibilité (message 7). |
| `FileDeCommande` | `+ajouterCommande(cmd: Commande): void` | Permet au `Superviseur` d'enfiler la sous-commande reçue (messages 20–21), en amont de `lireNombre()` / `lireCommandeSuivante()` de `5-9`. |

#### 2. Affinages structurels d'associations (+2 ajustements, +1 composition)

L'analyse chronologique de `5-8` (messages 7–11) met en évidence un défaut de la V1 :

1. **Création de l'`Itineraire` avant la `Caisse`** : l'itinéraire est calculé et stocké sur `NFS` à l'étape 5 (message 7–8), **avant** que le poste `LCT` n'associe une caisse physique à la commande à l'étape 7 (message 11). En V1, `Caisse` portait une composition (`◆`) vers `Itineraire` (`0..1`), ce qui était sémantiquement trop fort puisque l'itinéraire existe déjà avant la caisse.
   - **Correction** : ajout de la composition **`Commande (1)` ◆──`-itineraire (0..1)`──▶ `Itineraire`**, et assouplissement de `Caisse (0..1)` ──`-itineraire (0..1)`──▶ `Itineraire` en simple association navigable.
2. **Navigation depuis une `Caisse` détectée vers sa `Commande`** : lorsqu'un lecteur `LCB2` ou `LCB4` identifie une caisse (messages 12, 18), le serveur de production doit retrouver la `Commande` associée (pour extraire ses lignes ou mettre à jour son état).
   - **Correction** : passage de l'association `Commande ── Caisse` en **bidirectionnelle** avec le rôle privé `-commande (0..1)` côté `Commande`.

> **Intégrité du sous-modèle imposé p. 7** : toutes les classes, attributs, méthodes, types, multiplicités (`codeCIP: String[20]`, `quantiteAMettre: int[20]`, `Tas(code: String[200], nb: int[200])`), compositions et navigabilités du bloc `Magasin` – `Tas` – `TapisRoulant` – `FileDeCommande` – `Codeur` restent **100 % conformes** au dossier technique p. 7 en vue de la question `5-9`. Les ajouts sur `Magasin` et `FileDeCommande` sont strictement additifs.

### Aperçu schématique V2 finale (Mermaid)

```mermaid
classDiagram
    direction TB

    class Pharmacie {
        -idPharmacie: int
        -nom: String
        -adresse: String
        -telephone: String
        +getAdresse(): String
    }

    class Commande {
        -numCommande: int
        -dateCommande: Date
        -typeCommande: String
        -priorite: int
        -etat: String
        +Commande(num: int, type: String)
        +ajouterLigne(med: Medicament, qte: int): void
        +calculerMasseTotale(): double
        +estUrgente(): boolean
        +genererBL(): BonDeLivraison
        +associerCaisse(c: Caisse): void
        +extraireLignesAuto(): LigneCommande[]
        +setEtat(etat: String): void
    }

    class LigneCommande {
        -quantiteDemandee: int
        -quantitePreparee: int
        +LigneCommande(med: Medicament, qte: int)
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
        -typeConditionnement: String
        +getCodeCIP(): String
        +getMasseUnitaire(): double
        +estEnMagasinAuto(): boolean
        +getCodeGeo(): String
        +getPrixUnitaire(): double
    }

    class IHM {
        -typeInterface: String
        +saisirCommande(pharm: Pharmacie): Commande
        +programmerRecurrente(pharm: Pharmacie): Commande
        +afficherMessage(msg: String): void
    }

    class RapportProduction {
        -idRapport: int
        -dateGeneration: Date
        -nbCommandesTraitees: int
        -nbErreurs: int
        +generer(): void
        +sauvegarderNFS(chemin: String): boolean
    }

    class BonDeLivraison {
        -numeroBL: int
        -dateEdition: Date
        +BonDeLivraison(cmd: Commande)
        +formaterImpression(): String
    }

    class Facture {
        -numeroFacture: int
        -dateFacture: Date
        -montantTotal: double
        +Facture(cmd: Commande)
        +calculerMontant(): double
    }

    class TicketAdresse {
        -nomDestinataire: String
        -adresseLivraison: String
        +TicketAdresse(pharm: Pharmacie)
    }

    class Caisse {
        -codeBarre: String
        -tare: double
        -masseCourante: double
        -masseAttendue: double
        -nbPassagesMSA: int
        -etat: String
        +Caisse(codeBarre: String)
        +tarer(masse: double): void
        +verifierPoids(masseMesuree: double): boolean
        +incrementerPassagesMSA(): int
        +getCodeBarre(): String
        +setMasseAttendue(masse: double): void
    }

    class Itineraire {
        -idItineraire: int
        -etapeCourante: int
        +Itineraire(cmd: Commande)
        +calculer(): void
        +getEtapeSuivante(): EtapeItineraire
        +sauvegarderNFS(chemin: String): boolean
        +getEtapeParLCB(numLCB: int): EtapeItineraire
    }

    class EtapeItineraire {
        -numPos: int
        -positionConv: int
        -numLCB: int
        -cmdAiguillage: String
        -poidsPrevu: double
        +EtapeItineraire(pos: int, conv: int, lcb: int, aig: String, poids: double)
        +getPoidsPrevu(): double
        +getCmdAiguillage(): String
        +necessitePesee(): boolean
    }

    class Imprimante {
        -idImprimante: int
        -poste: String
        +imprimer(contenu: String): boolean
    }

    class PosteSemiAuto {
        -idMSA: int
        -disponible: boolean
        +estDisponible(): boolean
        +signalerFinPreparation(caisse: Caisse): void
    }

    class LecteurCodeBarre {
        -idLCB: int
        -emplacement: String
        +lireCodeBarre(): String
    }

    class Aiguillage {
        -idAiguillage: int
        -position: int
        +orienter(position: int): void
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

    class Balance {
        -idBalance: int
        -adresseModbus: int
        -dernierPoids: double
        +peser(): double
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
    Commande "1" *-- "1..*" LigneCommande : -lignes
    LigneCommande "*" --> "1" Medicament : -medicament
    RapportProduction "*" --> "*" Commande : -commandes

    TicketAdresse "*" --> "1" Pharmacie : -destinataire
    Commande "1" --> "0..1" TicketAdresse : -ticket
    Commande "1" --> "0..1" Facture : -facture
    Commande "1" --> "0..1" BonDeLivraison : -bl
    Commande "0..1" <--> "0..1" Caisse : -commande / -caisse
    Commande "1" *-- "0..1" Itineraire : -itineraire

    Caisse "1" --> "0..1" BonDeLivraison : -bl
    Caisse "0..1" --> "0..1" Itineraire : -itineraire
    Itineraire "1" *-- "1..*" EtapeItineraire : -etapes

    TicketAdresse "*" --> "1" Imprimante : -imprimante
    Facture "*" --> "1" Imprimante : -imprimante
    BonDeLivraison "*" --> "1" Imprimante : -imprimante

    EtapeItineraire "*" --> "0..1" LecteurCodeBarre : -lcb
    EtapeItineraire "*" --> "0..1" Balance : -balance
    EtapeItineraire "*" --> "0..1" Aiguillage : -aiguillage
    EtapeItineraire "*" --> "1" Convoyeur : -convoyeur

    PosteSemiAuto "*" --> "1" LecteurCodeBarre : -lcb
    PosteSemiAuto "*" --> "1" Balance : -balance
    PosteSemiAuto "*" --> "1" Convoyeur : -convoyeurParallele

    Magasin "1" *-- "40" Ejecteur : -ejecteurs
    Ejecteur "*" --> "0..1" Medicament : -medicament
    Tas "*" --> "1" Magasin : -magasin
    TapisRoulant "1" *-- "*" Tas : -tas[]
    TapisRoulant "1" *-- "1" Codeur : -codeur
    TapisRoulant --> "1" FileDeCommande : -file
    FileDeCommande --> "*" Commande : -commandesEnAttente
```
