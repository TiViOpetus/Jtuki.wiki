# NGINX-palvelin
Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.

![NGINX-välityspalvelin](https://github.com/TiViOpetus/Jtuki/blob/main/docs/pictures/Nginx4.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen ainoastaan `www.sysmaintenance.intra`-koneen **http** ja **https** portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim. tietokantaa käyttävät www-sivut, on sijoitettu kahdelle identtiselle palvelimelle (`www1.sysmaintenance.intra` ja `www2.sysmaintenance.intra`) NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä näihin kahteen palvelimeen ei sallita. Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena. `www.sysmaintenance.intra` toimii välityspalvelimena myös Tomcat-palvelimeen (`www3.sysmaintenance.intra`), jossa ajetaan Geoserver-palvelua Java-servletin avulla.

## Palvelimen asetuksista
Palvelimen asetusten osalta tärkein tiedosto on `nginx.conf`. Se määrittelee palvelimen käyttämät hakemistot ja tiedostotyypit sekä käytössä olevat osoitteet ja porttinumerot. Tiedostossa on joukko määreitä (directive), joilla palvelimen toimintaa ohjataan. Seuraavassa taulukossa tärkeimmät määreet:

| Määre | Käyttötarkoitus |
|---|---|
include | kirjaston tai tiedoston lataus osaksi konfiguraatiota, esim. `include mime.types` lataa määrityksen erilaisista tunnistettavista tiedostotyypeistä
listen | kuuntelevan portin määritys, esim. `listen 80`
root | hakemisto, joka toimii sivuston juurihakemistona, esim. `root /var/sysmaintenance` määrittelee hakemiston, jonka alle sivut on tallennettu
location | url-määritys, esim. `location /services` määrittelee, mihin hakemistoon http-kysely ohjataan. Staattisessa palvelimessa tämä yleensä yhdistetään root-hakemistoon.
alias | ohjaus toiseen hakemistoon location määrityksen yhteydessä
try_files | määritys, minkä nimisiä tiedostoja voidaan käyttää url:n lataamiseen
upstream | välityspalvelinlohko, jonka sisään määritellään taustapalvelimet (backend servers)
proxy_pass | uudelleenohjauskomento välityspalvelinlohkoon

Seuraavassa esimerkissä on määritelty taustajärjestelmiksi kaksi palvelinta joiden `geo`-hakemistosta löytyvät Rasekon 3D-karttatiedot:

```
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
	worker_connections 768;
	# multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# SSL Settings
	##

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	##
	# Logging Settings
	##

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	##
	# Gzip Settings
	##

	gzip on;

	# gzip_vary on;
	# gzip_proxied any;
	# gzip_comp_level 6;
	# gzip_buffers 16 8k;
	# gzip_http_version 1.1;
	# gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

	##
	# Virtual Host Configs
	##

	include /etc/nginx/conf.d/*.conf;
	#include /etc/nginx/sites-enabled/*;

	# include /etc/nginx/proxy.conf;

	# Backend server definitions for www1 and www2
	upstream backendserver {
		server 192.168.192.65:8080;
		server 192.168.192.70:8080;
	}

	# Server definitions
	server {
		listen 80;
		root /var/www/sysmaintenance;
	
		# Redirect to backend servers to get 3D map of Raseko
		location /map {
			proxy_pass http://backendserver/geo;
		}
		
		# Redirect to Tomcat's Geoserver Servlet on www3
		location /geo {
			proxy_pass http://192.168.192.75:8080/geoserver;
		}
		
		# Redirect to www2's dockerized Trilium server
		location /notes {
			proxy_pass http://192.168.192.70:9000;
		}

	}
}
```

## Taustapalvelimet
Kuormituksen tasausta varten luotiin 2 kpl Apache 2 -webpalvelimia. Ensimmäisessä palvelimessa käyttöjärjestelmänä on Debian 11 ja toisessa Linux Mint 21 Vanessa. Apache 2 -palvelinten konfiguraatiotiedostojen ja www root -hakemistojen polut ilmenevät seuraavasta taulukosta:

| Palvelin | Hakemisto tai tiedosto | Polku |
|---|---|---|
www1 | www root | var/www/html
www1 | geo-hakemisto | var/www/html/geo
www1 | apache2.conf | /etc/apache2/apache2.conf
www1 | port.conf | /etc/apache2/port.conf
www2 | www root | var/www/html
www2 | geo-hakemisto | var/www/html/geo
www2 | apache2.conf | /etc/apache2/apache2.conf
www2 | port.conf | /etc/apache2/port.conf

Molemmat palvelimet käyttävät http-porttina 8080-porttia. Salatun liikenteen https (443) portit on otettu pois käytöstä, koska taustapalvelun liikenteen salaaminen lisää latausviivetta. Tarvittaessa NGINX-palvelimelle voi asentaa varmenteen ja ottaa salauksen käyttöön. Sivustojen ylläpitäjää varten koneisiin asennettiin Webmin-sovellus, joka kuuntelee TCP-porttia 10000.

Linux Mint 21 -versio vaatii paketin asentamisen lataamalla asennustiedoston erikseen osoitteesta: [https://sourceforge.net/projects/webadmin/files/webmin/2.013/webmin_2.013_all.deb/download?use_mirror=nav](https://sourceforge.net/projects/webadmin/files/webmin/2.013/webmin_2.013_all.deb/download?use_mirror=nav)

Latauksen jälkeen se asennetaan komennolla `sudo apt-get install ./webmin_2.013_all.deb`

Debian koneeseen webmin asennetaan `root`-käyttäjänä seuraavasti:

```shell
apt-get install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sh setup-repos.sh
apt-get install webmin
```
### Tomcat
Java-pohjaisia web-sovelluksia varten järjestelmään kuuluu **Tomcat**-palvelin. Se asennetaan suraavan ohjeen mukaisesti [https://www.linuxtuto.com/how-to-install-tomcat-10-on-debian-11/](https://www.linuxtuto.com/how-to-install-tomcat-10-on-debian-11/). Ohjeessa asennetaan versio, jota ei enää ole saatavilla, **wget**-komento muutetaan muotoon: `wget https://downloads.apache.org/tomcat/tomcat-10/v10.1.7/bin/apache-tomcat-10.1.7.tar.gz`. Vastaavasti paketin purkukomentoon muutetaan paketin nimi muotoon: `apache-tomcat-10.1.7.tar.gz`.

Koska TCP-portti 8080 on jo Apache2-palvelimen käytössä, portiksi muutetaan 8000 tiedostossa `opt/tomcat/conf/server.xml`. Tiedoston `Connector port`-asetukseen: 

```
 <Connector port="8000" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
```
Tomcat-pääkäyttöä varten on tehty seuraava lisäys `/opt/tomcat/conf/tomcat-users.xml`-tiedostoon:

```
<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="mikav" password="Q2werty" roles="admin,admin-gui,manager,manager-gui"/>

```

