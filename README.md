
# **LAB 3: Versionnement des données et pipelines ML avec DVC**

-Étape 1 : Initialisation de DVC dans le projet
<img width="1240" height="654" alt="image" src="https://github.com/user-attachments/assets/930ea7f6-13ff-468e-b0ce-ee30e4e8c5c3" />

Lancement l’initialisation de DVC :
<img width="1287" height="677" alt="image" src="https://github.com/user-attachments/assets/aa66f90f-d1bd-49f2-8e40-54d9167f6e17" />

Vérifie les fichiers créés 
<img width="1215" height="471" alt="image" src="https://github.com/user-attachments/assets/5cef089c-91ad-4eab-9e54-3d9811ae9e0e" />


Étape 2 : Versionner les données brutes avec DVC

1.Ajoute du dataset au suivi DVC :

<img width="1393" height="284" alt="image" src="https://github.com/user-attachments/assets/fa4882c2-3520-44e5-b91a-097f3ff607a3" />

<img width="1390" height="239" alt="image" src="https://github.com/user-attachments/assets/d7276d20-ee8d-40a6-b66f-b2b98acfe3ca" />
data/raw.csv n’est plus suivi par Git

Étape 3 : Configuration d’un remote DVC

Créeation un dossier de remote :

<img width="1125" height="298" alt="image" src="https://github.com/user-attachments/assets/89ec0a64-eeeb-4fa1-b34b-78aa3a90c91b" />


Étape 4 : Push des données dans le remote DVC

<img width="1132" height="584" alt="image" src="https://github.com/user-attachments/assets/0e213372-eaa6-4e43-be60-84020dcfe50b" />

Étape 5 : imulation d’une collaboration : supprimer localement et récupérer depuis DVC

<img width="992" height="597" alt="image" src="https://github.com/user-attachments/assets/2b7b8cf2-72ad-4743-880b-473a6658f37a" />


Récupèration du  dataset via DVC

<img width="987" height="218" alt="image" src="https://github.com/user-attachments/assets/f312c9d8-9663-46c4-94b2-5df666eb9a55" />

<img width="1195" height="512" alt="image" src="https://github.com/user-attachments/assets/4f661212-6fbf-45d1-9af7-b2107e73ce43" />

Étape 6 : Création d’un pipeline reproductible dvc.yaml

<img width="1329" height="662" alt="image" src="https://github.com/user-attachments/assets/fcc8f10f-c4a7-4b29-b903-3b0a17ded0b0" />

Versionnement :

<img width="1544" height="257" alt="image" src="https://github.com/user-attachments/assets/e9cde401-1a63-43bd-bfa3-7fbb1f2f66ce" />


Étape 7 : Reproduire automatiquement tout le pipeline
<img width="1140" height="374" alt="image" src="https://github.com/user-attachments/assets/11afaee5-712b-4846-bf0b-ab67f1293fb9" />

<img width="1598" height="721" alt="image" src="https://github.com/user-attachments/assets/90091b4d-7045-47b2-bba5-7c3addebb4b7" />



# **LAB 4 :  Mise en place d’un pipeline CI/CD complet pour un projet Machine Learning**


Étape 1 : Créer le dépôt GitHub et connecter le remote

<img width="1009" height="320" alt="image" src="https://github.com/user-attachments/assets/65883d9a-db41-4b74-a544-61df582e5ea4" />

<img width="1204" height="639" alt="image" src="https://github.com/user-attachments/assets/40afd14c-fd71-45c7-b0c2-ce4b2dff3e16" />

Étape 2 : Définir les secrets GitHub

<img width="1310" height="946" alt="image" src="https://github.com/user-attachments/assets/0f4a4785-f582-4333-ad6a-caae619a4407" />

<img width="1274" height="975" alt="image" src="https://github.com/user-attachments/assets/8f03df5e-329e-4405-a540-562dae5b6290" />

Étape 3 : Créer le workflow CI/CD

<img width="1969" height="922" alt="image" src="https://github.com/user-attachments/assets/f14d3c5a-4be7-4b70-bd90-3785776c6beb" />


<img width="935" height="908" alt="image" src="https://github.com/user-attachments/assets/35339132-b4ce-4f9d-bf50-922c66b957ce" />

<img width="1286" height="443" alt="image" src="https://github.com/user-attachments/assets/9a67b2f6-7aa5-4e47-a81e-dcd523440adc" />

Étape 4 : Commit et push
<img width="1266" height="686" alt="image" src="https://github.com/user-attachments/assets/43648957-31b2-459c-9a84-d965deb974a7" />


# **Lab 5 : Du Notebook au Déploiement Conteneurisé d’un Modèle de Machine Learning**

Étape 1 : Vérifier l’installation de Docker

<img width="751" height="68" alt="image" src="https://github.com/user-attachments/assets/1253bd2e-fb14-4a54-af9d-45ec3568bd0f" />


Étape 2 : Lancer un serveur Nginx dans un conteneur


<img width="1238" height="440" alt="image" src="https://github.com/user-attachments/assets/479fcecd-813f-4a3f-90f3-7e9b9957aa84" />

