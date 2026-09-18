# Tietoa verkkosivusta

- **Debian** 13.6.x
- **VMware** workstation pro
- Käyttöjärjestelmä on asennettu Suomeksi. Se käyttää suomen kalenteriaikaa.

# NGINX-palvelimen asennus

>[!NOTE]
> Asennusprosessi toteutetaan **komentokehoitteen** kautta `root`-tunnuksella.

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