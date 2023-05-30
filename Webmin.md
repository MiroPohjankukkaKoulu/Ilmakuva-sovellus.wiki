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
