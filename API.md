# Comment utiliser l'API ?

## Introduction

L'api apparait réellement sous sa forme finale en version 2.0. Quasiment toutes les fonctions sont préfixées de GiveAll_. Je les ai classées en 3 catégories distinctes : 
1. Les fonctions d'exécution, qui permettent d'exécuter une commande,
2. Les fonctions d'information, qui retournent une valeur et qui permettent donc d'avoir des informations sur une donnée
3. Les fonctions d'action, qui sont peut utile pour vous car c'est surtout pour manipuler les GUIs etc côté dev.


## Les fonctions d'exécution

#### updateCheck()
La fonction updateCheck permet de notifier un joueur de si le script doit être mis a jour ou non.
```vb
updateCheck(PLAYER)
```

#### GiveAll_init()
La fonction GiveAll_init permet d'initier le script : il recréé toute "l'API" des conditions. Il est fortement déconseillé de l'utiliser, surtout si des GiveAlls sont en cours.
```vb
GiveAll_init()
```

#### GiveAll_newGiveAll()
La fonction GiveAll_newGiveAll permet de créer un nouveau giveall ! Il y a beaucoup de paramètres : 
```vb
GiveAll_newGiveAll(NOM, GROUP, DURÉE, COMPTE A REBOURS, DROPTYPE, CRÉATEUR, CRÉATION, ITEMS)
```
Si vous ne souhaitez pas entrer de groupe, mettez $none. (configurable dans le script).
Le nom doit être du texte.
La durée doit être un entier.
Le compte a rebours doit être un entier
Le drop type doit être "give" ou "drop"
Le créateur doit être du texte
La date de création doit être du texte
Les items doit être une liste d'items

#### GiveAll_newGroup()
La fonction GiveAll_newGroup permet de créer un nouveau groupe. Elle s'utilise comme ceci :
```vb
GiveAll_newGroup(NOM, DURÉE, COMPTE A REBOURS, CRÉATEUR, DATE)
```
La durée et le compte a rebours de sont pas encore utiliser.
Les types des paramètres sont les même que pour GiveAll_newGiveAll()

#### GiveAll_deleteGroup()
La fonction GiveAll_deleteGroup permet de supprimer un groupe. Elle s'utilise comme ceci :
```vb
GiveAll_deleteGroup(NOM)
```
Le nom doit être du texte

#### GiveAll_deleteGiveAll()
La fonction GiveAll_deleteGiveAll permet de supprimer un GiveAll. Elle s'utilise comme ceci :
```vb
GiveAll_deleteGiveAll(NOM)
```
Le nom doit être du texte

#### GiveAll_stop()
La fonction GiveAll_stop permet d'arrêter un GiveAll. Elle s'utilise comme ceci :
```vb
GiveAll_stop(NOM)
```
Le nom doit être du texte

#### GiveAll_purgeGiveAll()
La fonction GiveAll_purgeGiveAll permet de supprimer tous les GiveAlls.
```vb
GiveAll_purgeGiveAll()
```

#### GiveAll_purgeGroup()
La fonction GiveAll_purgeGroup permet de supprimer tous les groupes.
```vb
GiveAll_purgeGroup()
```

#### GiveAll_renameGiveAll()
La fonction GiveAll_renameGiveAll permet de renommer un giveall.
```vb
GiveAll_renameGiveAll(ANCIEN NOM, NOUVEAU NOM)
```
Les deux paramètres doivent être du texte.

#### GiveAll_copyItems()
La fonction GiveAll_copyItems permet de copier les items d'un giveall dans un autre giveall.
```vb
GiveAll_copyItems(GIVEALL IMPORT, GIVEALL EXPORT)
```
Les deux paramètres doivent être du texte.

#### GiveAll_setDropType()
La fonction GiveAll_setDropType permet de changer le type de drop d'un GiveAll.
```vb
GiveAll_setDropType(GIVEALL, TYPE DE DROP)
```
Les deux paramètres doivent être du texte.
Le type de drop doit être "give" ou "drop"

#### GiveAll_removeItem()
La fonction GiveAll_removeItem permet d'enlever un item d'un GiveAll.
```vb
GiveAll_removeItem(GIVEALL, ITEM)
```
Le nom doit être du texte.
Le type doit être un item

#### GiveAll_addCondition()
La fonction GiveAll_addCondition permet d'ajouter une condition à un GiveAll.
```vb
GiveAll_addCondition(GIVEALL, CONDITION, VALEUR)
```
Les trois paramètres doivent être du texte.
La condition doit être une des conditions parmis celle du /ga cond list

#### GiveAll_removeCondition()
La fonction GiveAll_removeCondition permet d'enlever une condition à un GiveAll.
```vb
GiveAll_removeCondition(GIVEALL, CONDITION)
```
Les deux paramètres doivent être du texte.
La condition doit être une des conditions parmis celle du /ga cond list

#### GiveAll_addGaToGroup()
La fonction GiveAll_addGaToGroup permet d'ajouter un GiveAll à un groupe.
```vb
GiveAll_addGaToGroup(GIVEALL, GROUP)
```
Les deux paramètres doivent être du texte.

#### GiveAll_removeGaFromGroup()
La fonction GiveAll_removeGaFromGroup permet d'enlever un GiveAll d'un groupe.
```vb
GiveAll_removeGaFromGroup(GIVEALL, GROUP)
```
Les deux paramètres doivent être du texte.

#### GiveAll_clearGroup()
La fonction GiveAll_clearGroup permet d'enlever tous les GiveAll d'un groupe.
```vb
GiveAll_clearGroup(GROUP)
```
Le paramètres doit être du texte.


## Les fonctions d'informations

#### titre
text

#### titre
text


## Les fonctions d'action

#### titre
text

#### titre
text