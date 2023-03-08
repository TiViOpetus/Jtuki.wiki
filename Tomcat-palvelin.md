# Java-pohjaiset web-palvelut
Apache on luonut Java-sovelluksia tukevan Tomcat web-palvelimen. Sen suosio on vähentynyt viimeaikoina, kun useat organisaatiot ovat siirtyneet Docker-sovelluksiin.

## GeoServer
Paikkatietojen jakamiseen ja karttojen katseluun käytetään usein GeoServer-palvelinta. Sen voi asentaa suoraan tai lisätä sen Tomcat-sovelluksena. Seuraavassa esimerkissä on asennusohje Tomcat 9-palvelimeen.

> :warning: Ohje on Ubuntu-asennusta varten. Java:n asennukseen liittyvät ohjeet täytyy soveltaa käyttöjärjestelmäkohtaisesti.

Java-ympäristö

GeoServer -palvelin vaatii toimiakseen JRE-version 8. Se ei toistaiseksi toimi uudemmilla versioilla. Ubuntu 18.04 -versioon se on asennettava lataamalla Oraclen sivustolta JRE- tai JDK-paketti, koska Ubuntun omassa ohjelmistopakettien latausjärjestelmässä paketti on merkitty vanhentuneeksi. Tässä asennuksessa ladattiin kehitysympäristö (SDK), joka sisältää myös ajoympäristön (RE).

https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

Käytössä oleva versio on 8.0.212

Ympäristön asentamista varten luodaan hakemisto `/usr/lib/jvm`, johon asennuspaketti puretaan.

```
    sudo tar -xvzf ~/Downloads/jdk-8u212-linux-x64.tar.gz
```

Purkamisen jälkeen määritellään ympäristömuuttujat viittaamaan JDK:n hakemistoihin tiedostossa `/etc/environment`.


````    PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:usr/lib/jvm/jdk1.8.0_212/bin:usr/lib/jvm/jdk1.8.0_212/db/bin:usr/lib/jvm/jdk1.8.0_212/jre/bin"
    J2SDKDIR="/usr/lib/jvm/jdk1.8.0_212"
    J2REDIR="/usr/lib/jvm/jdk1.8.0_212/jre"
    JAVA_HOME="/usr/lib/jvm/jdk1.8.0_212"
    DERBY_HOME="/usr/lib/jvm/jdk1.8.0_212/db"
````
Seuraavaksi päivitetään javan sijaintiedot järjestelmään:

```
    sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk1.8.0_212/bin/java" 0
    sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk1.8.0_212/bin/javac" 0
    sudo update-alternatives --set java /usr/lib/jvm/jdk1.8.0_212/bin/java
    sudo update-alternatives --set javac /usr/lib/jvm/jdk1.8.0_212/bin/javac
```
Hakemistomuutosten voimaan astumisen voi testata seuraavasti:

```
    update-alternatives --list java
    update-alternatives --list javac
```
Asetusmuutosten jälkeen järjestelmä on käynnistettävä uudelleen tai siitä on kirjauduttava ulos, jotta uudet asetukset luetaan ennen asennuksen jatkamista. Käynnistymisen tai uudelleen kirjautumisen jälkeen toiminnan voi varmistaa selvittämällä javan versionumeron: `java -version`
Tomcat -palvelutunnuksen luominen

Palvelimelle luodaan oma tunnus tomcat `sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat`


Tomcat-palvelimen asennus

Palvelimen uusin versio asennushetkellä on 9.0.19 ja se tukee edelleen java 8 -versiota. Sen voi ladata wget-komennolla tilapäishakemistoon ja purkaa asennuspaketin opt-hakemistoon. Lisäksi luodaan symbolinen linkki päivityksiä varten:

> :warning: Tomcat:n version pitää olla 9.x, koska uudemmissa versioissa on eri Java-moottori, joka ei tue GeoServer:n war-pakettia. Muista myös tarkistaa asennushakemiston polku! Siina ei nykyisin välttämättä ole esimerkin rakennetta.

