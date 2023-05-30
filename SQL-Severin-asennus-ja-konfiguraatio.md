Asennettu oletusinstanssi (Instance ID: MSSQLSERVER).
SQL Server Agent, Database Engine ja Server Browser määritetty automaattikäynnistykseen.
Autentikaatio: Sekoitettu SQL ja Windows -autentikaatio, salasana: Q2werty.
SQL Server Administrator: KIINTEISTO\administrator.
Windows Defender -asetukset: Sisääntulevien yhteyksien portti 1433 sallittu (Inbound Rule). Ulosmenevien yhteyksien portti 1433 sallittu (Outbound Rule).

SQL Server Management Studio (SSMS) 19.0.2: Asennettu polkuun C:\Program Files (x86)\Microsoft SQL Server Management Studio 19. Uusi tietokanta: KiinteistoDrone (omistaja: KIINTEISTO\administrator).

SQL Server -moduuli: Asennettu käyttäen PowerShell-komentoa Install-Module.
Kun käyttäjät on luotu Active Directoryyn, voit lisätä heidät SQL Serveriin käyttäen SQL-skriptiä. Tässä on esimerkki SQL-skriptistä, joka lisää käyttäjän SQL Serveriin:

´´´´
css
Copy code
CREATE LOGIN [DOMAIN\username] FROM WINDOWS;
GO

USE [database_name];
CREATE USER [DOMAIN\username] FOR LOGIN [DOMAIN\username];
GO
Tämä SQL-skripti luo käyttäjän SQL Serveriin, joka käyttää Windows-autentikointia. Vaihda "DOMAIN" käyttäjän Active Directoryn domain-nimeksi, ja "username" käyttäjän käyttäjänimeksi Active Directoryssa.
´´´´

Käyttäjäoikeuksien määritys: Määritetty käyttäjien oikeudet käyttäen SQL-skriptejä, joilla on luotu db_datareader ja db_datawriter -roolit käyttäjille 'KIINTEISTO\jakke.jayna' ja 'KIINTEISTO\aasi.kalma'. Skriptit tallennettu nimellä "Käyttäjienoikeuksienmuutos" ja "Käyttäjienoikeuksienmuutostapa2".
