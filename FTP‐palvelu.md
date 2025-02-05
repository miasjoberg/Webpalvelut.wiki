Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloin Webmin saattaa olla liian monimutkainen sovellus. Sivujen siirtoa varten asennettiin SFTP-palvelin.

Suojattu FTP-siirto (File Transfer Prototocol) SFTP edellyttää SSH-palvelun asentamisen. Se on asennettu koneeseen perusasennuksen yhteydessä. Jos asennus puuttuu, katso https://www.linuxtechi.com/setup-sftp-server-on-debian/. Asennuksen voi varmistaa komennolla `systemctl status sshd`.

### FTP-ryhmä ja käyttäjätunnus

FTP-palvelimen käyttöoikeuksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators.`
Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedotoja omalta työasemaltaan palvelimelle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle:

`useradd -m -G contentcreators -s /usr/sbin/nologin creator1.` Seuraavaksi määritellään salasana ko. käyttäjälle komennolla `passwd creator1` ja annetaan salasanaksi Q2werty.

Seuraavaksi muokataan asetustiedosto komennolla `nano /etc/ssh/sshd_config`. Tiedostoon tehdään seuraavat lisäykset:

![image](https://github.com/user-attachments/assets/53c73568-1207-4707-b6e7-740c4bf8c5a8)

WinSCP:ssä on bugi, joka saattaa estää tilin käyttämisen. Silloin muutetaan käyttäjän asetuksia seuraavasti:

![image](https://github.com/user-attachments/assets/81ae4b1d-fe71-4486-882b-8802e1c71d75)


