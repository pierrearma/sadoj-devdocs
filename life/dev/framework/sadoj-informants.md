# sadoj-informants

> Auteur de la page: SADoJ_Kuro.

---

## Informations

* Auteurs du script: Pierre (exports dynamiques : SADoJ_Kuro)
* Emplacement: `[SCRIPT]/[DARK]/sadoj-informants`

## Utilisation

### Enregistrer ou mettre à jour une information

Cet export vous permet d'injecter dynamiquement une information chez les informateurs PNJ Dark depuis une autre ressource (par exemple pour que l'indice se mette automatiquement à jour si un PNJ ou un point change de position).

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]] = exports["sadoj-informants"]:RegisterInformation(
    key --[[ string ]],
    data --[[ table ]],
    addToGeneral --[[ boolean? ]]
)
```

* **Paramètres:**
  * **key:** Identifiant unique de l'information (ex: `"openroad_contacts"`). Si la clé existe déjà, elle est mise à jour.
  * **data:** Table décrivant l'information :
    * **label** (`string`): Titre affiché dans le menu de l'informateur et comme titre de la note téléphone.
    * **desc** (`string`, optionnel): Description affichée en bas du menu RageUI.
    * **defaultPrice** ou **price** (`number`, optionnel, défaut `0`): Prix en espèces pour obtenir l'information (`0` = gratuit).
    * **getNoteContent** (`function`, requis si `note` absent): Fonction appelée **au moment de l'achat** qui retourne le texte (`string`) envoyé en note sur le smartphone (`lb-phone`).
    * **note** (`string`, requis si `getNoteContent` absent): Texte statique envoyé en note sur le smartphone.
    * **companies** (`table`, optionnel): Liste de noms de gangs/organisations autorisés à voir cette information (vérifié via `exports["sadoj-jobs"]:IsInCompany`). Si vide ou omis, visible par tous.
    * **canSee** (`function`, optionnel): Fonction appelée à l'ouverture du menu retournant `boolean` (`true` pour afficher l'info, `false` pour la masquer). Permet une condition personnalisée (compétence, grade, etc.).
  * **addToGeneral** (`boolean`, optionnel, défaut `true`): Si `true`, ajoute automatiquement la clé dans `Config.generalInformations` (accessible sur tous les informateurs de gangs et organisations, filtrée par `companies` / `canSee` si renseignés).
* **Résultats:**
  * `true` si l'information a bien été enregistrée, `false` si les paramètres sont invalides.

#### **Exemple**

```lua
local function registerMyInfo()
    if GetResourceState("sadoj-informants") ~= "started" then return end

    exports["sadoj-informants"]:RegisterInformation("mon_contact", {
        defaultPrice = 0,
        label = "Contact secret",
        desc = "Connaître la position actuelle du contact.",
        -- Optionnel : restreindre uniquement à certains gangs/organisations
        companies = { "Ballas", "Vagos" },
        -- Optionnel : condition personnalisée supplémentaire
        -- canSee = function() return exports["sadoj-jobs"]:HasSkill("mon_skill") end,
        getNoteContent = function()
            return "Tu trouveras le contact au secteur 7236."
        end
    }, true)
end

-- Enregistrement au démarrage + ré-enregistrement si sadoj-informants redémarre
CreateThread(function()
    Wait(500)
    registerMyInfo()
end)

AddEventHandler("onClientResourceStart", function(resourceName)
    if resourceName == "sadoj-informants" then
        SetTimeout(250, registerMyInfo)
    end
end)
```

<!-- tabs:end -->

### Supprimer une information

Cet export vous permet de retirer proprement une information enregistrée dynamiquement (utile dans `onResourceStop`).

<!-- tabs:start -->

#### **Export (client)**

```lua
local success --[[ boolean ]] = exports["sadoj-informants"]:RemoveInformation(key --[[ string ]])
```

* **Paramètres:**
  * **key:** Identifiant unique de l'information à supprimer.
* **Résultats:**
  * `true` si l'appel est valide, `false` sinon.

<!-- tabs:end -->
