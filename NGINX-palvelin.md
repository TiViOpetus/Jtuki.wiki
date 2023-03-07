# NGINX-palvelin
Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.

![NGINX-välityspalvelin](https://github.com/TiViOpetus/Jtuki/blob/main/docs/pictures/NGINX.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen **http** ja **https** portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim. tietokantaa käyttävät www-sivut, on sijoitettu kahdelle identtiselle palvelimelle. NXING-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä näihin kahteen palvelimeen ei sallita. Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena.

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

Seuraavassa esimerkissä on määritelty taustajärjestelmiksi kaksi palvelinta ja asetettu paikalliset url-osoitteet:
```
# Esiasetusten lataukset
http {
    include conf/mime.types;
    include /etc/nginx/proxy.conf;
    include /etc/nginx/fastcgi.conf;
    
    #Sivun oletusnimivaihtoehdot
    index index.html index.htm index.php;

    # Taustapalvelimina toimivien Apache-palvelimien IP-osoitteet ja porttinumerot
    upstream backendserver {
        server 192.168.192.65:80
        server 192.168.192.70:80
    }

    # Palvelimen asetukset: portti ja juurikansio
    server {
        listen 80;
        root /var/www/sysmaintenance;
    
        # Ohjaus services-sivulle, etsitään joko services.html tai index.html tiedostoja, 404-virhe, jos ei löydy
        location /services {
            root /var/sysmaintenance;
            try_files /services/services.html /index.html =404;
        }

        # Ohjaus contacts-sivulle, joka sijaitsee personell-hakemistossa, etsitään index.html-tiedostoa
        location /contacts {
            alias /var/sysmaintenance/personell;
        }

        # Ohjaus taustapalvelimille, jos url-osoitteessa on geo-hakemisto
        location /geo {
            proxy_pass http://backendserver/geo;
        }
    }
}
```
## Taustapalvelimet
Kuormituksen tasausta varten luotiin 2 kpl Apache 2 -webpalvelimia. Ensimmäisessä palvelimessa käyttöjärjestelmänä on Debian 11 ja toisessa Linux Mint 21 Vanessa. Apache 2 -palvelinten konfiguraatiotiedostojen ja www root -hakemistojen polut ilmenevät seuraavasta taulukosta:

| Palvelin | Hakemisto tai tiedosto | Polku |
|---|---|---|
www1 | www root | var/www/html
www1 | apache2.conf | /etc/apache2/apache2.conf
www1 | port.conf | /etc/apache2/port.conf
www2 | www root | var/www/html
www2 | apache2.conf | /etc/apache2/apache2.conf
www2 | port.conf | /etc/apache2/port.conf

Molemmat palvelimet käyttävät oletus http (80) ja https (443) portteja. Sivustojen ylläpitäjää varten koneisiin asennettiin Webmin-sovellus, joka kuuntelee TCP-porttia 10000.

Linux Mint 21 -versio vaatii paketin asentamisen lataamalla asennustiedoston erikseen osoitteesta: [https://sourceforge.net/projects/webadmin/files/webmin/2.013/webmin_2.013_all.deb/download?use_mirror=nav](https://sourceforge.net/projects/webadmin/files/webmin/2.013/webmin_2.013_all.deb/download?use_mirror=nav)

Latauksen jälkeen se asennetaan komennolla `sudo apt-get install ./webmin_2.013_all.deb`

Debian koneeseen webmin asennetaan `root`-käyttäjänä seuraavasti:

```shell
apt-get install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sh setup-repos.sh
apt-get install webmin
```



