Asennettu oletusinstanssi (Instance ID: MSSQLSERVER).
SQL Server Agent, Database Engine ja Server Browser määritetty automaattikäynnistykseen.
Autentikaatio: Sekoitettu SQL ja Windows -autentikaatio, salasana: Q2werty.
SQL Server Administrator: KIINTEISTO\administrator.
Windows Defender -asetukset: Sisääntulevien yhteyksien portti 1433 sallittu (Inbound Rule). Ulosmenevien yhteyksien portti 1433 sallittu (Outbound Rule).

SQL Server Management Studio (SSMS) 19.0.2: Asennettu polkuun C:\Program Files (x86)\Microsoft SQL Server Management Studio 19. Uusi tietokanta: KiinteistoDrone (omistaja: KIINTEISTO\administrator).

SQL Server -moduuli: Asennettu käyttäen PowerShell-komentoa Install-Module.
Kun käyttäjät on luotu Active Directoryyn, voit lisätä heidät SQL Serveriin käyttäen SQL-skriptiä. Tässä on esimerkki SQL-skriptistä, joka lisää käyttäjän SQL Serveriin Ensimäinen scripti tulee ajaa AD konella, Ensimäinen scripti oli projektissa käytössä:

```
Import-Module ActiveDirectory
Import-Module SqlServer

$adUsers = Get-ADUser -Filter * -Properties *
$serverInstance = "192.168.231.151"´
$databaseName = "KiinteistoDrone"

foreach ($user in $adUsers) {
    $loginName = "KIINTEISTO\$($user.SamAccountName)"
    try {
        Invoke-Sqlcmd -ServerInstance $serverInstance -Query "CREATE LOGIN [$loginName] FROM WINDOWS;" -TrustServerCertificate
    }
    catch {
        Write-Host "Error creating login for ${loginName}: $_"
    }
    try {
        Invoke-Sqlcmd -ServerInstance $serverInstance -Query "USE [$databaseName]; CREATE USER [$loginName] FOR LOGIN [$loginName];" -TrustServerCertificate
    }
    catch {
        Write-Host "Error creating user for ${loginName}: $_"
    }
}

```

```
css
Copy code
CREATE LOGIN [DOMAIN\username] FROM WINDOWS;
GO

USE [database_name];
CREATE USER [DOMAIN\username] FOR LOGIN [DOMAIN\username];
GO
Tämä SQL-skripti luo käyttäjän SQL Serveriin, joka käyttää Windows-autentikointia. Vaihda "DOMAIN" käyttäjän Active Directoryn domain-nimeksi, ja "username" käyttäjän käyttäjänimeksi Active Directoryssa.
```
```
# Yhdistä SQL Serveriin
$connectionString = "Server=SQL;Database=database_name;Integrated Security=True"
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

Käyttäjäoikeuksien määritys: Määritetty käyttäjien oikeudet käyttäen SQL-skriptejä, joilla on luotu db_datareader ja db_datawriter -roolit käyttäjille 'KIINTEISTO\jakke.jayna' ja 'KIINTEISTO\aasi.kalma'. Skriptit tallennettu nimellä "Käyttäjienoikeuksienmuutos"  "Käyttäjienoikeuksienmuutostapa2" ja "Käyttäjienoikeuksienmuutostapa3" Tapa 3 tulee ajaa AD koneessa, Automatisoinnin suhteen tapa 3 oli mielestäni paras varsinkin jos käyttäjiä on useampia ja suurelle määrälle tulee antaa esim lukuoikeudet tai kirjoitus yms.

TAPA 1
```
MSSQLSRV,KiinteistoDrone NEW query

USE [KiinteistoDrone];
GO

DECLARE @UserName NVARCHAR(128)
DECLARE @RoleName NVARCHAR(128)

-- Lisää käyttäjät ja roolit tähän taulukkoon
DECLARE @UserRoles TABLE (UserName NVARCHAR(128), RoleName NVARCHAR(128))

