# Java-pohjaiset web-palvelut
Apache on luonut Java-sovelluksia tukevan Tomcat web-palvelimen. Sen suosio on vähentynyt viimeaikoina, kun useat organisaatiot ovat siirtyneet Docker-sovelluksiin.

## Tomcat
Paikkatietojen jakamiseen ja karttojen katseluun käytetään usein **GeoServer-palvelinta**. Sen voi asentaa suoraan tai lisätä sen Tomcat-sovelluksena. Seuraavassa esimerkissä on asennusohje Tomcat 9-palvelimeen. Alkuperäinen ohje on ladattavissa osoitteesta : https://itslinuxfoss.com/how-to-install-tomcat-nine-on-debian-eleven/

Palvelimen tarvitsema Java-versio asennetaan komennolla: `sudo apt install default-jdk`
Seuraavaksi asennetaan varsinainen Tomcat-palvelin komennolla: `sudo apt install tomcat9 -y`
Palvelua varten luodaan käyttäjäryhmä **tomcat9**: `sudo groupadd tomcat9` ja lisätään käyttäjä **tomcat9** ja lisätään tunnus ryhmään komennolla: `sudo useradd -s /bin/false -g tomcat9 -d /etc/tomcat9 tomcat9`. Kun käyttäjä on luotu ja lisätty ryhmään käynnistetään palvelu komennolla `sudo systemctl start tomcat9`. 

Hallintaa ja pääkäyttöä varten luodaan tarvittavat roolit ja annetaan ne sopivalle käyttäjätunnukselle. Se tapahtuu muokkaamalla `tomcat-users.xml`-tiedostoa komennolla `sudo nano /etc/tomcat9/tomcat-users.xml`. Tiedostoon tehdään seuraava lisäys:

```
<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="mikav" password="Q2werty" roles="admin,admin-gui,manager,manager-gui"/>
```
Asetusten tekemisen jälkeen konfiguraatio ladataan uudelleen komennolla: `sudo systemctl restart tomcat9`.

Tässä versiossa pääkäyttösivujen komponentit asennetaan erikseen komenlloa `sudo apt install tomcat9-admin`

Tämän jälkeen voi avata hallintaistunnon osoitteesta: `localhost:8080/manager/html`.

## Geoserver
Geoserver on Java-servelet-pohjainen palvelin erilaisten karttojen tallentamiseen web-pohjaiseen esittämiseen. Sen voi ladata **war**-tiedostona osoitteesta https://geoserver.org/release/maintain/ ja purakaa Tomcat-palvelimen `/var/lib/tomcat9/webapps`-hakemistoon. Tiedosto tulee **zip**-pakattuna, koska sitä käytetään myös Windows-pohjaisissa Tomcat-palvelimissa. Debianissa ei ole vakiona `unzip`-sovellusta, vaan se on ensin asennettava komennolla `sudo apt install unzip`. Purkaminen pitää suorittaa pääkäyttöoikuksin: `sudo unzip geoserver-2.21.4-war.zip *.war -d /var/lib/tomcat9/webapps`. 

Tämä saattaa kestää jonkin aikaa. Sovellus voidaan avata osoitteesta `localhost:8080/geoserver`






