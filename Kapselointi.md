# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useinta eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encpsule).

![TCP-IP-Pino](https://github.com/user-attachments/assets/2ddac4e3-e246-4f16-afb7-7160b0890c24)

Edellisessä kuvassa näkyy TCP/IP-protokolapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http (HyperText Transfer Protocol)** ja **https (Secure HyperText Transfer Protocol)**. Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on **porttinumero (port number)**, joka kertoo pakettia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella.  **ICMP (Internet Control Message Protocol)** mahdollistaa aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher)** käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation)** mahdollistaa erilaisten VPN-ratkaisujen (Virtual Privat Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

![Kapselointi](https://github.com/user-attachments/assets/0d66cc3b-846f-490b-88bd-65f4b1f2a52c)

Kuvassa näkyy kapseloinnin periaate. Ethernet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä taas sovelluksen protokolla, esim. http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** TCP-porttinumeron, IP IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketti (socket) tarkoittaa sananmukaisesti pistotulppaa. Töpseleissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden tiedon IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero. Esim. Web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen, sen IP-osoitteen ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portin numeron, johon haluaa ladata sivun TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat`. Se kertoo, mitä soketteja on käytösä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`.

```shell
  TCP    0.0.0.0:49666          a253-00:0              LISTENING
  TCP    0.0.0.0:49669          a253-00:0              LISTENING
  TCP    0.0.0.0:49676          a253-00:0              LISTENING
  TCP    0.0.0.0:49677          a253-00:0              LISTENING
  TCP    0.0.0.0:49678          a253-00:0              LISTENING
  TCP    0.0.0.0:49702          a253-00:0              LISTENING
  TCP    0.0.0.0:50073          a253-00:0              LISTENING
  TCP    127.0.0.1:49706        a253-00:49707          ESTABLISHED
  TCP    127.0.0.1:49707        a253-00:49706          ESTABLISHED
  TCP    127.0.0.1:56974        a253-00:0              LISTENING
  TCP    172.30.80.1:139        a253-00:0              LISTENING
  TCP    192.168.253.100:139    a253-00:0              LISTENING
  TCP    192.168.253.100:7680   A251-10:63735          TIME_WAIT
  TCP    192.168.253.100:7680   A251-16:63797          TIME_WAIT
  TCP    192.168.253.100:7680   A253-07:63272          TIME_WAIT
```
Jos tilanne on `ESTABLISHED` koneesta on aktiivinen yhteys toiseen koneeseen.
`TIME_WAIT`-tila kertoo, että yhteyttä ollaan lopettamassa, mutta odotetaan vielä mahdollisesti puuttuvia paketteja.
`CLOSE_WAIT`-tilassa on yhteyden aloittaja ilmoittanut katkaisevansa yhteyden, mutta odottaa toisen pään ilmoittavan myös yhteyden katkaisemisesta. `LISTENING`kertoo, että koneessa on palvelinsovellus, joka käyttää porttia ja ottaa vastaan yhteyksiä ulkopuolelta.

![soketit](https://github.com/user-attachments/assets/2b5d5044-436b-4178-abb9-0be5841060d2)

Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) ja porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan jokin yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat Windows-koneissa yli 10 000. Soketit esitetään usein muodossa _IP-osoite_`:`_porttinumero_.

# Osoitteenkääntöpalvelu
Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan Internet-liikennettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internettiin. IPv4-toteutuksissa tämä tehdään yleensä reitittimeen asennetun NAT-palvelimen (Network Address Translation) avulla. Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100 kpl julkisia IP-osoitteita, jotka annetaan koneille silloin, kun ne liikennöivät internettiin. Nykyisin kuitenkin käytetään NAPT-palvelua (Network Address and Port Translation), jossa kaikki sisäverkon koneet käyttävät internet-liikenteessä reitittimen julkista IP-osoittetta ja muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkielessä terminä on yleensä pelkkä NAT.

![Natti](https://github.com/user-attachments/assets/90a58736-6bb6-4ce7-89ae-82021cf83473)

Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on Reititin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim. 10 000 eteenpäin. Yhteyksien ylläpito perustuu yksinkertaiseen taulukkoon:

| Alkuperäinen lähettäjä | Alkuperäinen vastaanottaja | Muutettu lähettäjä (dynaaminen) | Muutettu vastaanottaja |
|---|---|---|---|
192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447
192.168.253.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447

Taulukossa ei todellisuudessa muuteta vastaanotajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen, jolloin lähettäjän IP-osoitteet ja portit voidaan piilottaa käyttäjiltä. Tätä ominaisuutta ei juurikaan nykyaikana enää käytetä. Tämä on esimerkki ns. dynaamisesta oaoitteen käännöstä, jolla mahdollistetaan asiakkaiden (työasemien) käyttäminen yksityisistä (intranet) osoitteista. Tarvittaessa voidaan myös tehdä ns. staattinen osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää intranet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös termiä **port forwarding**.

| Alkuperäinen lähettäjä | Alkuperäinen vastaanottaja | Muutettu lähettäjä | Muutettu vastaanottaja (staattinen) |
|---|---|---|---|
0.0.0.0 : 0 | 83.138.183.2 : 80 | 0.0.0.0 : 0 | 192.168.253.10 : 8080
0.0.0.0 : 0 | 83.138.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447

Edellisessä esimerkissä sisäverkon koneeseen `192.168.253.10` on asennettu web-palvelin, joka käyttää http-portina TCP-porttia `8080` ja https-porttina vakioporttia `447`. Merkintä `0.0.0.0` tarkoittaa mitä tahansa IP-osoitetta. Samoin portti `0` tarkoittaa mitä tahansa porttia. Merkintä `255.255.255.255` taas tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että koko A-luokan osoitesarja `127.0.0.0/8` on tarkoitettu tietokoneen sisäiseen käyttöön, vaikka siitä käytetään vain **loopback**-osoiteetta `127.0.0.1`.