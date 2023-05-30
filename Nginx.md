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

Avaa palomuurin portti 80 liikenteelle nginxiä varten:

```$ sudo ufw allow from 192.168.231.0/24 to any port 80```