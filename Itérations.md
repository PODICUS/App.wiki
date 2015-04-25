Résumé
======

Itération           | Tasks (Website) | Tasks (Shaders)
------------------|-----------------|----------------
[1 (9)](#itération-1)   | [Créer et gérer des organisations, créer et gérer des projets](#itération-1) | [Créer un Shader minimal qui fonctionne et renvoie des données, Coder un Shader de Benchmarking](#itération-1)
[2 (10)](#itération-2) | [Upload de Shaders sur les projets, Les Peers doivent pouvoir cliquer sur un bouton lançant les calculs sur leur machine.](#itération-2) | [Créer un protocole de communication Shaders&nbsp;&harr;&nbsp;Serveur](#itération-2)
[3 (11)](#itération-3) | [Les peers doivent renvoyer les résultats au serveur](#itération-3) | [Convertir des floats depuis IEEE 754 vers des pixels en RGBA. Interpréter les valeurs de retour (RGBA) selon le type voulu du projet](#itération-3)
[4 (12)](#itération-4) | [Le serveur doit pouvoir traiter et afficher les résultats pour chaque projet](#itération-4) | [Coder un Shader qui exécute une simulation de Monte-Carlo.](#itération-4)
[5 (13)](#itération-5) | [Système d'entrée de paramètre pour chaque projet](#itération-5) | [Créer un scheduler afin de répartir le travail entre chaque peer](#itération-5)
[6 (14)](#itération-6) | [Intergration du système de compte et droits sur les pages](#itération-6) | [Coder des modèles de Shaders réutilisables et paramétriques (BitCoin, Monte-Carlo, etc.)](#itération-6)
[7 (15)](#itération-7) | [Outils d'administrations (tous les droits sur le site web)](#itération-7) | [Coder des modèles de Shaders réutilisables et paramétriques (BitCoin, Monte-Carlo, etc.) bis](#itération-7)
[8 (16)](#itération-8) | [Présentation](#itération-8) | [Présentation](#itération-8)

Détails
=======

Itération 1
-----------
### Objectifs

- Objectif général (résumé) en une phrase
Faire un Shader minimal qui marche et qui renvoie des données, Coder un Shader de Benchmarking
- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories
  * Gestion (Spécification/Conception/Rédaction/..)
        - Le shader tourne sur le processeur graphique du client et va stocker les résultats sous format RGBA.

  * Développement de l'infrastructure
  * Développement des fonctionnalités//Fonctionnalités web
    1. Les décrire en faisant référence aux cas d’utilisation
    2. Dire si le cas d’utilisation est réalisé en entier ou partiellement

    Dans le cas où le cas d’utilisation est réalisé partiellement (ce qui est souvent le cas):
        - Dire alors quelles étapes sont développées
        - Dire ce que l’on pourra voir & faire

    3. Dire encore s’il s’agit d’un développement définitif ou d’un développement qui sera amélioré dans des itérations ultérieures (par exemple du point de vue de l’interface Homme-Machine)


### Durée
(en nombre de semaines, normalement une semaine)

### Dates de début et de fin
Une itération commence normalement le jour du labo.

Partage du travail entre les membres du groupe
Indiquer les responsabilités de chacun si ces dernières ont été planifiées à l’avance

### Effort escompté
1. Effort total (cumul des heures de travail pour l’ensemble des membres du groupe)
  - En moyenne (sur l’ensemble du projet), compter 6 périodes (environ 5h30) de travail par personne par semaine. Toutefois, d’une itération à l’autre, cela peut varier.

2. Si le travail a été partagé entre les différents membres du groupe, indiqué l’effort escompté pour chacun des membres du groupe

### Bilan d’une itération

- Degré d'avancement dans la mise en œuvre des objectifs prévus pour cette itération
- Révision de(s) itération(s) suivante(s)
	- Mentionner les changements éventuels avec ce qui était prévu initialement (objectifs, partage du travail, effort prévu pour chacun, changement de rôle des participants..)
	- Apporter des précisions éventuelles
- Autocritique éventuelle, ce qui aurait pu être amélioré (du point de vue de la gestion de projet)
- Par collaborateur (partie personnelle, rédigée par chacun des collaborateurs)
	- Description du travail accompli, difficultés rencontrées, autocritique éventuelle
	- Effort effectué et effort prévu (à commenter)


Itération 2
-----------
### Objectifs

- Objectif général (résumé) en une phrase
  - Créer un protocole de communication Shaders ↔ Serveur

- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories
 * Gestion (Spécification/Conception/Rédaction/..)
    - 	Les shaders exécutés sur les machines des clients doivent retourner des résultats au serveur. Le but côté shaders de cette itération est de mettre en place un protocole de communication qui pourra ensuite permettre au serveur d'interpréter les résultats et aux organisations/utilisateur de les télécharger.

 * Développement de l'infrastructure
	  
 * Développement des fonctionnalités
		  1. Les décrire en faisant référence aux cas d’utilisation
		  2. Dire si le cas d’utilisation est réalisé en entier ou partiellement
    			- Dans le cas où le cas d’utilisation est réalisé partiellement (ce qui est souvent le cas):

    		a. Dire alors quelles étapes sont développées

    b. Dire ce que l’on pourra voir & faire

  	3. Dire encore s’il s’agit d’un développement définitif ou d’un développement qui sera amélioré dans des itérations ultérieures (par exemple du point de vue de l’interface Homme-Machine)

Le protocole pourra être adapté en fonction du développement des autres fonctionnalités.


#### Durée
(en nombre de semaines, normalement une semaine)
1

#### Dates de début et de fin
Une itération commence normalement le jour du labo.
07/05 - 13/05
Partage du travail entre les membres du groupe
Indiquer les responsabilités de chacun si ces dernières ont été planifiées à l’avance
Leonard, Henrik - Protocole shader <-> server
Fabien, Sacha - ??

#### Effort escompté
1. Effort total (cumul des heures de travail pour l’ensemble des membres du groupe)
	- En moyenne (sur l’ensemble du projet), compter 6 périodes (environ 5h30) de travail par personne par semaine. Toutefois, d’une itération à l’autre, cela peut varier.

2. Si le travail a été partagé entre les différents membres du groupe, indiqué l’effort escompté pour chacun des membres du groupe

#### Bilan d’une itération

- Degré d'avancement dans la mise en œuvre des objectifs prévus pour cette itération
- Révision de(s) itération(s) suivante(s)
	- Mentionner les changements éventuels avec ce qui était prévu initialement (objectifs, partage du travail, effort prévu pour chacun, changement de rôle des participants..)
	- Apporter des précisions éventuelles
- Autocritique éventuelle, ce qui aurait pu être amélioré (du point de vue de la gestion de projet)
- Par collaborateur (partie personnelle, rédigée par chacun des collaborateurs)
	- Description du travail accompli, difficultés rencontrées, autocritique éventuelle
	- Effort effectué et effort prévu (à commenter)



Itération 3
------------

### Objectif
- Objectif général (résumé) en une phrase  
Côté Shaders: Convertir des floats depuis IEEE 754 vers des pixels en RGBA. Interpréter les valeurs de retour (RGBA) selon le type voulu du projet  
- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories  
  	* Gestion (Spécification/Conception/Rédaction/..)

  	* Développement de l'infrastructure

  	* Développement des fonctionnalités
 
   		1. Les décrire en faisant référence aux cas d’utilisation
   		2. Dire si le cas d’utilisation est réalisé en entier ou partiellement

      * Dans le cas où le cas d’utilisation est réalisé partiellement (ce qui est souvent le cas):
    * Dire alors quelles étapes sont développées
    * Dire ce que l’on pourra voir & faire  
  				On pourra interpréter les résultats graphiques des shaders en différents types.   
   3. Dire encore s’il s’agit d’un développement définitif ou d’un développement qui sera amélioré dans des itérations ultérieures (par exemple du point de vue de l’interface Homme-Machine)  


#### Durée  
(en nombre de semaines, normalement une semaine)  

#### Dates de début et de fin   
Une itération commence normalement le jour du labo.  

Partage du travail entre les membres du groupe  
Indiquer les responsabilités de chacun si ces dernières ont été planifiées à l’avance  

#### Effort escompté  
1. Effort total (cumul des heures de travail pour l’ensemble des membres du groupe)  
  	- En moyenne (sur l’ensemble du projet), compter 6 périodes (environ 5h30) de travail par personne par semaine. Toutefois, d’une itération à l’autre, cela peut varier.  

2. Si le travail a été partagé entre les différents membres du groupe, indiqué l’effort escompté pour chacun des membres du groupe  

#### Bilan d’une itération  

- Degré d'avancement dans la mise en œuvre des objectifs prévus pour cette itération  
- Révision de(s) itération(s) suivante(s)  
	- Mentionner les changements éventuels avec ce qui était prévu initialement (objectifs, partage du travail, effort prévu pour chacun, changement de rôle des participants..)  
	- Apporter des précisions éventuelles  

- Autocritique éventuelle, ce qui aurait pu être amélioré (du point de vue de la gestion de projet)  
- Par collaborateur (partie personnelle, rédigée par chacun des collaborateurs)  
	- Description du travail accompli, difficultés rencontrées, autocritique éventuelle  
	- Effort effectué et effort prévu (à commenter)

Itération 4
------------

### Objectifs

Le serveur doit pouvoir traiter et afficher les résultats pour chaque projet, faire un scheduler afin de répartir le travail entre chaque peer. Coder un shader qui exécute une simulation de Monte-Carlo.
 - Gestion (Spécification/Conception/Rédaction/..)
 - Développement de l'infrastructure  
 - Développement des fonctionnalités  
     - Les résultats des calculs distribués doivent être présenté de la manière la plus pratique pour chaque organisation. Pour cela, les données seront affichées dans différents format, selon le choix de l'utilisateur. Les formats gérer seront en tout cas Json et XML. Ces données pourront aussi être téléchargées.
     - La création d'un shader effectuant une simulation de Monte-Carlo est un très bon exemple de calcul distribué. Ce shader nous permettra de tester en profondeur et d'améliorer l'entier de notre système.
     - Les simulations de Monte-Carlo requièrent de pouvoir générer une grande quantité de nombres aléatoires, ce qui n'est pas directement possible en WebGL. Il va donc falloir implémenter un générateur de nombres aléatoires qui pourra aussi être réutilisé plus tard.

#### Durée
Une semaine

#### Dates de début et de fin

#### Partage du travail entre les membres du groupe

Itération 5
------------

### Objectifs

Système d'entrée de paramètre pour chaque projet, coder un scheduler afin de répartir le travail entre chaque peer.
 - Gestion (Spécification/Conception/Rédaction/..)
 - Développement de l'infrastructure  
     - Création d'une collection destinée à l'enregistrement des paramètres des projets.

 - Développement des fonctionnalités  
     - Mise en place d'un formulaire complexe afin de permettre à l'utilisateur d'entrer des séries de paramètres. Ce formulaire doit permettre un maximum de souplesse dans le but de supporter un nombre maximum de cas d'utilisation des shaders. Ces différents paramètres seront ensuite entrer dans la base de données et envoyées au peer en même temps que le shader associé.
     - Mise en place d'un scheduler permettant de répartir les calculs à effectuer entre les différents peers. Ce scheduler doit gérer une file d'attente de tâches à effectuer pour chaque projet, puis les répartir au mieux (selon la puissance des peers, si possible). Si une tâche ne peut pas être effectuée entièrement par un peer (déconnexion, crash, etc.), la tâche est alors remise dans la file du scheduler.

#### Durée
Une semaine

#### Dates de début et de fin

#### Partage du travail entre les membres du groupe


Itération 6
------------

### Objectifs

- Objectif général (résumé) en une phrase  
Intégration du système de compte et droits sur les pages. Coder un shader calculant une fractale (probablement Mandelbrot).

- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories  

 a. Gestion (Spécification/Conception/Rédaction/..)
     - Créer des shaders réutilisables et permettant de tester les limites du système.
     - Un shader calculant une fractale est intéressant dans la mesure où il permettra de tester la capacité du système à traiter une grande quantité de données. De plus il est intéressant d'avoir un résultat visuel.

 b. Développement de l'infrastructure  
     - Créer les nouvelles entrées dans la base de donnée

 c. Développement des fonctionnalités
     - Possibilité de voir les comptes utilisateurs, modifier leurs droits

#### Durée
Une semaine pour la partie web, deux semaines pour les shaders

#### Dates de début et de fin

#### Partage du travail entre les membres du groupe
Sacha: Création du modèle dans la base de donnée
Fabien: Création de l'interface (basic) pour interfacer avec la base de donnée
Henrik: Création du shader de minage bitcoin
Leonard: Création du shader fractal


Itération 7
------------

### Objectifs

- Objectif général (résumé) en une phrase  
Outils d'administrations (tous les droits sur le site web) et coder des modèles de Shaders réutilisables et paramétriques (bis). Création d'une API basique implémentant quelques fonctions nécessaires en WebGL.

- Objectifs détaillés à classer dans l’une ou l’autre parmi 3 catégories  

 	a. Gestion (Spécification/Conception/Rédaction/..)
        		- Créer des shaders réutilisables comme Monte Carlo, minage de bitcoins etc.

 	b. Développement de l'infrastructure  
        		- Créer une nouvelle vue pour afficher l'administration

 	c. Développement des fonctionnalités
        		- Possibilité de voir les gens connecté en live, modifier, bannir des comptes etc.


#### Durée
Une semaine

#### Dates de début et de fin

#### Partage du travail entre les membres du groupe
Sacha & Fabien: Création de l'interface admin
Henrik: Création du shader de minage bitcoin
Leonard: Création du shader monte carlo
