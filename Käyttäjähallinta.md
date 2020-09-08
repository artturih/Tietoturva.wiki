Käyttäjien tärkeimmät asetukset voidaan dokumentoida powershell-skriptillä `KäyttäjätTSVTiedostoon.ps1` 

```powershell# Haetaan AD-käyttäjän olennaiset tiedot

# Kysytään käyttäjältä, minkä nimiseen tiedostoon käyttäjät dokumentoidaan
$Tiedosto = Read-Host "Mihin tallennetaan, anna polku ja nimi"

# Luetaan AD-käyttäjätiedot muuttujaan 
$Käyttäjät = Get-ADUser -Filter * -Properties AccountExpirationDate, Office, OfficePhone, Description, DisplayName, whenCreated, whenChanged

# Putkitetaan tiedot CSV-tiedostoon
$Käyttäjät | Export-Csv -Encoding Unicode -Delimiter "`t" -Path $Tiedosto