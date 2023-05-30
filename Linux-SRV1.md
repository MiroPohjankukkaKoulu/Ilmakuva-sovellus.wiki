Ubuntu 22.04 Desktop			


Päivitetään ubuntu ensin:
```sudo apt-get update & sudo apt-get upgrade -y```

Asetetaan salasana root käyttäjälle:
```$ sudo passwd root```
salasana: Q2werty7

Asenna ufw palomuuri ja kytke se päälle:
```$ sudo apt get install ufw -y```
```$ sudo ufw enable```		(Jos palomuuri täytyy jostain syystä saada pois käytöstä, käytä komentoa ```$ sudo ufw disable```)


