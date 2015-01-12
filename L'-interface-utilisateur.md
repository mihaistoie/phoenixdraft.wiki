## L' interface utilisateur
Pour  _construire_ une interface on a besoin de :
* [La description de l’interface (layout)](./L'interface-utilisateur-par-exemple) 
* La description de model (métadonnées) 

Pour _exécuter_ une interface on a besoin de:
* L'interface utilisateur (layout + métadonnées)
* Les données 
* La description contextuelle de model (métadonnées contextuelles) 

Types des formulaires :

* Liste 
  * Fonctions: Sort / Filter / Search / Multiselect  
  * Appliquer des fonction sur un sélection
  
* Formulaire détail
  * Mode consultation 
  * Mode modification 
  * Mode création

* Formulaire type "wizard"

Pour demander une interface utilisateur on utilise toujours le protocole OData:

`serverRoot/ui('ui_name')`

Le [réponse](./L'interface-utilisateur-par-exemple) représente une description de l'interface.

  






  

