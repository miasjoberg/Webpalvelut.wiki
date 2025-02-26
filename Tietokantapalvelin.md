# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin.
**PostgreSQL** ja sen **PostGIS**- laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostreSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimien asennus käynnistetään avaamalla `Un-usede Modules` ja valitsemalla sieltä PostgreSQL Server.
Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `Pearl`-moduulit, jos asennus ilmoittaa niiden puuttuvan. Ilmoituskentässä on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle `postgres` salasanaksi esim. `Q2werty`ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydet sallitaan lisäämällä `Allow Host`-painikkeella lisäämällä verkko 192.168.222.0/24 sallittujen koneiden listaan.

![image](https://github.com/user-attachments/assets/43eb4c27-ab9e-4708-9d97-9ed8936502f5)

Kaikki käyttäjät pääsevät näistä osoitteista kaikkiin tietokantoihin ja salasanat salakirjoitetaan MD5-algoritmillä ( Message Digest version 5). Tämä luo rivin `host all all 192.6168.222.0/24 md5`tiedostoon `pg_hba.conf`. PostgreSQL v. 15 ei kuitenkaan kuuntele oletuksena muita verkkokortteja kuin `127.0.0.1`-korttia. Jos halutaan, että kone kuuntelee kaikkia verkkokortteja lisätään rivi `listen_addresses = '*'` tiedostoon `postgresql.conf`. Debian-asennuksessa tiedosto löytyy `/etc/postgresql/15/main`-hakemistosta.

Kun `.conf`-tiedostoja on muokattu, palvelin on käynnistettävä uudestaan  Webminin stop ja start painikkeiden avulla tai annettava komentoriviltä komento `systemctl restart postgresql`.
