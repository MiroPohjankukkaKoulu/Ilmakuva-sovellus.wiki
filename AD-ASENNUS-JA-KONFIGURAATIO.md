## Käyttäjien lisäys Ad hen 
Tehty uusi käyttäjä  Jose Leino   Jose Leino adm   kirjautuminen  KIINTEISTO/JoseADM    salasana Q2werty

Aikasemmissa harjoituksesta lainattiin NewUsers.csv tiedosto joka sisälsi 15 käyttäjää.
Käyttäjien nimistä vaihdettiin ä  kirjain a kirjaimeksi jotta ad tunnistaa paremmin.

Users and computers sivulla tehtiin uusi ryhmä kiinteisto.intraan nimeltä ADKiinteistoUsers
Tehtiin uusi kansio 

C:\Users\New folder.    jonka sisälle laitettiin NewUsers.csv tiedosto

Tämän jälkeen avattiin power shell ise administraatorin oikeuksin ja syötettiin seuraavaa koodi/komento powershellissä
```
Import-Module ActiveDirectory

$users = Import-Csv -Path "C:\Users\New folder\NewUsers.csv"

foreach ($user in $users) {
    $firstName = $user.GivenName
    $lastName = $user.Surname
    $name = $user.Name
    $samAccountName = $user.SamAccountName
    $userPrincipalName = $user.UserPrincipalName

    $newUser = New-ADUser -Name $name -GivenName $firstName -Surname $lastName -SamAccountName $samAccountName -UserPrincipalName $userPrincipalName -AccountPassword (ConvertTo-SecureString -AsPlainText "Q2werty" -Force) -Enabled $true -PassThru

    Add-ADGroupMember -Identity "ADKiinteistoUsers" -Members $newUser
}

```
Seuraavalla powershell scriptillä saatiin lisättyä ad sta käyttäjät SQL palvelimen tietokantoihin.
HUOM! Komennon jälkeen SQL palvelin on hyvä uudellee käynnistää jotta käyttäjät löytyvät !!! 

```
Import-Module ActiveDirectory
Import-Module SqlServer

$adUsers = Get-ADUser -Filter * -Properties *
$serverInstance = "192.168.147.178"´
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
ADSTA SQL TIETOKANTAAN RYHMÄN LISÄYS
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
Dnssään menty ja tehty forward lookup zoneen uudet hostit :Webodm ja portainer nimiset. molempiin on laitettu ubuntu srv 2 verkko osoite 192.168.231.156
jotta ei tarvitse ip osoitetta kirjoittaa kun menee win 10 työasemalla portaineriin tai webodmään. dns palvelimeen ei muuten ole koskettu se on luotu samassa kun active directory on luotu.


Group policy, ladattu ms sivuilta MicrosoftEdgePolicyTemplates.cab tiedosto se purettu ja viety  C:\Windows\PolicyDefinitions\en-us\ paikkaan. tämä jälkeen tehty uusi group policy ja sieltä asetettu Edgeen http://portainer.kiinteisto.intra kotisivuksi ja http://webodm.kiinteisto.intra aina aukeavaksi uudeksi sivuksi.
