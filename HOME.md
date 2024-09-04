### TCP/IP-verkot
Nykyisin lähes kaikki tietoverkot toimivat TCP/IP-protokollan varassa. Se on lyhenne sanoista Transmission Control Protocol / Internet Protocol. Liikenne internetissä liikkuu IP-osoitteen perusteella. Käyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneiden nimiä. Yleensä nimi selviää hakukonetta, kuten Googlea tai Bingiä käyttämällä. DNS-palvelu (Domain Name Service vaihtaa nimen sitä vastaavaksi IP-osoitteeksi.

## IP-osoitteet
Nykysin käytetään rinnan kahta erilaista IP-osoitejärjestelmää IPv6 ja IPv4. IPv6 on uudempi standardi, jossa osoitteen pituus 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellään ns. verkkopeite eli maski, joka kertoo, mitkä bitit osoitteesta kuuluvat verkon osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan MAC-osoitteeksi (Media Access Control).

## Luokan A253 opettajan koneen asetukset
`ipconfig /all`-komennolla katsottuna koneen verkkoasetukset ovat seuraavat:

```shell
Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter #2
   Physical Address. . . . . . . . . : 9C-7B-EF-43-C9-13
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::f9c7:a82c:2753:d2df%8(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.100(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Wednesday, 21 August 2024 9.02.51
   Lease Expires . . . . . . . . . . : Thursday, 29 August 2024 9.03.34
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 379354095
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-45-D5-9C-7B-EF-43-C9-13
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

Näiden tietojen perusteella saadaan piirrettyä kaaviokuva luokan verkosta:
![image](https://github.com/user-attachments/assets/5e8c2dd3-081a-4013-92bc-68bb3bd4bcda)

## IPV4-osoitteet
IPv4 osoitteessa on 32 bittiä. Osoite koostuu koneosasta (host) ja verkko-osasta (network). Teoriassa verkko-osassa voi olla 1-31 bittiä, mutta käytännössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan luokallisista (class based) osoitteista. Reitittimissä ja operaattoreiden asiakasverkoissa käytetään yleensä luokattomia(Classless Inter Domain Routing, CIDR) osoitteita, joissa maski määritellään tarpeen mukaan.

## Luokalliset IP-osoitteet
Luokka | Bittimaski | Desimaalimaski | Osoitealue | Osoitteita / verkko
-- | -- | -- | -- | --
A | /8 | 255.0.0.0 | 0.0.0.0 - 127.255.255.255 | 16 milj.
B | /16 | 255.255.0.0 | 128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 - 223.255.255.255 | 256

Näiden lisäksi on myös D- ja E-luokka. Ne eivät kuitenkaan ota kantaa verkkobittien määrään. D-luokka on ryhmäosoitteita varten (multicast group). Osoitteen alkuosa (ensimmäinen oktetti) on väliltä 224 - 239. E-luokka (Experimental), johon loput osoitteet kuuluvat, on tarkoitettu tilapäiseen käyttöön, kun kehitetään uusia protokollia.

## Luokattomat osoitteet
Luokallisia osoitteita käytettäessä konemäärät ovat joko liian suuria tai liian pieniä. Suuret osoitesarjat (A- ja B-luokat) voidaan jakaa pienempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting).

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi

Alkuperäinan A-luokka `10.0.0.0/8` 16 miljoonaa konetta. Desimaalimaski on `255.0.0.0` (255 on binäärilukuna 11111111 eli 8 kpl. 1-bittejä)

Jaetaan verkko kahtia lisäämällä maskiin 1 bitti `10.0.0.0/9` ja uusi desimaalimaski on `255.128.0.0`

`1111111 00000000 00000000 00000000` on 8 bitin maski ja desimaaliesityksenä `255.0.0.0` `1111111 10000000 00000000 00000000` on 9 bitin maski ja se desimaalimaskina `255.128.0.0`

💡Oktetti (octet) tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla myös lyhyempi tai pidempi. Oktetti, jossa kaikki bitit ovat 1-bittejä on desimaalilukuna 255. Jos kaikki bitit ovat 0:a desimaaliarvo on 0.

Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
--| -- | -- | -- | -- | -- | -- | -- | -- 
2:n potenssi | 2<sup>7 | 2<sup>6 | 2<sup>5 | 2<sup>4 | 2<sup>3 | 2<sup>2 | 2<sup>1 | 2<sup>0
Desimaaliluku | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittikuvio | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1





Tästä välistä puuttuu




ARP-kyselyiden vastaukset tallennetaan tietokoneen ARP-välimuistiin (ARP Cache) Windows-koneissa tietoa pidetään välimuistissa 4 minuuttia. Aktiivilaitteissa ARP-välimuisteissa yleensä puoli tuntia. ARP-välimuistin sisällön saa näkyviin komennolla `arp -a`
```shell
C:\Users\aamu.jouste>arp -a

Interface: 192.168.253.109 --- 0x12
  Internet Address      Physical Address      Type
  192.168.253.1         c8-cb-b8-de-6b-00     dynamic
  192.168.253.100       9c-7b-ef-43-c9-13     dynamic
  192.168.253.103       84-a9-3e-8c-24-c1     dynamic
  192.168.253.105       84-a9-3e-8c-24-9b     dynamic
  192.168.253.113       84-a9-3e-8c-1f-9e     dynamic
  192.168.253.114       84-a9-3e-8c-24-8c     dynamic
  192.168.253.117       84-a9-3e-8c-21-1a     dynamic
  192.168.253.255       ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

Interface: 172.30.96.1 --- 0x13
  Internet Address      Physical Address      Type
  172.30.111.255        ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static
```