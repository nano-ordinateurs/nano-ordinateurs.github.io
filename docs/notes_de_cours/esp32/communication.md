# Communication

Jusqu'à maintenant, les capteurs que nous utilisions (potentiomètre, boutons, etc.) n'utilisaient qu'une broche pour envoyer des données vers notre ESP32. Or, il existe beaucoup de capteurs bien plus complexes qui envoient beaucoup de données de types différents. Un accéléromètre, par exemple, fournit des données sur plusieurs axes de manière simultanée. Afin de pouvoir lire et décoder les signaux envoyés par un composant électronique, on fait souvent appel à des protocoles de communication, qui formalisent la manière dont les composants communiquent entre eux.


# I2C

Le protocole I2C permet de relier un microcontrôleur à plusieurs composants électroniques et de s'adresser à chacun d'eux avec seulement 2 fils pour transmettre les données, plus 2 fils pour alimenter le circuit (l'alimentation et la masse). Ce protocole est bidirectionnel car il permet au microcontrôleur d'envoyer des données au composant, et au composant d'en envoyer au microcontrôleur.

| Fil | Nom complet | Rôle | Broche de l'ESP32 | Remarque |
| --- | --- | --- | --- | --- |
| SDA | Serial Data | Transporte les données, un bit à la fois, dans les deux sens | GPIO21 | Résistance de tirage vers 3,3 V |
| SCL | Serial Clock | Transporte l'horloge produite par le contrôleur (ESP32) | GPIO22 | Résistance de tirage vers 3,3 V |
| VCC | Alimentation | Alimente le module | 3V3 | Utilisez 3,3 V |
| GND | Ground | Sert de référence commune | GND | Doit être commune à tous les appareils |

Le principe derrière le fonctionnement du protocole est simple. On permet à tour de rôle au microcontrôleur de parler au composant, puis au composant de parler au microcontrôleur selon un certain timing bien précis. Ce timing est déterminé par un signal régulier d'un fréquence bien connu qu'on va appeler l'horloge. l'horloge du bus (le fil SCL) est produite par le microcontrôleur. À chaque impulsion d'horloge, un bit de données est lu sur le fil SDA.

L'I2C est un protocole qui fonctionne sur le principe d'une architecture **maître-esclave**. En d'autres termes, les composants sont placés sous le contrôle d'un seul maître, le microcontrôleur, qui commence chaque échange. Les esclaves (capteurs, écrans, etc.) ne parlent jamais d'eux-mêmes. Ils répondent seulement quand le maître les appelle par leur **adresse**.

!!! note "Adresse"
    Chaque composant a une adresse fixée par le fabricant. Il est donc essentiel de lire la documentation du composant que vous utilisez pour communiquer avec lui. On peut aussi trouver l'adresse d'un composant branché avec `i2c.scan()`.

    Il faut faire attention à ne pas avoir deux composants avec la même adresse. Si c'est le cas, les composants répondront en même temps, et les données lues seront fausses.


Les composants conservent leurs informations dans de petites cases mémoire appelées des **registres**. Chaque registre a un numéro. Certains contiennent des mesures (l'accélération, la température), d'autres servent à régler le composant (le mettre en marche, choisir une plage de mesure). Quand l'ESP32 demande un registre, le composant répond en envoyant son contenu, bit par bit, sur le fil SDA.

En d'autres termes, l'I2C fonctionne sur le principe d'une **transaction** entre le microcontrôleur et le composant. Une transaction se déroule toujours dans le même ordre :

1. **START** : le microcontrôleur annonce le début d'un échange.
2. **Adresse** : il appelle le composant par son adresse et indique s'il veut lire ou écrire.
3. **ACK** : le composant qui reconnaît son adresse confirme qu'il est là (*acknowledge*).
4. **Données** : les octets sont échangés un par un. Après chaque octet, celui qui le reçoit confirme la réception avec un ACK.
5. **STOP** : le microcontrôleur termine l'échange, et le bus redevient libre.

---

## MicroPython

### Initialiser et trouver

En MicroPython, on va utiliser la classe `I2C` du module `machine` pour mettre en place notre protocole. Voici un code permettant de trouver les composants connectés :

```python
from machine import Pin, I2C

# Créer le bus, contrôleur numéro 0, SCL sur GPIO22, SDA sur GPIO21
i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400000)

# Chercher les composants qui répondent
adresses = i2c.scan()
print("Composants trouvés :", [hex(a) for a in adresses])
```

La méthode `scan()` appelle chaque adresse possible et renvoie la liste de celles qui ont répondu par un ACK. Si il n'y a aucune adresse, vos connections sont défaillantes. 



### Lire et écrire des registres

Une fois le bus créé, on communique avec un composant en lisant et en écrivant ses registres. MicroPython offre deux méthodes pour ça, `readfrom_mem` pour lire et `writeto_mem` pour écrire. Les numéros de registres et leur rôle se trouvent dans la fiche technique du composant.

#### Lire : readfrom_mem

Pour lire, on donne trois informations au microcontrôleur :

1. **L'adresse du composant** : à qui on parle sur le bus.
2. **Le numéro du registre** : quelle case mémoire on veut lire dans ce composant.
3. **Le nombre d'octets** : combien de cases on veut lire.

Le microcontrôleur appelle le composant par son adresse, lui indique le registre voulu, puis le composant répond en envoyant le contenu de ce registre sur le fil SDA.

Si on demande plusieurs octets, le composant envoie le registre demandé, puis les registres suivants dans l'ordre. C'est pratique quand une mesure est répartie sur plusieurs registres qui se suivent : on récupère tout en une seule lecture.

La méthode renvoie une suite d'octets. Chaque octet est un nombre de 0 à 255, et on y accède par sa position : le premier, le deuxième, etc.

#### Écrire : writeto_mem

Pour écrire, on donne aussi trois informations :

1. **L'adresse du composant** : à qui on parle.
2. **Le numéro du registre** : quelle case mémoire on veut modifier.
3. **Les données** : la ou les valeurs à placer dans le registre.

On écrit dans un registre pour régler le composant : le mettre en marche, choisir une plage de mesure, allumer un pixel d'un écran, etc. Si on envoie plusieurs octets, ils sont placés dans le registre demandé, puis dans les registres suivants.

!!! warning "Des octets, pas des nombres"
    Les données à écrire doivent être fournies sous









## Documentation

[lien vers la documentation](https://docs.micropython.org/en/latest/library/machine.I2C.html#machine.I2C)