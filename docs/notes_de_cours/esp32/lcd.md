# Écran LCD

L'écran LCD que nous allons utiliser est le LCD1602 I2C. Il affiche 2 lignes de 16 caractères. Grâce à un module de conversion parallèle/série intégré, il n'y a que 4 branchements à faire. Référez-vous aux images suivantes pour les branchements :

![lcd_02](../../assets/images/lcd_02.png){.center .shadow}


!!! warning "L'adresse change selon le fabricant"
    L'adresse I2C du module LCD dépend du fabricant : votre écran peut utiliser `0x27` ou `0x3F`, même s'il semble identique à celui de votre voisin. Vérifiez-la avec `i2c.scan()` et notez-la une fois validée.

## Installation de la bibliothèque

L'écran a besoin de deux fichiers de la bibliothèque Freenove : `LCD_API.py` et `I2C_LCD.py`. Téléversez-les tous les deux sur l'ESP32 avec Thonny :

1. Téléchargez les deux fichiers (voir les liens dans les sources).
2. Dans Thonny, ouvrez **Affichage > Fichiers**.
3. Dans le panneau de l'ordinateur, faites un clic droit sur chaque fichier et choisissez **Upload to /**.

Gardez exactement les mêmes noms, avec les majuscules : `I2C_LCD.py` importe `LCD_API.py` par son nom.

## Utilisation

Le programme suivant affiche un texte sur les deux lignes de l'écran :

```python
from machine import Pin, I2C
from I2C_LCD import I2cLcd

i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400000)

# Choisir l'adresse de l'écran : 0x27 ou 0x3F selon le modèle
adresse = 0x27 if 0x27 in i2c.scan() else 0x3F

lcd = I2cLcd(i2c, adresse, 2, 16)   # bus, adresse, nombre de lignes, nombre de colonnes

lcd.move_to(0, 0)          # colonne 0, ligne 0 (en haut à gauche)
lcd.putstr("Bonjour!")
lcd.move_to(0, 1)          # colonne 0, ligne 1 (deuxième ligne)
lcd.putstr("ESP32 + I2C")
```

Pour écrire sur l'écran, on positionne d'abord le curseur à l'endroit voulu avec `move_to(colonne, ligne)`, puis on écrit le texte avec `putstr("mon texte")`. Les colonnes et les lignes sont numérotées à partir de 0.

| Méthode | Rôle |
| --- | --- |
| `move_to(colonne, ligne)` | Place le curseur à la colonne et à la ligne indiquées |
| `putstr("texte")` | Affiche le texte à partir de la position du curseur |
| `clear()` | Efface tout l'écran et replace le curseur en haut à gauche |
| `backlight_on()` / `backlight_off()` | Allume ou éteint le rétroéclairage |
| `show_cursor()` / `hide_cursor()` | Affiche ou cache le curseur |
| `blink_cursor_on()` / `blink_cursor_off()` | Fait clignoter le curseur ou arrête le clignotement |

!!! warning "Pas d'accents"
    L'écran ne connaît pas les lettres accentuées : un « é » s'affiche comme un symbole bizarre. Écrivez vos textes sans accents.


## Sources

[Bibliothèque pour écran LCD : LCD_API.py](https://github.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/blob/master/Python/Python_Libraries/LCD_API.py)

[Bibliothèque pour écran LCD : I2C_LCD.py](https://github.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/blob/master/Python/Python_Libraries/I2C_LCD.py)


[Documentation de l'écran LCD](https://docs.freenove.com/projects/fnk0047/en/latest/fnk0047/codes/Python/20_LCD1602.html)