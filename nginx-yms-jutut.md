Asenna nginx:
```$ sudo apt install nginx```

Tee webodm konfikuraatio nginxiin:
```$ sudo nano /etc/nginx/sites-available/webodm```

Lisää seuraava avautuneeseen tiedostoon:
```server {
    listen 80;
    server_name webodm.kiinteisto.intra;

    location / {
        proxy_pass http://192.168.231.156:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Tee portainer konfiguraatio nginxiin:
```$ sudo nano /etc/nginx/sites-available/webodm```

Lisää seuraava avautuneeseen tiedostoon:
```server {
    listen 80;
    server_name portainer.kiinteisto.intra;

    location / {
        proxy_pass http://192.168.231.156:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```





git clone https://github.com/OpenDroneMap/WebODM --config core.autocrlf=input --depth 1
cd WebODM
sudo usermod -aG docker $USER
su - $USER

sudo systemctl restart docker

cd WebODM

./webodm.sh start


Portti on jo käytössä ! 
Creating webapp            ... error

ERROR: for webapp  Cannot start service webapp: driver failed programming external connectivity on endpoint webapp (137bf824754e3ccffbb823f464168df03e54174ec2eeb64202f31cb038d104c9): Bind for 0.0.0.0:8000 failed: port is already allocated

ERROR: for webapp  Cannot start service webapp: driver failed programming external connectivity on endpoint webapp (137bf824754e3ccffbb823f464168df03e54174ec2eeb64202f31cb038d104c9): Bind for 0.0.0.0:8000 failed: port is already allocated
ERROR: Encountered errors while bringing up the project.

nano ~/WebODM/.env
Muutettu portti 8000 = 8001
./webodm.sh start


sudo systemctl enable docker
sudo systemctl start docker


sudo nano /etc/systemd/system/webodm.service

[Unit]
Description=WebODM
After=docker.service
Requires=docker.service

[Service]
ExecStart=/path/to/WebODM/webodm.sh start
ExecStop=/path/to/WebODM/webodm.sh stop
RemainAfterExit=yes
User=ubuntu
Group=docker

[Install]
WantedBy=multi-user.target

sudo systemctl daemon-reload

sudo systemctl enable webodm.service





nginx lataus
sudo apt install nginx
sudo nano /etc/nginx/sites-available/webodm
  GNU nano 6.2            /etc/nginx/sites-available/webodm *                   
server {
    listen 80;
    server_name webodm.kiinteisto.com;

    location / {
        proxy_pass http://192.168.231.156:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

sudo ln -s /etc/nginx/sites-available/webodm /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
(ei toiminut koska apache oli portissa 80 ) 

sudo lsof -i :80


webodm sivun osoite http://webodm.kiintiesto.intra
sudo nano /etc/nginx/sites-available/portainer


server {
    listen 443;
    server_name portainer.kiinteisto.com;

    location / {
        proxy_pass http://192.168.231.156:9443;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }



sudo nano /etc/nginx/sites-available/default



server {
        listen 80 default_server;
        listen [::]:80 default_server;

        listen 433 default_server;
        listen [::]:433 default_server;
