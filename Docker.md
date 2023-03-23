# Docker
Docker on virtualisointialusta sovellusvirtualisointiin. Sitä käytetään yleensä Linux-alustalla tai Windowsin Linux-alijärjestelmän kautta. Sitä voi ajaa myös HyperV:n tai VirtualBox:n avulla. Järjestelmässä se on asennettu Linux Mint -koneeseen `www2.sysmaintenance.intra`. Asennusohje: https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/

## Docker-komennot
Docker-virtualisointi tehdään **Docker image**:n avulla. Sen voi luoda itse ohjelmointiympäristössä tai ladata valmiin sovelluksen sopivasta repositoriosta. Yleiseen käyttöön tarkoitettuja image-tiedostoja voi ladata **dockerhub**:sta. Dockeria varten on tehty joukko graafisia käyttöliittymiä, mutta yleensä lataus ja docker-kontin luominen tehdään komentoriviltä.

Tärkeimmät komennot löytyvät seuraavasta kuvasta:
![Docker-komennot](https://raw.githubusercontent.com/sangam14/dockercheatsheets/master/dockercheatsheet8.png)

## Triliun Notes
Trillium Notes -palvelinta käytetään docker-kontin kautta. Trilium käyttää porttia `8080`, joka on jo Tomcat-palvelimen käytössä. Portti uudelleen ohjataan porttiin `9000`. 

### Asennus
Trilium Notes -palvelimen image asennetaan komennolla `docker pull zadam/trilium`.
Siitä luodaan kontti komennolla `docker run -p 9000:8080 zadam/trilium`