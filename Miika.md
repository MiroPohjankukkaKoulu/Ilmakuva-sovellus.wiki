webodm drone ohjelma
dockerille asennetaan
sql serveri, postgre, postqis ja ad serveri

docs.opendronemap.org/installation/







Ubuntu Docker asennus
Ubuntu 22.04 desktop

Päivitetään ubuntu ensin:
sudo apt-get update
sudo apt-get upgrade

Asenna Pip, Git, Python3 ja Docker

	Python3 asennus: (https://www.makeuseof.com/install-python-ubuntu/)
	$ sudo apt install python3 -y
	asennuksen valmistuttua varmista asennus komennolla: $ python3 --version
	
	Pip asennus: (https://linuxize.com/post/how-to-install-pip-on-ubuntu-20.04/)
	$ sudo apt install python3-pip -y
	asennusken valmistuttua varmista asennus komennolla: $ pip3 --version

	Git asennus: (https://github.com/git-guides/install-git)
	$ sudo apt-get install git-all -y
	asennuksen valmistuttua varmista asennus komennolla: $ git version

	Docker asennus: (https://docs.docker.com/engine/install/ubuntu/)
		Set up the repository:
			Update the apt package index and install packages to allow apt to use a repository over HTTPS:
				 	$ sudo apt-get update
					$ sudo apt-get install \ca-certificates \curl \gnupg -y

			Add Docker’s official GPG key:
					$ sudo install -m 0755 -d /etc/apt/keyrings
					$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
					$ sudo chmod a+r /etc/apt/keyrings/docker.gpg

			Use the following command to set up the repository:
					$ echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

		Install Docker Engine:
			Update the apt package index:
					$ sudo apt-get update

			Install Docker Engine, containerd, and Docker Compose:
					$ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

			Verify that the Docker Engine installation is successful by running the hello-world image:
					$ sudo docker run hello-world

	In addition to the three programs above, the dockercompose script is also needed. To verify if it’s installed try to type:
					$ docker-compose --version

	Linux post-installation steps for Docker Engine: (https://docs.docker.com/engine/install/linux-postinstall/)
		Luo docker käyttäjäryhmä:
			$ sudo groupadd docker

		Lisää käyttäjäsi docker käyttäjäryhmään:
			$ sudo usermod -aG docker $USER

		Tämän jälkeen kirjaudu ulos käyttäjältä ja takaisin sisään niin käyttäjäryhmäsi muuttuu. Tai vaihtoehtoisesti aja komento: 

		Varmista että voit ajaa docker komentoja ilman sudo komentoa:
			$ docker run hello-world

	Asenna Dockstation: (https://dockstation.io/)
		Lataa Dockstation osoitteesta: https://dockstation.io/

	Latauksen jälkeen mene kansioon: /home/user/Downloads
		Downloads kansiossa paina hiiren oikealla näppäimellä juuri lataamaasi tiedostoa (dockstation_1.5.1_amd64.deb) ja valitse "Open with other application"
		Valitse applikaatioksi "Software install" ja asenna paketti

	WebODM asennus: (https://docs.opendronemap.org/installation/)
		Lataa ja käynnistä webodm:
			$ git clone https://github.com/OpenDroneMap/WebODM
			$ cd WebODM
			$ ./webodm.sh start

	WebODM pääkäyttötunnus
	käyttäjänimi: Administrator
	salasana: Q2werty7

Lisätään WebODM Linux kone AD:hen: (https://ubuntu.com/server/docs/service-sssd-ad)


Avataan portti linux koneelta käyttäen "ufw" komentoa:

	Asenna ensin gufw paketti komennolla:
		$ sudo apt install gufw

	Avataan portti 8000 liikenteelle:
		$ sudo ufw allow 8000/tcp