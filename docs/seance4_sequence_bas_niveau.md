# R3.03 Analyse — Projet Atelier de conditionnement de médicaments

## Séance 4 : Diagramme de séquence de bas niveau (5-9)

- **Équipe** : Nathan Chaignon, Clément Bazin, Paul Maillard (`NUM = TD1` · `GP = 1C`)
- **Fichier StarUML associé** : [`uml/atelier_conditionnement.mdj`](../uml/atelier_conditionnement.mdj) *(modèle **`5) Séquence bas niveau`** → **`Séquence bas niveau - Magasin automatique (2 impulsions)`**)*
- **Références** : Dossier Technique *Atelier de conditionnement de médicaments* (E. Porcq, V2.4, p. 6–7), diaporama `tapis.pps` (slides 67–82), cours `R303_UML8.pdf` et `R303_UML9.pdf`

---

## 5-9) Diagramme de séquence de conception sur les 2 prochaines impulsions du codeur

### 1. Contexte initial et cartographie des 20 éjecteurs

Au début de l'étude, la méthode principale `GererCommandes()` de `tapis: TapisRoulant` est **déjà lancée**, deux tas progressent sur le tapis et deux commandes attendent dans `file: FileDeCommande` :

- **`tas[0]`** : en **position 9**, il lui reste **1 médicament `J`** à prendre.
- **`tas[1]`** : en **position 3**, il lui reste **4 médicaments `E`** à prendre.
- **`tas[2]`** *(en attente dans `file`)* : **4 médicaments `A`, 1 médicament `C`, 1 médicament `G`**.
- **`tas[3]`** *(en attente dans `file`)* : **1 médicament `K`, 1 médicament `N`**.

Pour chaque position $p \in \{1..10\}$, la numérotation des éjecteurs est imposée par les formules :
- $\text{num\_gauche} = 2 \times p - 1$
- $\text{num\_droite} = 2 \times p$

| Pos. tapis | Éjecteur gauche (`2p − 1`) | Médicament G | Stock init. G → fin BIP 2 | Éjecteur droite (`2p`) | Médicament D | Stock init. D → fin BIP 2 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 1 | `T` | 10 → 10 | 2 | `A` | 41 → **38** *(−3 `A` pour `tas[2]` à BIP 1)* |
| **2** | 3 | `S` | 52 → 52 | 4 | `A` | 98 → **97** *(−1 `A` pour `tas[2]` à BIP 2)* |
| **3** | 5 | `R` | 32 → 32 | 6 | `C` | 2 → 2 |
| **4** | 7 | `Q` | 85 → 85 | 8 | `E` | 2 → **0** *(−2 `E` pour `tas[1]` à BIP 1, rupture)* |
| **5** | 9 | `P` | 0 → 0 | 10 | `C` | 98 → 98 |
| **6** | 11 | `O` | 35 → 35 | 12 | `F` | 4 → 4 |
| **7** | 13 | `N` | 30 → 30 | 14 | `A` | 108 → 108 |
| **8** | 15 | `I` | 104 → 104 | 16 | `H` | 12 → 12 |
| **9** | 17 | `L` | 25 → 25 | 18 | `I` | 89 → 89 |
| **10** | 19 | `K` | 41 → 41 | 20 | `J` | 89 → **88** *(−1 `J` pour `tas[0]` à BIP 1)* |

---

### 2. Contraintes de modélisation et règles UML respectées

1. **Aucun fragment combiné (`pas de fragment`)** : le scénario exact est déroulé linéairement sur les **2 prochaines impulsions** du codeur.
2. **Utilisation stricte du sous-modèle imposé p. 7** *(directement référencé depuis `3) Diagramme de classes` dans le `.mdj`)* :
   - `Codeur` : `attendreSynchro()`
   - `FileDeCommande` : `lireNombre(): int`, `lireCommandeSuivante(): json`
   - `TapisRoulant` : `CreerTas()`, `GererCommandes()`
   - `Tas` : `Tas(code: String[200], nb: int[200])`, `majPosition(): int`
   - `Magasin` : `lireCode(code: int): String`, `ejecterMedicament(pos: int, nb: int): int`
