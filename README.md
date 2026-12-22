# TP 27 — Mesurer la concurrence sur un stock partagé

[Énoncé du TP sur MLIAEdu](https://mliaedu.toubkalit.com/student/courses/7/labs/271)

## Mettre en place les conditions du test

L’exécution de référence reprend la pile du TP 26 sous Podman, avec le profil `docker` et la base `bookdb_tp27` sur MariaDB. Renseigner `DB_USER` et `DB_PASSWORD` avec le compte MariaDB du poste avant le démarrage de la composition. Avant de lancer la charge, vérifier que les trois `book-service` et `pricing-service` sont **UP**.

![État de la pile avant l’envoi des requêtes](captures/01-services.png)

## Lire les résultats avec et sans service de prix

L’emprunt initial retire une unité du stock de 10 avec un prix de 60. Sur les 50 requêtes suivantes envoyées aux trois instances, 9 obtiennent HTTP **200** et 41 HTTP **409**. Le stock atteint zéro et aucun autre statut n’apparaît.

![Requêtes concurrentes et stock restant](captures/03-charge-stock.png)

Une fois `pricing-service` arrêté, 10 des 30 demandes aboutissent avec `price=0.0`. Les 20 autres obtiennent HTTP **409** lorsque le stock est épuisé.

![Résultats du deuxième test, avec le service de prix arrêté](captures/04-fallback.png)

## Relier les réponses aux mécanismes observés

Le verrou pessimiste fait attendre les transactions concurrentes sur la même ligne de stock. Chaque transaction relit le stock avant de le décrémenter. Une fois le stock à zéro, l’API répond **409** aux nouvelles demandes.

Actuator enregistre cinq appels en échec après les nouvelles tentatives. Sur l’instance du port 8081, le circuit passe à **OPEN** et refuse deux appels. Le prix de repli à zéro permet de poursuivre les emprunts éligibles.

![Compteurs Actuator de retry et de circuit breaker](captures/05-metriques.png)
