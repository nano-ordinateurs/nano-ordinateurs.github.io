# Exercice 10 - I2C : MPU-6050 et écran LCD

## Matériel et branchement

| Composant | Branchement |
| --- | --- |
| MPU-6050 | SCL sur GPIO22, SDA sur GPIO21 |
| Écran LCD I2C | SCL sur GPIO22, SDA sur GPIO21 (même bus que le MPU-6050) |
| DEL (avec sa résistance) | GPIO13 |
| Bouton poussoir | GPIO4 (utilisez la résistance de tirage interne) |


## Question 1

En utilisant la bibliothèque `mpu6050`, créez un programme qui allume une DEL lors d'une accélération trop soudaine.


## Question 2

En utilisant la bibliothèque de l'écran LCD et un bouton poussoir, faites un programme qui compte le nombre de fois qu'on appuie sur le bouton.


## Question 3

Maintenant, **sans utiliser la bibliothèque** `mpu6050`, affichez l'accélération sur les 3 axes dans le terminal de Thonny.

- Utilisez seulement `readfrom_mem` et `writeto_mem`.

## Question 4

Affichez des données du MPU-6050 sur l'écran LCD. Utilisez le même bus pour vos deux composants.


## Question 5

Réalisez un compteur basé sur l'accéléromètre qui compte le nombre de secousses que celui-ci subit.