# sadoj-ropes

> Auteur de la page: Thomas.

---

## Informations

* Auteurs du script: Thomas
* Emplacement: `[SCRIPT]/[BASE]/sadoj-ropes`

Ce script est un framework de cordes. Les autres scripts créent, modifient et suppriment des cordes via des exports ; une même API sert pour une corde, une chaîne, une laisse, une remorque ou un tuyau.

Les cordes sont simulées côté client (physique Verlet à pas fixe) et affichées selon leur **type** :

| renderer | rendu | assets |
|---|---|---|
| `native` | corde GTA (`AddRope`) épinglée sur la simulation | aucun |
| `props` | un modèle par segment (motif répété) + embouts | `.ydr` streamés ou props vanilla |
| `line` | `DrawLine`, pour le debug | aucun |

Il existe deux sortes de cordes :
- **Corde locale** (créée côté client, id `c:<n>`) : visible uniquement par le joueur qui l'a créée.
- **Corde synchronisée** (créée côté serveur, id `s:<n>`) : le serveur diffuse sa description et chaque client simule les cordes proches de lui. La forme peut donc légèrement différer d'un joueur à l'autre.

Les exports de modification côté client (`RemoveRope`, `SetRopeAnchor`, `SetRopeAnchors`, `SetRopeLength`, `SetRopePull`) ne touchent que les cordes locales. Une corde synchronisée se modifie avec les exports serveur. Les exports de lecture fonctionnent pour les deux.

Quand une ressource s'arrête, toutes les cordes qu'elle a créées sont supprimées automatiquement.

## Créer une corde

### CreateRope

Permet de créer une corde.

<!-- tabs:start -->

#### **Export (client)**

```lua
local id --[[ string | nil ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:CreateRope(spec --[[ table ]])
```

