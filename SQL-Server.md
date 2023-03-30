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