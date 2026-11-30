# Exercice 09 – DAC et PWM

## Question 1 – Luminosité d’une DEL

À l’aide du circuit fourni, contrôler la luminosité de la DEL avec la PWM.

- Faire varier la luminosité de 0 au maximum, puis retour à 0, en boucle.

---

## Question 2 – Balayage d’un servomoteur

Brancher un servomoteur à l’ESP32 et réaliser un balayage continu :

- de 0° à 180° ;
- puis de 180° à 0° ;
- avec une petite pause entre chaque position.

---

## Question 3 – Commande par deux boutons

Contrôler le servomoteur avec deux boutons :

- le premier bouton augmente l’angle ;
- le second bouton diminue l’angle ;
- rester entre 0° et 180°.

---

## Question 4 – Commande par potentiomètre

Contrôler le servomoteur avec un potentiomètre :

- la position du potentiomètre doit refléter la position du servomoteur ;
- potentiomètre au minimum → 0° ;
- potentiomètre au maximum → 180°.

---

## Question 5 – Erreur des convertisseurs

Brancher une broche DAC directement sur une broche ADC.

1. Envoyer plusieurs valeurs au DAC.
2. Lire la valeur ADC correspondante.
3. Estimer l’erreur entre la tension théorique et la tension mesurée.
4. Proposer des pistes pour réduire cette erreur.


--- 

## Question 6 (bonus) - Le thermistor

Le thermistor est une résistance donc la valeur varie on fonction de la température. Il est donc possible à l'aide du montage suivant et en applicant la formule suivante de calculer la température.

```
T2 = 1/((1/ T1) + ln (𝑅𝑡/R )/𝐵)

Avec T1 = 25
    B=3950
    R=10k

La variable Rt est la resistance du thermistor que vous devez determiner.
```

![Schéma du montage](thermistor.png)