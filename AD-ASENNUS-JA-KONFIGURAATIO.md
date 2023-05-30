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
