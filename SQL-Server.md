# Microsoft SQL Server Standard
Järjestelmään lisättiin Windows 2022-palvelin, johon asennettiin SQL Server Standard 2019. Asennushakemistot ilmenevät seuraavasta taulukosta:

| Hakemisto | Käyttötarkoitus |
|---|---|
`C:\'Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data` | SQL Server datahakemisto
`C:\'Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup` | SQL Server varmistukset
`C:\'Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Log` | SQL Server lokitiedostot
`C:\'Program Files\Microsoft SQL Server'MSAS15.MSSQLSERVER\OLAP\Data` | Analysis Service datahakemisto
`C:\'Program Files\Microsoft SQL Server'MSAS15.MSSQLSERVER\OLAP\Backup` | Analysis Service varmistukset

SQL Server -palveluita varten luotiin AD:n hakemistopalveluun seuraavat käyttäjätunnukset, joiden salasana on Q2werty
* SQL Agent
* SQL Analysis Service
* SQL Integration Service
* SQL Reporting Service
* SQL Server Service

Named Pipes otettiin käyttöön. Koneelle määriteltiin kiinteä IP-osoite 192.168.192.55. Palvelin käyttää TCP-oletusporttia `1433` ja palomuuriin lisättiin sisääntulevan liikenteen sääntö `SQL Server`, joka sallii liikenteen kaikista lähiverkon `192.168.192.0/24` osoitteista.

Palvelimen uudelleenasennus voidaan tehdä [konfiguraatiotiedoston avulla](https://github.com/TiViOpetus/Jtuki/blob/main/ConfigurationFile.ini).

## Käyttöoikeuksien testaaminen
Käyttöoikeuksien testaamisessa voi käyttää mahdollisuutta esiintyä toisena käyttäjänä. Sysadmin-roolin omaavat käyttäjät voivat suorittaa SQL-komentoja toisena käyttäjänä. Oikeuden voi myös myöntää mille tahansa käyttäjälle. Seuraavassa esimerkissä luodaan kaksi käyttäjätunnusta, joiden avulla testataan myöhemmin käyttöoikeuksia:

```tsql
-- Luodaan tarvittavat palvelintason tilapäistunnukset Master-tietokannassa
USE master;
GO

-- Luodaan testauksessa tarvittava palvelintason käyttäjätunnukset
CREATE LOGIN pomo_login WITH PASSWORD = 'Q2werty';  
CREATE LOGIN duunari_login WITH PASSWORD = 'Q2werty';  
GO

-- Vaihdetaan HR-tietokantaan
USE HR;
GO

-- Luodaan tietokantatason käyttäjätunnukset
CREATE USER pomo_user FOR LOGIN pomo_login;  
CREATE USER duunari_user FOR LOGIN duunari_login;  
GO  
-- Annetaan IMPERSONATE-oikeus on duunari_user-käyttäjänä esiintymiseen pomo_user-käyttäjälle  .  
GRANT IMPERSONATE ON USER:: duunari_user TO pomo_user;  
GO

-- Näytetään käyttjän järjestelmätunnus ja tietokantatason käyttäjätunnus (Admin käyttäjä).  
SELECT SUSER_NAME(), USER_NAME();

-- Suoritetaan komento pomona käyttäen login-tunnusta
EXECUTE AS LOGIN = 'pomo_login'; 

-- Näytetään käyttäjätiedot  
SELECT SUSER_NAME(), USER_NAME();  

-- Suoritetaan komento duunarina
EXECUTE AS USER = 'duunari_user';

-- Näytetään käyttäjätiedot  
SELECT SUSER_NAME(), USER_NAME();

-- Palataan takaisin pomoksi
REVERT;

-- Palataan takaisin pääkäyttäjäksi
REVERT;
```
## Käyttöoikeuksien määritteleminen
SQL Server mahdollistaa käyttöoikeuksien myöntämisen lukuisilla eri tavoilla ja niiden yhdistelmillä. Seuraavassa taulukossa on tärkeimmät termit:

| Termi | Selitys |
|---|---|
Principal | Entiteetti, jolle annetaan käyttöoikeuksia
Securable | Tietokantobjekti jota käyttöoikudet koskevat
Login | Tietokantapalvelintason (instance) käyttäjätunnus
User | Tietokantatason (database) käyttäjätunnus
Server role | Palvelintason (instance) käyttäjäryhmä
Database role | Tietokantatason (database) käyttäjäryhmä
Owner | Käyttäjä tai käyttäjäryhmä, jolla on täydet oikeudet entiteetin tai objektin muokkaamiseen
Schema | Nimi-avaruus (skeema), johon tietokantobjekteja tallennetaan

Yleisesti ottaen helpoin tapa hallita tietokannan käyttöoikeuksia on sijoittaa tietokantaobjektit (taulut, näkymät jne.) käyttöoikeustarpeiden mukaan luotuihin erillisiin nimiavaruuksiin (skeemoihin). Sen jälkeen luodaan rooli, jolle annetaan tarvittavat oikeudet koko skeemaan. Esimerkiksi luodaan skeema `palkkahallinto` ja luodaan sinne taulut ja näkymät luottamuksellisista palkanlaskentatiedoista. Luodaan tietoja tarvitseville henkilöille tietokantatason rooli `palkat` ja annetaan sille tarvittavat oikeudet. Liitetään tarvittavat hallinnon käyttäjätunnukset tähän rooliin. Yksittäisille henkilöille voidaan myöntää lisäoikeuksia, kuten tietojen poisto-oikeudet.