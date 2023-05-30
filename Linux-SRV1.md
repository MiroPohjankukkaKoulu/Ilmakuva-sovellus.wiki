Ubuntu 22.04 Desktop			


Päivitetään ubuntu ensin:
```sudo apt-get update & sudo apt-get upgrade -y```

Asetetaan salasana root käyttäjälle:
```$ sudo passwd root```
salasana: Q2werty7

Asenna ufw palomuuri ja kytke se päälle:
```$ sudo apt get install ufw -y```
```$ sudo ufw enable```		(Jos palomuuri täytyy jostain syystä saada pois käytöstä, käytä komentoa ```$ sudo ufw disable```)

Avaa palomuurin portti 80 liikenteelle nginxiä varten:
```$ sudo ufw allow from 192.168.231.0/24 to any port 80```

Lisätään WebODM Linux kone AD:hen: (https://ubuntu.com/server/docs/service-sssd-ad)

Vaihdetaan ensin tietokoneen nimi:
```$ sudo hostnamectl set-hostname WebODM-Linux```

Ladataan ja asennetaan tarvittavat paketit:
```$ sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit```

Etsitään foresti:
```$ sudo realm -v discover Kiinteisto.intra```

Yhdistetään forestiin käyttäjällä Administrator:
```$ sudo realm join -U Administrator Kiinteisto.intra```

Realm työkalu ei itse lisää käyttäjälle kotihakemistoa vaan hakemisto pitää luoda seuraavalla komennolla:
```$ sudo pam-auth-update --enable mkhomedir```

Vielä viimeiseksi käynnistetään sssd palvelu uudelleen:
```$ sudo systemctl restart sssd```

Lisätään vielä AD:hen luotu sudo käyttäjäryhmä sudoers.conf
```$ sudo visudo```

Ja lisätään tiedostoon seuraava lause jotta sudo ryhmässä olevat AD käyttäjät saavat sudo oikeudet
```%sudo@kiinteisto.intra ALL=(ALL:ALL) ALL```
