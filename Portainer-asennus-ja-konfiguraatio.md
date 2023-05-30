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
