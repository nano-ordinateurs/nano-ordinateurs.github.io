# Exercice 10 - I2C : MPU-6050 et écran LCD


## Question 1


```py
from machine import Pin, I2C
import time
import math
from mpu6050 import MPU6050


SCL_PIN = 22
SDA_PIN = 21

mpu = MPU6050(SCL_PIN, SDA_PIN)
mpu.MPU_Init() # reveille le capteur et met la plage a -2g a 2g

del1 = Pin(23, Pin.OUT)
del1.off()

# essentiel pour verifier le montage
#i2c = I2C(0, scl=Pin(SCL_PIN), sda=Pin(SDA_PIN), freq=400000)
#adresses = i2c.scan()
#print("Composants trouvés :", [hex(a) for a in adresses])


def signe(v):
    if(v >= 2**15):
        v = v - 2**16
    return v


# on va s'interresser a la variation de l'acceleration
dx = 0
dy = 0
dz = 0

# on garde la mesure precedente pour pouvoir calculer la variation
ax_prec = 0
ay_prec = 0
az_prec = 1 # au depart le capteur est a plat donc az = 1g

while True:
    
    # on obtient les acceleration (ca sera un nombre entre 0 et 2^16-1)
    # l'acceleration est representer sur 16 bit mais le premier bit est le bit de signe
    ax, ay, az = mpu.MPU_Get_Accelerometer()
    
    # On remet le signe puis on divise par 2^14 qui est equivalent a 1g sur une plage allant de -2g a 2g.
    ax = signe(ax) / 2**14
    ay = signe(ay) / 2**14
    az = signe(az) / 2**14 # <- cette composante aura une valeur de 1g a cause de la gravite (si le capteur est a plat).
    
    # la variation c'est la mesure actuelle moins la mesure precedente
    # comme la gravite est dans les deux mesures, elle s'annule
    dx = ax - ax_prec
    dy = ay - ay_prec
    dz = az - az_prec
    
    ax_prec = ax
    ay_prec = ay
    az_prec = az
    
    print(f"dx: {dx:.2f}, dy: {dy:.2f}, dz: {dz:.2f}")    
    if(abs(dx) > 0.10 or abs(dy) > 0.10 or abs(dz) > 0.10):
        del1.on()
    else:
        del1.off()
    
    
    time.sleep_ms(100)
```

## Question 2

```py
import time
from machine import I2C, Pin
from I2C_LCD import I2cLcd


SCL_PIN = 22
SDA_PIN = 21

i2c = I2C(scl=Pin(SCL_PIN), sda=Pin(SDA_PIN), freq=400000)
lcd = I2cLcd(i2c, 0x27, 2, 16)


btn = Pin(4, Pin.IN, Pin.PULL_DOWN) # 1 = pas appuye, 0 = appuye

btn_ancien = 1
btn_nouveau = 1

compteur = 0
while True:
    
    lcd.move_to(0, 1)
    lcd.putstr("Compteur:" + str(compteur))
    
    btn_nouveau = btn.value()
    
    # un autre type de debouncing qui peut fonctionner
    if(btn_ancien == 0 and btn_nouveau == 1):
        time.sleep_ms(50)
        if(btn.value() == 1):
            compteur = compteur + 1
    
    btn_ancien = btn_nouveau
    time.sleep_ms(10)

```

## Question 3

```py
import time
from machine import I2C, Pin


SCL_PIN = 22
SDA_PIN = 21

# l'adresse i2c du MPU
MPU_ADR = 0x68

i2c = I2C(scl=Pin(SCL_PIN), sda=Pin(SDA_PIN), freq=400000)

# le MPU6050 demarre en veille, on le reveille en ecrivant 0 dans le registre 0x6B
i2c.writeto_mem(MPU_ADR, 0x6B, bytes([0]))


# les valeur sortant de l'accelerometre sont signe : https://fr.wikipedia.org/wiki/Syst%C3%A8me_binaire#Repr%C3%A9sentation_des_entiers_n%C3%A9gatifs
# dans un evaluation aucun point n'aurait ete perdu, mais cette etape reste necessaire pour avoir des resultats coherent.
def signe(haut, bas):
    v = (haut << 8) | bas
    if(v >= 2**15):
        v = v - 2**16
    return v


while True:
    
    # les 6 octets d'acceleration commencent au registre 0x3B (X, Y, Z)
    # c'etait trouvable en regardant dans la documentation
    data = i2c.readfrom_mem(MPU_ADR, 0x3B, 6)
    
    # On les divise par 2^14 qui est equivalent a 1g sur une plage allant de -2g a 2g.
    ax = signe(data[0], data[1]) / 2**14
    ay = signe(data[2], data[3]) / 2**14
    az = signe(data[4], data[5]) / 2**14
    
    print(f"ax: {ax:.2f}, ay: {ay:.2f}, az: {az:.2f}")
    
    time.sleep_ms(100)

```

## Question 4


```py
import time
from machine import Pin
from I2C_LCD import I2cLcd
from mpu6050 import MPU6050


SCL_PIN = 22
SDA_PIN = 21
LCD_ADR = 0x27

mpu = MPU6050(SCL_PIN, SDA_PIN)
mpu.MPU_Init() # reveille le capteur et met la plage a -2g a 2g

# on utilise le meme bus i2c que celui cree par la librairie mpu6050
lcd = I2cLcd(mpu.i2c, LCD_ADR, 2, 16)


def signe(v):
    # la librairie renvoie un nombre de 0 a 2^16-1, le premier bit est le bit de signe
    if(v >= 2**15):
        v = v - 2**16
    return v


while True:
    
    ax, ay, az = mpu.MPU_Get_Accelerometer()
    
    # On les divise par 2^14 qui est equivalent a 1g sur une plage allant de -2g a 2g.
    ax = signe(ax) / 2**14
    ay = signe(ay) / 2**14
    az = signe(az) / 2**14
    
    # {:5.2f} = toujours 5 caracteres, comme ca le texte ne bouge pas avec le signe -
    # Le string aurait aussi pu etre concu en faisant de l'addition de plusieurs string.
    lcd.move_to(0, 0)
    lcd.putstr(f"X:{ax:5.2f} Y:{ay:5.2f}")
    lcd.move_to(0, 1)
    lcd.putstr(f"Z:{az:5.2f} g")
    
    time.sleep_ms(200)

```

## Question 5

```py
from machine import Pin
import time
import math
from mpu6050 import MPU6050


SCL_PIN = 22
SDA_PIN = 21

mpu = MPU6050(SCL_PIN, SDA_PIN)
mpu.MPU_Init() # reveille le capteur et met la plage a -2g a 2g

compteur = 0


def signe(v):
    # la librairie renvoie un nombre de 0 a 2^16-1, le premier bit est le bit de signe
    if(v >= 2**15):
        v = v - 2**16
    return v



while True:
    
    ax, ay, az = mpu.MPU_Get_Accelerometer()
    
    # On les divise par 2^14 qui est equivalent a 1g sur une plage allant de -2g a 2g.
    ax = signe(ax) / 2**14
    ay = signe(ay) / 2**14
    az = signe(az) / 2**14
    
    # au repos, l'acceleration totale vaut 1g (la gravite), peu importe la position du capteur
    # une autre maniere de faire aurait été de vérifie si individuellement chaque composante de l'acceleration change comme au numéro 1
    a = math.sqrt(ax**2 + ay**2 + az**2)
    
    if(abs(a - 1) > 0.5):
        compteur = compteur + 1
        time.sleep_ms(300) # on attend la fin de la secousse pour ne pas la compter 2 fois

    print(compteur)
    time.sleep_ms(20)
```