<img width="1345" height="575" alt="image" src="https://github.com/user-attachments/assets/b0b42410-e8f7-447d-85b0-835f60d79ebe" />

<img width="1204" height="519" alt="image" src="https://github.com/user-attachments/assets/45111857-30be-46ea-8f02-fa97ed0553bd" />


<img width="1106" height="134" alt="image" src="https://github.com/user-attachments/assets/47b462de-9075-4926-9887-2801f3cbe5f6" />

Étape 3 : Ouvrir un shell Linux isolé dans un conteneur

<img width="1318" height="293" alt="image" src="https://github.com/user-attachments/assets/5626ec70-7509-4f27-a9c9-1193cbd0aca7" />

<img width="1308" height="749" alt="image" src="https://github.com/user-attachments/assets/12e647c6-438e-44dc-af73-76fba2b4201e" />


<img width="1326" height="693" alt="image" src="https://github.com/user-attachments/assets/67897fe2-b6ab-4639-a881-e4cf14d9d760" />

<img width="1324" height="659" alt="image" src="https://github.com/user-attachments/assets/f8e9f735-0edc-421f-9056-08d22e9e8ea4" />

Étape 4 : Comprendre la structure d’une commande docker run


<img width="1266" height="409" alt="image" src="https://github.com/user-attachments/assets/b34aefb9-04bc-4e49-86d3-b95d55be27e8" />


Étape 5 : Conteneuriser l’API churn du projet mlops-lab-01 

<img width="1338" height="648" alt="image" src="https://github.com/user-attachments/assets/7799d3a4-3fe8-4523-82fc-183b631053c1" />

<img width="955" height="946" alt="image" src="https://github.com/user-attachments/assets/c8dd849c-7c7a-4e9d-b50c-1df0a07f35da" />


Étape 6 : Créer un fichier requirements.txt pour l’image Docker

<img width="1399" height="957" alt="image" src="https://github.com/user-attachments/assets/8fae01f1-7aaa-4763-bfa8-4a47fc3a5205" />

Étape 7 : Créer un Dockerfile pour l’API churn

<img width="1258" height="1246" alt="image" src="https://github.com/user-attachments/assets/b31df113-6906-4db8-89d7-c9ebbea24fe3" />

Étape 8 :Préparer un modèle actif avant de construire l’image

<img width="959" height="323" alt="image" src="https://github.com/user-attachments/assets/9637646c-cc52-4a9e-9658-d4e3c85eea89" />

<img width="958" height="152" alt="image" src="https://github.com/user-attachments/assets/c80e5713-43ae-4663-9b49-3d20c2bd6413" />

Étape 9 : Construire l’image Docker du projet churn


<img width="949" height="890" alt="image" src="https://github.com/user-attachments/assets/49c25e40-1e0b-4503-b47c-55d5b632ef52" />


Étape 10 : Lancer l’API churn dans un conteneur

<img width="1149" height="884" alt="image" src="https://github.com/user-attachments/assets/1ff0c82f-8419-4758-a02a-0b7e5a102401" />
Teste d'une requête POST /predict

<img width="918" height="370" alt="image" src="https://github.com/user-attachments/assets/754ec57a-c9e3-4f52-a90d-72279e4ae5b1" />

Étape 11 : Vérifier les logs générés à l’intérieur du conteneur

<img width="1180" height="514" alt="image" src="https://github.com/user-attachments/assets/0c8a7098-bcd5-4a35-ad35-c1f7c790eea9" />

Étape 12 : Orchestration locale avec Docker Compose

<img width="1143" height="909" alt="image" src="https://github.com/user-attachments/assets/cd02236d-fc84-4cba-8e78-c6e813b8e302" />


Étape 13 : Démarrer l’API via Docker Compose

<img width="1708" height="425" alt="image" src="https://github.com/user-attachments/assets/54012791-bb4b-4c1c-9283-488cd9e2adc4" />

<img width="1505" height="820" alt="image" src="https://github.com/user-attachments/assets/014f46a1-35fd-4bed-b6db-0aa52296b2e2" />

Étape 14 : lancer les services en arrière-plan et observer les logs

<img width="1387" height="511" alt="image" src="https://github.com/user-attachments/assets/03533241-141b-4d4e-b528-aa8689dff9fb" />

<img width="1450" height="906" alt="image" src="https://github.com/user-attachments/assets/841eb3ca-6b0f-45e2-a359-466d7e3ebd93" />

Testons /health et /predict pendant que les logs défilent.

<img width="1429" height="175" alt="image" src="https://github.com/user-attachments/assets/702afcdf-c53a-4139-8605-abecd9fadef6" />


<img width="1418" height="237" alt="image" src="https://github.com/user-attachments/assets/26e602c4-da72-482c-aeba-ad7ce38f3bc6" />
Étape 15 : liant  Docker Compose au reste du cours (Git + DVC)


<img width="1202" height="62" alt="image" src="https://github.com/user-attachments/assets/ce288f7f-c1fa-4eba-8369-f230de116eef" />

<img width="1196" height="197" alt="image" src="https://github.com/user-attachments/assets/05f593b8-335a-4d3e-853c-8d6e74444f17" />
