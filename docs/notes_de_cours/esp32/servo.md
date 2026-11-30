# Les servomoteurs

## Principe

Les servomoteurs sont un type de moteur électrique permettant de faire des mouvements très précis. L’invention des servomoteurs date de la Seconde Guerre mondiale : il y avait un besoin criant pour des moteurs simples et précis afin de contrôler des radars ou des canons. Pour résoudre ce problème, les ingénieurs ont inventé un moteur qui corrige sa position tant qu’il est sous tension pour rester sur l’angle prescrit par la commande.

Un servomoteur classique ne tourne donc pas en continu : il se positionne à un **angle précis** compris, dans la plupart des cas, entre `0°` et `180°`. Il contient généralement :

- un moteur DC
- un réducteur
- un capteur de position (souvent un potentiomètre)
- un composant qui fait la correction

## Branchement

Dans notre cas, nos servomoteurs seront munis de **3 connexions** :

- une alimentation de `5 V` 
- une commande (*control*) 
- une connexion à la terre (`GND`)

Le contrôle du moteur est fait à l’aide d’une simple broche GPIO de l’ESP32. Cette broche n’alimente pas le moteur : elle envoie uniquement le **signal de commande**. L’alimentation du servomoteur doit donc être fournie séparément, idéalement par une alimentation `5 V` capable de fournir assez de courant.


## Signal de commande

Le servomoteur standard se commande avec un signal **PWM** particulier :

- fréquence typique : `50 Hz`, soit une période de `20 ms` ;
- largeur d’impulsion : généralement entre `1 ms` et `2 ms` ;
- position : la largeur d’impulsion encode l’angle désiré.

Pour un servomoteur standard de `0°` à `180°` :

| Largeur d’impulsion | Angle approximatif |
|---|---|
| `1,0 ms` | `0°` |
| `1,5 ms` | `90°` |
| `2,0 ms` | `180°` |

Certains servomoteurs acceptent une plage légèrement plus large, par exemple de `0,5 ms` à `2,5 ms`. Il faut toujours vérifier la fiche technique du servomoteur pour éviter de le pousser en butée.

La période restant fixe à `20 ms`, le rapport cyclique correspondant est :

```text
a = largeur_impulsion / 20 ms
```

Exemples :

| Largeur d’impulsion | Rapport cyclique | Tension moyenne du signal |
|---|---|---|
| `1,0 ms` | `1 / 20 = 5 %` | `0,165 V` |
| `1,5 ms` | `1,5 / 20 = 7,5 %` | `0,2475 V` |
| `2,0 ms` | `2 / 20 = 10 %` | `0,33 V` |

> La tension moyenne n’est pas ce qui alimente le moteur : c’est la **durée de l’impulsion haute** qui est interprétée par l’électronique du servomoteur.

## Commande en MicroPython

En MicroPython sur ESP32, on utilise le périphérique `PWM` avec une fréquence de `50 Hz`. On peut exprimer le rapport cyclique de plusieurs façons :

- `duty_u16()` : valeur entre `0` et `65535` ;
- `duty_ns()` : durée de l’impulsion haute en nanosecondes, si disponible sur le port.

Avec `duty_u16()`, la valeur à envoyer pour une largeur d’impulsion donnée est :

```text
duty_u16 = (largeur_impulsion / période) × 65535
```

Pour une période de `20 ms` :

```text
duty_u16 = (largeur_impulsion_en_ms / 20) × 65535
```

Exemples :

| Largeur d’impulsion | Calcul | `duty_u16` approx. |
|---|---|---|
| `1,0 ms` | `(1 / 20) × 65535` | `3277` |
| `1,5 ms` | `(1,5 / 20) × 65535` | `4915` |
| `2,0 ms` | `(2 / 20) × 65535` | `6553` |

### Exemple simple : position fixe à 90°

```python
from machine import Pin, PWM
import time

servo = PWM(Pin(5), freq=50)

# Impulsion de 1,5 ms -> environ 90°
servo.duty_u16(4915)

while True:
    time.sleep(1)
```

### Exemple : Fonction de definition de l'angle

```python
from machine import Pin, PWM
import time

servo = PWM(Pin(5), freq=50)

def angle_vers_duty(angle):
    # angle entre 0 et 180
    # impulsion entre 1,0 ms et 2,0 ms
    largeur_ms = 1.0 + (angle / 180) * 1.0
    duty = int((largeur_ms / 20) * 65535)
    return duty

```
