	Ubuntu Docker, Webmin ja WebODM asennus	
	ja konfiguraatio			
						
	Ubuntu 22.04 Desktop			


Päivitetään ubuntu ensin:
```sudo apt-get update & sudo apt-get upgrade -y```

Asetetaan salasana root käyttäjälle:
```$ sudo passwd root```
salasana: Q2werty7

Asenna ufw palomuuri ja kytke se päälle:
```$ sudo apt get install ufw -y```
```$ sudo ufw enable```		(Jos palomuuri täytyy jostain syystä saada pois käytöstä, käytä komentoa ```$ sudo ufw disable```)

Asenna Webmin ajamalla seuraavat komennot: (https://phoenixnap.com/kb/install-webmin-on-ubuntu)

```$ sudo apt install software-properties-common apt-transport-https -y```
```$ sudo wget -q http://www.webmin.com/jcameron-key.asc -O- | sudo apt-key add -```
```$ sudo add-apt-repository "deb [arch=amd64] http://download.webmin.com/download/repository sarge contrib"```
	->paina enteriä
```$ sudo apt install webmin -y```
```$ sudo ufw allow 10000/tcp```
```$ sudo ufw reload```

Aseta salasana webmin root käyttäjälle:
```$ sudo /usr/share/webmin/changepass.pl /etc/webmin root [new password]```

Webminiin pääsee selaimessa Ubuntu serverin IP-osoitteella ja porttinumerolla 10000 (esim. https://192.168.231.120:10000)

Asenna Pip, Git, Python3 ja Docker

Python3 asennus: (https://www.makeuseof.com/install-python-ubuntu/)
```$ sudo apt install python3 -y```
asennuksen valmistuttua varmista asennus komennolla: ```$ python3 --version```
	
Pip asennus: (https://linuxize.com/post/how-to-install-pip-on-ubuntu-20.04/)
```$ sudo apt install python3-pip -y```
asennusken valmistuttua varmista asennus komennolla: ```$ pip3 --version```

Git asennus: (https://github.com/git-guides/install-git)
```$ sudo apt-get install git-all -y```
asennuksen valmistuttua varmista asennus komennolla: ```$ git version```

Docker asennus: (https://docs.docker.com/engine/install/ubuntu/)
Tee repositorio:
Päivitä apt paketti indexi ja asenna paketit päästääksesi apt käyttämään repositoriota HTTPS-yhteyden kautta:
```$ sudo apt-get update```
```$ sudo apt-get install \ca-certificates \curl \gnupg -y```

Lisää Dockerin virallinen GPG avain:
```$ sudo install -m 0755 -d /etc/apt/keyrings```
```$ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg```
```$ sudo chmod a+r /etc/apt/keyrings/docker.gpg```

Käytä seuraavaa komentoa tehdäksesi repositorio: ```
$ echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null```

Asenna Docker Engine:
Päivitä apt paketti indeksi:
```$ sudo apt-get update```

Asenna Docker Engine, containerd, Docker Compose ja muut tarvittavat paketit:
```$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose docker-compose-plugin -y```

Tarkista että Docker Engine asennus on onnistunut ajamalla "the hello-world" image:
```$ sudo docker run hello-world```

Linux jälkiasennus ohjeet Docker Enginelle: (https://docs.docker.com/engine/install/linux-postinstall/)
Luo docker käyttäjäryhmä:
```$ sudo groupadd docker```

Lisää käyttäjäsi docker käyttäjäryhmään:
```$ sudo usermod -aG docker $USER```

Tämän jälkeen kirjaudu ulos käyttäjältä ja takaisin sisään niin käyttäjäryhmäsi muuttuu. Tai vaihtoehtoisesti aja komento: 
```$ sudo newgrp docker``` ja ```$ exit```

Varmista että voit ajaa docker komentoja ilman sudo komentoa:
```$ docker run hello-world```

Asenna portainer: (https://www.virtualizationhowto.com/2022/04/how-to-install-portainer-on-ubuntu-22-04-and-upgrade-existing-installations/)

Luo volyymi jota Portainer Server käyttää tallentaakseen databasen:
```$ docker volume create portainer_data```

Lataa ja asenna Portainer Server container: ```
$ docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    portainer/portainer-ce:2.11.1```

Portaineriin pääsee selaimessa Ubuntu serverin IP-osoitteella ja porttinumerolla 9443 (esim. https://192.168.231.120:9443)

WebODM asennus: (https://docs.opendronemap.org/installation/)

Lataa WebODM:
```$ sudo git clone https://github.com/OpenDroneMap/WebODM```

Käynnistä WebODM portissa 8001 koska oletus portti 8000 on jo portainerin käytössä
```$ cd WebODM```
```$ sudo ./webodm.sh start --port 8001```

WebODM pääkäyttötunnus
käyttäjänimi: Administrator
salasana: Q2werty7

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

Avataan portti linux koneelta käyttäen "ufw" komentoa:
	
Avataan portti 8000 liikenteelle:
```$ sudo ufw allow 8000/tcp```

Päivitetään vielä varmuuden vuoksi palomuuri asetukset:
```$ sudo ufw reload```

Katsotaan onko porttiauki:
```$ sudo ufw status```

Linux käyttäjätunnukset:
|Käyttäjänimi|Salasana|
|---|---|
User | Q2werty
root | Q2werty7

|Ohjelma|Käyttäjänimi|Salasana|
|---|---|---| 
Webmin | root | Q2werty7
WebODM | administrator | Q2werty
Portainer | admin | Q2werty7

Linux tunnukset:
käyttäjänimi: user	käyttäjänimi: root
salasana: Q2werty		salasana: Q2werty7

Webmin
käyttäjänimi: root
salasana: Q2werty7

WebODM pääkäyttötunnus
käyttäjänimi: administrator
salasana: Q2werty

Portainer
käyttäjänimi: admin
salasana: Q2werty7