3. **Respect strict des associations** (`R303_UML8.pdf` p. 21, Erreur 3 évitée) : `TapisRoulant` n'est associée qu'à `Codeur`, `FileDeCommande` et `Tas`. Elle ne communique **jamais** directement avec `Magasin` : c'est chaque instance de `Tas`, au cours de `majPosition()`, qui interroge `Magasin.lireCode(...)` puis déclenche `Magasin.ejecterMedicament(...)`.
4. **Imbrication synchrone rigoureuse** (`R303_UML8.pdf` p. 17–25) :
   - `1 : GererCommandes()` reste actif pendant toute la durée du scénario.
   - `12 : CreerTas()` ouvre une bande d'activité imbriquée (dédoublée à droite sur `tapis`) qui englobe la lecture dans `file`, la création `«create»` de `tas[2]`, puis son avancée en position 1 (`16 : 1 = majPosition()`).
   - Conformément au cours (`R303_UML8.pdf` p. 20), la création de `tas[2]` est suivie d'un appel interne récursif au constructeur `15 : Tas(["A","C","G"], [4,1,1])`.
5. **Paramètres d'entrée et valeurs de retour explicites** : notation de *scénario précis* (`R303_UML8.pdf` p. 22) sur toutes les méthodes ayant des paramètres ou un type de retour (`10 = majPosition()`, `"J" = lireCode(20)`, `2 = ejecterMedicament(8, 3)`…).
6. **Contraintes métier de l'atelier** :
   - **Maximum 3 boîtes éjectées de suite** par éjecteur (le tapis ne s'arrêtant pas).
   - **Écart minimum de 2 positions** entre deux tas : un nouveau tas n'est créé que si une commande attend dans `file` **et** si le dernier tas créé se trouve au moins à la **position 4**.

---

### 3. Aperçu schématique (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant codeur as codeur: Codeur
    participant file as file: FileDeCommande
    participant tapis as tapis: TapisRoulant
    participant tas0 as tas[0]: Tas
    participant tas1 as tas[1]: Tas
    participant tas2 as tas[2]: Tas
    participant magasin as magasin: Magasin

    Note over tapis: État initial : tas[0] en pos. 9 (reste 1 J), tas[1] en pos. 3 (reste 4 E), file = 2 cmd
    tapis->>tapis: GererCommandes()
    activate tapis

    Note over codeur,magasin: Impulsion 1 (BIP 1)
    tapis->>codeur: attendreSynchro()
    activate codeur
    deactivate codeur

    tapis->>tas0: 10 = majPosition()
    activate tas0
    tas0->>magasin: "K" = lireCode(19)
    activate magasin
    deactivate magasin
    tas0->>magasin: "J" = lireCode(20)
    activate magasin
    deactivate magasin
    tas0->>magasin: 1 = ejecterMedicament(20, 1)
    activate magasin
    deactivate magasin
    deactivate tas0

    tapis->>tas1: 4 = majPosition()
    activate tas1
    tas1->>magasin: "Q" = lireCode(7)
    activate magasin
    deactivate magasin
    tas1->>magasin: "E" = lireCode(8)
    activate magasin
    deactivate magasin
    tas1->>magasin: 2 = ejecterMedicament(8, 3)
    activate magasin
    deactivate magasin
    deactivate tas1

    tapis->>file: 2 = lireNombre()
    activate file
    deactivate file

    tapis->>tapis: CreerTas()
    activate tapis
    tapis->>file: {"A":4,"C":1,"G":1} = lireCommandeSuivante()
    activate file
    deactivate file
    tapis-->>tas2: «create» (["A","C","G"], [4,1,1])
    tas2->>tas2: Tas(["A","C","G"], [4,1,1])
    activate tas2
    deactivate tas2

    tapis->>tas2: 1 = majPosition()
    activate tas2
    tas2->>magasin: "T" = lireCode(1)
    activate magasin
    deactivate magasin
    tas2->>magasin: "A" = lireCode(2)
    activate magasin
    deactivate magasin
    tas2->>magasin: 3 = ejecterMedicament(2, 3)
    activate magasin
    deactivate magasin
    deactivate tas2
    deactivate tapis

    Note over codeur,magasin: Impulsion 2 (BIP 2)
    tapis->>codeur: attendreSynchro()
    activate codeur
    deactivate codeur

    tapis->>tas0: 11 = majPosition()
    activate tas0
    deactivate tas0
    tapis->>tas0: «destroy»
    destroy tas0

    tapis->>tas1: 5 = majPosition()
    activate tas1
    tas1->>magasin: "P" = lireCode(9)
    activate magasin
    deactivate magasin
    tas1->>magasin: "C" = lireCode(10)
    activate magasin
    deactivate magasin
    deactivate tas1

    tapis->>tas2: 2 = majPosition()
    activate tas2
    tas2->>magasin: "S" = lireCode(3)
    activate magasin
    deactivate magasin
    tas2->>magasin: "A" = lireCode(4)
    activate magasin
    deactivate magasin
    tas2->>magasin: 1 = ejecterMedicament(4, 1)
    activate magasin
    deactivate magasin
    deactivate tas2

    Note over file,tas2: Fin BIP 2 : tas[2] en pos. 2 (< 4) → pas de création de tas[3]
    deactivate tapis
```

---

### 4. Détail chronologique des 29 messages

| N° | Phase | Émetteur → Destinataire | Appel / Message | Retour | Effet sur l'état des tas et des stocks |
| :---: | :---: | :--- | :--- | :---: | :--- |
| **1** | Init | `tapis` → `tapis` | `GererCommandes()` | — | Méthode déjà lancée au début de l'étude (reste active tout le long). |
| **2** | BIP 1 | `tapis` → `codeur` | `attendreSynchro()` | — | Attente bloquante jusqu'à la **1ʳᵉ impulsion** du codeur. |
| **3** | BIP 1 | `tapis` → `tas[0]` | `majPosition()` | `10` | `tas[0]` avance de la position 9 à la **position 10**. |
| **4** | BIP 1 | `tas[0]` → `magasin` | `lireCode(19)` | `"K"` | Éjecteur gauche ($2\times 10 - 1 = 19$) : médicament `K` (non requis). |
| **5** | BIP 1 | `tas[0]` → `magasin` | `lireCode(20)` | `"J"` | Éjecteur droite ($2\times 10 = 20$) : médicament `J` (requis : 1). |
| **6** | BIP 1 | `tas[0]` → `magasin` | `ejecterMedicament(20, 1)` | `1` | Éjecte 1 `J` (stock éj. 20 : **89 → 88**). `tas[0]` complet (**0 `J`** restant). |
| **7** | BIP 1 | `tapis` → `tas[1]` | `majPosition()` | `4` | `tas[1]` avance de la position 3 à la **position 4**. |
| **8** | BIP 1 | `tas[1]` → `magasin` | `lireCode(7)` | `"Q"` | Éjecteur gauche ($2\times 4 - 1 = 7$) : médicament `Q` (non requis). |
| **9** | BIP 1 | `tas[1]` → `magasin` | `lireCode(8)` | `"E"` | Éjecteur droite ($2\times 4 = 8$) : médicament `E` (requis : 4). |
| **10** | BIP 1 | `tas[1]` → `magasin` | `ejecterMedicament(8, 3)` | `2` | Plafonné à 3 boîtes, mais stock éj. 8 = **2** → 2 éjectées (**2 → 0**). Reste **2 `E`**. |
| **11** | BIP 1 | `tapis` → `file` | `lireNombre()` | `2` | `tas[1]` est en pos. $4 \ge 4$ et `file` contient 2 commandes → création possible. |
| **12** | BIP 1 | `tapis` → `tapis` | `CreerTas()` | — | Appel interne ouvrant la séquence de création et d'initialisation de `tas[2]`. |
| **13** | BIP 1 | `tapis` → `file` | `lireCommandeSuivante()` | `{"A":4,"C":1,"G":1}` | Extraction de la commande suivante (`4 A`, `1 C`, `1 G`), reste 1 cmd en file. |
| **14** | BIP 1 | `tapis` → `tas[2]` | `«create» (["A","C","G"], [4,1,1])` | — | Instanciation de `tas[2]` sur le tapis. |
| **15** | BIP 1 | `tas[2]` → `tas[2]` | `Tas(["A","C","G"], [4,1,1])` | — | Exécution du constructeur (`positionCourante = 0`). |
| **16** | BIP 1 | `tapis` → `tas[2]` | `majPosition()` | `1` | `tas[2]` entre sur le tapis en **position 1** dès l'impulsion 1 (`tapis.pps` slides 71–72). |
| **17** | BIP 1 | `tas[2]` → `magasin` | `lireCode(1)` | `"T"` | Éjecteur gauche ($2\times 1 - 1 = 1$) : médicament `T` (non requis). |
| **18** | BIP 1 | `tas[2]` → `magasin` | `lireCode(2)` | `"A"` | Éjecteur droite ($2\times 1 = 2$) : médicament `A` (requis : 4). |
| **19** | BIP 1 | `tas[2]` → `magasin` | `ejecterMedicament(2, 3)` | `3` | Besoin de 4 `A`, plafonné à **3** (stock éj. 2 : **41 → 38**). Reste **1 `A`, 1 `C`, 1 `G`**. |
| **20** | BIP 2 | `tapis` → `codeur` | `attendreSynchro()` | — | Attente bloquante jusqu'à la **2ᵉ impulsion** du codeur. |
| **21** | BIP 2 | `tapis` → `tas[0]` | `majPosition()` | `11` | `tas[0]` dépasse la position 10 → tombe dans **`bac0`** (aucun éjecteur à interroger). |
| **22** | BIP 2 | `tapis` → `tas[0]` | `«destroy»` | — | Destruction de l'objet `tas[0]` une fois déversé dans la caisse `bac0`. |
| **23** | BIP 2 | `tapis` → `tas[1]` | `majPosition()` | `5` | `tas[1]` avance en **position 5**. |
| **24** | BIP 2 | `tas[1]` → `magasin` | `lireCode(9)` | `"P"` | Éjecteur gauche ($2\times 5 - 1 = 9$) : médicament `P` (non requis, stock = 0). |
| **25** | BIP 2 | `tas[1]` → `magasin` | `lireCode(10)` | `"C"` | Éjecteur droite ($2\times 5 = 10$) : médicament `C` (non requis). Reste **2 `E`** non servis. |
| **26** | BIP 2 | `tapis` → `tas[2]` | `majPosition()` | `2` | `tas[2]` avance en **position 2**. |
| **27** | BIP 2 | `tas[2]` → `magasin` | `lireCode(3)` | `"S"` | Éjecteur gauche ($2\times 2 - 1 = 3$) : médicament `S` (non requis). |
| **28** | BIP 2 | `tas[2]` → `magasin` | `lireCode(4)` | `"A"` | Éjecteur droite ($2\times 2 = 4$) : médicament `A` (reste 1 requis). |
| **29** | BIP 2 | `tas[2]` → `magasin` | `ejecterMedicament(4, 1)` | `1` | Éjecte le dernier `A` (stock éj. 4 : **98 → 97**). Reste **0 `A`, 1 `C`, 1 `G`**. |

---

### 5. Bilan après la 2ᵉ impulsion du codeur

- **`tas[0]` (détruit)** : sa commande a été servie à 100 % et vient de tomber en bout de tapis dans le **`bac0`** ; l'objet est détruit (`22 : «destroy»`).
- **`tas[1]` (position 5)** : il lui reste **2 médicaments `E`** à prendre, alors que le dernier éjecteur `E` (n° 8 en pos. 4) vient de tomber en **rupture de stock (`0`)**. Aucun autre éjecteur sur les positions `5..10` ne contient `E` : la caisse sortira du magasin automatique avec un écart de poids détecté par la balance de contrôle (`B2`/`B3`/`B4`) et sera orientée vers un poste semi-automatique (`MSAx`) pour être complétée (scénario nominal du dossier p. 2–3).
- **`tas[2]` (position 2)** : ses **4 médicaments `A`** ont tous été éjectés (3 en pos. 1 puis 1 en pos. 2 ; le texte des slides 75–76 de `tapis.pps` comporte une coquille typographique indiquant encore *« 1 A »*, alors que l'animation slide 74 montre bien l'éjection de la 4ᵉ boîte verte depuis l'éjecteur `A` en pos. 2). Il lui reste **`1 C` et `1 G`** (le `C` sera servi dès la position 3 en BIP 3 ; `G` nécessitera un complément en MSA car absent des positions 1–10).
- **`tas[3]` (toujours dans `file`)** : bien que `file.lireNombre() == 1`, le dernier tas créé (`tas[2]`) n'est qu'en **position 2 (< 4)**. Pour respecter l'écart minimum de 2 positions entre deux tas, `CreerTas()` n'est **pas** appelé à la fin de l'impulsion 2.
