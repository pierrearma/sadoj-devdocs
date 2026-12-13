# sadoj-ropes

> Auteur de la page: Thomas.

---

## Informations

* Auteurs du script: Thomas
* Emplacement: `[SCRIPT]/[BASE]/sadoj-ropes`

Ce script est un framework de cordes. Les autres scripts créent, modifient et suppriment des cordes via des exports ; une même API sert pour une corde, une chaîne, une laisse, une remorque, un câble de treuil ou un tuyau.

Les cordes sont simulées côté client (physique Verlet à pas fixe) et affichées selon leur **type** :

| renderer | rendu | assets |
|---|---|---|
| `native` | corde GTA (`AddRope`) épinglée sur la simulation | aucun |
| `props` | un modèle par segment (motif répété) + embouts | `.ydr` streamés ou props vanilla |
| `line` | `DrawLine`, pour le debug | aucun |

Les embouts (`fromCap` / `toCap` : crochet, raccord, prise…) fonctionnent avec tous les renderers.

Il existe deux sortes de cordes :
- **Corde locale** (créée côté client, id `c:<n>`) : visible uniquement par le joueur qui l'a créée.
- **Corde synchronisée** (créée côté serveur, id `s:<n>`) : le serveur diffuse sa description et chaque client simule les cordes proches de lui. La forme peut donc légèrement différer d'un joueur à l'autre.

Les exports de modification côté client (`RemoveRope`, `SetRopeAnchor`, `SetRopeAnchors`, `SetRopeLength`, `SetRopePull`) ne touchent que les cordes locales. Une corde synchronisée se modifie avec les exports serveur. Les exports de lecture fonctionnent pour les deux.

Quand une ressource s'arrête, toutes les cordes qu'elle a créées sont supprimées automatiquement.

La ressource contient aussi l'[item « corde »](#item-corde) de sadoj-inventory, qui relie des véhicules entre eux.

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

