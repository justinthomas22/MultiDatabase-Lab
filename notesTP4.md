# Q1
Avec CREATE, relancer le script créerait des doublons.
Les trois CREATE CONSTRAINT imposent le fait que ce soit unique pour certaines propriétés (identifiants) et empêchent les doublons.

# Q2
Pour la requête avec la flèche, il y a 1 résultat "Pixel"
Tandis que sans la flèche, il y a 2 résultats "Pixel" et "Nova"
Le script d'import crée des relations orientées. Certaines relations peuvent pointer vers Krayz plutôt que partir de lui.

# Q3
count(DISTINCT ami) : compte le nombre d'amis différents qui possèdent le jeu.
count(*) : compte le nombre de chemins trouvés. Un même ami peut donc être compté plusieurs fois.

En passant de *1..2 à *1..4 :
Le nombre de lignes de la requête SQL/Cypher reste le même dans le code.
En SQL, il faudrait généralement ajouter des CTE récursives pour parcourir les relations à plusieurs niveaux, ou modifier la requête récursive existante.

# Q4
Parce que Nova possède déjà Stardew Valley.
et cette condition : 
AND NOT (moi)-[:POSSEDE]->(j)
exclut les jeux que Nova possède déjà.

# Q5 
Les deux ports servent à des usages différents :
17474 : interface web Neo4j Browser, utilisée dans le navigateur.
17687 : connexion Bolt, utilisée par l'application C# pour exécuter les requêtes Neo4j.
C'est le même serveur Neo4j, mais avec deux ports pour deux protocoles ou services différents.

# Q6
Le pseudo utilise $pseudo et new { pseudo } pour éviter les injections Cypher et séparer les données de la requête.
La profondeur est interpolée, car la syntaxe *1..N n'accepte pas directement un paramètre classique à cet endroit dans Cypher.

# Q7
Une session par méthode avec await using : chaque opération utilise sa propre session, qui est automatiquement libérée à la fin de l'opération.
Règle commune avec MongoClient et ConnectionMultiplexer : on réutilise les objets de connexion partagés au lieu d'en créer un nouveau à chaque requête, car ils sont conçus pour être partagés.

# Partie 2

# Q8
Les guillemets doubles permettent de respecter les noms sensibles à la casse, comme "Players" et "Pseudo".
PostgreSQL cherche une table appelée players en minuscules. Si seule la table "Players" existe, il renvoie une erreur indiquant que la relation players n'existe pas.

# Q9
UNIQUE ("PlayerId", "Titre") : empêche un joueur d'acheter deux fois le même jeu.
CHECK ("Coins" >= 0) : empêche d'avoir un solde négatif.
échoue car la contrainte coins_positifs interdit un solde inférieur à zéro.

# Q10
1re commande : modifiedCount = nombre de jeux dont le prix a été modifié à 800.
2e commande : modifiedCount = nombre de jeux notés au moins 4,7 dont le prix a été modifié à 1 200.
3e commande : modifiedCount = nombre de jeux de genre FPS dont le prix a été modifié à 0.

Documents réécrits en entier : aucun document n'est remplacé entièrement ; seul le champ prix est modifié avec $set.
En SQL : il aurait fallu exécuter trois requêtes UPDATE avec des clauses WHERE pour les deux dernières.
Si la première commande est exécutée en dernier : tous les prix repassent à 800, ce qui écrase les prix spécifiques de 1 200 et de 0.

# Q11
Non, si le catalogue a été mis en cache avant l'ajout des prix dans MongoDB.
Au maximum pendant la durée restante du TTL (durée de vie) affiché par TTL cache:catalogue:tous.

Quelle commande force la mise à jour ?
DEL cache:catalogue:tous

# Q12
cache:catalogue:tous : stocke le catalogue des jeux en cache pour accélérer les lectures.
classement:global : stocke le classement des joueurs, avec leurs scores, dans un ensemble trié Redis (ZSET).
Les autres clés éventuelles servent selon leur nom aux sessions, aux classements ou à d'autres données mises en cache.

# Q13
PostgreSQL contient les joueurs et leurs soldes : c'est la référence pour les paiements.
Neo4j contient les joueurs et leurs relations sociales : il sert aux recommandations.
Luna peut exister dans PostgreSQL sans exister dans Neo4j, si les données n'ont pas été synchronisées.
Si Luna achète un jeu, le débit peut réussir dans PostgreSQL, mais la mise à jour de Neo4j peut échouer si le nœud Luna est absent. Il faudra alors synchroniser ou créer le nœud manquant.

