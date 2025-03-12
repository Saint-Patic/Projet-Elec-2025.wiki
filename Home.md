Projet Réalisé par **Demarcq Alexis** 2TL2 HE202384, **Gavage Arthur** HE202431 2TL1, **Lamand Cyril** HE202387, **Lamand Gaylor** HE202372 2TL1, **Lemaire Nathan** HE202437 2TL2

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

Nous avons choisi de nous répartir le travail par petit groupe de deux. Chacun effectue une tâche principale avec l’aide d’un autre membre du groupe. Nathan s’est principalement occupé du code et de la maquette effectuée sur `Wokwi`. Alexis lui s’est occupé de reproduire la maquette sur une breadboard et sur `Fusion360`. Arthur lui est en train de préparer l’interface du site internet, Gaylor lui s’occupe de la création de la base de données. Et Cyril s’occupe du rapport écrit. Mais tout le monde essaye de participer à toute les tâches pour gagner en efficacité et aider les autres membres à repérer des erreurs et améliorer les idées. 

## Schéma électronique finalisé et définitif de la carte dans Fusion360

![image](https://github.com/user-attachments/assets/704ccf30-3a6c-40ff-8d9c-a274de304ab1)


## État d’avancement général

### État d’avancement de la simulation
 
Nous avons premièrement discuté de différentes idées pour notre projet de groupe et nous nous sommes mis d'accord sur l'idée de faire un casino. Certains du groupe l’ont aussi lié avec leur projet de groupe de développement informatique III. Après avoir trouvé l’idée nous avons commencé à faire un premier code directement  sur `Wokwi`, ce qui nous permet de simuler les différents éléments électroniques et donc d'avoir un premier aperçu du rendu du code. Une fois le matériel récupéré nous avons fait les premiers tests sur une breadboard. Une fois le début de projet fonctionnel nous avons attaqué le plan sur `Fusion360`.

### État d’avancement de la programmation

Pour la partie plus programmation, le code du jeu en lui même est fonctionnel. On est capable de lancer un nombre de partie en fonction de la mise puis de générer 3 nombres aléatoire, déterminer le gain, l'afficher et recommencer une autre partie et tout cela à partir du matériel physique (un `joystick`, plusieurs `afficheurs 7seg` et un `écran LCD`).

Nous devons encore améliorer notre génération aléatoire, implémenter la base de données et le site internet mais nous n'avons pas besoin de ça pour faire notre `PCB`. 