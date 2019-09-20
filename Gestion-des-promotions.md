# Gestion des promotions

* En tant que gestion des promotions, nous sommes en charge de calculer les promotions globales et spécifiques et de les renvoyer aux applications qui en ont besoin. Cependant, toutes les promotions ne sont pas cumulatives et certaines sont prioritaires sur d'autres.

* Nous communiquerons avec les applications suivantes : E-Commerce, CRM, Gestion Commerciale, Catalogue Produit, BI et Gestion Magasin.

# Pour le sprint

* En tant que gestion des promotions, nous voulons récupérer le catalogue de produit, afin de pouvoir le stocker en local dans notre base de données. Nous appellerons la route http://catalogueproduit/api/data pour récupérer les données nécessaires.
   * Notes : Nous discuterons avec le PO de Catalogue produit afin de connaître la structure du Json et ainsi établir notre base de données.
   * Critères d'acceptations : Les données stockées dans notre base de données sont conformes et peuvent être renvoyées après demande et mise en place d’un accès.

* En tant que gestion des promotions, nous voulons récupérer les données client de CRM, afin de pouvoir les stocker dans notre base de données. Nous appellerons la route http://crm/api/data pour récupérer les données nécessaires.
   * Notes : Nous discuterons avec le PO de CRM afin de connaître la structure du Json et ainsi établir notre base de données. Nous aurons également une discussion sur la gestion de la segmentation client afin d'établir au mieux la manière dont elles seront gérées.
   * Critères d'acceptations : Les données stockées dans notre base de données sont conformes et peuvent être renvoyées après demande et mise en place d’un accès.

# Pour le bonus du sprint - Scheduler

* En tant que gestion des promotions, nous voulons pouvoir programmer une requête récurrente afin de mettre à jour le catalogue produit que nous stockons en local.