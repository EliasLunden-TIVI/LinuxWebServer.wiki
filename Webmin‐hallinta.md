# Webmin palvelun asennus

>[!WARNING]
> Tämä osuus vaatii **Curl**-työkalun. Jos sinulla ei ole valmiiksi **Curl**-työkalua, voit asentaa sen seuraavalla komennolla:

```SHELL
apt update
apt install curl
```

**Asentaaksesi Webmin työkalun, suorita seuraava komento **curl** työkalun avulla:**

```SHELL
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
```
>[!TIP]
> Tämä komento asentaa **curl** työkalun avulla tarvittavat tiedostot webminin Github-repositoriosta.

**Tämän jälkeen komentokehote pyytää sinua luomaan stable repositorion. Hyväksy pyyntö.**

```SHELL
Setup Webmin stable repository? (y/N) y
```

<img width="711" height="72" alt="image" src="https://github.com/user-attachments/assets/1cb02b69-c679-440b-861b-fe9b0c388c5a" />


**Seuraavaksi komentohekehote suosittelee sinua asentamaan itse **webmin** ja **webmin usermin** palvelut.**

```SHELL
apt-get install --install-recommends webmin usermin
```

Tämän jälkeen voit tarkistaa seuraavalla komennolla onko palvelu käynnissä:

```SHELL
status webmin
```

# Yhdistäminen

Voit nyt yhdistää sivulle hakuselaimesta. Sivun osoite on sinun oma IP osoite + 10000 

**Löydät virtuaalikoneen IP osoitteen oikeasaa yläkulmassa olevan verkkosymboolin alta.**

>[!TIP]
> Navigaatiojärjestys on: Verkkohallintapainike > Verkkotilan nuolipainike > Kiinteän yhteyden asetukset > Wired > Ratas / asetuskuvake

<img width="1716" height="600" alt="image" src="https://github.com/user-attachments/assets/ac8ff7c3-0a73-4d9e-8b63-16c2f1b90d8f" />

Kun yhdistät tälle sivulle sinun täytyy kirjautua sisään.

| Käyttäjätunnus | Salasana |
|---|---|
| root | Q2werty7 | 

Kun olet kirjautunut sisään, näät seuraavan näkymän:

<img width="1915" height="700" alt="image" src="https://github.com/user-attachments/assets/5a969723-3275-4825-860d-6659dea0c3ae" />

# Sivujen lisääminen

**Voit lisätä omat sivut ja resurssit resource manager tuökalulla.**

Vie `index.html` ja resurssi-tiedostot HTML kansioon.

<img width="1912" height="500" alt="image" src="https://github.com/user-attachments/assets/d9184128-95b0-4b2b-874d-c9760374cc9f" />

>[!TIP]
> Kansiorakenne HTML kansioon on seuraava Root kansiosta: var/www/html


Nyt kun palaat localhost sivulle ja päivität sen, näät sinun oman sivusi:

<img width="1708" height="600" alt="image" src="https://github.com/user-attachments/assets/469b5366-3e2f-45b6-9560-5a8ae40d8e29" />

Olet nyt onnistuneesti saanut lisättyä oman verkkosivusi NGINX palveluun.



