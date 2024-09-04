# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (proocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useinta eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encpsule)

![TCP-IP-Pino](https://github.com/user-attachments/assets/2ddac4e3-e246-4f16-afb7-7160b0890c24)

Edellisessä kuvassa näkyy TCP/IP-protokolapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http (HyperText Transfer Protocol)** ja **https (Secure HyperText Transfer Protocol)**. Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on **porttinumero (port number)**, joka kertoo pakettia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella.  **ICMP (Internet Control Message Protocol)** mahdollistaa aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher)** käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation)** mahdollistaa erilaisten VPN-ratkaisujen (Virtual Privat Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

![Kapselointi](https://github.com/user-attachments/assets/6960ea4c-9ff9-447c-bece-093813b17337)

Kuvassa näkyy kapseloinnin periaate. Ethernet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä taas sovelluksen protokolla, esim. http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** TCP-porttinumeron, IP IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketti (socket) tarkoittaa sananmukaisesti pistotulppaa. Töpseleissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden tiedon IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero. Esim. Web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen, sen IP-osoitteen ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portin numeron, johon haluaa ladata sivun TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat`. Se kertoo, mitä soketteja on käytösä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`.