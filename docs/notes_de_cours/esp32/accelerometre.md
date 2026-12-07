# MPU-6050

Le MPU-6050 est un capteur de mouvement qui combine un **accéléromètre** 3 axes et un **gyroscope** 3 axes. L'accéléromètre mesure les accélérations (dont la gravité), en g. Le gyroscope mesure la vitesse de rotation, en degrés par seconde. Le module communique avec l'ESP32 par le bus I2C : il n'y a donc que 4 branchements à faire.

| MPU-6050 | ESP32 |
| --- | --- |
| VCC | 3V3 |
| GND | GND |
| SCL | GPIO22 |
| SDA | GPIO21 |


!!! warning "L'adresse"
    Le MPU-6050 répond à l'adresse `0x68`.

!!! warning "Les broches du module"
    Le voyant rouge doit toujours être allumé sinon le contacte n'est pas fait.

## Installation de la bibliothèque

Le capteur utilise le fichier `mpu6050.py` de la bibliothèque Freenove. Téléversez-le sur l'ESP32 avec Thonny :

1. Téléchargez le fichier (voir le lien dans les sources).
2. Dans Thonny, ouvrez **Affichage > Fichiers**.
3. Dans le panneau de l'ordinateur, faites un clic droit sur le fichier et choisissez **Upload to /**.

Gardez exactement le même nom : `mpu6050.py`, en minuscules.

!!! note "Si une erreur mentionne `const`"
    Si Thonny affiche une erreur du genre « name 'const' isn't defined », ajoutez la ligne `from micropython import const` au début du fichier `mpu6050.py` sur l'ESP32.

## Utilisation

Le programme suivant affiche l'accélération et la rotation sur les 3 axes, toutes les demi-secondes :

```python
from mpu6050 import MPU6050
import time

mpu = MPU6050(22, 21)    # broche SCL, puis broche SDA
mpu.MPU_Init()

def signe(v):
    # Convertir une valeur brute en nombre signé
    if v >= 32768:
        v = v - 65536
    return v

while True:
    ax, ay, az = mpu.MPU_Get_Accelerometer()
    x = signe(ax) / 16384    # 16384 = 1 g
    y = signe(ay) / 16384
    z = signe(az) / 16384
    print("x =", round(x, 2), "  y =", round(y, 2), "  z =", round(z, 2))
    time.sleep(0.5)
```

Posé à plat, le capteur affiche environ 0 g en X et en Y, et 1 g en Z à cause de la gravité. La rotation est proche de 0 tant qu'on ne tourne pas le module.

| Méthode | Rôle |
| --- | --- |
| `MPU6050(scl, sda)` | Crée l'objet et le bus I2C sur les broches indiquées |
| `MPU_Init()` | Initialise le capteur; renvoie `0` si tout va bien |
| `MPU_Get_Accelerometer()` | Renvoie l'accélération `(ax, ay, az)`, en valeurs brutes |
| `MPU_Get_Gyroscope()` | Renvoie la rotation `(gx, gy, gz)`, en valeurs brutes |
| `MPU_Set_Accel_Fsr(plage)` | Choisit la plage de l'accéléromètre (0 à 3) |
| `MPU_Set_Gyro_Fsr(plage)` | Choisit la plage du gyroscope (0 à 3) |

!!! warning "Des valeurs brutes"
    La bibliothèque renvoie des nombres bruts de 0 à 65 535, sans signe ni unité. Il faut :

    1. les convertir en nombres signés, avec la fonction `signe()` : une valeur au-dessus de 32 767 est en fait négative;
    2. les diviser par la sensibilité de la plage choisie, pour obtenir des g ou des °/s.

### Les plages et les sensibilités

| Plage | Accéléromètre | Sensibilité | Gyroscope | Sensibilité |
| --- | --- | --- | --- | --- |
| 0 | ±2 g | 16384 par g | 250 °/s | 131 par °/s |
| 1 | ±4 g | 8192 par g | 500 °/s | 65,5 par °/s |
| 2 | ±8 g | 4096 par g | 1000 °/s | 32,8 par °/s |
| 3 | ±16 g | 2048 par g | 2000 °/s | 16,4 par °/s |

Une plage plus grande permet de mesurer des mouvements plus brusques, mais avec moins de précision.


## Exemple : de quel côté le capteur penche-t-il ?

Au repos, la gravité se répartit sur les axes selon l'inclinaison du capteur. Ce programme indique de quel côté le module est penché :

```python
from mpu6050 import MPU6050
import time

mpu = MPU6050(22, 21)
mpu.MPU_Init()
mpu.MPU_Set_Accel_Fsr(0)    # +-2 g : 16384 = 1 g

def signe(v):
    return v - 65536 if v >= 32768 else v

while True:
    ax, ay, az = mpu.MPU_Get_Accelerometer()
    y = signe(ay) / 16384

    if y > 0.3:
        print("Penche a gauche")
    elif y < -0.3:
        print("Penche a droite")
    else:
        print("A plat")

    time.sleep(0.5)
```

Le seuil de 0,3 g correspond à une inclinaison d'environ 17°. Sous ce seuil, on considère que le capteur est à plat. Selon l'orientation de votre module, la gauche et la droite peuvent être inversées : les flèches imprimées sur le module indiquent le sens des axes.


## Sources

[Bibliothèque pour le MPU-6050 : mpu6050.py](https://github.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/blob/master/Python/Python_Libraries/mpu6050.py)

[Librarie pour le mpu6050](https://raw.githubusercontent.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/refs/heads/master/Python/Python_Libraries/mpu6050.py)