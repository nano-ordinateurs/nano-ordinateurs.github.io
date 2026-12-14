# Les langages C et C++

Le C est un langage impératif **compilé** créé au début des années 1970 par Dennis Ritchie. En 1973, il a servi à réécrire Unix. Il est encore aujourd'hui le langage le plus utilisé pour programmer les microcontrôleurs.

Compilé veut dire que le code est traduit en langage machine **avant** d'être envoyé sur la carte. C'est l'inverse de MicroPython, où la carte lit et exécute notre script ligne par ligne.

D'ailleurs, le firmware de MicroPython est écrit en C.

Le C++ est un langage orienté objet basé sur le C qui permet une gamme étendue d'opérations.


# Pourquoi le langage C?

Le C est un langage très simple à implémenter, en d'autres termes un compilateur C est très facile à mettre en place. Le langage ne contient qu'une trentaine de mots-clés. C'est pour ça que presque tous les microcontrôleurs ont un compilateur C.

La proximité du C à l'assembleur est aussi un atout majeur.

Au final, un programme en C est :

- Plus rapide, puisqu'il n'y a pas d'interpréteur.
- Plus petit, puisqu'on ne garde que ce qui est utilisé.
- Plus prévisible, ce qui est important quand un signal doit arriver au bon moment.


# Pourquoi le langage C++?

Le C++ a bien plus de fonctionnalités disponibles dans sa librairie standard. Par exemple, l'usage de tableaux dynamiques est possible sans `malloc()` grâce à la classe `std::vector`.

```cpp linenums="1"
#include <vector>

std::vector<int> mesures;   // tableau vide
mesures.push_back(42);      // la taille augmente toute seule
mesures.push_back(17);
// mesures.size() vaut 2, et la mémoire est libérée automatiquement
```


# Les difficultés du langage

## 1. La gestion de la mémoire.

Contrairement à bien d'autres langages, la mémoire est gérée par le programmeur. Si la mémoire utilisée par le programme ne peut être connue au lancement du programme, il faut qu'elle soit allouée lors de son exécution de manière **dynamique**.

- La mémoire réservée avec `malloc()` doit être libérée avec `free()`. Sinon, la mémoire se remplit petit à petit jusqu'au plantage.
- Le C ne vérifie pas les limites d'un tableau. Écrire en dehors ne donne aucune erreur, on écrase simplement autre chose.

```c linenums="1"
int mesures[10];      // cases 0 à 9
mesures[10] = 42;     // hors du tableau, aucune erreur!

char *tampon = malloc(32);
// ... on utilise le tampon ...
free(tampon);         // ne pas oublier!
```

## 2. La connaissance requise

- Il faut comprendre comment utiliser un compilateur. Il faut compiler, puis flasher, avant de pouvoir tester quoi que ce soit.
- La connaissance de l'architecture du support sur lequel on programme devient essentielle. Par exemple, un `int` fait 32 bits sur l'ESP32, mais 16 bits sur un Arduino Uno.


# Arduino Ino

Dans votre prochain cours, vous utiliserez l'éditeur [Arduino](https://www.arduino.cc/en/software) pour programmer dans un langage plus proche du C. Il s'agit du langage INO (l'extension des fichiers `.ino`). C'est du **C++** auquel Arduino ajoute des fonctions toutes prêtes pour utiliser les broches. Pour nos programmes, on écrira surtout comme en C (sans objet et de manière très impérative). 

Des exemples de code : https://docs.arduino.cc/built-in-examples/ .


# Allez plus loin :

Il y a beaucoup de fonctionnalités de l'ESP32 que nous n'avons pas eu le temps de voir.

- La connectivité (Bluetooth et Wi-Fi)
- Le mode d'économie d'énergie (deep sleep)
- L'usage d'un deuxième processeur
- L'usage du RTOS
