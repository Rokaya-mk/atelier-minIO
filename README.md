# TP MinIO – Gestion d'un stockage d'objets avec l'API S3


# Étape 1 : Création du bucket

<img src="screeshots/create_buckets.png" alt="mini-projet-storage">

# Étape 2 : Organisation des objets

- ventes/
- clients/
- logs/
- produits/
- documents/

<img src="screeshots/objects.png" alt="objets">

# Étape 3 : afficher les fichiers

- ventes/ventes.csv
<img src="screeshots/ventes_obj.png" alt="ventes">
- clients/clients.csv
<img src="screeshots/client_obj.png" alt="clients">
- logs/log.txt
<img src="screeshots/log_obj.png" alt="log">
- produits/produits.csv
<img src="screeshots/produit_obj.png" alt="produits">
- documents/document.pdf
<img src="screeshots/documents_obj.png" alt="document">

# Étape 4 : Lister les objets api

<img src="screeshots/postman_liste.png" alt="liste buckets">


# Étape 5 : Télécharger un objet 

<img src="/screeshots/postman_upload_obj.png" alt="">

# Étape 6 : Consulter les métadonnées 

<img src="screeshots/postman_metdonne.png" alt="">


# Étape 7 : Supprimer un objet 

<img src="screeshots/delete_obj.png" alt="">


# Étape 8 : Vérification dans MinIO

<img src="screeshots/verify_delete.png" alt="">

## la différence entre HDFS et MinIO ?

HDFS :Hadoop Distributed File System est un système de fichiers distribué c. Il stocke les fichiers sous forme de blocs répartis sur plusieurs machines.

MinIO est un système de stockage d'objets compatible avec l'API Amazon S3. Les données sont stockées sous forme d'objets dans des buckets et sont accessibles via des requêtes HTTP . 


# Réalisation
Dans ce tp on déployer MinIO avec docker et travailler sur l'interface : crée des buckets et organier les fichierset faire des opération vie postman 
