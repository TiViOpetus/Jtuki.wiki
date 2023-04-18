# Powershell tilitietojen lukemisessa

AD:n sisältämiä käyttäjätunnuksia voidaan tuoda esimerkiksi tietokantapalvelimen työntekijätiedoiksi. Tuonnin voi tehdä AD:n graafisesta käyttöliittymästä tai Powershell-skriptien avulla. Tyypillinen käyttäjätieto Powershell-ikkunassa näyttää seuraavalta: 

```
DistinguishedName : CN=Assi Kalma,CN=Users,DC=sysmaintenance,DC=intra
Enabled           : True
GivenName         : Assi
Name              : Assi Kalma
ObjectClass       : user
ObjectGUID        : eb8cd1a2-1c0e-4215-9fac-caa6b3d75b46
SamAccountName    : assi.kalma
SID               : S-1-5-21-337778151-2977362420-373259442-2602
Surname           : Kalma
UserPrincipalName : assi.kalma@sysmaintenance.intra
```
Käyttäjäobjektin sisältämien tietoja tietotyypit saa selville putkittamalla `Get-ADUser -Filter *` komennon `Get-Member`-komennolle. Lyhennettynä komento näyttää seuraavalta `Get-ADUser -Filter * | GM`, jossa `GM` on `Get-Member`-komennon alias.

Seuraavassa esimerkissä suodatetaan tilitietoja. Suodatukset eivät aina toimi aivan suoraviivaisesti, joten esimerkit kannattaa tallentaa myöhempää käyttöä varten.



