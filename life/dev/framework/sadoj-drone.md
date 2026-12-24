# sadoj-drone

> Auteur de la page: Kuro.

---

## Informations

* Auteurs du script: Kuro
* Emplacement: `[SCRIPT]/[LOISIR]/sadoj-drone`
* Dépendances: `ox_lib`, `ox_target`, `sadoj-medical`, `sadoj-core`, `sadoj-ui`, `sadoj-inventory`, `sadoj-jobs`, `sadoj-dispatch`, `sadoj-emotes`, `sadoj-pausemenu`, `sadoj-thermalvision`, `sadoj-vehicle` *(optionnelle)*

Ce script gère le déploiement, le pilotage, la batterie, le signal, les modes de vision, le scan de cibles et la destruction des drones de surveillance.

Il expose des **exports client**, des **state bags** et des **événements** utilisables par d'autres ressources (brouilleurs, menus admin, menottes, systèmes médicaux, inventaire, etc.).

## États du drone

La machine à états côté client passe par les valeurs suivantes :

| État | Description |
| :--- | :--- |
| `IDLE` | Aucun drone actif. |
| `DEPLOYING` | Déploiement du drone et création de l'entité en cours. |
| `FLYING` | Le joueur pilote le drone (vue caméra active). |
| `RETURNING` | Retour automatique (RTH) actif avec vue caméra. |
| `HOVERING` | Le joueur a quitté la vue ; le drone reste en vol stationnaire (ou termine son RTH / atterrissage en arrière-plan). |
| `RETRIEVING` | Animation de ramassage du drone en cours. |
| `DESTROYING` | Destruction du drone et apparition de l'épave en cours. |

## Exports

### ForceExitDrone

Force le joueur local à quitter la vue de la caméra de son drone. Le drone n'est **pas** supprimé : il passe en vol stationnaire (`HOVERING`) à sa position actuelle et le joueur retrouve le contrôle de son personnage. Si un retour automatique (RTH) était actif, il continue en arrière-plan.

<!-- tabs:start -->

#### **Export (client)**

```lua
local exited --[[ boolean ]] = exports["sadoj-drone"]:ForceExitDrone()
```

* **Retourne:**
  * **exited:** `true` si la vue a été quittée (le drone était en `FLYING` ou `RETURNING`), `false` sinon.

<!-- tabs:end -->

### IsPlayerPilotingDrone

Indique si le joueur local est actuellement dans la vue de son drone (états `FLYING` ou `RETURNING`). Utile pour bloquer l'inventaire, le menu radial ou les emotes.

<!-- tabs:start -->

#### **Export (client)**

```lua
local piloting --[[ boolean ]] = exports["sadoj-drone"]:IsPlayerPilotingDrone()
```

* **Retourne:**
  * **piloting:** `true` si le joueur pilote actuellement son drone, `false` sinon.

<!-- tabs:end -->

### ForceDestroyDrone

Détruit physiquement et immédiatement le drone actif du joueur local (en faisant apparaître l'épave, en jouant l'effet sonore et en retirant l'item de l'inventaire côté serveur). Idéal si le joueur est menotté, tasé ou neutralisé par un autre script.

<!-- tabs:start -->

#### **Export (client)**

```lua
local destroyed --[[ boolean ]] = exports["sadoj-drone"]:ForceDestroyDrone()
```

* **Retourne:**
  * **destroyed:** `true` si le drone n'était pas en `IDLE` et que la destruction a été demandée, `false` sinon.

<!-- tabs:end -->

### ForceReturnToHome

Déclenche la séquence de retour automatique (RTH). Le drone vole vers le joueur à l'altitude de croisière configurée puis redescend doucement pour atterrir à proximité.

<!-- tabs:start -->

#### **Export (client)**

```lua
local started --[[ boolean ]] = exports["sadoj-drone"]:ForceReturnToHome()
```

* **Retourne:**
  * **started:** `true` si le RTH a été déclenché (le drone était en `FLYING`), `false` sinon.

