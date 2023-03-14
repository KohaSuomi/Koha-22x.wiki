Tee seuraavat muutokset next-kannassa:

## IntranetUserCSS ja IntranetUserJS

Käy lisäämässä [IntranetUserCSS:ään](https://github.com/KohaSuomi/Koha-22x/wiki/IntranetUserCSS) ja [IntranetUserJS:ään](https://github.com/KohaSuomi/Koha-22x/wiki/IntranetUserJS) toimivat rimpsut. Poista kaikki vanhat ja lisää tarpeelliset rimpsut edellä olevien linkkien takana olevilta sivuilta. Vahvasti suostiteltavat ovat sellaisia, joilla lisätään jonkin toiminnallisuuden tarvitsema asia tai niillä varmistetaan tietojen oikeellisuus.

Vapaaehtoiset on sellaisia, jotka eivät ole yhdessä sovittujen käytäntöjen mukaisia (tai niistä ei ole sovittu  mitään) tai toiminnallisuus ei ole kaikilla käytössä, esim. Ceepos-kassa.

## Räätälöidyt rajaukset

Käy lisäämässä räätälöityihin rajauksiin Emokohde ja Osakohde. [Ohje rajausten tekemiseen](https://github.com/KohaSuomi/Koha-22x/wiki/Uutta#savedsearchfilters-eli-r%C3%A4%C3%A4t%C3%A4l%C3%B6idyt-rajaukset).

## Uudet järjestelmäasetukset

Käy läpi [uudet järjestelmäasetukset](https://github.com/KohaSuomi/Koha-22x/wiki/Uudet-j%C3%A4rjestelm%C3%A4asetukset). Osasta on jo suositus olemassa, mutta työ on vielä kesken.

Käy sallimassa kaksivaiheinen kirjautuminen järjestelmäasetuksessa TwoFactorAuthentication. Kaksivaiheista kirjautumista suositellaan käytettäväksi superlibrarian-tunnuksilla, jos se vain on mahdollista.

**HUOM!** Jos teet tuotantoon muutoksia järjestelmäastuksiin, tee sama muutos myös next-kantaan samantien. Alustavasti on sovittu, että järjestelmäasetukset kopioidaan nextiltä tuotantoon versionvaihdon aikaan.

## Päivitettävät vanhat järjestelmäasetukset

Asiakastietoihin on tullut uusia kenttiä kuten middle name ja pronouns. Piilota uudet kentät tarvittaessa BorrowerUnwantedFields-järjestelmäasetuksessa.

## Kuitit ja tulosteet

Käy läpi uudet [kuitti- ja viestipohjat](https://github.com/KohaSuomi/Koha-22x/wiki/Kuitit-ja-tulosteet), jotta sinne ei jää englanninkielisiä Koha-yhteisön oletustekstejä.

### Päivitysloki

Aika | Muutos
--- | ---
7.3.2023 klo 15.39 | Lisätty Päivitettävät vanhat järjestelmäasetukset -otsikko.
