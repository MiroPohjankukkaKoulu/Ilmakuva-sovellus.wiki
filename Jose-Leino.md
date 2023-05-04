## Tehtävä
https://github.com/TiViOpetus/Jtuki/wiki/Ilmakuvasovellus


## Tehty perjantain jälkeen 
RSAT AD domain services and lightweight directory services tools 
RSAT Group policy management tools 
RSAT Remote acces management tools 
RSAT Remote Desktop services Tools
RSAT Server Manager Tools 

## Windows 10 
Asennettu win10 mihin on asennettu kaikki päivitykset 
Liitetty Ad hen verkkot määritelty 
apps/features ( add optinal feature  rsat : ad certificate service, domain service and lightweight directory services tools, group policy managemet tools remote acces management tools remotedesktop service tools server manager 

lataa rsat etäkäyttö jutskat
excel ctrl + h saa vaihdettua kaikki spostit oikein  lisää kovalevyltä käyttäjien lisäys scripti.



## sriptin toinen osa 
Windows-käyttäjien lisääminen SQL Serveriin AD:sta tuodun CSV-tiedoston pohjalta voidaan toteuttaa PowerShell-skriptillä. Tässä esimerkki skriptistä, joka käy CSV-tiedoston läpi ja luo Windows-käyttäjät SQL Serveriin:

PowerShell
Copy code
Import-Module ActiveDirectory
Import-Module SQLPS

# Määritä tiedostonimi ja polku CSV-tiedostolle
$csvPath = "C:\kayttajat.csv"

# Määritä SQL Serverin nimi ja tietokannan nimi
$serverName = "localhost"
$databaseName = "AdventureWorks"

# Lue CSV-tiedosto
$users = Import-Csv $csvPath

# Käy läpi jokainen käyttäjä
foreach ($user in $users) {

  # Tarkista, onko käyttäjä jo olemassa Active Directoryssa
  $adUser = Get-ADUser -Filter {SamAccountName -eq $user.SamAccountName}
  if (!$adUser) {
    Write-Warning "Käyttäjää ei löytynyt Active Directorysta: $($user.SamAccountName)"
    continue
  }

  # Luo käyttäjä SQL Serveriin
  $newUser = New-SqlLogin -ServerInstance $serverName -Database $databaseName -LoginName $user.SamAccountName -Password $user.Password

  # Lisää käyttäjä rooleihin
  foreach ($role in $user.Roles.Split(',')) {
    Add-SqlRoleMember -ServerInstance $serverName -Database $databaseName -Role $role.Trim() -Member $newUser
  }

  Write-Output "Käyttäjä $($user.SamAccountName) luotu SQL Serveriin."
}
Tässä skriptissä käytetään Active Directoryn PowerShell-moduulia (ActiveDirectory) käyttäjien tarkistamiseen ja SQL Serverin PowerShell-moduulia (SQLPS) käyttäjien luomiseen ja roolien määrittämiseen. Skripti lukee CSV-tiedoston Import-Csv-komennolla, käy jokaisen käyttäjän läpi foreach-silmukassa ja tarkistaa, onko käyttäjä olemassa Active Directorysta Get-ADUser-komennolla. Jos käyttäjä löytyy, skripti luo käyttäjän SQL Serveriin New-SqlLogin-komennolla ja lisää käyttäjän määriteltyihin rooleihin Add-SqlRoleMember-komennolla.

Muokkaa skriptiä vastaamaan omaa ympäristöäsi, kuten SQL Serverin nimeä ja tietokannan nimeä. Lisäksi varmista, että CSV-tiedosto sisältää tarvittavat sarakkeet, kuten SamAccountName ja Password.

## AD
Standard desktop
päivitetty
nimi:ADkiinteistö vaihdettu kiinteisto.intra  netBIOS domain name : KIINTEISTO
AD asennettu  
Ethernet0 = 192.168.231.185
ie enhanced security configuration     AD off users on 
Ethernet adapter Ethernet0:
DNS Root hintsiin lisätty 8.8.8.8 Google.com
CSV. tekstiä muutettu siten että Ä kirjain on korvattu A kirjaimella jotta AD tunnistaa nämä paremmin.

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::c0fd:afde:6fdd:7212%4
   IPv4 Address. . . . . . . . . . . : 192.168.231.185
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.231.1

 
Avaa "Active Directory Users and Computers" -sovellus AD-palvelimelta. tee testi käyttäjä

Luo uusi tietoturvaryhmä, johon haluat liittää SQL-palvelimen käyttäjät. Esimerkiksi "SQLUsers" -ryhmä lisää käyttäjä testi ryhmään.

## SQL
Win 2019 datacenter desktop
ad Q2werty
päivitetty  
Liitetty domainiin 

Sql serveri Database Engine Services  asennettu sql serverin nimi MSSQLSERVER. 
Specify SQL SERVER admin SQLCOMPUTER\Administrator (administrator) koneen paikkallinen käyttäjä
ADDB on databasen nimi

Lataa SQL Serverin asennustiedostot Microsoftin sivuilta. tai katso image levyltä. 

Käynnistä asennusohjelma Windows 2019 Serverissä, johon haluat asentaa SQL Serverin.
Lisätty SSMS setup

Valitse haluamasi asennustyyppi ja asetusvaihtoehdot. Voit esimerkiksi valita "SQL Server Feature Installation" ja asentaa vain tarvittavat komponentit.

Valitse "Database Engine Services" ja "Management Tools - Basic" -asetukset.

Määritä haluamasi SQL Serverin asetukset, kuten ylläpitäjän salasana ja palvelimen nimi.

Valitse haluamasi käyttöoikeusasetukset.

Käynnistä SQL Serverin asennus ja odota, että asennus on valmis.

Tarkista, että SQL Server on asennettu oikein ja että se toimii odotetusti.


en_sql_server_2019_standard_x64_dvd_46f0ba38

installation newsql ser eka listasta 
valitty database engine services ja lisätty koneen oma administrator käyttäjä koneeseen
 ladattu SQL Server Management Studio . Kirjaudu sisään SQL-palvelimelle jollain SQL Server Authentication -käyttäjätunnuksella, jolla on riittävät oikeudet.

Klikkaa SQL-palvelimen nimeä SSMS:ssä, ja valitse "Properties".

Valitse "Security" välilehti, ja sitten "SQL Server and Windows Authentication mode".

Tallenna asetukset ja käynnistä SQL-palvelin uudelleen.
Verkko asetukset kuntoon "Palvelimen ad palvelimen dns  mielellää muutenkin kiinteä osoite"
liitos adhen 



Avaa "Active Directory Users and Computers" -sovellus AD-palvelimelta.

Luo uusi tietoturvaryhmä, johon haluat liittää SQL-palvelimen käyttäjät. Esimerkiksi "SQLUsers" -ryhmä.

Avaa SQL-palvelin uudelleen SSMS:ssä ja mene "Security" -> "Logins".

Klikkaa "New Login" ja valitse "Windows authentication".

Klikkaa "Search" ja etsi haluamasi AD-ryhmä, esim. "SQLUsers".

Lisää ryhmä SQL-palvelimen käyttäjiksi klikkaamalla "OK".

Tallenna muutokset ja käynnistä SQL-palvelin uudelleen.

Nyt SQL-palvelin on liitetty Active Directoryyn, ja voit käyttää AD:n käyttäjätunnuksia ja salasanoja SQL-palvelimelle kirjautumiseen.

Sama toiminto tulee tehdä myös Windows 10 työasemalle. Ohjeet ovat samankaltaiset kuin edellä, mutta nyt sinun tulee liittää Windows 10 työasema AD-domeeniin Active Directory Users and Computers sovelluksen avulla. Tämän jälkeen voit käyttää AD-käyttäjätunnuksia ja salasanoja kirjautumiseen Windows 10 työasemalle.

Voit käyttää PowerShellia CSV-tiedoston lukemiseen ja sen jälkeen käyttää SQL-komentoja SQL Serveriin yhdistämiseksi ja käyttäjien lisäämiseksi.

Tässä on esimerkki PowerShell-skriptistä, joka käyttää SQL-komentoja SQL Serveriin käyttäjän lisäämiseksi CSV-tiedoston perusteella:

```
# Yhdistä SQL Serveriin
$connectionString = "Server=sqlserver;Database=database_name;Integrated Security=True"
$connection = New-Object System.Data.SqlClient.SqlConnection($connectionString)
$connection.Open()

# Lue CSV-tiedosto
$users = Import-Csv -Path "C:\path\to\users.csv"

# Käy läpi jokainen käyttäjä ja lisää SQL Serveriin
foreach ($user in $users) {
    $domain = $user.Domain
    $username = $user.Username

    # Luo LOGIN SQL Serveriin
    $loginCommand = "CREATE LOGIN [$domain\$username] FROM WINDOWS"
    $loginCommand = New-Object System.Data.SqlClient.SqlCommand($loginCommand, $connection)
    $loginCommand.ExecuteNonQuery()

    # Luo USER SQL Serveriin
    $userCommand = "USE [database_name]; CREATE USER [$domain\$username] FOR LOGIN [$domain\$username]"
    $userCommand = New-Object System.Data.SqlClient.SqlCommand($userCommand, $connection)
    $userCommand.ExecuteNonQuery()
}

# Sulje yhteys SQL Serveriin
$connection.Close()
```
Tämä skripti lukee CSV-tiedoston, joka sisältää käyttäjien tiedot, ja käy läpi jokaisen käyttäjän. Sen jälkeen se luo SQL-komennot SQL Serveriin LOGIN- ja USER-tilien luomiseksi jokaiselle käyttäjälle. Skripti yhdistää myös SQL Serveriin käyttäen integroitua tietoturvaa.

Muista vaihtaa "sqlserver" oikeaksi SQL Serverin nimikkeeksi, "database_name" oikeaksi tietokannan nimeksi ja "C:\path\to\users.csv" oikeaksi poluksi CSV-tiedostoon, joka sisältää käyttäjien tiedot. Lisäksi sinun on mukautettava CSV-tiedosto vastaamaan tietoja, joita käytät käyttäjien luomiseen Active Directoryssä.

## Adesta Script Sql 
Tässä on esimerkkiskripti, joka luo yhteyden SQL Serveriin ja lisää käyttäjät AD:sta CSV-tiedoston perusteella:
```
# Lataa SQL Server -moduuli
Import-Module SqlServer

# Yhdistä SQL Serveriin
$SqlServer = "localhost"
$Database = "TietokantaNimi"
$SqlCred = Get-Credential
$SqlConnection = New-SqlConnection -ServerInstance $SqlServer -Database $Database -Credential $SqlCred

# Lue käyttäjät CSV-tiedostosta ja lisää heidät SQL Serveriin
$Users = Import-Csv -Path "C:\Users\UserName\Documents\Users.csv"
foreach ($User in $Users) {
    $Domain = $User.Domain
    $UserName = $User.UserName
    $SqlQuery = "CREATE LOGIN [$Domain\$UserName] FROM WINDOWS;
                 USE [$Database];
                 CREATE USER [$Domain\$UserName] FOR LOGIN [$Domain\$UserName];"
    $SqlCommand = New-SqlCommand -Connection $SqlConnection -CommandText $SqlQuery
    $SqlCommand.ExecuteNonQuery() | Out-Null
}

# Sulje SQL-yhteys
$SqlConnection.Close()
```
Muokkaa koodia vastaamaan omaa ympäristöäsi. Muuta $SqlServer ja $Database vastaamaan SQL Server -ympäristöäsi. Muuta CSV-tiedoston polku vastaamaan omaa polkuasi ja tiedostonimeäsi. Lisäksi määritä $Domain ja $UserName vastaamaan CSV-tiedoston sarakeotsikoita.

Jos käyttäjät ovat jo olemassa SQL Serverissä, voit jättää pois "CREATE LOGIN" -osan SQL-kyselystä ja lisätä käyttäjät vain "CREATE USER" -kyselyllä.