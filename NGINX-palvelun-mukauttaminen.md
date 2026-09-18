Seuraavaksi käsitellään NGINX palvelun muokkaamista.

**Ensin käyttäjän täytyy navigoida NGINX pavelun kansioon seuraavilla komennoilla:**



```SHELL
cd ~
```

```SHELL
cd /etc/nginx

```

Nyt olemme NGINX kansiossa. Voit nyt muokata tarvittavia ominaisuuksia, kuten aktiivisia sivuja.

**Default-sivun muokkaaminen**

```SHELL
cd /etc/nginx/sites-enabled
cat default

```

>[!TIP]
> `cat` komennolla voi lukea tiedoston sisällön. `nano` komennolla voi muokata tiedoston sisältöä.