<!-- tabs:end -->

### ForceLandDrone

Force le joueur à quitter la vue (si elle est active) et fait atterrir lentement le drone sur place jusqu'au sol, avant de figer son entité. Utile pour un brouilleur de signal.

<!-- tabs:start -->

#### **Export (client)**

```lua
local landing --[[ boolean ]] = exports["sadoj-drone"]:ForceLandDrone()
```

* **Retourne:**
  * **landing:** `true` si l'atterrissage a été lancé (le drone était en `FLYING`, `RETURNING` ou `HOVERING`), `false` sinon.

<!-- tabs:end -->

### GetDroneEntity

Récupère le handle de l'entité physique (prop) du drone actif du joueur local. Utile pour y attacher des éléments externes ou calculer une distance.

<!-- tabs:start -->

#### **Export (client)**

```lua
local entity --[[ number | nil ]] = exports["sadoj-drone"]:GetDroneEntity()
```

* **Retourne:**
  * **entity:** Handle de l'entité du drone s'il est actif et existe, `nil` sinon.

<!-- tabs:end -->

#### Exemple d'utilisation

```lua
-- Brouilleur : faire atterrir le drone si le joueur est en train d'en piloter un
if exports["sadoj-drone"]:IsPlayerPilotingDrone() then
    exports["sadoj-drone"]:ForceLandDrone()
end
```

## State Bags

Ces state bags répliqués permettent de consulter l'état des drones depuis n'importe quel script client ou serveur sans appel d'export ni événement supplémentaire.

| State Bag | Type | Portée | Description |
| :--- | :--- | :--- | :--- |
| `LocalPlayer.state.isDroning` | `boolean` | Joueur | `true` lorsque le joueur est dans la vue de son drone, `false` sinon. |
| `Entity(drone).state.isDroneActive` | `boolean` | Entité | `true` tant que le prop drone est actif et déployé, `false` avant sa suppression. |
| `GlobalState.activeDroneNetIds` | `table<string, string>` | Global | Table des drones actifs sur le serveur : clé = `tostring(netId)`, valeur = nom d'item (`itemName`). |

```lua
-- Vérifier côté serveur si un joueur pilote actuellement un drone
local isDroning = Player(src).state.isDroning

-- Vérifier côté client si une entité est un drone actif
local isDrone = Entity(entity).state.isDroneActive
```

## Événements

### Événements client

Ces événements sont écoutés côté client par `sadoj-drone`.

#### sadoj-drone:client:DeployFromItem

Gère l'utilisation d'un item de drone : déploie le drone si `IDLE`, quitte la vue si `FLYING` ou `RETURNING`, ou reprend la vue si `HOVERING`.

<!-- tabs:start -->

#### **Event (client)**

```lua
TriggerClientEvent("sadoj-drone:client:DeployFromItem", source, itemUuid --[[ string ]], initialBattery --[[ number ]], droneType --[[ string ]])
```

* **Paramètres:**
  * **itemUuid:** UUID de l'item drone dans l'inventaire.
  * **initialBattery:** Pourcentage de batterie initial (`0` à `100`).
  * **droneType:** Clé du drone dans `Config.Drones` (ex: `"drone_police"`).

<!-- tabs:end -->

#### sadoj-drone:client:DroneDestroyed

Avertit le propriétaire que son drone a été détruit (suite à un tir d'un autre joueur ou à l'arrêt de la ressource côté serveur) et déclenche le nettoyage côté client.

<!-- tabs:start -->

#### **Event (client)**

```lua
TriggerClientEvent("sadoj-drone:client:DroneDestroyed", ownerSource)
```

<!-- tabs:end -->

#### sadoj-drone:client:OnDronePickedUpByOther

Avertit le propriétaire qu'un autre joueur vient de ramasser son drone. Affiche une notification, nettoie le drone et repasse l'état à `IDLE`.

