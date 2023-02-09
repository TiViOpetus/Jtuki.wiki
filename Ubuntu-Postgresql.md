# Asennushakemistot ja perusasetukset

Palvelimena käytetään versiota 15 **apt** repositoriosta. Asennus suoritetaan komennolla:
skripitin avulla, joka löytyy postgre.org:n sivulta: https://www.postgresql.org/download/linux/ubuntu/
```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql
```


Seuraavassa koodikatkelmassa on keskeiset oletusasetukset:

```
Created symlink /etc/systemd/system/multi-user.target.wants/postgresql.service → /lib/systemd/system/postgresql.service.
Setting up postgresql-14 (14.6-0ubuntu0.22.04.1) ...
Creating new PostgreSQL cluster 14/main ...
/usr/lib/postgresql/14/bin/initdb -D /var/lib/postgresql/14/main --auth-local peer --auth-host scram-sha-256 --no-instructions
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locales
  COLLATE:  en_US.UTF-8
  CTYPE:    en_US.UTF-8
  MESSAGES: en_US.UTF-8
  MONETARY: fi_FI.UTF-8
  NUMERIC:  fi_FI.UTF-8
  TIME:     fi_FI.UTF-8
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

```

## postgresql.conf

Asennuksen jälkeen aktivoidaan kaikki verkkokortit ottamaan vastaan yhteyksiä. Se tehdään muokkaamalla `postgresql.conf`-tiedostoa sopivalla editorilla esim. **nanolla**. Muokkaus on tehtävä pääkäyttäjänä. Asetustiedostot löytyvät hakemistosta `/etc/postgresql/14/main`.

`postgresql.conf`-tiedostoon muutetaan kaikki verkkokortit ja poistetaan kommenttimerkintä pääkäyttäjäyhteyksien määrästä

```
listen_addresses = '*'                  # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 100                   # (change requires restart)
superuser_reserved_connections = 3      # (change requires restart)


```
## pg_hba.conf

Tiedostoon lisätään kaikille käyttäjille pääsy kaikkiin tietokantoihin paikallisesta lähiverkosta `192.168.192.0/24`

```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow connections from local network (intranet VMNet 2)
host    all             all             192.168.192.0/24        scram-sha-256

# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                      
```

## Tietokannan pääkäyttäjä

Tietokannan pääkäyttäjälle luotiin tili `pgadministrator` **psql**-komenolla. Komennon suoritus edellytää impersonointia `postgres`-käyttäjäksi: `sudo -i -u postgres`. Tämän jälkeen käynnistetään komentopohjainen sql-tulkki komennolla `psql` Uusi käyttäjätunnus on luotava versio 14:n tukemalla tavalla: `CREATE ROLE pgadministrator PASSWORD 'Q2werty' SUPERUSER INHERIT LOGIN;` Käyttäjänluonnin onnoistumisen voi tarkistaa komellolla `\du`.

## Paikkatietolaajennus PostGIS
Paikkatietojen käsittelyä vareten asennettiin **PostGIS** 3.2 komennolla `sudo apt install postgis`.

## Palomuuriasetukset
Graafinen palomuurin hallintaohjelma ei välttämättä tee liikenteen sallivaa sääntöä oikein. Säännön voi tehdä terminaalista komennolla:
`sudo ufw allow from 192.168.192.0/24 to any port 5432/tcp`. Webmin-hallintaa varten lisättiin sääntö: `sudo ufw allow from 192.168.192.0/24 to any port 10000` Terminaalista tehtyjä sääntöjä ei voi muokata graafisesta käyttöliittymästä (Gufw).



## Webmin-hallinta
Palveluiden ja käyttäjien hallintaa varten koneeseen on asennettu **Webmin**-hallintasovellus. Asennus on tehty seuraavan ohjeen mukaisesti: https://www.digitalocean.com/community/tutorials/how-to-install-webmin-on-ubuntu-20-04. Sovellus kuuntelee TCP-porttia `10000`.