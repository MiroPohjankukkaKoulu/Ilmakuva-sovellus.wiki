## Windows Server 2019 AD 
```
- Windows Server 2019
- nimetty tietokone ADKiinteisto
- Active directory oletusasetuksilla
- Uusi metsä 
```
## Windows SQL serveri
Yleiset asetukset: Suomen kieli. Järjestelmän nimi: MSSQLSRV. Käyttäjä: Administrator, salasana: Q2werty.

Liittyminen domainiin: Liitetty Kiinteisto.intra-domainiin.

Päivitykset ja lisäasennukset: Windows ja VMware Tools päivitetty.

Verkkoyhteydet: IP-osoite: 192.168.231.151, Gateway: 192.168.231.1, DNS: 192.168.231.153.

SQL Server -asennus:[Sql Asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/SQL-Severin-asennus-ja-konfiguraatio)

Asennettu oletusinstanssi (Instance ID: MSSQLSERVER).
SQL Server Agent, Database Engine ja Server Browser määritetty automaattikäynnistykseen.
Autentikaatio: Sekoitettu SQL ja Windows -autentikaatio, salasana: Q2werty.
SQL Server Administrator: KIINTEISTO\administrator.
Windows Defender -asetukset: Sisääntulevien yhteyksien portti 1433 sallittu (Inbound Rule). Ulosmenevien yhteyksien portti 1433 sallittu (Outbound Rule).

SQL Server Management Studio (SSMS) 19.0.2: Asennettu polkuun C:\Program Files (x86)\Microsoft SQL Server Management Studio 19. Uusi tietokanta: KiinteistoDrone (omistaja: KIINTEISTO\administrator).

SQL Server -moduuli: Asennettu käyttäen PowerShell-komentoa Install-Module.

Käyttäjäoikeuksien määritys: Määritetty käyttäjien oikeudet käyttäen SQL-skriptejä, joilla on luotu db_datareader ja db_datawriter -roolit käyttäjille 'KIINTEISTO\jakke.jayna' ja 'KIINTEISTO\aasi.kalma'. Skriptit tallennettu nimellä "Käyttäjienoikeuksienmuutos" ja "Käyttäjienoikeuksienmuutostapa2".
## Window 10 työasema 
Yleiset asetukset: Suomen kieli, englantilainen näppäinasettelu. Järjestelmän nimi: Windows10Työasema. Käyttäjä: User (ilman salasanaa).

Liittyminen domainiin: Järjestelmä liitetty Kiinteisto.intra-domainiin.

Päivitykset ja lisäasennukset: Windows päivitetty, VMware Tools asennettu. Lisäasennuskyselyihin vastattu kielteisesti tai tarvittaessa.

Verkkoyhteydet: Ethernet-adapteri Ethernet0 määritetty. IP-osoite: 192.168.231.176, Gateway: 192.168.231.1, DNS: 192.168.231.153.

Ohjelma-asennukset: RSAT Active Directory Domain Services, Lightweight Directory Tools, QGIS 3.30.2-1, pgAdmin 4 v7, DBeaver Community 23.0.3 ja PuTTY 0.78 asennettu.

Jakokansio: Luotu kansio, johon on jaettu asennustiedostot DBeaver, PuTTY, pgAdmin ja SSMS domain admin -ryhmälle.

QGIS: Asennettu polkuun C:\Program Files\QGIS 3.30.2\


## SRV1 Ubuntu kone

## SRV2 Ubuntu kone

Ensin Ubuntu-64bit asennetaan koneelle vakio asetuksilla. (media ubuntu-22.04-desktop-amd64.iso)

Käyttäjänimi: User Salasana: Q2*****

###  Postgresql

[Postgres ja Pgadmin asennus ja konfiguraatio](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Postgres-ja-Pgadmin-asennus-ja-konfigurointi)

|||
|---|---|
Database name | Kiiinteisto 
Username | Postgres 
Password | Q2werty



## Windows työasema
```
-Windows 10 64bit
-rsat active directory domain services and lightweight directory tools
-pgadmin4
```