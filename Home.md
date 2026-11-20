# Tietoa verkkosivusta

- **Debian** 13.6.x
- **VMware** workstation pro
- Käyttöjärjestelmä on asennettu Suomeksi. Se käyttää suomen kalenteriaikaa.

- **NGINX** palvelin
- **Webmin**

# NGINX-palvelimen asennus

>[!NOTE]
> Asennusprosessi toteutetaan **komentokehotteen** kautta `root`-tunnuksella.

**Ensiksi käyttäjän täytyy olla `su`-tilassa (Superuser)**

Pääset `su`-tilaan seuraavalla komennolla:

```shell
su

```

Tämän jälkeen komentorivi pyytää `root` käyttäjän salasanan.

Yleinen "default" on Q2werty7

```plaintext
Q2werty7
```

**Kun olemme `su`-tilassa, tarkistamme vielä että päivitykset ovat ajantasalla.**

```shell
apt update
```
>[!TIP]
> `~` tarkoittaa kotihakemistoa, `$` tarkoittaa että käyttäjällä on tavallisen käyttäjän oikeudet, `#` tarkoittaa että käyttäjällä on pääkäyttöoikeudet.

>[!WARNING]
> Kaikki tulevat komennot suoritetaan `root`-käyttäjänä ellei erikseen mainittu.

**Seuraavaksi asennamme NGINX-palvelun virtuaalikoneelle**

Asennus onnistuu seuraavalla komennolla:


```SHELL
apt install nginx
```
>[!NOTE]
> Jos asennus ei onnistu tällä komenolla, aja seuraava `get` komento: 

```SHELL 
apt-get install nginx
```

**Tämän jälkeen NGINX plavelu käynnistetään seuraavalla komennolla:**

```SHELL
systemctl start nginx
```

>[!TIP]
> komentokehote ei ilmoita käynnistyksestä erikseen!

**Voit tarkistaa että NGINX on päällä kirjoittamalla `locahost` hakuselaimeen virtuaalikoneella.**

Sivun pitäisi avautua seuraavan näköiseksi:

<img width="1118" height="484" alt="image" src="https://github.com/user-attachments/assets/c2f3ce13-90b3-4acc-ba3e-c04b278fa808" />

_Jos näet tämän sivut olet asentanut NGINX palvelun oikein._

>[!TIP]
> Linux-komennot noudattavat seuraavaa järjestystä: `ohjelma` - `verbi` - `objekti` ESIM: `systemctl start nginx`

 # NGINX palvelun komennot:

Alla on lista tärkeistä NGINX-komennoista:

| Komento | Käyttötarkoitus|
|---|---|
| `systemctl enable [Palvelu]`| Tekee palvelusta automaattisesti käynnistyvän|
| `systemctl start [Palvelu]` | Käynnistää palvelun tai ohjelman |
| `systemctl stop [Palvelu]` | Sammuttaa / pysäyttää palvelun tai ohjelman |
| `systemctl restart [Palvelu]`| Käynistää palvelun tai ohjelman uudelleen |
| `systemctl status [Palvelu]` | Näyttää palvelun tai ohjelman tilan |

Jos käyynistymiskokemmnon antamisen jälkeen ruudulle ei tule virheilmoituksia, palvelin on lähtenyt onnistuneesti käyntiin.

Voit tarkistaa tarkemmin palvelun tiedot seuraavalla komennolla:
``` SHELL
systemctl status nginx
```
Palvelimen verkkotoiminnan saa tarkistettua kirjoittamalla `localhost` selaimen osoitteeksi tai [`http://127.0.01`](http://127.0.01)