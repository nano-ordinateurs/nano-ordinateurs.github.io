## La communication pulsée par modulation de largeur (PWM)

### Principe

Comment transmettre une information continue avec un signal discret allant de `0` à `1` sans utiliser de convertisseur numérique à analogue ? Une des possibilités est d’utiliser la **durée des impulsions** pour encoder l’information : c’est la **PWM** (*Pulse Width Modulation*, modulation de largeur d’impulsion).

Le signal PWM est un signal carré qui alterne entre deux états :

- `0 V` → état `0` (`LOW`)
- `3,3 V` → état `1` (`HIGH`)

On fait varier le rapport cyclique (duty cycle en anglais), c’est-à-dire la proportion du temps où le signal reste à 1.

```text
a = t_on / T
```

avec :

- `a` : rapport cyclique, entre `0` et `1` (ou entre `0 %` et `100 %`)
- `t_on` : durée pendant laquelle le signal est à l’état haut
- `T` : période du signal (c'est simplement l'inverse de la fréquence)


![Rapport Cyclique](Duty_Cycle_Examples.png)

### Rapport cyclique et tension moyenne

Un signal PWM n’est pas une tension analogique continue, il oscille rapidement entre `0 V` et `3,3 V`. Cependant, si la valeur change assez rapidement, elle sera perçu comme étant constante et elle sera égale à la moyenne du temps on/off.

La tension moyenne est calculable de la manière suivante :

```text
V_moyenne = a × 3,3v (Ca peut aussi être autre chose que 3,3v mais dans notre cas ca le sera toujours)
```

### Choix de la fréquence

La fréquence dépend de l’application :

- LED : fréquence suffisamment élevée pour éviter un clignotement visible, souvent `1 kHz` ou plus ;
- moteur : fréquence adaptée au moteur et au driver, souvent quelques `kHz` ;
- servomoteur : souvent `50 Hz`, avec des impulsions de largeur particulière.

Il faut aussi vérifier que la fréquence choisie reste compatible avec la résolution souhaitée.

### Résolution du PWM

La résolution correspond au nombre de valeurs intermédiaires possibles pour le rapport cyclique.

Exemples :

| Résolution | Valeurs possibles | Rapport cyclique minimal |
|---|---|---|
| 8 bits | `0` à `255` | `1 / 255` |
| 10 bits | `0` à `1023` | `1 / 1023` |
| 12 bits | `0` à `4095` | `1 / 4095` |
| 16 bits | `0` à `65535` | `1 / 65535` |

En MicroPython sur ESP32, on utilise souvent `duty_u16()` avec une valeur entre `0` et `65535`.

Formule de conversion :

```text
a = duty_u16 / 65535
V_moyenne = (duty_u16 / 65535) × 3,3
```


### Exemple MicroPython

```python
from machine import Pin, PWM
import time

pwm = PWM(Pin(5), freq=1000, duty_u16=32768)  # 50 %

while True:
    # Augmente progressivement la luminosité
    for valeur in range(0, 65536, 1024):
        pwm.duty_u16(valeur)
        time.sleep_ms(20)

    # Diminue progressivement la luminosité
    for valeur in range(65535, -1, -1024):
        pwm.duty_u16(valeur)
        time.sleep_ms(20)
```
