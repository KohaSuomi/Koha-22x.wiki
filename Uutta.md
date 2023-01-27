Alle on kerätty suomalaisten kannalta keskeisiä muutoksia, jotka on tullut versioihin 22.05 ja 22.11, eli niihin, jotka toukokuun 2023 versionvaihdossa tulevat mukaan.

## Uutta versiossa 22.05

[Yhteisön tiedote versiosta 22.05](https://koha-community.org/koha-22-05-released/)

### Yleistä

* Takaisin ylös -nappula
  * Pitkillä sivuilla näkyy Takaisin ylös -nappula

### Hankinta

* Tili-taulun sarakkeiden näkyvyyttä voi säätää.

* Toimittaja-haun tuloksissa pääsee helpommin muokkaamaan toimittajan tietoja. Epäaktiiviset toimittajat näkyvät eri tyylillä kuin aktiiviset toimittajat.

### Taustalla

* Taustatöihin mukaan indeksoinnit

* Kuittiin saa tulostettua asiakkaan viestiasetustyypin, eli millä tavalla asiakkaalle on lähtenyt viesti esim. noutoilmoituksesta.
  * https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30076
  * https://wiki.koha-community.org/wiki/Notices_and_Slips_Library#Hold_Slip_-_Print_patron_messaging_preference

### Autentikointi

* asiakastyypille voi asettaa salasanan vanhentumisjan päivissä. Käyttäjä saa sisään kirjautuessa ilmoituksen/linkin, jolla pääsee vaihtamaan salasanan. Periaatteessa toimii myös käyttäjätunnuksille, mutta yhteisön manuaalin mukaan salasanan vaihto tapahtuu opacin puolella ja Koha-Suomen kimpoissa ei ole Kohan oma verkkokirjasto käytössä. **Pitää testata**.

## Uutta versiossa 22.11

* Täysin uusittu vihreä ulkonäkö.
  * Fonttikoko monessa paikkaa pienempi, kaipaa säätöä.

* autoControlNumber  
  * 001:een biblionumber 
  * Toimii myös, kun lisätään tietue hankinnassa uudesta tyhjästä tietueesta 


* Desimaalierotin näkyy kaikilla näytöillä noudatten CurrencyFormat-asetusta 
  * Desimaalierottimena toimii edelleen piste tietoja syöttäessä. 

* ONLYMESSAGE-toiminto yhteisössä 

* Luettelointi-osioon "aloitussivu" 
  * Tänne siirretty luettelointiin liittyvät työkalut

#### Item bundles

#### Nideryhmät

Nideryhmillä voi nimensä mukaan ryhmittää niteitä yhteen ja ryhmään voi sitten tehdä varauksen, jonka voi täyttää mikä tahansa ryhmään kuuluva nide. Vaatii käyttäjäoikeuden manage_item_groups ja järjestelmäasetukset EnableItemGroups ja EnableItemGroupHolds

Nideryhmän tekeminen tietueelle
![kuva](https://user-images.githubusercontent.com/33121325/215065990-f4d5531d-bf88-4b54-b6b9-8c10316246e2.png)

Niteen lisääminen nideryhmään
![kuva](https://user-images.githubusercontent.com/33121325/215066589-3ae4d64d-0198-4b58-879d-08b1cbbf294a.png)

Varauksen tekeminen nideryhmään
![kuva](https://user-images.githubusercontent.com/33121325/215066175-2d2aff23-8b2f-4f5c-a522-56b5985a0c39.png)

Nideryhmään tehty varaus
![kuva](https://user-images.githubusercontent.com/33121325/215066322-b9cfad9e-a433-483a-b474-9a05daa7466e.png)

#### Tervetuloviestin lähetys asiakkaalle

Asiakkaalle voi lähettää tervetulosähköpostiviestin asiakkaan tiedoista käsin. Muita toimintoja -> Lähetä tervetulosähköposti
![kuva](https://user-images.githubusercontent.com/33121325/215068813-8221733b-5c9c-420c-b976-505de6566b8c.png)

Sähköpostiviestin ilmoituspohja on nimeltään WELCOME ja se löytyy Työkalut -> Ilmoitukset ja kuitit

Mahdollisia käyttötarkoituksia: uusille asiakkaille lähtetään kortin tekemisen jälkeen sähköpostiin tervetuloviesti, jossa kerrotaan kirjaston/kimpan keskeiset tiedot kuten mistä löytyy verkkokirjasto/käyttösäännöt/aukioloajat yms.


