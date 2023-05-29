Welcome to the Ilmakuva-sovellus wiki!

Ensin Ubuntu-64bit asennetaan koneelle vakio asetuksilla. (media ubuntu-22.04-desktop-amd64.iso)

Käyttäjänimi: User
Salasana: Q2*****

Ensin päivitä kone: `sudo apt-get update` ja `sudo apt-get upgrade`

https://computingforgeeks.com/join-ubuntu-debian-to-active-directory-ad-domain/
Domainiin liittyminen:
1. sudo hostnamectl set-hostname ubuntupostgres
2. sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
3. sudo realm discover Kiinteisto.intra
4. sudo realm join -U Administrator Kiinteisto.intra
5. sudo pam-auth-update
6. Valitse OK ja varmista että “activate mkhomedir” on valittu.
7. sudo systemctl restart sssd
8. Jos kaikki toimii komennon`id "username"` pitäisi näyttää ad tunnuksia

Sitten postgres asennus:

Jos et viellä ole päivittänyt konettasi, tee se:`sudo apt-get update` ja `sudo apt-get upgrade`

1. sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

2. wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

3. sudo apt-get update

4. sudo apt-get -y install postgresql-15

Asennus on valmis.

Sitten määritellään asetukset ja muutenkin configuroidaan.

1. cd /etc/postgresql/15/main/
2. sudo nano postgresql.conf
3. siellä connection settings kohta "#listen_addresses = 'local host'" muutetaan: listen_addresses = '*' (risuaita alusta pois sekä viimeneinen osa muutetaan tähteen.)
sekä connection settings kohta "#superuser_reserved_connections = 3" muutetaan: superuser_reserved_connections = 3 (risuaita pois)
4. Pysy main hakemiston alla ja tee `sudo nano pg_hba.conf` sinne lisää ipv6 tekstien alle tämä:
#Allow connections from local network
host all all 192.168.231.0/24 scram-sha-256

Sitten palomuuri,
tee `sudo ufw allow from 192.168.231.0/24 to any port 5432` ja `sudo ufw allow from 192.168.231.0/24 to any port 80` ja `sudo ufw allow from 192.168.231.0/24 to any port 443`


Sitten postgressiin käyttäjä:
1. sudo -i -u postgres
2. psql
Kun olet psql:ssä sisällä 
3. CREATE ROLE käyttäjänimi PASSWORD 'salasana' SUPERUSER INHERIT LOGIN; 
(Salasana = Q2***** ||| Käyttäjä postgres) tai voit vaihtaa postgres salasanan `ALTER USER `käyttäjänimi` PASSWORD 'uusisalasana'`

\du komennolla näet käyttäjän nimen kun olet psql.

sitten `sudo apt update` ja `sudo apt upgrade`
sitten `sudo apt install postgis`


Sitten asennetaan pgadmin.

1. apt install curl
2. curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add
3. sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'
4. sudo apt install pgadmin4
5. sudo /usr/pgadmin4/bin/setup-web.sh

Kun apache aukeaa webbiin osoitteella http://localhost 
teemme seuraavasti:
sudo /usr/pgadmin4/bin/setup-web.sh

nyt pgadminia voi käyttää osoitteessa http://localhost/pgadmin4


https://computingforgeeks.com/join-ubuntu-debian-to-active-directory-ad-domain/
liitytään domainiin:
1. sudo hostnamectl set-hostname ubuntupostgres
2. sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
3. sudo realm discover Kiinteisto.intra
4. sudo realm join -U Administrator Kiinteisto.intra
5. sudo pam-auth-update
6. Valitse OK ja varmista että “activate mkhomedir” on valittu.
7. sudo systemctl restart sssd
8. Jos kaikki toimii komennon`id "username"` pitäisi näyttää ad tunnuksia


database name= Kiinteisto
username= Postgresss
pw= Q2werty

käyttäjä: postgres
salasana: Q3werty
