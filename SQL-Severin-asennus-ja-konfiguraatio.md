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

Käyttäjäoikeuksien määritys: Määritetty käyttäjien oikeudet käyttäen SQL-skriptejä, joilla on luotu db_datareader ja db_datawriter -roolit käyttäjille 'KIINTEISTO\jakke.jayna' ja 'KIINTEISTO\aasi.kalma'. Skriptit tallennettu nimellä "Käyttäjienoikeuksienmuutos" ja "Käyttäjienoikeuksienmuutostapa2".
