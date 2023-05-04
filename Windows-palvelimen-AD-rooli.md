# Manuaalinen asennus
Yleensä asennus tehdään manuaalisesti lisäämällä palvelinroolit palvelimen hallintasovelluksen rooli-työkalun avulla. Roolien lisääminen tuottaa XML-tiedoston, joka sisältää lisätyt roolit ja niihin liittyvät ominaisuudet (feature). AD:n asennuksen yhteydessä lisätään **Active Directory Domain Services** -rooli ja siihen liittyvät pääkäyttötyökalut.

Roolien lisäämisen jälkeen kone muutetaan **Domain Controller** -palvelimeksi hallintasovelluksen **Promote to Domain Controller**-toiminnolla. Toiminto tuottaa Powershell-skriptin, jolla konfigurointi voidaan tehdä tarvittaessa uudelleen.

# Automatisoitu asennus
Tarvittaessa voidaan luoda lisää AD-palvelimia hyödyntämällä ensimmäisen palvelimen asennuksen yhteydessä luotua XML-tiedostoa. Roolin lisäys tehdään pääkäyttäjänä Powerhell-komentosovelman avulla:

```powershell
# AD-roolin ja hallintatyökalujen lisäys xml-tiedoston avulla
# ============================================================

# Asetustiedosto on tikulla ja  nimeltään ADRoolinLisays.xml
$XmlTiedosto = 'D:\ADRoolinLisays.xml'
Install-WindowsFeature -ConfigurationFilePath  $XmlTiedosto
```
AD-roolin asennuksen voisi myös tehdä ilman xml-tiedostoa:

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Ensimmäisen AD-palvelimen konfiguraatio voidaan tehdä uudelleen powershell-komennolla, ks. https://github.com/TiViOpetus/Jtuki/wiki#asennetut-roolit 

Ensimmäistä palvelinta asennettaessa luodaan metsä, jolloin Powershell-kometosovelmana on `Install-ADDSForest`. Kun metsä ja sitä hallitseva DC-kone on luotu, voidaan luoda lisää hakemistopalvelimia toimialueeseen. Ne tehdään seuraavasti:

```powershell
# Lisätään uusi hallinta- ja DNS-palvelin toimialueelle sysmaintenance.intra
# =========================================================================

Install-ADDSDomainController -DomainName sysmaintenance.intra -InstallDns
```
