# Verkon vianhaku
Käyttöjärjestelmä tarjoaa verkon toiminnan selvittämiseen ja vianhakuun valmiit perustyökalut. Ne ovat pääosin komentopohjaisia.

| Ohjelma | Käyttötarkoitus |
|---|---|
PING (Packet Internet Grouper) | Lähettää yhteyden testauspaketin kohdejärjestelmälle
NSLOOKUP | Lähettää kyselyitä DNS-palvelimille
NETSTAT | Selvittää yhteyksien tilan ja kuuntelussa olevat palvelinportit
IPCONFIG (Windows)/IFCONFIG (Linux) | Koneen IP-asetukset ja MAC-osoitteet
TRACERT | Reitityksen selvittämiseen oman ja kohdejärjestelmän välillä
ROUTE | Oman koneen reititystaulun tutkiminen ja muokkaus
ARP | IP-MAC-osoiteparien selvittäminen

## PING
Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää ICMP Echo Request -viestinä testipaketin vastaanottajalle. Vastaanottaja lähettää (jos haluaa) paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon peruspalvelut.

`ping www.raseko.fi` selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan IP-osoite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä NS-LOOKUP -komentoa.
`ping 10.66.0.2` selvittää muodostuuko yhteys tiettyyn IP-osoitteeseen. Pääsääntönä palomuureissa on se, että palvelimet vastaavat IMCH Echo -viesteihin ja työasemat eivät.

`ping /?` näyttää komennon syntaksin ja käytettävissä olevat parametrit.

```
PS C:\Users\aamu.jouste> ping /?

Usage: ping [-t] [-a] [-n count] [-l size] [-f] [-i TTL] [-v TOS]
            [-r count] [-s count] [[-j host-list] | [-k host-list]]
            [-w timeout] [-R] [-S srcaddr] [-c compartment] [-p]
            [-4] [-6] target_name

Options:
    -t             Ping the specified host until stopped.
                   To see statistics and continue - type Control-Break;
                   To stop - type Control-C.
    -a             Resolve addresses to hostnames.
    -n count       Number of echo requests to send.
    -l size        Send buffer size.
    -f             Set Don't Fragment flag in packet (IPv4-only).
    -i TTL         Time To Live.
```

Hakasulut `[ ]` tarkoittavat valinnaista (optional) parametria.

## NSLOOKUP
Työkalu on tarkoitettu nimenselvitysongelmien hakemiseen. Komennolla on suora ja interaktiivinen tila. `nslookup www.raseko.fi` selvittää oletusnimipalvelimelta, mitä IP-osoitetta kohdejärjestelmä käyttää. `nslookup` käynnistää interaktiivisen tilan, jossa voi kysyä useamman koneen tietoja tai hakea muita kuin osoitetietueita DNS-palvelimelta. Interaktiivisesta tilastata poistutaan `exit`-komennolla. 

Komennon ohjeen saa näkyville interaktiivisessa tilassa komennolla `help`. Ohjeen alku näyttää seuraavalta:
```
PS C:\Users\aamu.jouste> nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> help
Commands:   (identifiers are shown in uppercase, [] means optional)
NAME            - print info about the host/domain NAME using default server
NAME1 NAME2     - as above, but use NAME2 as server
help or ?       - print info on common commands
set OPTION      - set an option
    all                 - print options, current server and host
    [no]debug           - print debugging information
    [no]d2              - print exhaustive debugging information
    [no]defname         - append domain name to each query
    [no]recurse         - ask for recursive answer to query
    [no]search          - use domain search list
    [no]vc              - always use a virtual circuit
    domain=NAME         - set default domain name to NAME
    srchlist=N1[/N2/.../N6] - set domain to N1 and search list to N1,N2, etc.
    root=NAME           - set root server to NAME
    retry=X             - set number of retries to X
    timeout=X           - set initial time-out interval to X seconds
    type=X              - set query type (ex. A,AAAA,A+AAAA,ANY,CNAME,MX,NS,PTR,SOA,SRV)
    querytype=X         - same as type
    class=X             - set query class (ex. IN (Internet), ANY)
    [no]msxfr           - use MS fast zone transfer
    ixfrver=X           - current version to use in IXFR transfer request
server NAME     - set default server to NAME, using current default server
lserver NAME    - set default server to NAME, using initial server
root            - set current default server to the root
ls [opt] DOMAIN [> FILE] - list addresses in DOMAIN (optional: output to FILE)
    -a          -  list canonical names and aliases
    -d          -  list all records
    -t TYPE     -  list records of the given RFC record type (ex. A,CNAME,MX,NS,PTR etc.)
view FILE           - sort an 'ls' output file and view it with pg
exit            - exit the program
```
`nslookup www.raseko.fi 8.8.8.8` komennolla kysytään rasekon web-palvelimen tietoja Googlen DNS-palvelimelta `8.8.8.8`.

