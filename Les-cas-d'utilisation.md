* [Règle de propagation simple](#r%C3%A8gle-de-propagation-simple)
* Règle de propagation complexe

### Règle de propagation simple
Exemple : Patrimoine/Fiche Bien : Saisie de catégorie, nature, famille    

Initial les champs catégorie, nature, famille sont vides : 
L’utilisateur saisie la famille « MBU_IMP »

**Règles de propagation  à appliquer :** 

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