-- serveur : corde de remorquage synchronisée entre deux véhicules
local id, err = exports["sadoj-ropes"]:CreateRope({
    type = "tow_rope",
    length = 8.0,
    from = { netId = towTruckNetId, offset = vector3(0.0, -3.2, 0.6) },
    to = { netId = carNetId, bone = "bodyshell" },
    pull = { breakAt = 3.0 },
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
| `autoLength` | Facteur ≥ 1 : la corde s'allonge (segments ajoutés) pour valoir au moins `distance entre les ancres × autoLength` au lieu de s'étirer, puis revient à `length` quand les ancres se rapprochent. `length` reste le minimum. |
| `autoLengthSlack` | Mou (m) toléré avant que `autoLength` raccourcisse la corde quand les ancres se rapprochent. Par défaut : un segment (évite que la longueur oscille). Mettez une petite valeur (`0.03`) pour un câble qui doit rester tendu en remontant, comme un treuil d'hélicoptère. |
| `maxLength` | Longueur maximale (m), entre `length` et `Config.MaxLength`. Plafonne `autoLength`. Au-delà, l'événement [`stretched`](#sadoj-ropesstretched) est émis. |
| `distance` | Distance d'activation (m) pour cette corde. Défaut `Config.ActivationDistance` (120.0). |
| `removeOnAnchorLost` | `true` : supprime la corde si une entité ou un joueur d'ancrage disparaît. Sinon l'extrémité devient libre. |

> [!NOTE]
> Avec `autoLength`, la longueur change en continu du côté de l'ancre qui bouge : le segment voisin de cette ancre s'allonge ou raccourcit, puis il est coupé en deux ou fusionné avec son voisin, sans secousse. Pour un type à plusieurs modèles de segments, les segments sont ajoutés ou retirés entiers.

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

> [!NOTE]
> Les deux ancres sont remplacées : une ancre `nil` rend cette extrémité libre, elle ne la laisse pas inchangée.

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

### SetRopeAutoLength

Permet d'activer ou de couper [`autoLength`](#spec) sur une corde existante, par exemple pour la roue libre d'un treuil (débrayé : le câble se déroule à la demande ; embrayé : longueur fixe, enroulée avec `SetRopeLength`).

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeAutoLength(id --[[ string ]], factor --[[ number | false ]], maxLength --[[ number | false | nil ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde (locale uniquement).
  * **factor:** Facteur ≥ 1 (voir `autoLength`), ou `false` pour couper.
  * **maxLength:** Nouvelle longueur maximale, `false` pour la retirer, `nil` pour la garder.
* **Retourne:**
  * **success:** `true` si la corde a été modifiée.
  * **err:** Message d'erreur.

#### **Export (serveur)**

```lua
local success --[[ boolean ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:SetRopeAutoLength(id --[[ string ]], factor --[[ number | false ]], maxLength --[[ number | false | nil ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **factor:** Facteur ≥ 1 (voir `autoLength`), ou `false` pour couper.
  * **maxLength:** Nouvelle longueur maximale, `false` pour la retirer, `nil` pour la garder.
* **Retourne:**
  * **success:** `true` si la corde a été modifiée.
  * **err:** Message d'erreur.

<!-- tabs:end -->

> [!NOTE]
> Quand `autoLength` est coupé, la corde revient à `length`. Pour figer la longueur atteinte, appelez d'abord `SetRopeLength` avec la longueur voulue, puis `SetRopeAutoLength(id, false)`.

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

### GetRopeState

Permet de connaître l'état de simulation d'une corde sur ce client.

<!-- tabs:start -->

#### **Export (client)**

```lua
local state --[[ string | nil ]] = exports["sadoj-ropes"]:GetRopeState(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **state:** `"loading"` (modèles en chargement), `"inactive"` (hors de portée, pas simulée), `"sleeping"` (simulée mais immobile), `"active"`, ou `nil` si la corde n'existe pas.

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
      * **maxLength:** Valeur de `spec.maxLength` (`nil` si non définie).
      * **overLength:** Mètres au-delà de la longueur maximale (négatif tant qu'il reste de la marge).
      * **stretched:** `true` tant que l'événement `stretched` est en cours.
      * **tension:** Tension max (N), voir [GetRopeTension](#getropetension).
      * **contacts:** Nombre de nœuds en appui sur un mur, un véhicule ou un prop.
      * **ropeContacts:** Nombre de segments en contact avec une autre corde.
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

### GetRopeNode

Permet de récupérer la position d'un seul nœud de la corde.

<!-- tabs:start -->

#### **Export (client)**

```lua
local pos --[[ vector3 | nil ]], err --[[ string | nil ]] = exports["sadoj-ropes"]:GetRopeNode(id --[[ string ]], index --[[ number ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **index:** Indice du nœud : `1` = extrémité `from`. Un indice négatif est compté depuis la fin (`-1` = extrémité `to`).
* **Retourne:**
  * **pos:** Position du nœud, `nil` si la corde n'est pas active ou si l'indice est hors de la corde.
  * **err:** Message d'erreur.

<!-- tabs:end -->

### GetRopeTension

Permet de récupérer la tension de la corde, en newtons.

<!-- tabs:start -->

#### **Export (client)**

```lua
local tension --[[ table | nil ]] = exports["sadoj-ropes"]:GetRopeTension(id --[[ string ]])
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
* **Retourne:**
  * **tension:** `{ from, to, max }` : tension aux deux extrémités et maximum le long de la corde. `nil` si la corde n'est pas simulée.

<!-- tabs:end -->

La tension additionne :
* le poids porté par la corde, d'après `physics.massPerMeter` (kg/m, réglé par type : 0.8 pour `fuel_hose`, 3.0 pour `tanker_hose`…) ;
* avec `pull`, la force qui tire les entités.

C'est une estimation tirée du solveur, assez stable pour un seuil de rupture (`pull.breakForce`) ou une jauge, mais pas une mesure physique exacte.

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
    type = "tow_rope",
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
| `breakForce` | `nil` | Tension (N) au-delà de laquelle la corde casse (événement `broken`). Voir [GetRopeTension](#getropetension). |

* **Répartition:** la correction est partagée selon les masses. Un point fixe (`coords`), une entité gelée ou une extrémité `pull.from/to = false` ne bougent pas.
* **Véhicules et objets:** l'impulsion est appliquée au point d'attache, ils pivotent donc comme une vraie remorque.
* **Ped dans un véhicule:** c'est le véhicule qui est tiré.
* **Réseau:** chaque client ne tire que les entités qu'il contrôle. Pour tirer l'entité d'un autre joueur ou un véhicule possédé par quelqu'un d'autre, utilisez une **corde serveur** : le propriétaire de chaque entité appliquera la force.
* **Rupture d'une corde serveur:** le client qui la détecte la signale, puis le serveur revérifie avant de supprimer la corde. Le serveur ne peut pas calculer la tension : pour `breakForce`, il vérifie seulement que la corde est presque tendue.

## Événements

Ces événements sont déclenchés côté client pour les cordes locales, et côté serveur pour les cordes synchronisées (sauf `stretched`, voir plus bas).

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

Déclenché quand une corde casse (`pull.breakAt` ou `pull.breakForce` dépassé).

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

### sadoj-ropes:stretched

Déclenché quand les extrémités s'écartent au-delà de la longueur maximale de la corde, puis toutes les `Config.Stretched.repeatEvery` ms (1 s) tant que ça dure. La longueur maximale est :
* `maxLength` si elle est définie ;
* sinon, avec `autoLength`, `Config.MaxLength` ;
* sinon, la longueur de la corde.

<!-- tabs:start -->

#### **Event (client)**

Déclenché pour toutes les cordes simulées par ce client (locales et synchronisées).

```lua
AddEventHandler("sadoj-ropes:stretched", function(id --[[ string ]], ownerResource --[[ string ]], excess --[[ number ]], source --[[ string ]])
end)
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **ownerResource:** Ressource qui a créé la corde.
  * **excess:** Mètres au-delà de la longueur maximale.
  * **source:** `"local"` ou `"server"`.

#### **Event (serveur)**

Déclenché pour les cordes synchronisées.

```lua
AddEventHandler("sadoj-ropes:stretched", function(id --[[ string ]], ownerResource --[[ string ]], excess --[[ number ]], playerSrc --[[ number ]])
end)
```

* **Paramètres:**
  * **id:** Identifiant de la corde.
  * **ownerResource:** Ressource qui a créé la corde.
  * **excess:** Mètres au-delà de la longueur maximale.
  * **playerSrc:** Joueur qui a signalé la corde.

<!-- tabs:end -->

C'est au script appelant de réagir : lâcher le tuyau, casser la corde, afficher un message… Pour une corde serveur, seul un client qui contrôle une extrémité (son ped, ou une entité dont il est propriétaire) prévient le serveur. Le serveur limite ces messages à un par seconde et par corde et vérifie grossièrement la distance avant d'émettre l'événement.

```lua
AddEventHandler("sadoj-ropes:stretched", function(id, owner, excess)
    if owner == GetCurrentResourceName() and id == myHose then
        dropNozzle() -- le joueur s'est trop éloigné de la pompe
    end
end)
```

## Collisions

### Murs, véhicules et props

Chaque frame, quelques nœuds lancent un rayon asynchrone (`StartShapeTestLosProbe`) de leur dernière position libre vers leur position actuelle. Quand un rayon touche, le nœud reçoit un plan de contact (point + normale) qui l'empêche de passer au travers. Ses voisins utilisent le même plan, et sur une entité (véhicule, prop) le plan suit l'entité quand elle bouge.

Seules les cordes éveillées et proches du joueur (`Config.Collision.distance`) lancent des rayons. Les objets tenus en main aux extrémités (pistolet de pompe…) sont ignorés.

Désactivable par type ou par corde avec `physics.collide = false` (corde de décoration, câble aérien…).

### Entre cordes

Deux cordes qui se touchent s'écartent au lieu de se traverser : une corde qui tombe sur une autre repose dessus, une corde traînée contre une corde posée au sol lui passe par-dessus. L'écart gardé est la somme des `physics.radius` des deux cordes, plus `Config.RopeContact.margin`. Une corde ne se touche pas elle-même.

Désactivable par type ou par corde avec `physics.ropeContact = false`.

### Peds

Les peds proches écartent la corde horizontalement au passage, comme s'ils marchaient dedans. Une corde tendue ne peut pas s'écarter : le ped passe alors dessus. Les peds qui tiennent une extrémité sont ignorés.

Désactivable par type ou par corde avec `physics.pedPush = false`.

### Sol

Le sol est sondé avec `GetGroundZFor_3dCoord`. Un nœud posé qui glisse plus lentement que `physics.staticFriction` s'arrête net, ce qui permet à la corde de se mettre en veille.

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
| `winch_cable` | `props` | Câble de treuil acier (Ø 12 mm, segments de 0.25 m), crochet `winch_hook` côté `to`, rayon de pliure mini 0.40 m, 39.75 m max. |
| `tow_rope` | `props` | Corde de remorquage textile (Ø 20 mm, segments de 0.20 m), crochet `tow_hook` aux deux bouts, rayon de pliure mini 0.15 m, 31.8 m max. |
| `hoist_cable` | `props` | Câble de treuil d'hélicoptère (Ø 6 mm, segments de 0.50 m), sans embout (le crochet est une entité à part), rayon de pliure mini 0.40 m, 79.5 m max. Créé par sadoj-helirappel. |

Les types sont déclarés dans `config/types.lua`.

### Câble de treuil

Le treuil est côté `from` : `SetRopeLength` ajoute ou retire les segments de ce côté, le crochet reste au bout. Pour tirer un véhicule ou un joueur contrôlé par quelqu'un d'autre, créez la corde **côté serveur** avec `pull`.

```lua
local id, err = exports["sadoj-ropes"]:CreateRope({
    type = "winch_cable",
    length = 12.0,
    from = { netId = towTruck, offset = vector3(0.0, 2.6, 0.3) }, -- treuil (pare-chocs avant)
    to = { netId = car, offset = vector3(0.0, 2.2, 0.0) },        -- point de remorquage
    pull = { breakAt = 4.0 },                                     -- avec un joueur : pull = { peds = "ragdoll" }
    removeOnAnchorLost = true,
})

-- enrouler : la corde se raccourcit, la traction rapproche le véhicule
exports["sadoj-ropes"]:SetRopeLength(id, 6.0)
```

* Le crochet dépasse d'environ 8 cm au-delà du point d'attache `to`. Rapprochez l'`offset` d'autant si le crochet doit mordre pile sur un anneau.
* Le crochet est l'embout du type : il reste en place après un `SetRopeAnchor` tant que la nouvelle ancre n'a pas de `cap`.

### Corde de remorquage

Longueur fixe : relie deux véhicules, ou un véhicule et un joueur, avec une corde **serveur** et `pull` (voir l'exemple de [CreateRope](#createrope)).

* Chaque crochet dépasse d'environ 11 cm au-delà de son point d'attache.
* Comme pour le treuil, un `SetRopeAnchor` sans `cap` conserve les crochets.

### Pièces incluses

Les pièces nommées (`Config.Pieces`) peuvent être utilisées partout où une pièce est attendue (`segments`, `fromCap`, `toCap`, `spec.fromCap`, `spec.toCap`, `anchor.cap`).

| pièce | usage | modèle |
|---|---|---|
| `hose_fuel` | segment | `sadoj_hose_fuel` |
| `hose_tanker` | segment | `sadoj_hose_tanker` |
| `cable_ev` | segment | `sadoj_cable_ev` |
| `cable_winch` | segment | `sadoj_cable_winch` |
| `rope_tow` | segment | `sadoj_rope_tow` |
| `cable_hoist` | segment | `sadoj_cable_hoist` |
| `fuel_ferrule` | embout | `sadoj_fitting_fuel_ferrule` |
| `ev_ferrule` | embout | `sadoj_fitting_ev_ferrule` |
| `tanker_coupler` | embout | `sadoj_fitting_tanker_coupler` |
| `tanker_outlet` | embout | `sadoj_fitting_tanker_outlet` |
| `winch_hook` | embout | `sadoj_fitting_winch_hook` |
| `tow_hook` | embout | `sadoj_fitting_tow_hook` |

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
> Les modèles de tuyaux, câbles et raccords ne sont streamés que par cette ressource : sadoj-fuels l'utilise pour ses tuyaux. Chaque jeu de modèles a son propre `.ytyp` (`sadoj_ropes_hose_props.ytyp`, `sadoj_winch_props.ytyp`, `sadoj_tow_props.ytyp`, `sadoj_hoist_props.ytyp`) ; sadoj-fuels déclare ses bornes de dépotage dans son propre `.ytyp`.

> [!WARNING]
> Un `.ytyp` ne doit jamais déclarer les modèles d'une autre ressource : quand celle-ci redémarre, ses `.ydr` sont retirés alors que l'archétype reste, et le jeu plante. Pour la même raison, à l'arrêt de sadoj-ropes, tous les objets qui utilisent ses modèles (`Config.StreamedModels`) sont supprimés, y compris ceux créés par d'autres ressources (sorties de cuve de sadoj-fuels…).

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
    physics = { damping = 0.97, massPerMeter = 2.0 },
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

1. Déposez les modèles dans `stream/` : un `.ydr` par pièce, plus un `.ytyp` qui les déclare (le manifest charge déjà `stream/**/*.ytyp`). Ajoutez les modèles à `Config.StreamedModels`. Une autre ressource peut aussi streamer ses modèles elle-même.
2. Respectez les [conventions des pièces](#conventions-des-pièces) : avec elles, une pièce se déclare sans `axis`, `offset` ni `rotation` à régler à l'œil.
3. Déclarez les pièces dans `Config.Pieces` et le type dans `config/types.lua`, ou depuis votre script avec `RegisterRopePiece` / `RegisterRopeType`.

Pour un tuyau ou un câble rigide, `physics.bendStiffness` et `physics.minBendRadius` limitent la courbure à chaque jointure. Réglez aussi `physics.radius` (épaisseur, pour les collisions) et `physics.massPerMeter` (pour la tension).

Les modèles inclus ne sont pas faits à la main : ils sont générés par script (voir [Générateur de modèles](#générateur-de-modèles)). C'est la méthode à suivre pour tout nouveau modèle.

#### Conventions des pièces

Repère commun à toutes les pièces : **Y** = axe long de la corde, **Z** = « haut » de la pièce (la normale transportée le long de la corde), **X** = côté. Unités en mètres, pas de collision.

| sorte de pièce | exemples | origine et orientation du modèle | déclaration Lua |
|---|---|---|---|
| **Segment étiré** | câble, corde, tuyau, gaine | Cylindre de `y = 0` à `y = L`, demi-sphère de rayon Ø/2 à chaque bout (les jointures restent fermées quand la corde plie). | `{ model, length = L, pivot = "start", stretch = true }` |
| **Segment rigide** | maillon de chaîne, perle, élément articulé | Centre de l'articulation, axe long sur +Y. `L` = pas entre deux articulations (pour une chaîne : longueur **intérieure** du maillon). | `{ model, length = L, roll = 90.0 }` (pas de `stretch`) |
| **Embout** | crochet, manille, mousqueton, anneau, prise, raccord | Centre de l'ouverture côté corde. La corde arrive le long de +Y, le corps s'étend vers -Y, rien ne dépasse `y = 0`. Partie fonctionnelle (gueule du crochet, levier, broche) vers +Z. | `{ model, rotation = FITTING_ROTATION }` (180° autour de Z) |
| **Pièce d'ancrage** | sortie de cuve, anneau soudé, départ de treuil | Si elle termine la corde : c'est un embout, utilisé en [mode fixe](#mode-fixe). Sinon c'est un prop classique, origine au point de fixation. | embout : comme ci-dessus ; prop : aucune |

Détails par sorte :

* **Segment étiré :**
  * La texture doit se raccorder d'un segment à l'autre : nombre entier de torons sur le tour et nombre entier de pas de câblage par segment.
  * 8 à 12 côtés suffisent : ce modèle est répété jusqu'à 159 fois.
  * Choix de `L` : plus court, la corde plie mieux mais coûte plus cher. Longueur max = `(Config.MaxNodes - 1) × L`.
* **Segment rigide :**
  * Avec `roll = 90`, deux maillons voisins se recouvrent sur l'épaisseur du fil à chaque bout : vérifiez qu'ils ne se traversent pas.
  * 150 à 400 triangles par pièce.
  * Physique type chaîne : `bendStiffness = 0`, `damping` plus fort, `iterations` ≈ 20, `massPerMeter` élevé.
* **Embout :**
  * Prévoir un alésage d'environ Ø corde + 1,6 mm et au moins aussi profond que le rayon de la corde, pour cacher la demi-sphère du dernier segment.
  * 300 à 2000 triangles, texture de 128 px par matériau.
  * Mesurez la distance entre l'ouverture et le point de travail (fond du crochet, axe de la manille) : c'est ce que l'embout dépasse au-delà de l'ancre, à indiquer dans la doc du type.
  * Nommez l'embout pour ce qu'il est (`shackle_m16`), pas pour une corde : il peut servir à plusieurs types et être changé par ancre (`anchor.cap`).
* **Motif alterné :** `segments = { A, B }` donne A B A B… Changer la longueur recrée toutes les pièces : à éviter pour un treuil.

Textures et streaming :

* Shader `normal_spec.sps` (diffuse + normal + spec), textures intégrées au `.ydr` (texture dictionary = nom du modèle), 256 px max.
* Couleurs du diffuse sur des niveaux exacts DXT1 5:6:5, et gris neutres : la compression teinte les gris qui ne le sont pas.
* Un `.ytyp` par jeu de modèles, qui ne déclare **que** ses propres modèles. Ne jamais modifier `sadoj_ropes_hose_props.ytyp` ni le `.ytyp` d'une autre ressource.
* Noms de modèles en `sadoj_…`, embouts en `sadoj_fitting_…`, tous ajoutés à `Config.StreamedModels`.

#### Générateur de modèles

`tools/generate_rope_props.py` génère les modèles des cordes à crochet (`.ydr` + `.ytyp`) avec Blender et Sollumz, puis les vérifie. Il réutilise, sans les copier, les scripts `tools/generate_hose_props.py` et `tools/generate_hose_fittings.py` de sadoj-fuels (textures, classe `Geo` pour la géométrie, matériaux `alu`, `steel`, `steel_paint`, `brass`, `red_paint`, `rubber`, `plastic`, export).

Prérequis :
* Blender 5.2 avec Sollumz (export binaire natif, PyMateria inclus).
* Un Python système avec Pillow et numpy (`$SADOJ_PYTHON`, sinon `py -3`, sinon `python`).
* Le dossier `tools/` de sadoj-fuels (`$SADOJ_FUELS_TOOLS`, sinon `../../[VEHICULE]/sadoj-fuels/tools` depuis la ressource).

```bat
"C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" --background --python-exit-code 1 ^
    --python tools\generate_rope_props.py -- --set tow
```

| option (après `--`) | description |
|---|---|
| `--set <nom>` | Jeu à générer (répétable). Défaut : tous (`winch`, `tow`, `hoist`). |
| `--out <dossier>` | Dossier de sortie. Défaut : `stream/`. |
| `--xml-dir <dossier>` | Exporte aussi une copie CodeWalker XML (debug). |
| `--no-verify` | Ne vérifie pas après l'export. |
| `--verify-only` | Vérifie les fichiers existants sans rien régénérer. |

La vérification réimporte chaque `.ydr`, mesure les dimensions par rapport aux conventions, lit le `.ytyp` et compare le tout avec `config/types.lua` (longueur, `pivot`, `stretch`, `FITTING_ROTATION`, embouts du type, `physics.radius`). Elle doit afficher `[verify] OK`.

> [!NOTE]
> Aujourd'hui, un jeu (`SETS`) contient un segment étiré et au plus un crochet. Pour une autre forme (maillon, manille, prise, prop), il faut ajouter au script une fonction de géométrie et ses contrôles : c'est prévu dans le prompt ci-dessous.

#### Prompt pour Claude

Pour faire générer un nouveau modèle par Claude Code, ouvrez une session sur la ressource `sadoj-ropes`, remplissez la section 1 et collez le prompt. Claude propose d'abord un plan et attend votre accord avant d'écrire du code.

```text
Je veux créer de nouveaux modèles 3D pour sadoj-ropes (FiveM). Ils sont générés par script
avec Blender 5.2 + Sollumz, en export binaire natif .ydr / .ytyp. On ne modélise jamais à la
main, et chaque modèle est vérifié automatiquement avant d'être livré.

=====================================================================
1. CE QUE JE VEUX (fiche à remplir, efface les lignes inutiles)
=====================================================================

Corde / objet : <ex. chaîne de remorquage acier galvanisé>
Nom du jeu (clé de SETS) : <ex. chain>
Nom du type Lua : <ex. tow_chain>
Usage en jeu : <ex. relier deux véhicules, traction forte, posée au sol>
Longueur max visée : <ex. 8 m>

Pièces à créer (une ligne par pièce) :
- SEGMENT ÉTIRÉ : <oui/non> | matière <ex. câble acier 6 torons> | Ø <mm> | couleur <RGB>
                  | longueur d'un segment <m>
- SEGMENT RIGIDE : <oui/non> | forme <ex. maillon ovale> | fil Ø <mm> | longueur intérieure <mm>
                   | largeur <mm> | roulis entre deux pièces <ex. 90°>
- MOTIF ALTERNÉ : <oui/non> | pièces dans l'ordre <ex. A, A, B>
- EMBOUT FROM : <aucun | crochet | manille | mousqueton | anneau | prise | raccord | autre : décrire>
                | dimensions <mm> | matières
- EMBOUT TO : <idem, ou « comme FROM »>
- PIÈCE D'ANCRAGE FIXE : <oui/non> | <ex. anneau soudé sur pare-chocs, sortie de treuil, borne>
- PROP ANNEXE (hors corde) : <oui/non> | <ex. corde enroulée tenue en main, bobine posée au sol>

Comportement physique voulu : <souple / raide>, <léger / lourd>, <glisse / accroche au sol>
Références visuelles : <description ou photos>

=====================================================================
2. À LIRE AVANT TOUT (ne rien écrire avant d'avoir lu)
=====================================================================

Dans cette ressource :
- tools/generate_rope_props.py (en entier) : SETS, build_hook, sweep, build_ytyp, verify. C'est
  le générateur de cette ressource ; tu l'étends, tu n'en crées pas un deuxième.
- config/types.lua : l'en-tête documente tous les champs des pièces (axis, pivot, offset,
  rotation, roll, stretch, scale) et des types ; Config.Pieces ; FITTING_ROTATION.
- config/config.lua : Config.MaxNodes, Config.StreamedModels.
- client/renderers/props.lua : comment un segment est posé (pivot, stretch, roll cumulé).
- client/caps.lua et RopeMath.PlacePiece dans client/helpers.lua : comment un embout est posé
  (son axe long pointe vers l'extérieur de la corde ; mode libre et mode fixe).
- README.md : « Créer ses propres cordes », « Câble de treuil », « Corde de remorquage », et
  le paragraphe sur les .ytyp dans « Tuyaux inclus ».

Dans ../../[VEHICULE]/sadoj-fuels/tools/ (importés tels quels, NE PAS les modifier ni copier) :
- generate_hose_props.py : textures DDS (DXT1 + mipmaps), bruit, normal map, segment
  cylindrique, matériau normal_spec.sps, export Sollumz, find_system_python.
- generate_hose_fittings.py : classe Geo (lathe, cylinder, torus, box, _face), frame(),
  front_bore(), MATERIALS (alu, steel, steel_paint, brass, red_paint, rubber, plastic),
  material_maps / write_material_maps, build_materials, geo_to_mesh, et des exemples
  d'embouts complets (build_fuel_ferrule, build_tanker_coupler, build_tanker_outlet…).

Si une brique manque dans sadoj-fuels, écris-la dans tools/generate_rope_props.py.

=====================================================================
3. CONVENTIONS PAR TYPE DE PIÈCE
=====================================================================

Repère commun : Y = axe long de la corde, Z = « haut » de la pièce (normale transportée le
long de la corde), X = côté. Unités : mètres. Pas de collision (physics_dictionary vide).

A. SEGMENT ÉTIRÉ (câble, corde, tuyau, gaine)
   - Cylindre de y = 0 à y = L, avec une demi-sphère de rayon Ø/2 à chaque bout (les
     jointures restent fermées quand la corde plie).
   - Lua : { model, length = L, pivot = 'start', stretch = true }.
   - La texture doit se raccorder d'un segment à l'autre : nombre entier de torons sur le tour
     et nombre entier de pas de câblage par segment (voir cable_lays). Motif identique tous les
     360/torons degrés, pour que la rotation du segment ne se voie pas.
   - Budget : 8 à 12 côtés, 2 anneaux de calotte. Ce modèle est répété jusqu'à 159 fois.
   - Choix de L : plus court = la corde plie mieux mais coûte plus cher ; longueur max =
     (Config.MaxNodes - 1) × L. Le rayon de pliure mini doit rester cohérent avec L.

B. SEGMENT RIGIDE (maillon de chaîne, perle, élément articulé)
   - NON étiré (stretch absent) : L = pas entre deux noeuds = distance entre les points
     d'articulation de deux pièces consécutives (pour une chaîne : longueur intérieure du
     maillon, pas la longueur hors tout).
   - Origine au centre de l'articulation choisie, pivot cohérent ('center' en général), axe long
     le long de +Y.
   - roll = 90 pour que les maillons s'emboîtent en alternance. Vérifie que deux pièces voisines
     ne s'interpénètrent pas avec ce roulis (les maillons se recouvrent sur Ø du fil à chaque
     bout).
   - Géométrie : torus étiré / sweep d'un fil le long d'un ovale (Geo.torus, sweep).
   - Budget : 150 à 400 triangles par pièce.
   - Physique : damping plus fort, iterations ≈ 20, bendStiffness ≈ 0 (une chaîne ne résiste
     pas à la pliure), massPerMeter élevé.

C. MOTIF ALTERNÉ
   - segments = { A, B, … } est répété en boucle ; les longueurs peuvent différer. Chaque pièce
     suit A ou B. Changer la longueur recrée toutes les pièces : à éviter pour un treuil.

D. EMBOUT (fromCap / toCap : crochet, manille, mousqueton, anneau, prise, raccord…)
   - Origine = centre de l'ouverture côté corde. La corde arrive le long de +Y, le corps
     s'étend vers -Y, rien ne dépasse au-delà de y = 0.
   - Partie fonctionnelle (gueule du crochet, linguet, levier, broche de prise) tournée vers +Z,
     pièce symétrique en X si la forme le permet.
   - Alésage (front_bore) d'ouverture ≈ Ø corde + 1,6 mm et de profondeur ≥ rayon de la corde,
     pour cacher la demi-sphère du dernier segment.
   - Lua : { model, rotation = FITTING_ROTATION } (180° autour de Z : le +Y du modèle regarde
     la corde). offset seulement si l'origine ne peut pas suivre la convention.
   - Budget : 300 à 2000 triangles (HOOK_TRI_RANGE), texture 128 px par matériau.
   - Pour la doc, mesure la distance entre l'ouverture et le point de travail (fond du
     crochet, axe de la manille) : c'est ce que l'embout dépasse au-delà de l'ancre.
   - Un embout peut servir à plusieurs types et être changé par ancre (spec.fromCap,
     anchor.cap) : nomme-le pour ce qu'il est (ex. shackle_m16), pas pour une corde.

E. PIÈCE D'ANCRAGE FIXE (posée sur un véhicule ou au sol, la corde y part ou y arrive)
   - Si elle termine la corde : c'est un embout (convention D) utilisé en mode fixe (ancre avec
     rotation, voir README « Mode fixe »). Son origine est le point d'attache de la corde.
   - Si c'est un objet indépendant (borne, potelet, anneau soudé) : prop classique, origine au
     point de fixation, posé au sol en z = 0, avec collision seulement si on doit pouvoir s'y
     cogner. Demande-moi avant d'ajouter une collision.

F. PROP ANNEXE (corde enroulée en main, bobine, sac)
   - Pas une pièce de corde : origine au point de prise (main) ou au point de pose (sol, z = 0).
   - Dis-moi comment il sera utilisé (attach à l'os 57005, objet d'inventaire…) avant de
     coder l'intégration ; par défaut, livre seulement le modèle et son archétype.

Matières et textures (toutes pièces) :
- Shader normal_spec.sps (diffuse + normal + spec), textures intégrées au .ydr
  (texture_dictionary = nom du modèle), 256 px max (128 pour les petites pièces).
- Couleurs du diffuse sur des niveaux exacts DXT1 5:6:5, gris neutres (la compression teinte
  les gris non neutres ; le script échoue si la dérive dépasse 3).
- Réutilise MATERIALS de sadoj-fuels. Un nouveau matériau s'ajoute dans
  generate_rope_props.py, pas dans sadoj-fuels.
- LOD : LOD_DIST de sadoj-fuels (80 m), une seule LOD haute.

=====================================================================
4. RÈGLES DE STREAMING (un crash serveur si on les ignore)
=====================================================================

- Un .ytyp par jeu : stream/<nom>_props.ytyp, qui ne déclare QUE les modèles de ce jeu.
- Ne touche jamais à stream/sadoj_ropes_hose_props.ytyp ni aux .ytyp d'autres ressources.
- Un .ytyp ne déclare jamais les modèles d'une autre ressource.
- Ajoute les nouveaux modèles dans Config.StreamedModels (config/config.lua), sous un
  commentaire au nom du .ytyp.
- Les noms de modèles commencent par sadoj_ ; les embouts par sadoj_fitting_.

=====================================================================
5. ÉTAPES
=====================================================================

1. Lis la section 2, puis propose-moi un plan court, AVANT d'écrire du code :
   - liste des modèles (nom, type de pièce A à F, dimensions, matières, budget de triangles) ;
   - changements du générateur : nouvelle entrée SETS seulement, ou nouvelles fonctions de
     géométrie (et lesquelles) ;
   - pièces et type Lua prévus, avec les valeurs de physics ;
   - longueur max obtenue.
   Attends mon accord.

2. Générateur (tools/generate_rope_props.py) :
   - Généralise SETS si besoin : aujourd'hui un jeu = un segment étiré (cable) + au plus un
     crochet (hook). Fais-en une liste de pièces typées (segment étiré, segment rigide, embout,
     prop), chacune avec sa fonction de construction, SANS changer les modèles déjà générés
     (winch, tow, hoist) : regénère-les et vérifie qu'ils passent toujours la vérification.
   - Une fonction build_<pièce>(s) par forme, à partir de Geo / lathe / sweep / torus / box,
     dimensions en tête de fonction, commentées.
   - Mets à jour la docstring (jeux, conventions, comment ajouter une pièce).

3. Vérification (fonction verify), un contrôle par convention de la section 3 :
   - segment étiré : rayon aux anneaux y = 0 et y = L, bbox Y = [-r, L + r], axe centré ;
   - segment rigide : bbox attendue, axe centré, pas d'interpénétration avec le voisin tourné
     de roll (au moins par bbox) ;
   - embout : rien au-delà de y = 0, ouverture centrée et à la bonne taille, alésage ≥ rayon,
     partie fonctionnelle vers +Z, triangles dans le budget ;
   - toutes : shader, textures intégrées, archétypes du .ytyp = modèles du jeu, cohérence avec
     config/types.lua (length, pivot, stretch, rotation = FITTING_ROTATION, segments / caps,
     physics.radius = Ø/2), présence dans Config.StreamedModels.
   Si un contrôle échoue, corrige le modèle ; n'assouplis pas le contrôle.

4. Lua :
   - Config.Pieces : une entrée par pièce, commentaire avec Ø / dimensions.
   - Config.Types : le type (renderer = 'props', segments, fromCap / toCap, physics) avec en
     commentaire l'usage et la longueur max.

5. Génération :
   "C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" --background --python-exit-code 1 --python tools\generate_rope_props.py -- --set <nom>
   puis tous les jeux (sans --set) pour prouver que les anciens n'ont pas bougé.
   Le résultat attendu est [verify] OK.

6. Test en jeu : une commande dans le bloc Config.Debug de server/main.lua, sur le modèle de
   /ropesvtowrope (corde serveur synchronisée, pull si c'est une corde de traction).

7. README : une section comme « Corde de remorquage » (tableau type / segments / embouts /
   rayon de pliure / longueur max, exemple CreateRope, dépassement de l'embout au-delà de
   l'ancre, fichiers du .ytyp).

=====================================================================
6. CE QUE TU ME RENDS
=====================================================================

- La liste des fichiers créés ou modifiés (stream/, tools/, config/, server/, README).
- Pour chaque modèle : dimensions mesurées, nombre de triangles, matériaux.
- Le rapport complet de vérification (nouveau jeu + anciens).
- La commande pour tester en jeu, et ce qu'il faut regarder à l'œil : raccord des textures
  entre segments, embout qui cache bien le bout de la corde, sens du crochet, maillons qui ne
  se traversent pas.
- Ce que tu n'as pas pu vérifier, dit clairement.
```

Une fois les modèles générés, pensez à mettre à jour cette page : [Types inclus](#types-inclus), [Pièces incluses](#pièces-incluses) et la liste des `.ytyp`.

## Item corde

L'item `rope` de sadoj-inventory (metadata `Longueur (m)`) crée une corde `tow_rope` synchronisée, avec traction, entre deux points d'attache de véhicules (sadoj-interact). Code dans `item/`, menu via sadoj-ui-menu.

Un point d'attache ne porte qu'une corde ; un véhicule peut en porter plusieurs (une par point). Les points utilisés sont publiés dans le state bag `sadoj-ropes:itemPoints` du véhicule (`{ [os] = { r = id, w = "from" | "to", held, free } }`), lu par les interactions.

Le serveur fait foi : il vérifie l'item (uuid) avant de le retirer, la distance au véhicule, et qu'une seule personne manipule une corde à la fois. Les positions des véhicules encordés sont enregistrées par sadoj-persistentvehicles tant qu'une corde y est attachée.

| situation | résultat |
|---|---|
| Véhicule supprimé, corde tenue en main | Corde rendue au joueur. |
| Véhicule supprimé, corde entre deux véhicules | L'extrémité pend sur l'autre véhicule (« Prendre le bout libre » ou « Détacher et ranger la corde »). |
| Joueur déconnecté en tenant la corde | L'extrémité pend sur le véhicule ; si la corde était encore enroulée, elle est rendue. |
| Corde cassée (`pull.breakAt` / `breakForce`) | Corde perdue. |
| Arrêt de la ressource | Cordes en main rendues, cordes posées perdues. |

Dépendances : sadoj-inventory, sadoj-callbacks, sadoj-ui, sadoj-core, sadoj-ui-menu, sadoj-interact (et, si elles sont démarrées, sadoj-vehicle et sadoj-persistentvehicles).

Fichier `config/item.lua` :

| clé | défaut | description |
|---|---|---|
| `enabled` | `true` | `false` désactive tout le module. |
| `name` | `"rope"` | Nom de l'item dans sadoj-inventory. |
| `lengthKey` | `"Longueur (m)"` | Clé de metadata contenant la longueur. |
| `defaultLength` | `5.0` | Longueur si l'item n'a pas de metadata. |
| `minLength` | `1.0` | Longueur minimale. |
| `type` | `"tow_rope"` | Type de corde utilisé. |
| `handBone` | `57005` | Os du ped qui tient l'extrémité. |
| `holdTolerance` | `1.5` | Marge (m) au-delà de la longueur avant que le joueur lâche la corde. |
| `pull` | `{}` | Traction une fois les deux extrémités attachées (voir [Traction des entités](#traction-des-entités)). `false` : aucune traction. |
| `pointDistance` | `5.0` | Distance (m) d'affichage des points d'attache (sadoj-interact). |
| `interactDst` | `1.5` | Distance (m) pour utiliser un point. |
| `holdTime` | `500` | Durée (ms) de maintien de **E**. |
| `serverDistance` | `12.0` | (serveur) Distance max (m) entre le joueur et le véhicule. |
| `attachDuration` | `15000` | Durée (ms) de l'animation pour attacher / détacher. |
| `animation` | | `{ dict, name }` de l'animation. |
| `bones` | | Points d'attache proposés (`{ label, bone, interactDst? }`) ; seuls ceux présents sur le véhicule sont affichés. `interactDst` donne une distance propre à un point difficile d'accès (châssis, toit…). |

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
| `Config.StreamedModels` | | Modèles déclarés par les `.ytyp` de `stream/`, supprimés du jeu à l'arrêt de la ressource. À tenir à jour quand un modèle est ajouté. |
| `Config.AnchorCheckInterval` | `2000` | (serveur) Intervalle (ms) de vérification des entités servant d'ancre. |
| `Config.Pull` | | Valeurs par défaut de la traction (voir [Traction des entités](#traction-des-entités)), plus `pedMass` (80.0) et `objectMass` (100.0). |
| `Config.Physics` | | Physique par défaut (voir [Physique](#physique)). |
| `Config.Collision` | | Collisions avec les murs, véhicules et props (voir ci-dessous). |
| `Config.RopeContact` | | Contact entre cordes (voir ci-dessous). |
| `Config.PedPush` | | Peds qui poussent la corde (voir ci-dessous). |
| `Config.Stretched` | | `tolerance` (0.05 m au-delà de la longueur max avant de signaler) et `repeatEvery` (1000 ms entre deux événements `stretched`). |

### Physique

`Config.Physics` est surchargeable par type (`def.physics`) ou par corde (`spec.physics`).

| clé | défaut | description |
|---|---|---|
| `timestep` | `1 / 60` | Pas fixe de simulation. |
| `maxSteps` | `4` | Pas max rattrapés par frame (évite la spirale quand les FPS chutent). |
| `gravity` | `-9.81` | Gravité. |
| `damping` | `0.985` | Part de la vitesse conservée à chaque pas (1.0 = aucun amortissement). |
| `viscosity` | `0.25` | 0..1, amortit les vibrations entre nœuds voisins sans freiner le balancement d'ensemble. |
| `directPasses` | `3` | Résolutions directes max par pas (une seule suffit quand la corde bouge peu). `0` = ancien solveur itératif seul, 3 à 5 fois plus coûteux. |
| `tolerance` | `0.01` | Erreur relative de longueur acceptée avant de refaire une passe directe. |
| `compliance` | `0.001` | Souplesse numérique de la résolution directe (ne pas mettre 0). |
| `iterations` | `14` | Passes de l'ancien solveur, utilisées seulement si `directPasses = 0`. |
| `anchorDeadband` | `0.008` | Écart (m) qu'une ancre doit dépasser pour réveiller la simulation. Absorbe le tremblement d'une main qui tient la corde. `0` = désactivé. |
| `stiffness` | `1.0` | 0..1, raideur des contraintes de longueur. |
| `bendStiffness` | `0.0` | 0..1, résistance à la pliure (0 = corde souple). |
| `minBendRadius` | `0.0` | Rayon de courbure minimal (m) quand `bendStiffness > 0`. |
| `ground` | `true` | Empêche les nœuds de passer sous le sol. |
| `radius` | `0.03` | Épaisseur (m) utilisée pour les collisions (sol, obstacles, autres cordes). |
| `friction` | `0.5` | 0..1, vitesse horizontale perdue au contact du sol. |
| `staticFriction` | `0.0005` | Glissement (m par pas) en dessous duquel un nœud posé s'arrête net. |
| `groundChecksPerFrame` | `6` | Nombre de tests de sol par frame. |
| `collide` | `true` | Collisions avec les murs, véhicules et props. |
| `ropeContact` | `true` | Contact avec les autres cordes. |
| `pedPush` | `true` | Les peds qui marchent dans la corde la poussent. |
| `massPerMeter` | `1.0` | kg/m, sert uniquement au calcul de la tension. |
| `resizeWindow` | `12` | Segments sur lesquels la longueur ajoutée d'un coup (`autoLength`, `SetRopeLength`) est répartie. Trop petit : la corde fait un zigzag. |
| `sleep` | `true` | Met la corde en veille quand elle est immobile. |
| `prewarmSteps` | `90` | Pas simulés à l'apparition pour que la corde soit déjà posée. |

### Collisions

| `Config.Collision` | défaut | description |
|---|---|---|
| `enabled` | `true` | Interrupteur global. |
| `flags` | `19` | Obstacles touchés par les rayons (1 = map, 2 = véhicules, 16 = objets). |
| `probesPerFrame` | `12` | Rayons lancés par frame, toutes cordes confondues. |
| `maxPending` | `32` | Rayons en attente de résultat au maximum. |
| `spacing` | `2` | Un nœud sondé sur N ; ses voisins utilisent le même contact. |
| `skipEnds` | `2` | Nœuds non sondés à côté d'une extrémité attachée. |
| `minMove` | `0.01` | Déplacement (m) en dessous duquel un nœud n'est pas resondé. |
| `distance` | `40.0` | Seules les cordes à moins de X m du joueur sont testées. |
| `planeLife` / `entityPlaneLife` | `2000` / `300` | Durée de vie (ms) d'un contact non retouché, sur la map / sur une entité. |
| `planeReach` | `0.35` | Distance (m) au point de contact au-delà de laquelle le contact est oublié. |
| `margin` | `0.01` | Marge (m) ajoutée au rayon de la corde. |

| `Config.RopeContact` | défaut | description |
|---|---|---|
| `enabled` | `true` | Interrupteur global. |
| `distance` | `40.0` | Seules les cordes à moins de X m du joueur sont testées. |
| `margin` | `0.005` | Écart (m) gardé entre deux cordes, en plus de leurs rayons. |
| `friction` | `0.2` | 0..1, part du glissement d'une corde sur l'autre perdue à chaque pas en contact. |
| `skipEnds` | `2` | Segments non testés à côté d'une extrémité attachée. |
| `lift` | `0.5` | Pente minimale pour qu'une corde qui avance monte sur une corde posée au sol (0 = jamais, 0.5 = 30°). |
| `groundGrip` | `0.5` | 0..1, facilité d'une corde posée au sol à glisser quand une autre appuie dessus. |

| `Config.PedPush` | défaut | description |
|---|---|---|
| `enabled` | `true` | Interrupteur global. |
| `radius` | `0.32` | Rayon (m) du cylindre d'un ped. |
| `interval` | `250` | Délai (ms) entre deux recherches de peds proches. |
| `distance` | `30.0` | Distance au joueur (m) des peds pris en compte. |
| `maxPeds` | `12` | Peds pris en compte au maximum (les plus proches). |

## Performances

Le coût d'une corde dépend surtout de son nombre de nœuds (longueur / longueur d'un segment) et de son état :

* **En veille** (immobile) : presque rien, et aucun rayon de collision. Une extrémité tenue en main ne l'empêche pas de dormir grâce à `anchorDeadband`.
* **En mouvement** : un pas de simulation à 60 Hz, plus la pose des pièces qui ont bougé.

Pour alléger : des segments plus longs (moins de nœuds), une `distance` plus petite sur les cordes, `physics.collide = false` sur les cordes qui n'en ont pas besoin, et `Config.Debug = false` en production.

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
| `/ropesvwinch [len] [breakAt]` | Câble de treuil synchronisé de l'avant du dernier véhicule vers le véhicule le plus proche, à défaut le joueur le plus proche (traîné en ragdoll). |
| `/ropesvtowrope [len] [breakAt]` | Corde de remorquage à crochets de l'arrière du dernier véhicule vers le véhicule le plus proche, à défaut le joueur le plus proche. |
| `/ropesvlen <len>` | Enroule / déroule la dernière corde synchronisée de test. |
| `/ropesvclear` | Supprime les cordes de test synchronisées. |

## Limites

* Collisions par rayons : un obstacle très fin (grillage, poteau plus fin qu'un segment) peut passer entre deux nœuds sondés.
* Une corde en veille ne lance pas de rayons : un véhicule qui roule sur une corde posée la traverse. Elle ne réagit qu'à son réveil (ancre qui bouge, ped qui la pousse).
* Sans `pull`, la corde ne tire pas sur les entités : elle s'étire. Lisez `stretch` (`GetRopeInfo`) ou écoutez [`stretched`](#sadoj-ropesstretched) pour réagir.
* La traction agit en ligne droite entre les deux points d'attache : la corde ne s'enroule pas autour des obstacles.
* La simulation n'est pas synchronisée entre les clients (seule la description de la corde l'est).
