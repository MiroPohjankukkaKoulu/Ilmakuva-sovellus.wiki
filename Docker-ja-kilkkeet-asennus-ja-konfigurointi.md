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