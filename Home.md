# Järjestelmätuen ympäristö

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:


![JTVerkko](https://user-images.githubusercontent.com/24242044/212892328-60ca77c0-02c6-419e-a08a-d2f98d75ce98.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.196.10`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskumuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (VMNet 2)