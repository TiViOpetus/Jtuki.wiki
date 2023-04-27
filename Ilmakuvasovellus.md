#Ortokuvien tallennusjärjestelmä

Rasekon kiinteistönhoitajaopiskelijat tarvitsevat ilmakuvakarttapalvelun. He kuvaavat droonin avulla mm. kattorakenteita ja etsivät niistä imfrapunakameran avulla lämpövuotoja ja kosteusvaurioita. Tarkoituksena on luoda järjestelmä, johon voidaan tallentaa oikaistuja ilmakuvia eli ns. ortokuvia ja verrata eri vuosina otettuja kuvia keskenään.

Toteutukseen tarvitaan:

1. Palvelin, johon tallennetaan ilmakuvat ja tarvittavat kartta-aineistot tai asemapiirrokset
2. Palvelin, jonka avulla voidaan prosessoida ilmakuvat ortokuviksi tai korkeusmalleiksi. Ilmakuvista tuotetaan sekä pintamalleja (Digital Surface Model, DSM) että maastomalleja (Digital Terrain Model, DTM).

Dockeriin graafinen käyttöliittymä Windows Työasema jolla otetaan kiinni dockeriin ja ilmakuvatietokantoihin.

webodm

https://www.opendronemap.org/webodm/download/ docker image webodm

Ilmakuvakanta, johon laitetaan ilmakuvat jotka otetaan Rasekon dronella. Järjestelmä tulee kiinteistöhoitajatutkinnon opiskelijoiden käyttöön.

Palvelimet
Windows Server

AD-palvelut
Ubuntu 1

Docker
Graafinen käyttöliittymä Dockeriin
Dockerin konttiin WebODM https://docs.webodm.org/#introduction
Ubuntu 2

PostgreSQL
Postgis
w10

Qgis, pgAdmin