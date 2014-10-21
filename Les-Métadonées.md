En lieu d’utiliser le protocole odata ($metadata) pour obtenir des métadonnées on va implémenter me propre protocole plus adapté  aux besoins d’une interface utilisateur.

### Le format d’URI :

**Demander le prototype d'une liste des ressources**

`GET serviceRoot/$prototype#People`

**Demander le prototype d'une entité**

`GET serviceRoot/$prototype#People/$entity`


### Les types simples

### Les relations

