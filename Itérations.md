Résumé
======

Itération           | Tasks (Website) | Tasks (emscripten & shaders)
------------------|-----------------|----------------
[1](#itération-1)   | [Créer et gérer des organisations, créer et gérer des projets](#itération-1) | [Créer un shader minimal qui fonctionne et renvoie des données, Coder un shader de Benchmarking](#itération-1)
[2](#itération-2) | [Upload de shaders sur les projets, Les Peers doivent pouvoir cliquer sur un bouton lançant les calculs sur leur machine.](#itération-2) | [Créer un protocole de communication shaders&nbsp;&harr;&nbsp;Serveur](#itération-2)
[3](#itération-3) | [Les peers doivent renvoyer les résultats au serveur](#itération-3) | [Créer un script Docker pour automatiquement créer et lancer un container contenant emsripten au lancement du serveur.](#itération-3)
[4](#itération-4) | [Le serveur doit pouvoir traiter et afficher les résultats pour chaque projet](#itération-4) | [Coder un shader qui exécute une simulation de Monte-Carlo.](#itération-4)
[5](#itération-5) | [Système d'entrée de paramètre pour chaque projet](#itération-5) | [Créer un scheduler afin de répartir le travail entre chaque peer](#itération-5)
[6](#itération-6) | [Intergration du système de compte et droits sur les pages](#itération-6) | [Coder des modèles de shaders réutilisables et paramétriques (BitCoin, Monte-Carlo, etc.)](#itération-6)
[7](#itération-7) | [Outils d'administrations (tous les droits sur le site web)](#itération-7) | [Coder des modèles de shaders réutilisables et paramétriques (BitCoin, Monte-Carlo, etc.) bis](#itération-7)
[8](#itération-8) | [Présentation](#itération-8) | [Présentation](#itération-8)

Détails
=======

Itération 1
-----------

### Objectifs


- Objectif général 
  - Faire un shader minimal qui marche et qui renvoie des données, Coder un shader de Benchmarking. 
  - Création/Gestion/Liste des organisations et projets

- Objectifs détaillés
  - Le shader minimal effectue un simple algorithme et retourne la valeur dans une texture. Le shader tourne sur le processeur graphique du client et va stocker les résultats sous format RGBA.
  - Un utilisateur doit pouvoir créer, gérer et lister des organisations ainsi que leurs projets. Pour ce faire, il disposera de différents formulaires HTML. Une fois ces formulaires validés, les données seront ajoutées à la base de données.

### Durée

Une semaine

### Dates de début et de fin

Du 22 avril au 29 avril 2015

### Partage du travail entre les membres du groupe

Sacha: Création de l'environnement de travail, création de la base de donnée
Fabien: Ajout de divers module frontend, base de style, création des formulaires
Léonard et Henrik: Réfléxion sur les possiblité de communication entre Javascript et les shaders, création des shaders simples et de benchmarking.

### Effort escompté

- Sacha: 8h
- Fabien: 5h
- Léonard et Henrik: 7h

### Bilan de l’itération

#### Degré d’avancement

L'itération a été terminée avec succès. Toutefois, quelques problème de comportement sur les shaders sont à noter.  
Par exemple, les shaders effectuent le calcul à chaque nouvelle frame au lieu d'une seul fois par lancement du script. De plus, le nombre d'opération du langage est très fortement limité et la récupération des données s'avère fastidieuse.

#### Révision des itérations suivantes

Des tests approfondis de faisabilité par rapport à l'utilisation de _fragment shaders_ pour les calculs sont à effectuer.

Tâches ajoutées:
- Léonard et Sacha: faire des tests de faisabilité avec des shaders WebGL. (2h)
- Fabien: faire des tests de faisabilité avec la lib WebCLGL.js. (1h30)

#### Autocritique éventuelle

La communication à distance entre les membres (chat, vidéo-conférence) peut encore être améliorée.

#### Travail accompli

- **Sacha Bron**  
Apprentissage approfondi des différentes technologies utilisées: Meteor.js, MongoDB, différentes glues, WebGL. Implémentation complète des schémas de collections et des formulaires de création des organisations et projets.

- **Fabien Salathe**  
Lecture et apprentissage de la documentation de LESS ainsi que de meteor. Code javascript pour meteor (routes, templates, configuration de Meteor.js). Design du logo.

- **Henrik Akesson**  
Etude de WebGL, HTML/Javascript, développement de _minimalPi.html_, développement d’un shader minimal de benchmark, permettant à l’application de déterminer la puissance d’une machine cliente afin de pouvoir attribuer des processus et intervalles de calcul appropriés (cf _minimalPi_).

- **Léonard Berney**  
Étude de WebGL, implémentation d’un système de types permettant de convertir des entiers et floats en RGBA.
Ecriture de shaders de tests.

#### Effort effectué

- Sacha: 8h
- Fabien: 7h
- Léonard: 5h
- Henrik: 5h

#### Effort prévu

Aucune modification n'est à apporter.

Itération 2
-----------

### Objectifs

- Objectif général
  - Créer un protocole de communication shaders ↔ Serveur
  - Upload de shaders sur les projets, Les Peers doivent pouvoir cliquer sur un bouton lançant les calculs sur leur machine.

- Objectifs détaillés
  - Les shaders exécutés sur les machines des clients doivent retourner des résultats au serveur. Le but côté shaders de cette itération est de mettre en place un protocole de communication qui pourra ensuite permettre au serveur d'interpréter les résultats et aux organisations/utilisateur de les télécharger.
  - Les shaders doivent pouvoir être envoyé sur le serveur, stocké en base de données et rendu sur demande. Les peers doivent pouvoir cliquer sur un bouton téléchargeant le shader et lançant les calculs.

### Durée

Une semaine

### Dates de début et de fin

29 avril au 6 mai 2015

### Partage du travail entre les membres du groupe

- Leonard, Henrik: Protocole shader <-> server
- Fabien: Lancement des calculs à partir d'un clic sur un bouton
- Sacha: Formulaire d'envoi du shader et stockage de ce dernier

### Effort escompté

- Sacha: 6h
- Fabien: 6h
- Léonard et Henrik: 7h

### Bilan de l'itération

#### Abandon des shaders
Un des attraits principaux du projet était de pouvoir bénéficier de la puissance des cartes graphique pour faire du calcul distribué.  
Après plusieurs tests, nous avons réalisé que la technologie WebGL n'était pas encore assez mature pour un tel projet et avons donc dû l’abandonner pour plusieurs raisons:
- Il est incroyablement complexe d'implémenter des algorithmes en WebGL à cause des limitations du langage (peu de fonctions à disposition, manque d'opérateurs, etc.). Les utilisateurs auraient donc dû passer en temps beaucoup trop élevé pour implémenter des algorithmes même basiques.
- Un des plus gros problèmes est que WebGL ne supporte pas la double précision. Faire des gros calculs pour au final n’obtenir que quelques chiffres de précision n'a pas d'intérêt.
- Dans les tests que nous avons effectués, les shaders n'étaient souvent pas portables et fonctionnaient rarement sur plus d'un navigateur.
- Il arrivait fréquemment que, lorsque la charge de calcul était élevée, le driver de la carte graphique plante.

C'est donc toutes ces raisons qui nous ont incités à abandonner WebGL au profit d'asm.js. Les programmes seront nettement plus simple à écrire pour les utilisateurs et fonctionneront sans problème sur chaque navigateur.

#### Travail effectué
- **Sacha**
Création d'un système d'upload de fichiers, création d'une page de gestion de projets.

- **Fabien**
Création d'un bouton permettant de lancer les calculs du côté du client.

- **Léonard, Henrik**
Écriture de shaders de tests et benchmarks, découverte et approfondissement quant à l'impossibilité de continuer d'utiliser WebGL.

#### Changements dans la planification des itérations
- L'itération 3 doit être complètement revue.
- La partie "shaders" des itérations suivantes sera à replanifier en tenant compte des derniers changement de conception.


#### Effort effectué

- Sacha: 5h
- Fabien: 2h
- Léonard: 5h
- Henrik: 3h

#### Effort prévu

La replanification des itérations va demander une légère charge de travail supplémentaire.  
Cependant, l'utilisation d'_asm.js_ sera probablement un gain de temps, étant donné que tous les tests seront fait dans des langages connus des développeurs.

Itération 3
------------

### Objectif

- Objectif général

  - Creer un script Docker qui doit créer un container et installer emscripten au démarrage du serveur.

- Objectifs détaillés

  - Le but d'avoir un container pour contenir emscripten est d'augmenter la sécurité du serveur.
  - Un utilisateur envoyant du code malicieux ne pourra pas récupérer de données liées au serveur, car un container ne peux pas accéder au système hôte.
  - Dans le cas où le container est corrompu, il suffit de le détruire et de le recréer avec le même script.

### Durée

Une semaine

### Dates de début et de fin

Du 6 mai au 13 mai 2015

### Partage du travail entre les membres du groupe

- Sacha & Fabien : partie serveur, gestion des résultats
- Léonard : écrire le dockerFile
- Henrik : Interpréter les valeurs de retour (RGBA) selon le type voulu du projet

### Effort escompté  

- Sacha: 5h
- Fabien: 6h
- Léonard et Henrik: 8h


Itération 4
------------

### Objectifs


- Objectif général

  - Le serveur doit pouvoir traiter et afficher les résultats pour chaque projet, faire un scheduler afin de répartir le travail entre chaque peer. Coder un shader qui exécute une simulation de Monte-Carlo.


- Objectifs détaillés

  - Les résultats des calculs distribués doivent être présenté de la manière la plus pratique pour chaque organisation. Pour cela, les données seront affichées dans différents format, selon le choix de l'utilisateur. Les formats gérer seront en tout cas Json et XML. Ces données pourront aussi être téléchargées.
  - La création d'un shader effectuant une simulation de Monte-Carlo est un très bon exemple de calcul distribué. Ce shader nous permettra de tester en profondeur et d'améliorer l'entier de notre système.
  - Les simulations de Monte-Carlo requièrent de pouvoir générer une grande quantité de nombres aléatoires, ce qui n'est pas directement possible en WebGL. Il va donc falloir implémenter un générateur de nombres aléatoires qui pourra aussi être réutilisé plus tard.

#### Durée

Une semaine

#### Dates de début et de fin

Du 13 mai au 20 mai 2015

#### Partage du travail entre les membres du groupe

- Sacha & Fabien : partie web
- Henrik & Leonard : coder un scheduler

#### Effort escompté  

- Sacha: 8h
- Fabien: 5h
- Léonard et Henrik: 7h


Itération 5
------------

### Objectifs

- Objectif général

  - Système d'entrée de paramètre pour chaque projet, coder un scheduler afin de répartir le travail entre chaque peer.

- Objectifs détaillés
  
  - Création d'une collection destinée à l'enregistrement des paramètres des projets.
  - Mise en place d'un formulaire complexe afin de permettre à l'utilisateur d'entrer des séries de paramètres. Ce formulaire doit permettre un maximum de souplesse dans le but de supporter un nombre maximum de cas d'utilisation des shaders. Ces différents paramètres seront ensuite entrer dans la base de données et envoyées au peer en même temps que le shader associé.
  - Mise en place d'un scheduler permettant de répartir les calculs à effectuer entre les différents peers. Ce scheduler doit gérer une file d'attente de tâches à effectuer pour chaque projet, puis les répartir au mieux (selon la puissance des peers, si possible). Si une tâche ne peut pas être effectuée entièrement par un peer (déconnexion, crash, etc.), la tâche est alors remise dans la file du scheduler.

#### Durée

Une semaine

#### Dates de début et de fin

Du 20 mai au 27 mai 2015

#### Partage du travail entre les membres du groupe

- Sacha & Fabien : partie web
- Henrik & Leonard : coder un scheduler

#### Effort escompté 

- Sacha: 4h
- Fabien: 5h
- Léonard et Henrik: 11h

Itération 6
------------

### Objectifs

- Objectif général (résumé) en une phrase

  - Intégration du système de compte et droits sur les pages. Coder un shader calculant une fractale (probablement Mandelbrot).

- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories  

  - Créer des shaders réutilisables et permettant de tester les limites du système.
  - Un shader calculant une fractale est intéressant dans la mesure où il permettra de tester la capacité du système à traiter une grande quantité de données. De plus il est intéressant d'avoir un résultat visuel.
  - Créer les nouvelles entrées dans la base de donnée
  - Possibilité de voir les comptes utilisateurs, modifier leurs droits

#### Durée

Une semaine pour la partie web, deux semaines pour les shaders

#### Dates de début et de fin

Du 27 mai au 3 juin 201

#### Partage du travail entre les membres du groupe

Sacha: Création du modèle dans la base de donnée
Fabien: Création de l'interface (basic) pour interfacer avec la base de donnée
Henrik: Création du shader de minage bitcoin
Leonard: Création du shader fractal

#### Effort escompté  

- Sacha: 4h
- Fabien: 4h
- Léonard et Henrik: 8h

Itération 7
------------

### Objectifs

- Objectif général (résumé) en une phrase

  - Outils d'administrations (tous les droits sur le site web) et coder des modèles de shaders réutilisables et paramétriques (bis). Création d'une API basique implémentant quelques fonctions nécessaires en WebGL.

- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories  

  - Créer des shaders réutilisables comme Monte Carlo, minage de bitcoins etc.
  - Créer une nouvelle vue pour afficher l'administration
  - Possibilité de voir les gens connecté en live, modifier, bannir des comptes etc.


#### Durée

Une semaine

#### Dates de début et de fin

Du 3 juin au 10 juin 2015

#### Partage du travail entre les membres du groupe

- Sacha & Fabien: Création de l'interface admin
- Henrik: Création du shader de minage bitcoin
- Leonard: Création du shader monte carlo et autre cas

#### Effort escompté  
- Sacha: 9h
- Fabien: 9h
- Léonard et Henrik: 10h