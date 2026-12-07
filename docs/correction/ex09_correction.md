# Correction exercice 8

## Question 1

```py
from machine import Pin, PWM
from time import sleep_ms


del_pwm = PWM(Pin(2), freq=1000, duty_u16=0)

PAS = 512        # pas du rapport cyclique
DELAI_MS = 5     
MAX = 65535      # rapport cyclique maximal (16 bits)



# try except pour liberer le correctement la broche du PWM
try:
    while True:
        
        # Montee
        for duty in range(0, MAX + 1, PAS):
            del_pwm.duty_u16(duty)
            sleep_ms(DELAI_MS)
        del_pwm.duty_u16(MAX)

        # Descente
        for duty in range(MAX, -1, -PAS):
            del_pwm.duty_u16(duty)
            sleep_ms(DELAI_MS)
        del_pwm.duty_u16(0)

except KeyboardInterrupt:
    del_pwm.duty_u16(0)
    del_pwm.deinit()
```

## Question 2

```py
from machine import Pin, PWM
from time import sleep_ms

servo = PWM(Pin(25), freq=50)

PAS = 10          
PAUSE_MS = 150    


def set_angle(angle, servo):
    pas =  (8192 - 1638)/180
    duty = int(pas*angle  + 1638)
    servo.duty_u16(duty)
    
try:
    while True:
        # 0 a 180
        for angle_pos in range(0, 181, PAS):
            set_angle(angle_pos,servo)
            print("Angle :", angle_pos)
            sleep_ms(PAUSE_MS)

        # de 180 a 0
        for angle_pos in range(180, -1, -PAS):
            set_angle(angle_pos,servo)
            print("Angle :", angle_pos)
            sleep_ms(PAUSE_MS)

except KeyboardInterrupt:
    servo.deinit()

```

## Question 4

```py
from machine import Pin, PWM, ADC
from time import sleep_ms

def set_angle(angle, servo):
    pas = (8192 - 1638) / 180
    duty = int(pas * angle + 1638)
    servo.duty_u16(duty)

servo = PWM(Pin(25), freq=50)

pot = ADC(Pin(34))
pot.atten(ADC.ATTN_11DB)   # lecture de 0 a 3,3 V

while True:
    valeur = pot.read_u16()           # 0 a 65535
    angle = valeur * 180 // 65535     # 0 a 180°
    set_angle(angle, servo)
    sleep_ms(20)

```

## Question 5 

```py

from machine import Pin, DAC, ADC
from time import sleep_ms

dac = DAC(Pin(26))
adc = ADC(Pin(34))
adc.atten(ADC.ATTN_11DB)   

VREF = 3.3          
DAC_MAX = 255
ADC_MAX = 65535     


def dac_vers_volts(valeur_dac):
    return valeur_dac / DAC_MAX * VREF


def adc_vers_volts(valeur_adc):
    return valeur_adc / ADC_MAX * VREF


somme_erreurs = 0
nb_mesures = 0

for valeur_dac in range(256):     
    dac.write(valeur_dac)
    sleep_ms(10)

    tension_theorique = dac_vers_volts(valeur_dac)
    tension_mesuree = adc_vers_volts(adc.read_u16())

    erreur = abs(tension_mesuree - tension_theorique)
    somme_erreurs += erreur
    nb_mesures += 1

erreur_moyenne = somme_erreurs / nb_mesures
print("Erreur moyenne :", erreur_moyenne, "V")
print("Pourcentage d'erreur", erreur_moyenne/3.3,"V")


```