-- Lisää käyttäjänimi ja rooli alla olevan esimerkin mukaisesti Valuesiin voi lisätä käyttäjiä enemmän:
INSERT INTO @UserRoles (UserName, RoleName)
VALUES ('KIINTEISTO\jakke.jayna', 'db_datareader'),
       ('KIINTEISTO\aasi.kalma', 'db_datawriter')

DECLARE userroles_cursor CURSOR FOR
SELECT UserName, RoleName
FROM @UserRoles

OPEN userroles_cursor

FETCH NEXT FROM userroles_cursor INTO @UserName, @RoleName

WHILE @@FETCH_STATUS = 0
BEGIN
    EXEC sp_addrolemember @RoleName, @UserName
    FETCH NEXT FROM userroles_cursor INTO @UserName, @RoleName
END

CLOSE userroles_cursor
DEALLOCATE userroles_cursor


Execute F5!
Tallenettu
C:\Users\administrator.KIINTEISTO\Documents\SQL Server Management Studio nimellä Käyttäjienoikeuksienmuutos
```
TAPA 2
```
MSSQLSRV,KiinteistoDrone NEW query

USE [KiinteistoDrone];
GO

CREATE PROCEDURE [dbo].[AssignUserRole]
    @UserName NVARCHAR(128),
    @RoleName NVARCHAR(128)
AS
BEGIN
    SET NOCOUNT ON;
    EXEC sp_addrolemember @RoleName, @UserName;
END;
GO
execute F5 ! 

USE [KiinteistoDrone];
GO

DECLARE @UserName NVARCHAR(128)
DECLARE @RoleName NVARCHAR(128)

-- Muuta arvoja tarpeidesi mukaan
SET @UserName = 'KIINTEISTO\pasi.pitkamieli'
SET @RoleName = 'db_datareader'
Käytä joka yllä tai alla olevaa pohjaa vaihtaaksesi käyttäjä oikeuksia, toinen täytyy siksi aikaa poistaa !
SET @UserName = 'KIINTEISTO\jonne.janttari'
SET @RoleName = 'db_datawriter'
EXEC [dbo].[AssignUserRole] @UserName, @RoleName
Tallennettu
 C:\Users\administrator.KIINTEISTO\Documents\SQL Server Management Studio nimellä Käyttäjienoikeuksienmuutostapa2
```
Tapa 3 ADSTA SQL TIETOKANTAAN RYHMÄN LISÄYS
Tehty uusi ryhmä ad hen nimeltä:DroneSQLlukijat
Käyttäjä Lukija1 ja lukija2 on lisätty tähän ryhmään Salasana: Q2werty
Alla oleva scripti tulee ajaa powershell ise ssä. rivillä 4-7 tietoja voidaan tarpeen mukaan muuttaa.
```
Import-Module ActiveDirectory
Import-Module SqlServer

$ADGroupName = "DroneSQLlukijat"
$serverInstance = "MSSQLSRV"
$databaseName = "KiinteistoDrone"
$roleName = "db_datareader"  
Useampi rooli voi olla $roleNames = @("db_datareader", "db_datawriter")

$group = Get-ADGroup -Identity $ADGroupName
$groupSid = $group.SID.Value

$loginName = "KIINTEISTO\$($group.Name)"

try {
    Invoke-Sqlcmd -ServerInstance $serverInstance -Query "CREATE LOGIN [$loginName] FROM WINDOWS WITH DEFAULT_DATABASE=[master], DEFAULT_LANGUAGE=[us_english], SID = $($groupSid);" -TrustServerCertificate
}
catch {
    Write-Host "Error creating login for ${loginName}: $_"
}

try {
    Invoke-Sqlcmd -ServerInstance $serverInstance -Query "USE [$databaseName]; CREATE USER [$loginName] FOR LOGIN [$loginName];" -TrustServerCertificate
}
catch {
    Write-Host "Error creating user for ${loginName}: $_"
}

try {
    Invoke-Sqlcmd -ServerInstance $serverInstance -Query "USE [$databaseName]; EXEC sp_addrolemember @RoleName = '$roleName', @MemberName = '$loginName';" -TrustServerCertificate
}
catch {
    Write-Host "Error adding ${loginName} to the ${roleName} role: $_"
}
```



