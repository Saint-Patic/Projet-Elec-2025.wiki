Projet Réalisé par 
* **Demarcq Alexis** 2TL2 HE202384 2TL2
* **Gavage Arthur** HE202431 2TL1
* **Lamand Cyril** HE202387 2TL2
* **Lamand Gaylor** HE202372 2TL1
* **Lemaire Nathan** HE202437 2TL2

# Rapport intermédiaire du projet d’électronique

## Objectifs du projet basés sur l’idée du groupe 

Le concept de notre projet est de simuler un **casino** qui contient plusieurs jeux. Le jeu principal est une **machine à sous**. Grâce à un `joystick` il est possible de lancer une partie qui consiste en une génération de 3 nombres aléatoires, chaque combinaison multiplie la mise. Les gains sont ensuite enregistré dans une base de données ainsi que le nombre de partie joué qui est incrémenté.

D’autres jeux seront rajoutés mais ne seront disponible qu’en ligne sur le site qui sera hébergé par notre `Pi pico W`. Il est aussi possible de joué à la machine à sous sans passer par le joystick et de passer par le site internet. Grâce à la base de données il est aussi possible de s'enregistrer avec un pseudo et avec un suivi de son gain.

## Objectifs personnel

* Alexis : Approfondir mes compétences en électronique et en programmation.

* Arthur : M’améliorer en base de données et en gestion de travail en groupe.

* Cyril :  M’améliorer en microPython et en gestion de travail en groupe.

* Gaylor : Améliorer ma compréhension des bases de données et renforcer ma cohésion de groupe

* Nathan : Grâce à ce projet, je compte améliorer mes compétences et ma logique en programmation en travaillant sur un sujet que je connais moins bien. Utiliser les composants électroniques apporte aussi un plus car même si ça peut être énervant, y travailler reste amusant. 

## Répartition du travail au sein du groupe : 

Concernant la répartition du travail, nous avons opté pour une division de thème par étudiant. Chaque étudiant est en charge de cette partie mais les autres membres du groupe l'aide si besoin : 

- Nathan s'occupe du code micropython et aide au câblage du circuit. Il a aussi fait la simulation wokwi
- Cyril s'est occupé du rapport et a servi d'esclave à Nathan
- Alexis a demandé de faire la partie Fusion360 et a aidé à la simulation wokwi
- Arthur a aidé Alexis et s'occupera du site web
- Gaylor travaille sur la base de données du projet
## Schéma électronique finalisé et définitif de la carte dans Fusion360

![image](https://github.com/user-attachments/assets/21acbe8e-8f09-42a6-8963-721bf1a257ce)


## État d’avancement général

### État d’avancement de la simulation
 
Nous avons premièrement discuté de différentes idées pour notre projet de groupe et nous nous sommes mis d'accord sur l'idée de faire un casino. Certains du groupe l’ont aussi lié avec leur projet de groupe de développement informatique III. Après avoir trouvé l’idée nous avons commencé à faire un premier code directement  sur `Wokwi`, ce qui nous permet de simuler les différents éléments électroniques et donc d'avoir un premier aperçu du rendu du code. Une fois le matériel récupéré nous avons fait les premiers tests sur une breadboard. Une fois le début de projet fonctionnel nous avons attaqué le plan sur `Fusion360`.

### État d’avancement de la programmation

Pour la partie plus programmation, le code du jeu en lui même est fonctionnel. On est capable de lancer une partie puis déterminer le gain (plus la combinaison est rare, plus le gain est grand), l'afficher et recommencer une autre partie et tout cela à partir du matériel physique (un `joystick`, plusieurs `afficheurs 7seg` et un `écran LCD`).

Nous devons encore améliorer notre génération aléatoire, implémenter la base de données et le site internet mais nous n'avons pas besoin de ça pour faire notre `PCB`. 
La génération des chiffres aléatoires se fait pour l'instant via la fonction randint du package random mais on essayerait de faire un autre algorithme pour générer les chiffres