* **Paramètres:**
  * **spec:** Description de la corde (voir [Spec](#spec)).
* **Retourne:**
  * **id:** Identifiant de la corde (`c:<n>`), `nil` en cas d'erreur.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local id --[[ string | nil ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:CreateRope(spec --[[ table ]])
```

* **Paramètres:**
  * **spec:** Description de la corde (voir [Spec](#spec)).
* **Retourne:**
  * **id:** Identifiant de la corde (`s:<n>`), `nil` en cas d'erreur.
  * **err:** Message d'erreur.

<!-- tabs:end -->

Exemples :

```lua
-- client : corde locale de la main droite vers un point fixe
local id, err = exports["sadoj-ropes"]:CreateRope({
    type = "default",
    length = 6.0,
    from = { entity = PlayerPedId(), bone = 57005 },
    to = vector3(200.0, -800.0, 30.5),
})

-- serveur : corde synchronisée entre deux véhicules
local id, err = exports["sadoj-ropes"]:CreateRope({
    type = "thick",
    length = 8.0,
    from = { netId = towTruckNetId, offset = vector3(0.0, -3.2, 0.6) },
    to = { netId = carNetId, bone = "bodyshell" },
    removeOnAnchorLost = true,
})
```

### Spec

| champ | description |
|---|---|
| `type` | Nom d'un type enregistré, ou table de définition (voir [Types de corde](#types-de-corde)). Défaut `"default"`. |
| `length` | Longueur au repos (m). Défaut `Config.DefaultLength` (5.0), max `Config.MaxLength` (100.0). |
| `from`, `to` | Ancres des deux extrémités (voir [Ancres](#ancres)). Au moins une doit être attachée. |
| `fromCap`, `toCap` | Surcharge des embouts du type : table de pièce, nom de pièce, ou `false` pour les retirer. |
| `physics` | Surcharge de `Config.Physics` pour cette corde (voir [Physique](#physique)). |
| `pull` | Traction des entités : `true` ou table (voir [Traction des entités](#traction-des-entités)). |
| `autoLength` | Facteur ≥ 1 : la corde s'allonge (segments ajoutés) pour valoir au moins `distance entre les ancres × autoLength` au lieu de s'étirer. `length` reste le minimum. |
| `distance` | Distance d'activation (m) pour cette corde. Défaut `Config.ActivationDistance` (120.0). |
| `removeOnAnchorLost` | `true` : supprime la corde si une entité ou un joueur d'ancrage disparaît. Sinon l'extrémité devient libre. |

### Ancres

Une ancre peut prendre les formes suivantes :

```lua
vector3(x, y, z)                                       -- point fixe
{ coords = vector3(x, y, z) }                          -- point fixe
{ entity = handle, offset = vector3, bone = ... }      -- entité (client : handle local / serveur : converti en netId)
{ netId = netId, offset = vector3, bone = ... }        -- entité réseau
{ player = serverId, offset = vector3, bone = ... }    -- ped d'un joueur
{ model = "prop_gas_pump_1a", coords = vector3, offset = vector3 } -- objet de la map le plus proche de coords
{ free = true }                                        -- extrémité libre (nil ou false donnent le même résultat)
```

Options :
* **bone:** Nom d'os (`"bodyshell"`, `"SKEL_R_Hand"`) ou id d'os de ped (`57005` = main droite).
* **offset:** Décalage dans le repère de l'entité ; pour un ped avec un id d'os, dans le repère de l'os.
* **model:** Avec `coords`, ancre la corde sur l'objet de la map de ce modèle trouvé à moins de 1,5 m (pompe, borne…), y compris pour une corde serveur. Avec `entity` / `netId`, sert de vérification : l'ancre est ignorée si l'entité n'a pas ce modèle.
* **rotation:** (vector3, degrés) Active le [mode fixe](#mode-fixe).
* **cap:** Embout propre à cette extrémité (nom de pièce, table, ou `false`). Prioritaire sur `fromCap` / `toCap`. Il est conservé quand l'ancre change, ce qui permet de garder l'embout après un `SetRopeAnchor`.
* **mass:** Masse utilisée par la traction. Par défaut : handling pour un véhicule, `Config.Pull.pedMass` pour un ped, `Config.Pull.objectMass` pour un objet.

> [!NOTE]
> Côté serveur, une ancre `entity` doit exister côté serveur au moment de l'appel, elle est convertie en `netId`. Une entité réseau que le serveur ne voit pas encore (créée à l'instant par un client) a 10 secondes pour apparaître avant d'être considérée comme perdue.

### Mode fixe

Par défaut, l'embout s'aligne sur le dernier segment : la corde pend librement depuis le point d'attache. Avec `rotation`, l'extrémité est **encastrée** :

* l'embout prend l'orientation de l'ancre : repère de l'entité (ou du monde pour une ancre `coords`), tourné de `rotation` selon l'ordre GTA (comme `AttachEntityToEntity`) ;
* la corde sort selon l'axe **+Y** de ce repère : le premier segment est tenu dans cet axe, puis la corde plie librement (dans la limite de `minBendRadius`).

```lua
-- tuyau qui sort horizontalement vers l'arrière d'une citerne, puis tombe
from = { netId = truck, offset = vector3(0.0, -4.1, 0.2), rotation = vector3(0.0, 0.0, 180.0), cap = "tanker_outlet" }
-- pistolet tenu en main : le tuyau part du talon de la poignée, vers le bas
to = { entity = nozzle, offset = vector3(0.0, -0.08, -0.05), rotation = vector3(-90.0, 0.0, 0.0) }
```

> [!NOTE]
> Il faut au moins 3 nœuds pour encastrer une extrémité, 4 pour les deux.

## Modifier une corde

### RemoveRope

Permet de supprimer une corde.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:RemoveRope(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde (locale uniquement).
* **Retourne:**
  * **success:** `true` si la corde a été supprimée.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:RemoveRope(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **success:** `true` si la corde a été supprimée.
  * **err:** Message d'erreur.

<!-- tabs:end -->

### SetRopeAnchor

Permet de changer une extrémité de la corde : accrocher, lâcher (`{ free = true }`), changer de main, etc.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeAnchor(id --[[ string ]], which --[[ string ]], anchor --[[ vector3 | table ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde (locale uniquement).
  * **which:** Extrémité : `"from"` ou `"to"`.
  * **anchor:** Nouvelle ancre (voir [Ancres](#ancres)).
* **Retourne:**
  * **success:** `true` si l'ancre a été modifiée.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeAnchor(id --[[ string ]], which --[[ string ]], anchor --[[ vector3 | table ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **which:** Extrémité : `"from"` ou `"to"`.
  * **anchor:** Nouvelle ancre (voir [Ancres](#ancres)).
* **Retourne:**
  * **success:** `true` si l'ancre a été modifiée.
  * **err:** Message d'erreur.

<!-- tabs:end -->

> [!NOTE]
> Les deux extrémités ne peuvent pas être libres en même temps : pour lâcher la corde entièrement, utilisez `RemoveRope`.

### SetRopeAnchors

Permet de changer les deux extrémités en une seule fois.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeAnchors(id --[[ string ]], from --[[ vector3 | table ]], to --[[ vector3 | table ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde (locale uniquement).
  * **from:** Nouvelle ancre de départ.
  * **to:** Nouvelle ancre d'arrivée.
* **Retourne:**
  * **success:** `true` si les ancres ont été modifiées.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeAnchors(id --[[ string ]], from --[[ vector3 | table ]], to --[[ vector3 | table ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **from:** Nouvelle ancre de départ.
  * **to:** Nouvelle ancre d'arrivée.
* **Retourne:**
  * **success:** `true` si les ancres ont été modifiées.
  * **err:** Message d'erreur.

<!-- tabs:end -->

### SetRopeLength

Permet de changer la longueur de la corde (treuil). Les segments sont ajoutés ou retirés côté `from`.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeLength(id --[[ string ]], length --[[ number ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde (locale uniquement).
  * **length:** Nouvelle longueur (m), limitée à `Config.MaxLength`.
* **Retourne:**
  * **success:** `true` si la longueur a été modifiée.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeLength(id --[[ string ]], length --[[ number ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **length:** Nouvelle longueur (m), limitée à `Config.MaxLength`.
* **Retourne:**
  * **success:** `true` si la longueur a été modifiée.
  * **err:** Message d'erreur.

<!-- tabs:end -->

### SetRopePull

Permet d'activer, de modifier ou de désactiver la traction des entités.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopePull(id --[[ string ]], pull --[[ boolean | table ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde (locale uniquement).
  * **pull:** `true`, table de traction (voir [Traction des entités](#traction-des-entités)), ou `false` pour désactiver.
* **Retourne:**
  * **success:** `true` si la traction a été modifiée.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopePull(id --[[ string ]], pull --[[ boolean | table ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **pull:** `true`, table de traction (voir [Traction des entités](#traction-des-entités)), ou `false` pour désactiver.
* **Retourne:**
  * **success:** `true` si la traction a été modifiée.
  * **err:** Message d'erreur.

<!-- tabs:end -->

## Lire une corde

### DoesRopeExist

Permet de savoir si une corde existe.

<!-- tabs:start -->

#### **Export (client & serveur)**

```lua
local exists --[[ boolean ]] = exports["sadoj-ropes"]:DoesRopeExist(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **exists:** Booléen qui indique si la corde existe.

<!-- tabs:end -->

### GetRopeInfo

Permet de récupérer l'état d'une corde (locale ou synchronisée) tel que simulé par ce client.

<!-- tabs:start -->

#### **Export (client)**

```lua
local info --[[ table | nil ]] = exports["sadoj-ropes"]:GetRopeInfo(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **info:** `nil` si la corde n'existe pas, sinon une table :
    * **id**, **source** (`"local"` ou `"server"`), **owner** (ressource qui a créé la corde), **type** (nom du type ou `"inline"`), **length**, **active**.
    * Si la corde est active (joueur à portée) :
      * **restLength:** Longueur au repos réelle (peut dépasser `length` avec `autoLength`).
      * **nodes:** Nombre de nœuds simulés.
      * **sleeping:** Corde en veille (immobile).
      * **span:** Distance entre les deux extrémités.
      * **curveLength:** Longueur réelle de la courbe.
      * **stretch:** Environ 1 quand la corde est détendue, > 1 quand on tire dessus. Utile pour casser ou bloquer une corde trop tendue.
      * **excess:** (traction) Mètres au-delà de la longueur.
      * **taut:** Corde tendue (`excess > 0`).
      * **pulling:** Traction active.
      * **from**, **to:** Positions (`vector3`) des extrémités.

<!-- tabs:end -->

### GetRopeNodes

Permet de récupérer la position de chaque nœud de la corde.

<!-- tabs:start -->

#### **Export (client)**

```lua
local nodes --[[ table | nil ]] = exports["sadoj-ropes"]:GetRopeNodes(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **nodes:** Liste de `vector3`, `nil` si la corde n'est pas active.

<!-- tabs:end -->

### GetRope

Permet de récupérer une corde synchronisée.

<!-- tabs:start -->

#### **Export (serveur)**

```lua
local rope --[[ table | nil ]] = exports["sadoj-ropes"]:GetRope(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **rope:** `{ id, owner, spec }`, `nil` si la corde n'existe pas.

<!-- tabs:end -->

### GetRopes

Permet de récupérer la liste des cordes.

<!-- tabs:start -->

#### **Export (client)**

```lua
local ropes --[[ table ]] = exports["sadoj-ropes"]:GetRopes()
```

* **Retourne:**
  * **ropes:** `{ { id, source, owner, active }, ... }` (cordes locales et synchronisées connues de ce client).

#### **Export (serveur)**

```lua
local ropes --[[ table ]] = exports["sadoj-ropes"]:GetRopes()
```

* **Retourne:**
  * **ropes:** `{ { id, owner, spec }, ... }` (cordes synchronisées).

<!-- tabs:end -->

## Traction des entités

Avec `pull`, la corde ne s'étire plus : elle tire les entités dès que la distance entre les deux points d'attache dépasse sa longueur.

```lua
-- remorquage : les deux véhicules se tirent selon leur masse, la corde casse au-delà de 3 m d'excès
exports["sadoj-ropes"]:CreateRope({
    type = "thick",
    length = 5.0,
    from = { netId = truck, offset = vector3(0.0, -3.0, 0.4) },
    to = { netId = car, offset = vector3(0.0, 2.2, 0.2) },
    pull = { breakAt = 3.0 },
})

-- laisse : le joueur (from) retient sans être tiré, le chien (to) est retenu
pull = { from = false }

-- grue : point fixe au-dessus d'un véhicule, plus court que la hauteur → le véhicule est soulevé
from = vector3(x, y, z + 10.0), to = { netId = car }, length = 8.0, pull = true
```

| champ `pull` | défaut | description |
|---|---|---|
| `from`, `to` | `true` | `false` : cette extrémité retient mais n'est jamais tirée. |
| `stiffness` | `5.0` | Vitesse de rappel (m/s) par mètre d'excès. |
| `maxSpeed` | `15.0` | Vitesse de rappel max (m/s). |
| `slack` | `0.0` | Marge tolérée (m) au-delà de la longueur. |
| `peds` | `"hold"` | `"hold"` : le ped est retenu, `"ragdoll"` : il tombe et est traîné, `false` : jamais tiré. |
| `ragdollAt` | `1.0` | (`"ragdoll"`) Excès (m) à partir duquel le ped tombe. |
| `breakAt` | `nil` | Excès (m) au-delà duquel la corde casse (événement `broken`). `nil` = incassable. |

* **Répartition:** la correction est partagée selon les masses. Un point fixe (`coords`), une entité gelée ou une extrémité `pull.from/to = false` ne bougent pas.
* **Véhicules et objets:** l'impulsion est appliquée au point d'attache, ils pivotent donc comme une vraie remorque.
* **Ped dans un véhicule:** c'est le véhicule qui est tiré.
* **Réseau:** chaque client ne tire que les entités qu'il contrôle. Pour tirer l'entité d'un autre joueur ou un véhicule possédé par quelqu'un d'autre, utilisez une **corde serveur** : le propriétaire de chaque entité appliquera la force.
* **Rupture d'une corde serveur:** le client qui la détecte la signale, puis le serveur revérifie la distance avant de supprimer la corde.

## Événements

Ces événements sont déclenchés côté client pour les cordes locales, et côté serveur pour les cordes synchronisées.

### sadoj-ropes:removed

Déclenché quand une corde est supprimée.

<!-- tabs:start -->

#### **Event (client & serveur)**

```lua
AddEventHandler("sadoj-ropes:removed", function(id --[[ string ]], ownerResource --[[ string ]], reason --[[ string ]])
end)
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **ownerResource:** Ressource qui a créé la corde.
  * **reason:** `"removed"`, `"anchorLost"`, `"broken"` ou `"resourceStop"`.

<!-- tabs:end -->

### sadoj-ropes:anchorLost

Déclenché quand une entité ou un joueur d'ancrage disparaît.

<!-- tabs:start -->

#### **Event (client & serveur)**

```lua
AddEventHandler("sadoj-ropes:anchorLost", function(id --[[ string ]], which --[[ string ]], ownerResource --[[ string ]])
end)
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **which:** Extrémité perdue : `"from"` ou `"to"`.
  * **ownerResource:** Ressource qui a créé la corde.

<!-- tabs:end -->

### sadoj-ropes:broken

Déclenché quand une corde casse (`pull.breakAt` dépassé).

<!-- tabs:start -->

#### **Event (client & serveur)**

```lua
AddEventHandler("sadoj-ropes:broken", function(id --[[ string ]], ownerResource --[[ string ]])
end)
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **ownerResource:** Ressource qui a créé la corde.

<!-- tabs:end -->

## Types de corde

### Types inclus

| type | renderer | description |
|---|---|---|
| `default` | `native` | Corde GTA fine, aucun asset requis. |
| `thick` | `native` | Corde GTA plus épaisse. |
| `debug` | `line` | Rendu filaire pour vérifier la simulation. |
| `beads` | `props` | Démo du renderer `props` avec un prop vanilla (`prop_tennis_ball`). |
| `fuel_hose` | `props` | Tuyau de pompe à essence (Ø 30 mm), embout `fuel_ferrule` côté `from`, rayon de pliure mini 0.20 m. |
| `tanker_hose` | `props` | Tuyau de camion-citerne (Ø 100 mm), embout `tanker_coupler` aux deux bouts, rayon de pliure mini 0.45 m. |
| `ev_cable` | `props` | Câble de borne de recharge (Ø 25 mm), embout `ev_ferrule` côté `from`, rayon de pliure mini 0.15 m. |

Les types sont déclarés dans `config/types.lua`.

### Pièces incluses

Les pièces nommées (`Config.Pieces`) peuvent être utilisées partout où une pièce est attendue (`segments`, `fromCap`, `toCap`, `spec.fromCap`, `spec.toCap`, `anchor.cap`).

| pièce | usage | modèle |
|---|---|---|
| `hose_fuel` | segment | `sadoj_hose_fuel` |
| `hose_tanker` | segment | `sadoj_hose_tanker` |
| `cable_ev` | segment | `sadoj_cable_ev` |
| `fuel_ferrule` | embout | `sadoj_fitting_fuel_ferrule` |
| `ev_ferrule` | embout | `sadoj_fitting_ev_ferrule` |
| `tanker_coupler` | embout | `sadoj_fitting_tanker_coupler` |
| `tanker_outlet` | embout | `sadoj_fitting_tanker_outlet` |

```lua
-- tuyau citerne qui part d'une sortie de cuve
exports["sadoj-ropes"]:CreateRope({
    type = "tanker_hose",
    length = 8.0,
    from = { netId = truck, offset = vector3(0.0, -4.1, 0.2) },
    fromCap = "tanker_outlet",
    to = { player = serverId, bone = 57005 },
})
```

> [!NOTE]
> Les modèles de tuyaux et de raccords (`stream/sadoj_hose_*.ydr`, `stream/sadoj_cable_ev.ydr`, `stream/sadoj_fitting_*.ydr`) ne sont streamés que par cette ressource : sadoj-fuels l'utilise pour ses tuyaux. Le fichier `stream/sadoj_hose_props.ytyp` existe en copie identique dans les deux ressources (il déclare aussi les bornes de dépotage de sadoj-fuels).

### RegisterRopeType

Permet d'enregistrer un nouveau type de corde depuis un autre script.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:RegisterRopeType(name --[[ string ]], def --[[ table ]])
```

* **Paramètres:**
  * **name:** Nom du type.
  * **def:** Définition du type (voir ci-dessous).
* **Retourne:**
  * **success:** `true` si le type a été enregistré.
  * **err:** Message d'erreur.

<!-- tabs:end -->

Champs d'un type :

| champ | renderer | description |
|---|---|---|
| `renderer` | tous | `"native"`, `"props"` ou `"line"`. |
| `spacing` | `native`, `line` | Distance entre deux nœuds de simulation (m). |
| `ropeType` | `native` | Type de corde GTA, de 0 à 7. |
| `color` | `line` | `{ r, g, b, a }`. |
| `segments` | `props` | Motif de pièces répété le long de la corde : `{ A, B }` donne A B A B… Les segments peuvent avoir des longueurs différentes. Peut être un nom de pièce. |
| `fromCap`, `toCap` | tous | Pièce posée au début / à la fin de la corde. |
| `physics` | tous | Surcharge de `Config.Physics`. |

Exemple :

```lua
exports["sadoj-ropes"]:RegisterRopeType("chain", {
    renderer = "props",
    segments = {
        { model = "sadoj_chain_link", length = 0.09, roll = 90.0 }, -- maillons alternés à 90°
    },
    fromCap = { model = "sadoj_chain_ring" },
    toCap = { model = "sadoj_chain_hook", offset = vector3(0.0, 0.05, 0.0) },
    physics = { damping = 0.97, iterations = 20 },
})
```

> [!NOTE]
> Il est aussi possible de passer directement une définition (table) dans le champ `type` de `CreateRope`, sans l'enregistrer.

### RegisterRopePiece

Permet d'enregistrer une pièce nommée réutilisable comme segment ou embout.

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:RegisterRopePiece(name --[[ string ]], def --[[ table ]])
```

* **Paramètres:**
  * **name:** Nom de la pièce.
  * **def:** Définition de la pièce (voir ci-dessous).
* **Retourne:**
  * **success:** `true` si la pièce a été enregistrée.
  * **err:** Message d'erreur.

<!-- tabs:end -->

Champs d'une pièce (segment ou embout) :

| champ | description |
|---|---|
| `model` | Nom ou hash du modèle (vanilla ou streamé). |
| `length` | (segment) Longueur du segment = écart entre deux nœuds (m). |
| `axis` | Axe long du modèle : `"x"`, `"y"` ou `"z"` (défaut `"y"`). |
| `pivot` | (segment) Position de l'origine du modèle : `"center"`, `"start"` ou `"end"` (défaut `"center"`). |
| `offset` | Décalage dans le repère de la pièce : x = côté, y = le long de la corde, z = normale. |
| `rotation` | Rotation locale (vector3, degrés) pour corriger l'orientation du modèle. |
| `roll` | (segment) Rotation ajoutée autour de la corde à chaque segment (90 pour une chaîne). |
| `stretch` | (segment) `true` : étire le modèle pour remplir exactement l'écart réel (idéal pour un câble). |
| `scale` | Échelle uniforme (défaut 1.0). |

Pour un embout, l'axe long pointe vers l'extérieur de la corde.

### GetRopeTypes

Permet de récupérer les noms des types enregistrés.

<!-- tabs:start -->

#### **Export (client)**

```lua
local types --[[ table ]] = exports["sadoj-ropes"]:GetRopeTypes()
```

* **Retourne:**
  * **types:** Liste des noms de types.

<!-- tabs:end -->

### Ajouter ses propres modèles

1. Déposez les modèles dans `stream/` : un `.ydr` par pièce, plus un `.ytyp` qui les déclare (le manifest charge déjà `stream/**/*.ytyp`). Une autre ressource peut aussi streamer ses modèles elle-même.
2. Modélisez chaque segment **le long de son axe Y**, origine au centre. Sinon, réglez `axis`, `pivot` et `rotation`.
3. Déclarez le type dans `config/types.lua`, ou depuis votre script avec `RegisterRopeType`.

## Configuration

Fichier `config/config.lua` :

| clé | défaut | description |
|---|---|---|
| `Config.Debug` | `true` | Active les commandes de test. **À passer à `false` en production.** |
| `Config.ActivationDistance` | `120.0` | Une corde n'est simulée et affichée que si le joueur est à moins de cette distance (m). |
| `Config.ActivationInterval` | `500` | Intervalle (ms) entre deux vérifications de distance / d'existence des ancres. |
| `Config.DefaultLength` | `5.0` | Longueur par défaut (m). |
| `Config.MaxLength` | `100.0` | Longueur maximale (m). |
| `Config.MaxNodes` | `160` | Nombre max de nœuds par corde. Avec le renderer `props`, une corde dont les segments sont trop courts pour sa longueur sera raccourcie à cette limite. |
| `Config.TeleportDistance` | `5.0` | Si une ancre se déplace de plus de X m d'un coup, la corde est réinitialisée. |
| `Config.ModelTimeout` | `5000` | Délai (ms) de chargement des modèles. |
| `Config.AnchorCheckInterval` | `2000` | (serveur) Intervalle (ms) de vérification des entités servant d'ancre. |
| `Config.Pull` | | Valeurs par défaut de la traction (voir [Traction des entités](#traction-des-entités)), plus `pedMass` (80.0) et `objectMass` (100.0). |
| `Config.Physics` | | Physique par défaut (voir ci-dessous). |

### Physique

`Config.Physics` est surchargeable par type (`def.physics`) ou par corde (`spec.physics`).

| clé | défaut | description |
|---|---|---|
| `timestep` | `1 / 60` | Pas fixe de simulation. |
| `maxSteps` | `4` | Pas max rattrapés par frame (évite la spirale quand les FPS chutent). |
| `gravity` | `-9.81` | Gravité. |
| `damping` | `0.985` | Part de la vitesse conservée à chaque pas (1.0 = aucun amortissement). |
| `iterations` | `14` | Passes de contraintes par pas (plus = corde moins élastique). |
| `stiffness` | `1.0` | 0..1, raideur des contraintes de longueur. |
| `bendStiffness` | `0.0` | 0..1, résistance à la pliure (0 = corde souple). |
| `minBendRadius` | `0.0` | Rayon de courbure minimal (m) quand `bendStiffness > 0`. |
| `ground` | `true` | Empêche les nœuds de passer sous le sol. |
| `radius` | `0.03` | Épaisseur (m) utilisée pour la collision au sol. |
| `friction` | `0.5` | 0..1, vitesse horizontale perdue au contact du sol. |
| `groundChecksPerFrame` | `6` | Nombre de tests de sol par frame. |
| `sleep` | `true` | Met la corde en veille quand elle est immobile. |
| `prewarmSteps` | `90` | Pas simulés à l'apparition pour que la corde soit déjà posée. |

## Commandes de test

Disponibles uniquement avec `Config.Debug = true`.

| commande | effet |
|---|---|
| `/ropetest [type] [len]` | Corde de la main droite vers le sol devant soi. |
| `/ropehang [type] [len]` | Corde pendue à un point fixe, extrémité libre. |
| `/ropeveh [type] [len]` | De l'arrière du dernier véhicule vers la main. |
| `/ropelen <len>` | Change la longueur de la dernière corde de test (treuil). |
| `/ropedrop` | Lâche l'extrémité `from` de la dernière corde. |
| `/ropeinfo` | Affiche `GetRopeInfo` dans la console F8. |
| `/ropeleash [len] [hold\|ragdoll]` | Laisse fixée au sol, attachée à sa main. |
| `/ropetow [len] [breakAt]` | Remorque locale du dernier véhicule vers le véhicule le plus proche. |
| `/ropecrane [hauteur] [len]` | Suspend le dernier véhicule à un point fixe. |
| `/ropepull` | Active / désactive la traction sur la dernière corde de test. |
| `/ropeclear` | Supprime les cordes de test. |
| `/ropesv [type] [len]` | Comme `/ropetest`, mais synchronisée par le serveur. |
| `/ropesvtow [len] [breakAt]` | Remorque synchronisée (serveur). |
| `/ropesvclear` | Supprime les cordes de test synchronisées. |

## Limites

* Collision avec le sol uniquement : la corde traverse les murs, les véhicules et les props.
* Sans `pull`, la corde ne tire pas sur les entités : elle s'étire. Lisez `stretch` (`GetRopeInfo`) pour réagir.
* La traction agit en ligne droite entre les deux points d'attache : la corde ne s'enroule pas autour des obstacles.
* La simulation n'est pas synchronisée entre les clients (seule la description de la corde l'est).
