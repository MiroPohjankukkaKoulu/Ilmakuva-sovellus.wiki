# Ohjeet

[Ohjeet](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Ohjeet-kaiken-k%C3%A4ytt%C3%B6%C3%B6n.)

## Windows Server 2019 AD
 Tietokoneen medianan käytetty : SW_DVD9_Win_Server_STD_CORE_2019_1809.7_64Bit_English_DC_STD_MLF_X22-38323.ISO
ja sieltä laitettu desktop experience

Yleiset asetukset: Suomen kieli. Järjestelmän nimi: ADKIINTEISTO. Käyttäjä: Administrator, salasana: Q2werty.

Päivitykset ja lisäasennukset: Windows ja VMware Tools päivitetty.

Verkkoyhteydet: IP-osoite: 192.168.231.153, Gateway: 192.168.231.1.

Active Directory Domain Services (AD DS): Asennettu ja promotoitu domain controlleriksi.

Uusi metsä: Kiinteisto.intra
Directory Services Restore Mode (DSRM) salasana: Q2werty
NetBIOS-nimi: KIINTEISTO

Asennus ja konfiguraatiot: [AD konfiguraatio](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/AD-ASENNUS-JA-KONFIGURAATIO)

## Windows SQL serveri
Tietokoneen mediaksi valittu : en_sql_server_2019_standard_x64_dvd_46f0ba38.iso Ja sieltä Database Desktop version
Yleiset asetukset: Suomen kieli. Järjestelmän nimi: MSSQLSRV. Käyttäjä: Administrator, salasana: Q2werty.

Liittyminen domainiin: Liitetty Kiinteisto.intra-domainiin.

Päivitykset ja lisäasennukset: Windows ja VMware Tools päivitetty.

Verkkoyhteydet: IP-osoite: 192.168.231.151, Gateway: 192.168.231.1, DNS: 192.168.231.153.

SQL Server -asennus:[Sql Asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/SQL-Severin-asennus-ja-konfiguraatio)

## Window 10 työasema 
Asennettu windows koneen versio : SW_DVD9_Win_Pro_10_22H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-20019.ISO mediaksi valittu win 10 education
Yleiset asetukset: Suomen kieli, englantilainen näppäinasettelu. Järjestelmän nimi: Windows10Työasema. Käyttäjä: User (ilman salasanaa).

Liittyminen domainiin: Järjestelmä liitetty Kiinteisto.intra-domainiin.

Päivitykset ja lisäasennukset: Windows päivitetty, VMware Tools asennettu. Lisäasennuskyselyihin vastattu kielteisesti tai tarvittaessa.

Verkkoyhteydet: Ethernet-adapteri Ethernet0 määritetty. IP-osoite: 192.168.231.176, Gateway: 192.168.231.1, DNS: 192.168.231.153.

Ohjelma-asennukset: RSAT Active Directory Domain Services, Lightweight Directory Tools, QGIS 3.30.2-1, pgAdmin 4 v7, DBeaver Community 23.0.3 ja PuTTY 0.78 asennettu.

Jakokansio: Luotu kansio, johon on jaettu asennustiedostot DBeaver, PuTTY, pgAdmin ja SSMS domain admin -ryhmälle.

QGIS: Asennettu polkuun C:\Program Files\QGIS 3.30.2\


## SRV1 Ubuntu kone

Ensin Ubuntu-64bit asennetaan koneelle vakio asetuksilla. (media ubuntu-22.04-desktop-amd64.iso)
[Linux SRV1 Asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Linux-SRV1)

Verkkoyhteydet: IP-osoite: 192.168.231.156, Gateway: 192.168.231.1, DNS: 192.168.231.153.

Linux käyttäjätunnukset:
|Käyttäjänimi|Salasana|
|---|---|
User | Q2werty
root | Q2werty7

[Docker ja dockerin tarvitsemat paketit](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Docker-ja-kilkkeet-asennus-ja-konfigurointi)

[Portainer asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Portainer-asennus-ja-konfiguraatio)

[Webmin asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Webmin)

[WebODM Asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/WebODM-Asennus)

[Nginx asennus](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/nginx-yms-jutut)

|Ohjelma|Käyttäjänimi|Salasana|
|---|---|---| 
Webmin | root | Q2werty7
WebODM | administrator | Q2werty
Portainer | admin | Q2werty7

## SRV2 Ubuntu kone

Ensin Ubuntu-64bit asennetaan koneelle vakio asetuksilla. (media ubuntu-22.04-desktop-amd64.iso)

Käyttäjänimi: User Salasana: Q2*****

Verkkoyhteydet: IP-osoite: 192.168.231.157, Gateway: 192.168.231.1, DNS: 192.168.231.153.

###  Postgresql

[Postgres ja Pgadmin asennus ja konfiguraatio](https://github.com/MiroPohjankukkaKoulu/Ilmakuva-sovellus/wiki/Postgres-ja-Pgadmin-asennus-ja-konfigurointi)

|Oleellista||
|---|---|
Database name | Kiiinteisto 
Username | Postgres 
Password | Q2werty