```
    wget http://www-eu.apache.org/dist/tomcat/tomcat-9/v9.0.19/bin/apache-tomcat-9.0.19.tar.gz -P /tmp
    sudo tar xf /tmp/apache-tomcat-9*.tar.gz -C /opt/tomcat
    sudo ln -s /opt/tomcat/apache-tomcat-9.0.19 /opt/tomcat/latest
    sudo chown -RH tomcat: /opt/tomcat/latest
```
Palvelimen skriptitiedostoille on annettava suoritusoikeudet: `sudo sh -c 'chmod +x /opt/tomcat/latest/bin/*.sh'`
Tomcat-palvelun asetukset

Hakemistoon /etc/systemd/system/ luodaan asetustiedosto tomcat.service.
Asetukset ovat seuraavat:

```
    [Unit]
    Description=Tomcat 9 servlet container
    After=network.target
    
    [Service]
    Type=forking
    
    User=tomcat
    Group=tomcat
    
    Environment="JAVA_HOME=/usr/lib/jvm/jdk1.8.0_212"
    Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom -Djava.awt.headless=true"
    
    Environment="CATALINA_BASE=/opt/tomcat/latest"
    Environment="CATALINA_HOME=/opt/tomcat/latest"
    Environment="CATALINA_PID=/opt/tomcat/latest/temp/tomcat.pid"
    Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"
    
    ExecStart=/opt/tomcat/latest/bin/startup.sh
    ExecStop=/opt/tomcat/latest/bin/shutdown.sh
    
    [Install]
    WantedBy=multi-user.target

```
Asetustiedoston luomisen jälkeen ladataan asetukset ja käynnistetään palvelu:

```
    sudo systemctl daemon-reload
    sudo systemctl start tomcat
```
Toiminnan voi tarvittaessa varmistaa komennolla: `sudo systemctl status tomcat`

Tomcat-palvelun määritteleminen automaattisesti käynnistyväksi: `sudo systemctl enable tomcat`


Web-pohjaisen hallinnan asetukset

Web-hallinnan käyttäjämääritykset tehdään tiedostoon /opt/tomcat/latest/conf/tomcat-users.xml.

```
      <role rolename="admin-gui"/>
      <role rolename="manager-gui"/>
      <user username="mikav" password="seivulivuli" roles="admin-gui,manager-gui"/>
```

Sallitut työasemat määritellään erikseen tiedostoihin /opt/tomcat/latest/webapps/manager/META-INF/context.xml ja /opt/tomcat/latest/webapps/host-manager/META-INF/context.xml. Niihin lisätään ne IP-osoitteet, joista hallintaa voidaan tehdä. Ne sallitaan paikallisesta lähiverkosta:

```
    <Context antiResourceLocking="false" privileged="true" >
      <Valve className="org.apache.catalina.valves.RemoteAddrValve"
             allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1|192.168.192.\d+"/>
      
    </Context>
```
Muutosten jälkeen palvelin on käynnistettävä uudelleen: `sudo systemctl restart tomcat`
Geoserver

Geoserver on helpoin asentaa WAR-tiedostona. Se ladataan linkistä http://geoserver.org/release/maintain/

Zip-tiedoston purkamisen jälkeen geoserver.war-tiedosto siirretään Tomcat-palvelimen webapps-hakemistoon. ` sudo mv ~/Downloads/geoserver.war /opt/tomcat/latest/webapps/`

Tiedoston kopioinnin jälkeen Tomcat-palvelu käynnistetään uudelleen: `sudo systemctl restart tomcat`

Geoserver vastaa osoitteesta 192.168.192.75:8080/geoserver tai palvelimen paikallisesta osoitteesta localhost:8080/geoserver. Geoserverin pääkäyttötunnus on admin ja sen salasanksi on muutettu Q2werty
