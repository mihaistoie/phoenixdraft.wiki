* [Règle de propagation simple](#r%C3%A8gle-de-propagation-simple)
* [Règle de propagation d'interface](#r%C3%A8gle-de-propagation-dinterface)
* [Règle de action](#r%C3%A8gle-de-action)

### Règle de propagation simple
Exemple : Patrimoine/Fiche Bien : Saisie de catégorie, nature, famille    

Initial les champs catégorie, nature, famille sont vides : 
![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/bien-cfn-1.png)

L’utilisateur saisie la famille "MBU_IMP"
![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/bien-cfn-2.png)


**Règles de propagation appliquées :** 

1/ AfterNatureChanged
```
if (Bien.CodeCategorie is null) {
   var Nature = LoadNatureByCode(Bien.CodeNature);
   Bien.CodeCategorie = Nature.CodeCategorie;
}
```
2/ AfterFamilleChanged
```
if (Bien.CodeNature is null) {
  var Famille = LoadFamilleByCode(Bien.CodeFamille);
  Bien.CodeNature = Famille.CodeNature;
}
```

**_Les règles sont exécutées dans serveur._** 


### Règle de propagation d'interface

Exemple : Financements/Emprunt : Préfinancement 

Quand on change le mode de préfinancement il y a des champs qui deviennent visibles: 

![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/emprumut-pref-1.png)

![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/emprumut-pref-2.png)

**Règles de interface appliquées :** 

1/AfterModePrefinancementChanged

```
var hasPref = (Emprunt.ModePrefinancement != non);
Emprunt.State.TauxPrefi.IsHidden = !hasPref; 
Emprunt.State.IntPrefi.IsHidden = !hasPref;
Emprunt.ActionsState.CalculatePrefi.IsHidden = !hasPref;	
```

**_Il faut avoir la possibilité de écrire de réglés d'interface._**
* [Règle de propagation simple](#r%C3%A8gle-de-propagation-simple)

###Règle de action
Une réglé d'action c'est une méthode qui est appelé quand l’utilisateur appuie sur un button (link).

Exemples: 
* Financements/Emprunt: l'utilisateur appuie sur le link qui calcule le tableau de remboursement
* Patrimoine/Bien: l'utilisateur appuie sur le link qui fait la mise en service

En fonction de l’état d’objet on peut modifier l’état de l'action:

`Bien.ActionsState.MiseEnService.IsDisabled = true;`