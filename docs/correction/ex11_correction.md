## Questions de compréhension

### Question 1

Faire varier la luminosité d'une DEL revient à faire varier le courant qui lui est fourni. Pour cela, il existe deux méthodes :

- La méthode de la tension moyenne (PWM) : On allume et on éteint la DEL très rapidement (des centaines de fois par seconde). L'oeil ne voit pas le clignotement, il voit seulement la moyenne. Plus la DEL reste allumée longtemps pendant chaque période, plus elle paraît brillante.

- La méthode par DAC : Le DAC (convertisseur numérique-analogique) produit une vraie tension continue réglable entre 0 et 3,3 V. En changeant la tension, on change le courant qui passe dans la DEL. Sur l'ESP32, il y a seulement 2 sorties DAC (GPIO 25 et 26) sur 8 bits.

### Question 2

C'est la proportion du temps pendant laquelle le signal est à 1 sur une période complète c'est le temps à 1 / (temps à 1 + temps à 0). Il s'exprime en %. Par exemple, 1 ms à 1 et 3 ms à 0 donne un rapport cyclique de 25 %.

### Question 3

Au maximum 128 (2^7), car les adresses I2C sont codées sur 7 bits. En pratique, environ 112, car certaines adresses sont réservées. Chaque composant doit avoir une adresse différente.

### Question 4

Le servomoteur contient un potentiomètre qui mesure sa position réelle. Son circuit compare cette position à celle demandée par le signal (la largeur de l'impulsion, entre 1 et 2 ms toutes les 20 ms). Si on le force, il détecte la différence et le moteur corrige jusqu'à revenir à la bonne position. C'est une boucle de rétroaction.

### Question 5

Matériellement, on dispose de deux canaux I2C. Donc, lorsque deux composants ont la même adresse, on peut placer l'un sur le canal 0 et l'autre sur le canal 1.


---

### Question 1

Puisqu'on vous demande de le faire pour 3 del, il devient obligatoire d'utiliser la PWM.

```py
from machine import Pin, PWM
import time


del1 = PWM(Pin(25), freq=1000)
del2 = PWM(Pin(26), freq=1000)
del3 = PWM(Pin(27), freq=1000)




pas = 65535 / 3
v1 = 0
v2 = pas * 1	
v3 = pas * 2

vitesse = 300 # de combien on avance dans le cycle a chaque tour


def intensite(v):
    # 1re moitie du cycle : la DEL monte, 2e moitie : la DEL descend
    if(v < 65535 / 2):
        return int(v * 2)
    return int((65535 - v) * 2)


while True:
    
    # on avance dans le cycle, et on revient a 0 quand on depasse 65535
    v1 = (v1 + vitesse) % 65535
    v2 = (v2 + vitesse) % 65535
    v3 = (v3 + vitesse) % 65535
    
    del1.duty_u16(intensite(v1))
    del2.duty_u16(intensite(v2))
    del3.duty_u16(intensite(v3))
    
    time.sleep_ms(10)

```



### Question 2


```py
import time
from machine import I2C, Pin, ADC
from I2C_LCD import I2cLcd


SCL_PIN = 22
SDA_PIN = 21
POT_PIN = 34

i2c = I2C(scl=Pin(SCL_PIN), sda=Pin(SDA_PIN), freq=400000)
lcd = I2cLcd(i2c, 0x27, 2, 16)

pot = ADC(Pin(POT_PIN))
pot.atten(ADC.ATTN_11DB) 

while True:
    
    val = pot.read() # de 0 a 4095 (12 bits)
    
    # on convertit en volts 
    tension = val / 4095 * 3.3
    
    # nombre de cases a remplir
    n = int(val / 4095 * 16)
    
    lcd.move_to(0, 0)
    lcd.putstr(f"Tension: {tension:.2f} V")
    
    # n cases pleines, puis des espaces pour effacer le reste de la ligne
    lcd.move_to(0, 1)
    lcd.putstr(chr(255) * n + " " * (16 - n))
    
    time.sleep_ms(100)

```


### Question 3

```py
import time
from machine import I2C, Pin
from I2C_LCD import I2cLcd


SCL_PIN = 22
SDA_PIN = 21

i2c = I2C(scl=Pin(SCL_PIN), sda=Pin(SDA_PIN), freq=400000)
lcd = I2cLcd(i2c, 0x27, 2, 16)


btn1 = Pin(4, Pin.IN, Pin.PULL_UP)  # demarre / arrete
btn2 = Pin(18, Pin.IN, Pin.PULL_UP) # remise a zero

btn1_ancien = 1
btn2_ancien = 1

en_marche = False
temps = 0 # temps accumule en ms (quand le chrono est arrete)
debut = 0 # moment ou on a demarre le chrono

lcd.move_to(0, 0)
lcd.putstr("Chronometre") 

while True:
    
    btn1_nouveau = btn1.value()
    btn2_nouveau = btn2.value()
    
    if(btn1_ancien == 1 and btn1_nouveau == 0):
        time.sleep_ms(50) # debouncing
        if(btn1.value() == 0):
            if(en_marche):
                
                # on arrete
                temps = temps + time.ticks_diff(time.ticks_ms(), debut)
                en_marche = False
            else:
                # on demarre 
                debut = time.ticks_ms()
                en_marche = True
    
    if(btn2_ancien == 1 and btn2_nouveau == 0):
        time.sleep_ms(50) # debouncing
        if(btn2.value() == 0):
            temps = 0
            debut = time.ticks_ms()
    
    btn1_ancien = btn1_nouveau
    btn2_ancien = btn2_nouveau
    
    # temps a afficher
    if(en_marche):
        t = temps + time.ticks_diff(time.ticks_ms(), debut)
    else:
        t = temps

    # pas obligatoire mais interessant
    minutes = t // 60000
    secondes = (t // 1000) % 60
    dixiemes = (t // 100) % 10
    
    lcd.move_to(0, 1)
    lcd.putstr(f"{minutes:02d}:{secondes:02d}.{dixiemes}")
    
    time.sleep_ms(10)
```


### Question 5



```py

from mpu6050 import MPU6050
from machine import Pin, PWM
import time

mpu = MPU6050(22, 21)
mpu.MPU_Init()

servo = PWM(Pin(13), freq=50)   

def signe(v):
    return v - 65536 if v >= 32768 else v

def set_angle(angle, servo):
    pas =  (8192 - 1638)/180
    duty = int(pas*angle  + 1638)
    servo.duty_u16(duty)

while True:
    ax, ay, az = mpu.MPU_Get_Accelerometer()
    y = signe(ay) / 16384
    y = max(-1, min(1, y))      # on reste entre -1 g et 1 g

    angle = 90 + y * 90         # a plat : 90, gauche : 180, droite : 0
    set_angle(angle, servo)
    print("y =", round(y, 2), "angle =", round(angle))

    time.sleep(0.05)

```