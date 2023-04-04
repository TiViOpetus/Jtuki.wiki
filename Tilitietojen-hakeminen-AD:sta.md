# Powershell tilitietojen lukemisessa

AD:n sisältämiä käyttäjätunnuksia voidaan tuoda esimerkiksi tietokantapalvelimen työntekijätiedoiksi. Tuonnin voi tehdä AD:n graafisesta käyttöliittymästä tai Powershell-skriptien avulla. Seuraavassa esimerkissä suodatetaan tilitietoja. Suodatukset eivät aina toimi aivan suoraviivaisesti, joten esimerkit kannattaa tallentaa myöhempää käyttöä varten.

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