![DNSForward](https://github.com/user-attachments/assets/8b85f6e2-9c48-4450-a29e-9e47cdf067c4)

Koneen asetuksissa on määritelty käytettävissä olevay DNS-palvelimet. Yleensä ne ovat AD-integroidut oman sisäverkon DNS-palvelimet. Niiden tehtävänä on vastata oman ogranisaation koneita koiskeviin kyselyihin. Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman operaattorin DNS-palvelimille. Niiden välimuistista teito löytyy suurella todennäköisyydellä Jos tietoa ei saada, kysytään osoitetta juuitason palvelimilta.

## NETSTAT
Komennolla selvitetään, mitä yhteyksiä (soketteja) on käytössä. `-a` -parametria käyttämällä nähdään myös palvelinsovellusten yhteyksiä vastaanottavien (kuuntelevien) portien numerot. Komennon ohje näyttää seuraavalta:
```
PS C:\Users\aamu.jouste> netstat /?

Displays protocol statistics and current TCP/IP network connections.

NETSTAT [-a] [-b] [-e] [-f] [-i] [-n] [-o] [-p proto] [-r] [-s] [-t] [-x] [-y] [interval]

  -a            Displays all connections and listening ports.
  -b            Displays the executable involved in creating each connection or
                listening port. In some cases well-known executables host
                multiple independent components, and in these cases the
                sequence of components involved in creating the connection
                or listening port is displayed. In this case the executable
                name is in [] at the bottom, on top is the component it called,
                and so forth until TCP/IP was reached. Note that this option
                can be time-consuming and will fail unless you have sufficient
                permissions.
  -e            Displays Ethernet statistics. This may be combined with the -s
                option.
  -f            Displays Fully Qualified Domain Names (FQDN) for foreign
                addresses.
  -i            Displays the time spent by a TCP connection in its current state.
  -n            Displays addresses and port numbers in numerical form.
  -o            Displays the owning process ID associated with each connection.
  -p proto      Shows connections for the protocol specified by proto; proto
                may be any of: TCP, UDP, TCPv6, or UDPv6.  If used with the -s
                option to display per-protocol statistics, proto may be any of:
                IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, or UDPv6.
  -q            Displays all connections, listening ports, and bound
                nonlistening TCP ports. Bound nonlistening ports may or may not
                be associated with an active connection.
  -r            Displays the routing table.
  -s            Displays per-protocol statistics.  By default, statistics are
                shown for IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, and UDPv6;
                the -p option may be used to specify a subset of the default.
  -t            Displays the current connection offload state.
  -x            Displays NetworkDirect connections, listeners, and shared
                endpoints.
  -y            Displays the TCP connection template for all connections.
                Cannot be combined with the other options.
  interval      Redisplays selected statistics, pausing interval seconds
                between each display.  Press CTRL+C to stop redisplaying
                statistics.  If omitted, netstat will print the current
                configuration information once.
```

## IPCONFIG (Windows)/IFCONFIG (Linux)
Näyttää koneen käytössä olevat asetukset. Jos ne on saatu DHCP-palvelimelta, ne voidaan vaihtaa pääkäyttäjätilassa (run as administrator).

`ipconfig /all` näyttää kaikkien verkkokorttien asetukset, myös virtuaalikorttien. `ipconfig /release` poistaa DHCP-palvelimelta saadut asetukset käytöstä. `ipconfig /renew` pyttää palvelimelta uudet asetukset.

## TRACERT
Selvittää kahden koneen välillä olevat reitittimet.
```
PS C:\Users\adm> tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.140.230]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.253.1
  2    <1 ms    <1 ms    <1 ms  192.168.66.1
  3     2 ms     1 ms     2 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     2 ms     1 ms     2 ms  inet-sr2x.o.dnaip.fi [62.78.106.251]
  5     4 ms     4 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6     5 ms     5 ms     5 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
  7     5 ms     5 ms     5 ms  core31.hel1.hetzner.com [213.239.224.38]
  8     5 ms     5 ms     5 ms  hel1-dc3-ex9k1.hetzner.com [213.239.224.126]
```
Kuvasta nähdään, että ensimmäinen reititin on koneen oletusyhdyskäytävä (default gateway) `192.168.253.1`, josta liike menee edelleen Rasekon sisäverkon reitittimelle `192.168.66.1`. Seuraava IP-osoite on julkinen ja laitteella on myös nimi, joka kertoo sen kuuluvan DNA:lle. **FICIX** (Finnish Internet Exchange) on suomalaisten internetoperaattoreiden omistama yritys, joka huolehtii operaattoriverkkojen välisestä reitityksestä. 

## ROUTE
Komennon avulla hallitaan Windows-koneen reititystä. Nykyinen reititystaulu saadaan näkyviin komennolla `route print`. Tulosteen alku on seuraava:
```
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.253.1  192.168.253.109     25
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
```
Merkintä `0.0.0.0` tarkoittaa mitä tahansa verkkoa tai maskia, jota ei ole erikseen mainittu reititystaulussa. Sitä käytetään oletusreitin määrittelyyn. Oletusreitti johtaa aina lähimpään reitittimeen eli oletusyhdyskäytävään (default gateway). Gateway-sarakkeessa on sen IP-osoite `192.168.253.1`. Interface-sarakkeessa on sen verkkokortin IP-osoite, josta on yhteys ko. reitittimeen. Metric-sarake kertoo yhteyden suhteellisen nopeuden. `127.0.0.1`-osoitetta kone käyttää keskustelleessaan itsensä kanssa. `On-link`-merkintä tarkoittaa, ettei yhteyden muodostamiseen tarvita reititintä.

## ARP
`arp -a`-komennolla nähdään onko saatu vastaus MAC-osoitetta koskevaan kyselyyn. Jos oman lähiverkon IP-osoitetta vastaavaa MAC-osoitetta ei ole näkyvissä, syynä on yleensä se, että kone ei ole päällä tai fyysinen yhteys on poikki.

```
C:\Windows\System32>arp -a

Interface: 192.168.253.100 --- 0xa
  Internet Address      Physical Address      Type
  192.168.253.1         c8-cb-b8-de-6b-00     dynamic
  192.168.253.101       84-a9-3e-8c-21-1b     dynamic
  192.168.253.102       84-a9-3e-8c-24-89     dynamic
  192.168.253.103       84-a9-3e-8c-24-c1     dynamic
```
Ensimmäisellä rivillä on reitittimen `192.168.253.1` MAC-osoite. Tästä tiedetään, että yhteys on kunnossa. Muiden kuin oman verkon koneiden liikenteen kuuluu mennä tämän osoitteen kautta. Oman verkon koneiden MAC-osoitteiden pitää näkyä.

> ⚠️ Windows-koneessa ARP-välimuisti tyhjennetään 4 min välein. Jos halutaan tutkia vastaako kone ARP-kyselyihin, kannattaa ensin tehdä PING-testi ja katsoa vasta sen jälkeen ARP-taulua.