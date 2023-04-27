# Ortokuvien tallennusjärjestelmä

Rasekon kiinteistönhoitajaopiskelijat tarvitsevat ilmakuvakarttapalvelun. He kuvaavat droonin avulla mm. kattorakenteita ja etsivät niistä ifrapunakameran avulla lämpövuotoja ja kosteusvaurioita. Tarkoituksena on luoda järjestelmä, johon voidaan tallentaa oikaistuja ilmakuvia eli ns. ortokuvia ja verrata eri vuosina otettuja kuvia keskenään.

Toteutukseen tarvitaan:

1. Palvelin, johon tallennetaan ilmakuvat ja tarvittavat kartta-aineistot tai asemapiirrokset
2. Palvelin, jonka avulla voidaan prosessoida ilmakuvat ortokuviksi tai korkeusmalleiksi. Ilmakuvista tuotetaan sekä pintamalleja (Digital Surface Model, DSM) että maastomalleja (Digital Terrain Model, DTM).

## Työkalut
Ilmakuvien prosessointiin käytetään **WebODM**-sovellusta. Sitä ajetaan **Docker**-sovelluksena. Asennustiimi voi vapaasti päättää, mille alustalle WebODM asennetaan. Ilmakuvien prosessointia varten tehdään oma työasema. Karttojen ja piirustusten käsittelyä varten tehdään toinen työasem, johon asennetaan **QGIS**-ohjelmiston uusin LTR-versio. Dockeriin halutaan myös graafinen käyttöliittymä 

## WebODM
Sovelluksen sivut löytyvät osoitteesta:
https://www.opendronemap.org

## Palvelimet ja palvelut
Kuvajärjestelmää varten luodaan oma toimialue ja sille käyttäjätietokanta. Toimialueeseen liitetään työasemat ja Windows-pohjaiset tietokoneet.
* Windows Server ja AD-palvelut käyttäjien hallintaan
* Palvelin WebODM-sovellusta varten
* Palvelin paikkatietojen käsittelyyn PostgreSQL ja Postgis
* Palvelin paikkatietojen käsittelyyn Microsoft SQL Server

## Työasemat

Työasemia varten luodaan seuraavat mallikoneet:
* Ilmakuvien oikaisutyöasema WebODM-käyttäjille
* Karttatyöasema QGIS-käyttäjille
* Tietokantojen ylläpitäjän työsema PostgreSQL- ja SQL Server -palvelimille
* Työasema käyttäjien ylläpitoon

## Automaatio

Ylläpitotehtävien automatisoimiseksi tehdään seuraavat skriptit

* Käyttäjien luominen Excel-taulukon pohjalta
* Windows-käyttäjien lisääminen SQL Serveriin AD:sta tuodun CSV-tiedoston pohjalta

> 💡 Arvosanaan vaikuttavat olennaisesti dokumentoinnin taso ja omat ratkaisut käyttäjäkokemuksen parantamiseksi. Kannattaa miettiä, mitä aputyökaluja voisi asentaa työasemiin tai palvelimiin helpottamaan niiden käyttöä. Muistakaa, että käyttäjäryhmä on kaikkea muuta kuin ICT-ammattilaisia. Käyttöohjeet, kuten ohje kuvien lataamisesta prosessointia varten pitää tehdä riittävän yksityiskohtaiseksi ja helppolukuiseksi.

## Projektisuunnittelu

Projektia varten tehdään projektisuunnitelma, jossa projekti jaetaan osatehtäviin ja aikataulutetaan. Projektin hallintaa varten tehdään Github-repositorio, johon dokumentit ja skriptit tallennetaan. Repositorioon sisältyvällä Projektinhallintatyökalulla suunnitellaan ja seurataan tehtävien etenemistä.