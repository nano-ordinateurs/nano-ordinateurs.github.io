# Exercice de révision finale

---

## Questions de compréhension

### Question 1.

Quelles sont les deux façons de faire varier la luminosité d'une DEL?

### Question 2.

Qu'est-ce que le rapport cyclique?

### Question 3.

Combien de composants peut-on piloter avec l'I2C?

### Question 4.

Une fois sous tension, pourquoi est-il difficile de déplacer le bras d'un servomoteur?

### Question 5.

Que faire si deux composants ont la même adresse lorsqu'on utilise l'I2C?

---

## Questions de programmation

### Question 1

Utilisez 3 DEL et faites en sorte que l'intensité de leur lumière soit sinusoïdale (ou bien tout autre forme qui monte et descent sur un periode), l'une à la suite de l'autre. En d'autres termes, on veut une guirlande qui donne l'impression que la lumière voyage à travers elle.

### Question 2

À l'aide de votre écran LCD, affichez la tension du potentiomètre en volts sur la première ligne. Sur la deuxième ligne, affichez une barre qui se remplit selon la position du potentiomètre.

- Potentiomètre au minimum : la ligne est vide. 
- Potentiomètre au maximum : les 16 cases sont pleines (essayez `chr(255)` pour la caractere plein).

### Question 3

À l'aide de deux boutons, faites un chronomètre. Le premier bouton démarre et arrête le chronomètre, le deuxième le remet à zéro. Le temps est affiché sur l'écran LCD.


### Question 5

Utilisez un accéléromètre MPU6050 pour contrôler les mouvements d'un servomoteur. Vous devez choisir l'axe approprié (x, y ou z).

En d'autres termes, quand on penche le capteur vers la gauche, le bras du servomoteur tourne vers la gauche. Quand on le penche vers la droite, le bras tourne vers la droite. Quand le capteur et à plat le servomoteur est à 90°.