# Q14
UPDATE "Players"
SET "Coins" = "Coins" - @prix
WHERE "Id" = @id
  AND "Coins" >= @prix;

C'est plus sûr que de lire le solde en C#, car la vérification et le débit sont réalisés dans une seule opération SQL. Deux achats simultanés ne peuvent donc pas utiliser tous les deux le même solde disponible.

# Q15
AnyAsync seul ne suffit pas : deux requêtes simultanées peuvent constater que le jeu n'a pas encore été acheté.
L'index unique PostgreSQL garantit l'absence de doublons.
La violation est interceptée et convertie en DejaPossede.
Neo4j ne doit pas garantir l'achat : PostgreSQL est la source de vérité transactionnelle, tandis que Neo4j représente la possession pour les recommandations.

# Question intermédiaire

Appel -> Résultat HTTP

Nova achète Terraria -> Code 200

Nova achète Baldur's Gate 3 -> Code 200 si son solde suffit

Nova achète Valorant -> Code 200

Nova rachète Valorant -> Code 409

Nova achète Tetris -> Code 404

Luna achète Terraria -> Code 404 si 

GET /social/Nova/recommendations -> Code 200 

# Q16
L'achat échoue avec 409 Jeu déjà acheté si Krayz a déjà acheté Valorant dans PostgreSQL.
Si seul Neo4j indique qu'il possède le jeu, mais pas PostgreSQL, l'achat peut réussir. PostgreSQL est la référence pour les achats réels.
Cela montre que les données importées manuellement dans Neo4j ne correspondent pas forcément aux achats réellement enregistrés.

# Q18
PostgreSQL : 2 requêtes (joueur, puis nombre d'achats).
Redis : 1 requête (rang).
Neo4j : 2 requêtes (amis, jeux possédés).
MongoDB : 1 requête pour récupérer toutes les fiches des jeux.

Pour 200 jeux :
Avec GetByTitlesAsync : 1 requête MongoDB.
Avec une boucle de GetByTitleAsync : 200 requêtes MongoDB.

# Q19
C'est PostgreSQL qui décide que Luna n'existe pas
Oui, car PostgreSQL est la référence pour les joueurs et leurs soldes.

# Q20
Erreur : HTTP : 500 Internal Server Error 
Ombre est débité et l'achat est enregistré dans PostgreSQL.
Ombre croit que l'achat a échoué.
Les 30 secondes correspondent au délai d'attente avant que la connexion à Neo4j échoue.

# Q21
Erreur : HTTP : 409 Conflict, car l'achat existe déjà.

Il n'est pas débité une seconde fois grâce à la contrainte UNIQUE ("PlayerId", "Titre") dans PostgreSQL.

# Q22
Non. PostgreSQL contient l'achat, mais Neo4j ne connaît pas encore la possession de Rocket League. La projection Neo4j est en retard.

# Q23
MERGE crée les nœuds et relations seulement s'ils n'existent pas. Avec CREATE, chaque resynchronisation créerait des relations en double.

# Q24

Donnée -> Système de référence -> Projection(s) -> Reconstruction depuis… -> Retard acceptable ?

Solde de monnaie -> PostgreSQL -> Aucune -> PostgreSQL -> Non

Achat d'Ombre -> PostgreSQL -> Neo4j, Redis -> PostgreSQL -> Oui

Prix courant -> MongoDB -> Cache Redis -> MongoDB -> Oui, temporairement

Prix payé par Ombre -> PostgreSQL -> Aucune -> PostgreSQL -> Non

Meilleures ventes -> PostgreSQL -> Redis -> PostgreSQL -> Oui

Catalogue complet -> MongoDB -> Cache Redis -> MongoDB -> Oui, temporairement

# Q25
Parce que CachedGameCatalog dépend de Redis. Dans le code initial, la panne du cache provoque une erreur au lieu de récupérer les données directement depuis MongoDB.

# Q26
Redis : c'est un cache ou une projection secondaire. On peut continuer sans lui, avec des données partielles ou un accès plus lent.

PostgreSQL : il garantit les soldes et les achats. Si sa disponibilité est compromise, il faut refuser l'opération plutôt que risquer une transaction incorrecte.