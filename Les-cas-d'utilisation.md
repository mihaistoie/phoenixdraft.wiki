* [Règle de propagation simple](#r%C3%A8gle-de-propagation-simple)
* [Règle de propagation d'interface](#r%C3%A8gle-de-propagation-d'interface)
* Règle de action

### Règle de propagation simple
Exemple : Patrimoine/Fiche Bien : Saisie de catégorie, nature, famille    

Initial les champs catégorie, nature, famille sont vides : 
![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/bien-cfn-1.png)

L’utilisateur saisie la famille "MBU_IMP"
![](https://raw.github.com/mihaistoie/phoenixdraft/master/images/bien-cfn-2.png)


**Règles de propagation  à appliquées :** 

1/ AfterFamilleChanged
```
if (Bien.CodeNature is null) {
  var Famille = LoadFamilleByCode(Bien.CodeFamille);
  Bien.CodeNature = Famille.CodeNature;
}
```
2/ AfterNatureChanged
```
if (Bien.CodeCategorie is null) {
   var Nature = LoadNatureByCode(Bien.CodeNature);
   Bien.CodeCategorie = Nature.CodeCategorie;
}
```
Les règles sont exécutées dans serveur.  

### Règle de propagation d'interface