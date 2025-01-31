# Sähköinen asiointipalvelu

Yritys myy ja marrkinoi sähköisiä paikkatietopalveluita. Niitä tuotetaan useilla eri tekniikoilla. Yhteistä niille on se, että asiakas käyttää niitä selaimen avulla. Palveluihin päästää yrityksen web-sivustolta. Palveluita tuottavat palvelimet halutaan suojata suoralta käytöltä. Asiakkaat eivät koskaan pääse niihin internetistä käsin. Liikenne sallitaan ainoastaan edustapalvelimena toimivalle **NGINX**-web-palvelimelle.

## NGINX-palvelin
Palvelin luodaan **HyperV**-virtuaalikoneelle, jonka käyttöjärjestelmä on **Debian 12 ** 

Virtuaalikoneen asetusten yhteenveto;
```
Name: Debian12
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\Debian12\Debian12\Virtual Hard Disks\Debian12.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.9.0-amd64-netinst.iso
```
Koneelle määriteltiin kiinteä IP-osoite `192.168.222.70/24`. Muut asetukset ilmenevät seuraavasta taulukosta

| Asetus | Arvo|
|---|---|
Reititin  | 192.168.222.1
DNS-Palvelin 1 | 10.66.0.2
DNS-Palvelin 2 | 10.66.0.3
konenimi (Host) | webdeb
verkko (network) | spatial.intra
pääkäyttäjä salasana | Q2werty
ensimmäinen käyttäjä | mias
ensimmäisen käyttäjän salana | Q2werty

Koneen palveluihin lisättiin **SSH**-palvelin. Muutoin asennus tehtiin oletusasetuksin.

Koneen asennuksen jälkeen lisättiin ensimmäinen käyttäjä sudoers-ryhmään:

```shell
su -
adduser mias sudo

````

Lisäyksen voi tehdä  Debian 12 versiossa useilla eri tavoilla ks. https://itslinuxguide.com/add-users-sudoers-file-debian/

### NGINX-palvelun asennus

Web-palvelu asennetaan seuraavia komentoja käyttämällä
```shell
apt update
apt install nginx 
systemctl enable nginx
```
Viimeinen komentoa tekee web-palvelimesta automaattisesti käynnistyvän. `systemctl`-komennoilla käynnistetään ja sammutetaan palveluita:

* `systemctl status nginx` näyttää palvelimen tilan ja sen käyttämät resurssit
* `systemctl stop nginx` pysäyttää palvelimen
* `systemctl start nginx` käynnistää palvelimen
* `systemctl restart nginx` käynnistää palvelimen uudelleen. Käytetään päivitysten yhteydessä. 

### Webmin-hallinta
Sivujen päivittämistä ja tiedostojen siirtoa helpottamaan asennettiin  **Webmin**-sovellus:

```shell
apt install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
apt-get install --install-recommends webmin usermin
systemctl enable webin
```

Webmin-palvelimeen päästään todellisen koneen selaimella osoitteella `http://192.168.222.70:10000`.



