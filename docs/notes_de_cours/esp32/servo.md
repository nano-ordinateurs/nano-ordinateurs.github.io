# Les servomoteurs

## Principe

Les servomoteurs sont un type de moteur électrique permettant de faire des mouvements très précis. L’invention des servomoteurs date de la Seconde Guerre mondiale : il y avait un besoin criant pour des moteurs simples et précis afin de contrôler des radars ou des canons. Pour résoudre ce problème, les ingénieurs ont inventé un moteur qui corrige sa position tant qu’il est sous tension pour rester sur l’angle prescrit par la commande.

Un servomoteur classique ne tourne donc pas en continu : il se positionne à un **angle précis** compris, dans la plupart des cas, entre `0°` et `180°`. Il contient généralement :

- un moteur DC ;
- un réducteur ;
- un capteur de position (souvent un potentiomètre) ;
- une électronique de commande qui compare la consigne et la position réelle, puis corrige l’erreur.

C’est cette boucle de régulation interne qui permet au servomoteur de maintenir sa position et de résister à une petite force extérieure.

## Branchement

Dans notre cas, nos servomoteurs seront munis de **3 connexions** :

- une alimentation DC de `5 V` ;
- une commande (*control*) ;
- une connexion à la terre (`GND`).

Le contrôle du moteur est fait à l’aide d’une simple broche GPIO de l’ESP32. Cette broche n’alimente pas le moteur : elle envoie uniquement le **signal de commande**. L’alimentation du servomoteur doit donc être fournie séparément, idéalement par une alimentation `5 V` capable de fournir assez de courant.

> Important : la masse (`GND`) de l’alimentation du servomoteur et celle de l’ESP32 doivent être reliées ensemble. Sinon, le signal de commande n’a pas de référence commune et le servomoteur peut mal fonctionner.

> Attention : un servomoteur peut consommer beaucoup de courant, surtout lorsqu’il force. Il est déconseillé de l’alimenter directement par la broche `5 V` de l’ESP32 si le courant demandé est important. Il vaut mieux utiliser une alimentation externe `5 V`.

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
α = largeur_impulsion / 20 ms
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

### Exemple : balayage de 0° à 180°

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

while True:
    for angle in range(0, 181, 10):
        servo.duty_u16(angle_vers_duty(angle))
        time.sleep_ms(500)

    for angle in range(180, -1, -10):
        servo.duty_u16(angle_vers_duty(angle))
        time.sleep_ms(500)
```

Pour arrêter le signal PWM :

```python
servo.deinit()
```

## Bonnes pratiques

- Vérifier la plage d’impulsion supportée par le servomoteur avant de l’utiliser.
- Ne pas alimenter un servomoteur puissant directement depuis l’ESP32.
- Relier les masses (`GND`) de l’alimentation du servo et de l’ESP32.
- Éviter les mouvements brusques répétés qui peuvent faire chauffer le servomoteur.
- Certains servomoteurs sont des **servomoteurs à rotation continue** : le signal ne contrôle plus un angle mais une vitesse et un sens de rotation. La commande reste un PWM à `50 Hz`, avec une impulsion proche de `1,5 ms` pour l’arrêt.

## Points clés à retenir

- Un servomoteur se positionne à un angle précis, souvent entre `0°` et `180°`.
- Il possède généralement trois fils : alimentation `5 V`, commande et `GND`.
- La commande se fait avec un signal PWM à `50 Hz` (période `20 ms`).
- L’angle est encodé par la largeur de l’impulsion haute, typiquement entre `1 ms` et `2 ms`.
- `1,5 ms` correspond souvent au centre, soit `90°`.
- La broche GPIO de l’ESP32 envoie seulement le signal de commande ; elle n’alimente pas le moteur.
- Les masses de l’ESP32 et de l’alimentation du servomoteur doivent être communes.
- En MicroPython, on utilise `PWM(Pin(...), freq=50)` puis `duty_u16(...)` ou `duty_ns(...)`.