<!-- tabs:start -->

#### **Event (client)**

```lua
TriggerClientEvent("sadoj-drone:client:OnDronePickedUpByOther", ownerSource)
```

<!-- tabs:end -->

### Événements serveur

Ces événements sont écoutés côté serveur par `sadoj-drone` pour la persistance, la sécurité et l'inventaire.

#### sadoj-drone:server:DroneDeployed

Enregistre le drone déployé dans le suivi serveur et met à jour `GlobalState.activeDroneNetIds`. Les permissions sont revérifiées côté serveur.

<!-- tabs:start -->

#### **Event (serveur)**

```lua
TriggerServerEvent("sadoj-drone:server:DroneDeployed", netId --[[ number ]], itemUuid --[[ string ]], initialBattery --[[ number ]], itemName --[[ string ]])
```

* **Paramètres:**
  * **netId:** Network ID de l'entité drone déployée.
  * **itemUuid:** UUID de l'item drone dans l'inventaire du joueur.
  * **initialBattery:** Pourcentage de batterie initial (`0` à `100`).
  * **itemName:** Clé du drone dans `Config.Drones`.

<!-- tabs:end -->

#### sadoj-drone:server:DroneRecovered

Confirme la récupération du drone par son propriétaire, sauvegarde la batterie restante sur l'item (`"Batterie (%)"`) et supprime l'entité côté serveur.

<!-- tabs:start -->

#### **Event (serveur)**

```lua
TriggerServerEvent("sadoj-drone:server:DroneRecovered", clientBattery --[[ number | nil ]])
```

* **Paramètres:**
  * **clientBattery:** *(Optionnel)* Pourcentage de batterie restant transmis par le client. Borné entre `0` et la batterie de départ ; si omis, calculé côté serveur selon le temps écoulé.

<!-- tabs:end -->

#### sadoj-drone:server:DroneDestroyed

Notifie la destruction du drone par son propriétaire : retire l'item (via son `itemUuid`) de son inventaire, supprime l'entité et met à jour `GlobalState.activeDroneNetIds`.

<!-- tabs:start -->

#### **Event (serveur)**

```lua
TriggerServerEvent("sadoj-drone:server:DroneDestroyed")
```

<!-- tabs:end -->

#### sadoj-drone:server:DroneShot

Appelé lorsqu'un joueur tire sur un drone qui ne lui appartient pas. Notifie le propriétaire via `sadoj-drone:client:DroneDestroyed`, retire l'item de son inventaire et nettoie le suivi serveur.

<!-- tabs:start -->

#### **Event (serveur)**

```lua
TriggerServerEvent("sadoj-drone:server:DroneShot", netId --[[ number ]])
```

* **Paramètres:**
  * **netId:** Network ID du drone touché.

<!-- tabs:end -->

#### sadoj-drone:server:PickupBrokenDrone

Permet à un joueur autorisé de ramasser les restes d'un drone détruit et de recevoir l'item `brokenItem` correspondant dans son inventaire.

<!-- tabs:start -->

#### **Event (serveur)**

```lua
TriggerServerEvent("sadoj-drone:server:PickupBrokenDrone", itemName --[[ string ]])
```

* **Paramètres:**
  * **itemName:** Clé du drone dans `Config.Drones`.

<!-- tabs:end -->

#### sadoj-drone:server:DronePickedUpByOther

Appelé lorsqu'un joueur ramasse un drone déployé par un autre joueur. Vérifie les permissions, transfère l'item (avec la batterie restante) vers l'inventaire du ramasseur, notifie l'ancien propriétaire et supprime l'entité. Si le drone est orphelin, supprime simplement l'entité.

<!-- tabs:start -->

#### **Event (serveur)**

```lua
TriggerServerEvent("sadoj-drone:server:DronePickedUpByOther", netId --[[ number ]])
```

* **Paramètres:**
  * **netId:** Network ID du drone ramassé.

<!-- tabs:end -->

