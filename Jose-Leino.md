## Windows 10 
Asennettu win10 mihin on asennettu kaikki päivitykset 


## AD
Standard desktop
päivitetty
nimi:ADkiinteistö
AD asennettu 
uusi metsä :ADKiinteistö.intra (ADKIINTEISTO)
 
Avaa "Active Directory Users and Computers" -sovellus AD-palvelimelta.

Luo uusi tietoturvaryhmä, johon haluat liittää SQL-palvelimen käyttäjät. Esimerkiksi "SQLUsers" -ryhmä.

## SQL
Win 2019 datacenter desktop
ad Q2werty
päivitetty 

en_sql_server_2019_standard_x64_dvd_46f0ba38

installation newsql ser eka listasta 
valitty database engine services ja lisätty koneen oma administrator käyttäjä koneeseen
 ladattu SQL Server Management Studio . Kirjaudu sisään SQL-palvelimelle jollain SQL Server Authentication -käyttäjätunnuksella, jolla on riittävät oikeudet.

Klikkaa SQL-palvelimen nimeä SSMS:ssä, ja valitse "Properties".

Valitse "Security" välilehti, ja sitten "SQL Server and Windows Authentication mode".

Tallenna asetukset ja käynnistä SQL-palvelin uudelleen.
Verkko asetukset kuntoon "Palvelimen ad palvelimen dns  mielellää muutenkin kiinteä osoite"
liitos adhen 



Lataa SQL Serverin asennustiedostot Microsoftin sivuilta.

Käynnistä asennusohjelma Windows 2019 Serverissä, johon haluat asentaa SQL Serverin.

Valitse haluamasi asennustyyppi ja asetusvaihtoehdot. Voit esimerkiksi valita "SQL Server Feature Installation" ja asentaa vain tarvittavat komponentit.

Valitse "Database Engine Services" ja "Management Tools - Basic" -asetukset.

Määritä haluamasi SQL Serverin asetukset, kuten ylläpitäjän salasana ja palvelimen nimi.

Valitse haluamasi käyttöoikeusasetukset.

Käynnistä SQL Serverin asennus ja odota, että asennus on valmis.

Tarkista, että SQL Server on asennettu oikein ja että se toimii odotetusti.

Nyt sinulla on käytössäsi Windows 2019 Server, jossa on asennettuna SQL Server. Voit nyt käyttää SQL Serveriä ja tallentaa tietokantoja siihen. Muista myös suojata SQL Server tarvittavilla käyttöoikeusasetuksilla ja ylläpitää sitä säännöllisesti.


Avaa "Active Directory Users and Computers" -sovellus AD-palvelimelta.

Luo uusi tietoturvaryhmä, johon haluat liittää SQL-palvelimen käyttäjät. Esimerkiksi "SQLUsers" -ryhmä.

Avaa SQL-palvelin uudelleen SSMS:ssä ja mene "Security" -> "Logins".

Klikkaa "New Login" ja valitse "Windows authentication".

Klikkaa "Search" ja etsi haluamasi AD-ryhmä, esim. "SQLUsers".

Lisää ryhmä SQL-palvelimen käyttäjiksi klikkaamalla "OK".

Tallenna muutokset ja käynnistä SQL-palvelin uudelleen.

Nyt SQL-palvelin on liitetty Active Directoryyn, ja voit käyttää AD:n käyttäjätunnuksia ja salasanoja SQL-palvelimelle kirjautumiseen.

Sama toiminto tulee tehdä myös Windows 10 työasemalle. Ohjeet ovat samankaltaiset kuin edellä, mutta nyt sinun tulee liittää Windows 10 työasema AD-domeeniin Active Directory Users and Computers sovelluksen avulla. Tämän jälkeen voit käyttää AD-käyttäjätunnuksia ja salasanoja kirjautumiseen Windows 10 työasemalle.
