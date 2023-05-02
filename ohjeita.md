## WEBODM
Avaa Wbodm-ohjelma Ubuntu-koneellasi.

Valitse "New Connection" tai vastaava toiminto Wbodm:n päävalikosta.

Valitse tietokantapalvelin, jonka haluat liittää. Tässä tapauksessa valitse joko Microsoft SQL Server tai PostgreSQL-palvelin.

Anna tarvittavat tiedot, kuten palvelimen nimi, porttinumero ja käyttäjätunnus sekä salasana.

Tallenna yhteysasetukset ja yritä muodostaa yhteys palvelimeen.

Kun yhteys on muodostettu, voit käyttää Wbodm-ohjelmaa tietokantapalvelimella olevien tietokantojen hallintaan ja tietojen käsittelyyn.

## WebODM-palveluun uusien käyttäjien lisääminen tapahtuu seuraavasti:

Kirjaudu sisään WebODM-palveluun pääkäyttäjänä.

Valitse "Users" tai vastaava toiminto, joka avaa käyttäjähallinnan.

Valitse "Add User" tai vastaava toiminto, joka avaa lomakkeen uuden käyttäjän lisäämiseksi.

Syötä tarvittavat tiedot, kuten käyttäjänimi, sähköpostiosoite ja salasana.

Valitse käyttäjälle halutut oikeudet ja roolit. Esimerkiksi voit määrittää, voiko käyttäjä luoda uusia projekteja tai tarkastella vain tiettyjä projekteja.

Tallenna uuden käyttäjän tiedot.

Käyttäjä saa sähköpostiviestin, jossa on ohjeet kirjautumiseen WebODM-palveluun.

Huomaa, että uuden käyttäjän luominen edellyttää pääkäyttäjän oikeuksia WebODM-palvelussa. Jos et ole pääkäyttäjä, sinun on pyydettävä pääkäyttäjältä oikeuksia käyttäjien hallintaan.


## Voit käyttää seuraavaa komentoa asettaaksesi palomuurisäännön, joka sallii liikenteen Windows-työasemalta Ubuntu-koneelle:

css
Copy code
sudo ufw allow from <windows-työaseman-IP> to any port 8000
Korvaa <windows-työaseman-IP> Windows-työaseman IP-osoitteella, joka on yhteydessä Ubuntu-koneeseen. Portti 8000 on oletusportti, jota WebODM käyttää, mutta jos käytät eri porttia, korvaa se porttinumerolla.

Voit tarkistaa ufw:n tilan ja säännöt komennolla:

lua
Copy code
sudo ufw status
Jos palomuuri on käytössä, sääntö pitäisi näkyä luettelossa. Huomaa, että joskus palomuurin asetukset voivat olla monimutkaisia, ja joskus on tarpeen muuttaa myös muiden palomuurien tai reitittimien asetuksia. Lisätietoja ufw:n käytöstä ja mukauttamisesta löytyy Ubuntu:n virallisesta dokumentaatiosta.




## Käyttäjien lisäys 
Käyttäjät voidaan myös luoda ja hallita Powershellin avulla. Lisätietoja tästä löydät Microsoftin dokumentaatiosta.

MS SQL Serverin osalta voit luoda käyttäjät SQL Server Management Studio -ohjelman avulla. Tässä on ohjeet:

Kirjaudu sisään SQL Server Management Studio -ohjelmaan.

Klikkaa hiiren oikealla painikkeella SQL-palvelinta ja valitse "New Query".

Kirjoita seuraava SQL-komento:

css
Copy code
CREATE LOGIN [domain\username] FROM WINDOWS;
Tässä "domain\username" tulee korvata halutulla käyttäjänimellä ja Windows-palvelintunnuksella.

Suorita SQL-komento klikkaamalla "Execute" -painiketta.

Käyttäjä on nyt luotu SQL Serveriin.

PostgreSQL:n osalta voit luoda käyttäjiä käyttämällä komentoriviä tai pgAdmin-ohjelmaa. Tässä on esimerkki komentorivikomennosta:

Kirjaudu sisään PostgreSQL-tietokantaan pääkäyttäjän tunnuksilla.

Avaa komentorivi ja kirjoita seuraava komento:

css
Copy code
createuser --interactive
Anna käyttäjän tiedot, kuten käyttäjänimi, salasana ja käyttäjän rooli.

Käyttäjä on nyt luotu PostgreSQL-tietokantaan.

Huomaa, että sinun tulee myös antaa käyttäjille tarvittavat käyttöoikeudet WebODM-ohjelmassa, jotta he voivat käyttää sitä. Tämä voidaan tehdä WebODM:n hallintapaneelissa.



## postgis
https://scdm.geography.wisc.edu/2020/12/08/spatial-database-connect-to-postgresql-postgis-through-qgis/#:~:text=Spatial%20Database%3A%20Connect%20to%20PostgreSQL%2FPostGIS%20Through%20QGIS%201.,configure%20the%20PostGIS%20server%2C%20and%20database%20%28nyc1%29.%20