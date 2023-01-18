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

* item bundles
* nideryhmät (ent. volumes)