```powershell
# Suodatetaan ei-aktiiviset tilit Filter-parametrin avulla
Get-ADUser -Filter "Enabled -eq 'false'"

# Suodatetaan ainoastaan käytössä olevat tilit putkittamalla Where-Object Sovelmalle 
# $_ on putkitukseen menevän tuloksen alias, jonka Enabled-ominaisuuden pitää olla Tosi
Get-ADUser -Filter * | Where-Object {$_.Enabled -eq $true}


# Haetaan palvelutilit (Managed Service Account -kansion tunnukset) AD:sta
# Filter-parametriksi ei voi antaa osaa DistinguishedName merkkijonosta, käytetään SearchBase parametria sen sijaan
Get-ADUser -Filter * -SearchBase "CN=Managed Service Accounts,DC=sysmaintenance,DC=intra"

# Haetaan User-hakemistossa olevat käyttäjätunnukset
Get-ADUser -Filter * -SearchBase "CN=Users,DC=sysmaintenance,DC=intra"

# Haetaan User-hakemiston käytössä olevat käyttäjätunnukset
Get-ADUser -Filter "Enabled -eq 'true'" -SearchBase "CN=Users,DC=sysmaintenance,DC=intra"
```
> Huomaa, että `-Filter`-parametria käytettäessä suodatin on merkkijono, jossa on ominaisuuden nimi `Enabled`, vertailuoperaattori `-eq` ja arvo, joka on merkkijono `'true'`. Tästä syystä tarvitaan kahdet erilaiset lainausmerkit: `Get-ADUser -Filter "Enabled -eq 'false'"`. `Where-Object`-komennossa käytetään taas vakiota `$true`(tosi). Powershell-syntaksi ja komentojen toiminta ei ole koskaan ollut erityisen johdonmukaista, joten dokumentaation lukeminen ja esimerkkien huolellinen kopiointi on tarpeen. Listan käytössä olevista vertailuoperaattoreista löydät [täältä](https://github.com/MikaVainio/Powershell/wiki/2.-Skriptien-kirjoittaminen#matemaattiset-vertailuoperaattorit).

## Omien objektien luonti
Joskus on helpointa luoda uusia objekteja ja tallenttaa tiedot niiden avulla SQL Serveriin. Kun tallennetaan useamman objektin tietoja samalla kertaa, objektit tallennetaan ns. vektoriin (array). Seuraavassa esimerkissä tallennetaan käyttäjän nimitiedot AD:sta tekstitiedostoon.

```powershell
# Haetaan aktiiviset käyttäjätunnukset, jotka eivät ole palvelutunnuksia

# Muuttujat, näiden avulla määritellään, mitä haetaan ja mihin tallennetaan
$Base = "CN=Users,DC=sysmaintenance,DC=intra"
$OutPutFile = "C:\Users\mika.vainio.adm\Documents\tyontekijat.csv"

# Haetaan tiedot ja tallennetaan ne tiedostoon
$UserAccounts = Get-ADUser -Filter "Enabled -eq 'true'" -SearchBase $Base

# Määritellään uusi työntekijäluokka, SQL Serveriin siirtoa varten
class Worker 
{
    [string]$Etunimi
    [string]$Sukunimi
}

# Luodaan tyhjä vektori olioiden tallentamiseen
$Results = @()

# Luetaan silmukassa kaikki käyttäjätilitiedot
foreach ($UserAccount in $UserAccounts)
{
    $Worker = [Worker]::new()
    $Worker.Etunimi = $UserAccount.GivenName
    $Worker.Sukunimi = $UserAccount.Surname
    $Results = $Results + $Worker
}

# Kun kaikki on luettu, tallennetaan oliot tiedostoon
$Results | Export-Csv -Path $OutPutFile -Delimiter ";" -Encoding Unicode

# Ilmoitetaan, kun kaikki on valmista
Write-Warning -Message "Käyttäjät tallennettu tidostoon $OutputFile"
```

Komento `Get-ADUser - Filter *` hakee käyttäjän perustiedot: nimet ja käyttäjätunnukset sekä tilin aktiivisuustiedon. Jos tarvitaan muita tietoja lisätään `-Properties`-parametri. Sille voi antaa luettelon halutuista ominaisuuksista tyyliin `-Properties 'ominaisuus1', 'ominaisuus2'` Jos halutaan kaikki AD:n tukemat ominaisuudet parametriksi annetaan `-Properties *`. Putkittamalla tulokset `Get-Member`-komennolle saa selville ominaisuuksien nimet. Ne eivät aina ole saman nimisiä, kuin graafisessa käyttöliittymässä.

Seuraavassa esimerkissä luetaan käyttäjän nimi- ja työ-tiedot:

```powershell
# Haetaan aktiiviset käyttäjätunnukset, jotka eivät ole palvelutunnuksia

# Muuttujat, näiden avulla määritellään, mitä haetaan ja mihin tallennetaan
$Base = "CN=Users,DC=sysmaintenance,DC=intra" # 
$OutPutFile = "C:\Users\mika.vainio.adm\Documents\laajennettutyontekijat.csv"  
$AdditionalProperties = 'Office', 'OfficePhone'

# Haetaan tiedot ja tallennetaan ne tiedostoon
$UserAccounts = Get-ADUser -Filter "Enabled -eq 'true'" -Properties $AdditionalProperties   -SearchBase $Base

# Määritellään uusi työntekijäluokka, SQL Serveriin siirtoa varten
class Worker 
{
    [string]$Etunimi
    [string]$Sukunimi
    [string]$Tyohuone
    [string]$Puhelin
}

# Luodaan tyhjä vektori olioiden tallentamiseen
$Results = @()

# Luetaan silmukassa kaikki käyttäjätilitiedot ja luodaan uusi objetki
foreach ($UserAccount in $UserAccounts)
{
    $Worker = [Worker]::new()
    $Worker.Etunimi = $UserAccount.GivenName
    $Worker.Sukunimi = $UserAccount.Surname
    $Worker.Tyohuone = $UserAccount.Office
    $Worker.Puhelin = $UserAccount.OfficePhone

    # Lisätään uusi objekti tulosvektoriin
    $Results = $Results + $Worker
}


# Kun kaikki on luettu, tallennetaan oliot tiedostoon
$Results | Export-Csv -Path $OutPutFile -Delimiter ";" -Encoding Unicode

# Ilmoitetaan, kun kaikki on valmista
Write-Warning -Message "Käyttäjät tallennettu tidostoon $OutputFile"
```

# Käyttäjätilien luominen CSV-tiedostosta

Seuraavan skriptin avulla voi luoda käyttäjätunnuksia CSV-tiedoston perusteella. Tiedostossa on sarakeotsikoina `ADUser`-objektin nimitiedot, käyttäjätunnukset ja kuvaus:

```
GivenName;Surname;Name;SamAccountName;UserPrincipalName;Description
Jakke;Jäynä;Jakke Jäynä;jakke.jayna;jakke.jayna@maintenance.intra;Järjestelmätukihenkilö
```

```powershell
# Skripti, joka luo käyttäjätunnukset AD:n hakemistoon
# ====================================================

# CSV-tiedosto on tallennettu Documents-hakemistoon
$Polku = "C:\Users\MikaVainio\Documents\"

# Kysytään CSV-tiedoston nimi
$CsvTiedosto = Read-Host -Prompt "Anna tidoston nimi"

# Luodaan polku tiedostoon ja luetaan CSV-tiedosto objektilistaan
$ListanPolku = $Polku + $CsvTiedosto
$Lista = Import-Csv -Path $ListanPolku -Delimiter ";" -Encoding Default
$Määrä = $Lista.Count
# Määritellään käyttäjän ensimmäinen salasana
$Salasana = ConvertTo-SecureString -String "Q2werty" -AsPlainText -Force

# Putkitetaan lista New-ADUser-komennolle
$Lista | New-ADUser -AccountPassword $Salasana -Enabled 1 -ChangePasswordAtLogon 1

Write-Warning -Message "Luotiin uusia käyttäjiä $Määrä"
```