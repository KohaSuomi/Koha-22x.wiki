Alle on kerätty suomalaisten kannalta keskeisiä muutoksia, jotka on tullut versioihin 22.05 ja 22.11, eli niihin, jotka toukokuun 2023 versionvaihdossa tulevat mukaan.

# Uutta versiossa 22.05-22.11

[Yhteisön tiedote versiosta 22.05](https://koha-community.org/koha-22-05-released/)

[Yhteisön tiedote versiosta 22.11](https://koha-community.org/koha-22-11-released/)

## Yleistä


### Täysin uusittu vihreä ulkonäkö

Fonttikoko on monessa paikkaa pienempi. "Pikakorjauksena" kannattaa käyttää selaimen zoomaustoimintoja eli ctrl+ ja ctrl-. Zoomaus ei ole optimaalinen kaikissa tapauksissa, esim. päivämääräkentät eivät suurene samassa suhteessa kuin niiden sisällä olevat numerot.

### Desimaalierotin näkyy kaikilla näytöillä noudattaen CurrencyFormat-asetusta 
  
Desimaalierottimena toimii edelleen piste tietoja syöttäessä. 

### Sivut-toiminto

Työkaluissa on uusi Sivut-toiminto, jolla voi tehdä omia sivuja Kohaan.

Sivujen ylläpito
![kuva](https://user-images.githubusercontent.com/33121325/216358772-e38e10b2-aab5-4a67-a224-7e062a89e8b2.png)

Testisivu
![kuva](https://user-images.githubusercontent.com/33121325/216358989-cd17e371-b2db-4bb8-85ba-b1c39e2e3d05.png)

## Hankinta

### Tili-taulukon sarakkeiden näkyvyyttä voi säätää.

Hankinnat-osion etusivulla olevan tili-taulukon sarakkeiden näkyvyyttä voi säätää.

![kuva](https://user-images.githubusercontent.com/33121325/217510648-8dd35cf0-9c6a-43d6-902e-8cdeb5f30441.png)

### Toimittaja-haun tuloksissa pääsee helpommin muokkaamaan toimittajan tietoja

Toimittaja-haun tuloksissa pääsee helpommin muokkaamaan toimittajan tietoja.

![kuva](https://user-images.githubusercontent.com/33121325/217511473-5b78a729-3686-4882-b9a8-75680d097a7d.png)

Epäaktiiviset toimittajat näkyvät eri tyylillä kuin aktiiviset toimittajat.

![kuva](https://user-images.githubusercontent.com/33121325/217511868-db9b2da1-bfed-446a-984e-eb922b7cea4c.png)


## Kuvailu ja niteiden käsittely

### Tietueelle automaattisesti biblionumber 001:een

Järjestelmäasetukselle autoControlNumber voi määritellä asetetaanko biblionumber automaattisesti kuvailutietueen 001:een tallennuksen yhteydessä. Toimii myös, kun lisätään tietue hankinnassa uudesta tyhjästä tietueesta.

Tarpeellisuus: Pakollinen

### Kuvailu-osioon "aloitussivu" 
  
Tänne siirretty luettelointiin liittyvät työkalut.

### Niteille "nidearvopohjat"

Niteiden lisäykselle voi tehdä "nidearvopohjia". Niteelle valitaan halutut arvot ja valitaan nidemuokkaustaulukon alapuolelta "Tallenna pohjana".
![kuva](https://user-images.githubusercontent.com/33121325/216349860-bd19779a-e805-4ed2-957a-a2156dd248b8.png)

Pohjalle pitää antaa nimi. Sen voi jakaa myös muiden käyttöön.
![kuva](https://user-images.githubusercontent.com/33121325/216349940-c330e811-683f-4daf-a4b2-ac7b6457536a.png)

Kun luodaan uutta nidettä, nidetietojen yläpuolelle tulee ehdolle mahdollisuus käyttää pohjaa. Valitse haluttu pohja ja klikkaa _Käytä pohjaa_. Uuden niteen kentät täyttyvät tallennetuilla arvoilla.

![kuva](https://user-images.githubusercontent.com/33121325/216350507-64b94c5d-a12c-4660-908f-710e42f92bf3.png)

### ApplyFrameworkDefaults

Asetuksella määritetään, milloin käytetään luettelointipohjan oletusarvoja. Vaihtoehdot ovat:
* uutta tietuetta kuvailtaessa
* kun vaihdetaan kuvailupohja muokatessa olemassa olevaa kuvailutietuetta
* kun luodaan olemassa olevasta tietueesta kopio
* kun tuodaan tietue z39.50-rajapinnan kautta

![kuva](https://user-images.githubusercontent.com/33121325/218450845-9e63f9bc-1544-4351-b6e4-9ea800025fb4.png)


## Taustalla

### Taustatöihin mukaan indeksoinnit

Indeksoinnit tallentuvat taustatöiden jonoon.

### Kuittiin saa tulostettua asiakkaan viestiasetustyypin 

eli millä tavalla asiakkaalle on lähtenyt viesti esim. noutoilmoituksesta.
  * https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30076
  * https://wiki.koha-community.org/wiki/Notices_and_Slips_Library#Hold_Slip_-_Print_patron_messaging_preference

### ONLYMESSAGE-toiminto yhteisössä 

UpdateNotForLoanStatusOnCheckin-järjestelmäasetuksessa ollut Koha-Suomen toiminto ONLYMESSAGE, jolla näytetään ei lainata -tilan kuvaus palautuksessa on päätynyt nyt myös yhteisöversioon.

## Autentikointi

### Salasanalle vanhentumisaika

Asiakastyypille voi asettaa salasanan vanhentumisjan päivissä. Käyttäjä saa sisään kirjautuessa ilmoituksen/linkin, jolla pääsee vaihtamaan salasanan. Periaatteessa toimii myös käyttäjätunnuksille, mutta yhteisön manuaalin mukaan salasanan vaihto tapahtuu opacin puolella ja Koha-Suomen kimpoissa ei ole Kohan oma verkkokirjasto käytössä. **Pitää testata**.


### Kaksivaiheinen kirjautuminen

Kohaan on lisätty virkailijaliittymään tuki [kaksivaiheiselle kirjautumiselle](https://koha-community.org/manual/22.11/en/html/patrons.html#two-factor-authentication-staff-label).

Ehdotus: käyttöön ainakin superlibrarian-oikeuksilla oleville tunnuksille?

### Tuki laajemmin erilaisille SSO-kirjautumispalveluille

Setting up Single Sign On (SSO) authentication in Koha is now easier than ever.

There are different protocols (agreed set of rules) for implementing SSO. Traditionally, the Koha community has used SAML protocol SSO. However, with this enhancement it is now easier than ever to implement SSO using the OAuth and OIDC (OpenIDConnect) protocols.

Koha is no longer tied to using Google as the Identity Provider (application storing user information), it's now possible to integrate with other identity providers, and not just one at a time.

Lähde: https://www.catalyst.net.nz/blog/release-of-koha-2211

## Varaukset

### RealTimeHoldsQueue

https://bywatersolutions.com/education/koha-22-05-new-holds-functionality

[Bug 29346](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29346) Real-time holds queue update - Sponsored by Montgomery County Public Libraries
This enhancement adds a new system preference called RealTimeHoldsQueue: “[Enable/Disable] updating the holds queue in real time.” Setting to Enable will make the Holds queue update in realtime by using a background job. Updates to the queue are triggered by actions on a bib with holds including including items being checked in or out, items being added, or holds on the bib being canceled, modified, or filled. When one of those triggers occurs, Koha will use background jobs to update the queue for that specific bib only without rebuilding the entire queue. This means that the queue will not update for bibs that aren't triggered until one of those prompts occur, unless libraries are also running the build_holds_queue cron.

### Nideryhmät

Nideryhmillä voi nimensä mukaan ryhmittää niteitä yhteen ja ryhmään voi sitten tehdä varauksen, jonka voi täyttää mikä tahansa ryhmään kuuluva nide. Vaatii käyttäjäoikeuden manage_item_groups ja järjestelmäasetukset EnableItemGroups ja EnableItemGroupHolds

Nideryhmän tekeminen tietueelle
![kuva](https://user-images.githubusercontent.com/33121325/215065990-f4d5531d-bf88-4b54-b6b9-8c10316246e2.png)

Niteen lisääminen nideryhmään
![kuva](https://user-images.githubusercontent.com/33121325/215066589-3ae4d64d-0198-4b58-879d-08b1cbbf294a.png)

Varauksen tekeminen nideryhmään
![kuva](https://user-images.githubusercontent.com/33121325/215066175-2d2aff23-8b2f-4f5c-a522-56b5985a0c39.png)

Nideryhmään tehty varaus
![kuva](https://user-images.githubusercontent.com/33121325/215066322-b9cfad9e-a433-483a-b474-9a05daa7466e.png)

###  OPACAllowUserToChangeBranch

Järjestelmäasetuksella OPACAllowUserToChangeBranch voidaan määrittää, minkä "ei odottavien" -varausten noutokirjaston asiakas voi muuttaa. Vaihtoehtoja ovat Pending, In transit ja Suspended. Näistä kannattaa valita ainakin suspended, mutta pitää varmistaa asetuksen toimivuus Finnan kanssa.

### Noudettavissa olevat varaukset -raportille varauksen vanhenemispäivä

Noudettavissa olevat varaukset -raportille on lisätty uusi sarake, jossa näytetään varauksen vanhenemispäivä.
![kuva](https://user-images.githubusercontent.com/33121325/216627456-ab4878a8-7aa6-4cfb-8a0f-1b6691016228.png)

### Varausjono-raportille asiakastyyppi

Varausjono-raportille on mahdollista saada näkyville omaan sarakkeeseen varaajan asiakastyyppi.
![kuva](https://user-images.githubusercontent.com/33121325/216628515-28042e14-5a18-46b1-9641-6471bbf0f7ea.png)


### Asiakkaan tiedoissa varaukset-välilehdelle nidetyyppi näkyviin

Asiakkaan tietoihin/lainaukseen varaukset-välilehdelle on lisätty Nidetyyppi-sarake, johon tulee näkyviin nidetyyppi, kun varaus on jäänyt kiinni. Jos varaus on nidevaraus, näkyy nidetyyppi silloin myös ennen kiinnijäämistä.

![kuva](https://user-images.githubusercontent.com/33121325/217239513-03398cf9-9e40-4858-9bd1-fe6e725646ab.png)

### Varauksenteko-sivulle lisätty tekijä-tieto

Kun tekee varausta, näytetään varauksenteko-sivulla nyt nimekkeen lisäksi myös tekijätieto:

![kuva](https://user-images.githubusercontent.com/33121325/217240485-566f9e55-6846-4e37-84d9-aa7d57e974d5.png)

### Varausmuistutuksen lähetykseen lähetä vain kerran -vaihtoehto

Tällä hetkellä kun lähetetään varausmuistutuksia, lähetetään viesti joka päivä, jos muistutus halutaan lähettää esim. 3 päivää ennen viimeistä noutopäivää. Jatkossa voidaan määrittää, että ilmoitus lähetetään vain sinä päivänä, mitä on määritetty. Eli viesti lähtee kerran esim. 3 päivää ennen viimeistä noutopäivää.

### Oletussäännöt noudettavissa olevien varausten peruutukselle

Laina- ja maksusäännöissä on uusi osio _Oletussäännöt noudettavissa olevien varausten peruutukselle_, jolla voi määrittää asiakastyyppikohtaisesti, voiko asiakas peruttaa noudettavissa olevan varauksen.

![kuva](https://user-images.githubusercontent.com/33121325/234830479-304ab3ec-708f-41f7-b709-ddfaa15270a5.png)

Finna ei tue tätä ominaisuutta, joten se ei toimi meidän kokoonpanossa.

Lisätty: 27.4.2023

## Lainaus ja palautus

### Item bundles

Itemn bundles -toiminnolla voidaan tehdä tietueita ja siihen niteitä, joihin voi yhdistää muiden tietueiden niteitä "paketeiksi". Esim. kirjakassi, johon kerätään tiettyyn aiheeseen liittyvää aineistoa ja kassi lainataan pakettina, eikä yksittäisiä niteitä tarvitse erikseen lainata asiakkaalle. Tietueella pitää olla nimiössä merkkipaikalla 7 arvo c, jotta nidepaketteja voi lisätä tietueelle. 

Pakettia palauttaessa virkailijan pitää vahvistaa, että kaikki pakettiin kuuluvat niteet ovat läsnä.

Liittyy järjestelmäasetukset BundleLostValue ja BundleNotLoanValue.

[Kuvaus yhteisön manuaalissa](https://koha-community.org/manual/22.11/en/html/circulation.html#circulating-bundles).

###  AllowSetAutomaticRenewal 

Asetuksella voi määrittää piiloon automaattinen uusinta -täpän lainauksessa. Korvaa aiemman IntranetUserCSS:ään lisätyn piilotuksen.

### AutomaticConfirmTransfer

Järjestelmäasetus, jossa valitaan, vahvistetaanko niteen kuljetus automaattisesti, jos kuljetuspoppari "ohitetaan".

## Asiakkaat

### Tervetuloviestin lähetys asiakkaalle

Asiakkaalle voi lähettää kahdella tapaa tervetuloviestin.

#### Asiakkaan tiedoista käsin

Asiakkaalle voi lähettää tervetulosähköpostiviestin asiakkaan tiedoista käsin. Muita toimintoja -> Lähetä tervetulosähköposti
![kuva](https://user-images.githubusercontent.com/33121325/215068813-8221733b-5c9c-420c-b976-505de6566b8c.png)

Sähköpostiviestin ilmoituspohja on nimeltään WELCOME ja se löytyy Työkalut -> Ilmoitukset ja kuitit

Tähän liittyy myös järjestelmäasetus AutoEmailNewUser Älä lähetä sähköpostitervehdystä|Lähetä sähköpostitervehdys juuri lisättyjen asiakkaiden sähköpostiosoitteisiin.

Mahdollisia käyttötarkoituksia: uusille asiakkaille lähtetään kortin tekemisen jälkeen sähköpostiin tervetuloviesti, jossa kerrotaan kirjaston/kimpan keskeiset tiedot kuten mistä löytyy verkkokirjasto/käyttösäännöt/aukioloajat yms.

#### Automaattisesti, kun asiakas luodaan

AutoEmailNewUser ja AutoEmailPrimaryAddress asetuksissa määritetään, lähetetäänkö tervetuloviesti automaattisesti ja mihin asiakkaan osoitteeseen se lähetetään.

### DisplayClearScreenButton-järjestelmäasetuksessa uusia vaihtoehtoja

DisplayClearScreenButton-järjestelmäasetukseen on tullut uusia vaihtoehtoja. Nyt siellä voi valita näytetäänkö tyhjennysnappi vai ei ja lisäksi valita "Show print slip and clear screen buttons" sekä "Show print quick slip and clear screen buttons". Eli käytännössä voi valita, tulostetaanko printteripainikkeesta asiakkaan lainakuitti (kaikki lainat) vai pikakuitti (tänään lainatut).

![kuva](https://user-images.githubusercontent.com/33121325/215079010-a6dc665a-49a4-439f-80cb-abeb8e7749b6.png)

### Patron restrictions

Ylläpito -> Patron restrictions
![kuva](https://user-images.githubusercontent.com/33121325/215767969-8769f541-7b72-401a-8fa4-ad25de39a7a1.png)

Toiminnolla voi lisätä asiakasrajoitetyyppejä, jotka näkyvät asiakkaan Rajoitukset-välilehdellä.
![kuva](https://user-images.githubusercontent.com/33121325/215767707-ee61aadf-593a-40ec-a7c5-8ab432cc91f0.png)

Jotta näkyvät asiakkaan rajoitukset-sivulla, pitää järjestelmäasetuksessa PatronRestrictionTypes olla Allow.

[Koha-manuaali](https://koha-community.org/manual/22.11/en/html/administration.html#patron-restrictions)

### NotifyPasswordChange

NotifyPasswordChange-asetuksella määritetään, lähetetäänkö asiakkaalle sähköpostiviesti, kun hänen salasanansa vaihtuu. Viestissä käytetään viestipohjaa PASSCHANGE.

### Aikuisasiakastyypin voi määrittää huollettavaksi

Aikuisasiakastyypin voi määrittää huollettavaksi asiakastyyppien ylläpidossa. Aiemmin asiakastyyppi piti määrittää lapsi-tyyppiseksi, jotta asiakkaan lisäys/muokkausnäytölle tuli mahdollisuus lisätä asiakkaalle takaaja. Tätä voi käyttää esim. Huollettava muu kuin lapsi -asiakastyypillä.

![kuva](https://user-images.githubusercontent.com/33121325/216356296-0be5b1db-a643-4026-8db6-d912aaed1e05.png)
(Kuva englanniksi, koska suomenkielisessä versiossa oli käännösvirhe)

### Ilmoitukset-välilehteä selkeytetty

Ilmoitukset-välilehdellä on selkeytetty yksittäisen viestin näyttämistä.
![kuva](https://user-images.githubusercontent.com/33121325/216629917-ffbad8f1-6db4-4140-ae38-9f36d6b23403.png)

Jos viestin lähetys on epäonnistunut, on esikatselussa myös Lähetä uudelleen -nappula.
![kuva](https://user-images.githubusercontent.com/33121325/216630137-9e2aeec0-35ed-49c0-b0bb-148717f3e653.png)

### Show fines to guarantor/Näytä maksut huoltajalle -riville oma tunniste

Asiakkaan tiedot-sivulla on lisätty Show fines to guarantor -riville on tunniste, jolloin sen käsittely esim. IntranetUserCSS-asetuksessa on helpompaa. Tämä rivi lienee monessa kimpassa jo nyt piilotettu.

### RetainPatronsSearchTerms

Asetuksella voi määrittää, tyhjennetäänkö vai ei asiakashakukenttä lainauksessa ja asiakashaussa.

## Maksut

### RequirePaymentType

Asetuksella voi määrittää maksua vastaanotettaessa Maksutyypin valinnan pakolliseksi.

![kuva](https://user-images.githubusercontent.com/33121325/217827836-481f2af2-14c9-4f9a-b8ad-11a69c7c824e.png)


## Tiedonhaku

### SavedSearchFilters eli Räätälöidyt rajaukset

Hakufilttereillä voi luoda tiedonhaussa linkkejä fasettien yläpuolelle tallennettuihin hakuihin. Tällä voisi toteuttaa esim. Emokohde/osakohde-fasetin. Vaatii käyttäjäoikeuden _manage_search_filters_.

![kuva](https://user-images.githubusercontent.com/33121325/215780726-13ab6f40-1445-45eb-a498-67aaca13caa9.png)

Ohje: 
* Laita päälle SavedSearchFilters-järjestelmäasetus. 
* Tee haku bib-level:("a") -> Klikkaa hakutuloslistan saatuasi _Tallenna haku rajauksena_ 
![kuva](https://user-images.githubusercontent.com/33121325/222130824-f0a74f08-b16f-4ddf-9d0d-50fa3598d88c.png)
  * Laita rasti kohtaan _Näytä virkailijaliittymässä?_
  * Anna haulle nimi **Osakohde** tai **Rajaa osakohteisiin** ja tallenna. 
  * Voit myös korvata jonkin aiemman rajauksen, jos olet harjoitellut tekemistä aiemmin.
* Tee uusi haku bib-level:("m") -> Klikkaa _Tallenna haku rajauksena_ 
![kuva](https://user-images.githubusercontent.com/33121325/222131310-15e9b6f7-ec88-4872-ac43-815ac7e6be92.png)
  * Laita rasti kohtaan _Näytä virkailijaliittymässä?_
  * Anna haulle nimi **Emokohde** tai **Rajaa emokohteisiin** ja tallenna.
  * Voit myös korvata jonkin aiemman rajauksen, jos olet harjoitellut tekemistä aiemmin.
* Rajauksia voi muokata jälkikäteen Ylläpito -> Haun rajaukset

**Huom!** Jos haluat rajauksiin laajemmin mukaan eri tyyppisiä tietueita, niin 
* emokohderajauksen voi tehdä myös tästä hausta: bib-level:m OR bib-level:c OR bibl-level:i OR bib-level:s
* osakohderajauksen voi tehdä myös tästä hausta: bib-level:a OR bib-level:b OR bibl-level:d

###  StaffHighlightedWords

StaffHighlightedWords-järjestelmäasetuksella määritetään korostetaanko virkailijaliittymässä haun tuloksissa haettu/haetut termit.
![kuva](https://user-images.githubusercontent.com/33121325/216061306-0ea3d726-a85a-455f-978a-46ddc98c6018.png)

### IntranetAddMastheadLibraryPulldown

Järjestelmäasetuksella IntranetAddMastheadLibraryPulldown voi määritellä näytetäänkö ns. pikahaussa alasvetovalikko kirjastoista.
![kuva](https://user-images.githubusercontent.com/33121325/216064725-906712b6-a69b-4179-af9e-76a713a3d6d0.png)

### Tarkassa haussa "Muokkaa hakua" -linkki

Tarkan haun jälkeen hakutuloksissa näytetään tulostaulukon yläpuolella Muokkaa hakua -linkki, jolla voi palata muokkaamaan tekemäänsä tarkkaa hakua.

![kuva](https://user-images.githubusercontent.com/33121325/217170057-380e8603-9c11-4ebd-926d-ddd38b29a1d9.png)

### Hakutuloksista hakeminen

Hakutuloslistalta pystyy hakemaan taulukon yläpuolella olevalla Hae tuloksista -kentällä. Tällöin hakutuloksia rajataan kenttään kirjoitetulla termillä.

Hakutulos

![kuva](https://user-images.githubusercontent.com/33121325/217170542-29b8bd84-0d62-4970-b71f-ab2886604324.png)

Rajattu tulos

![kuva](https://user-images.githubusercontent.com/33121325/217170765-14446b56-de38-4238-a021-da8888660817.png)


### Nidehaun tuloksiin eräpäivä

Nidehaun tuloksiin on lisätty uusi sarake, jossa kerrotaan lainan eräpäivä, mikäli nide on lainassa.

![kuva](https://user-images.githubusercontent.com/33121325/217238677-996445c5-9d7a-48c7-abb7-51ccedbb4b58.png)

### RetainCatalogSearchTerms

Asetuksella valitaan, tyhjennetäänkö vai ei pikahakukenttä haun jälkeen.

## SIP2

SIP2-rajapintaan liittyen on kaksi uutta järjestelmäasetusta

### SIP2SortBinMapping

Use the following mappings to determine the sort_bin of a returned item.
The mapping should be of the form 'branchcode:item field:comparator:item field value:sort bin number', with one mapping per line.
- 'branchcode' is the location where the checkin is being performed (i.e. branch assigned to SIP user)
- 'item field' is a database column in the items table
- 'comparator' is the type of comparison, possible values are: eq,<,<=,>,>=,ne
- 'item field value' is the value to compare against the value in the specified 'item field'
- 'sort bin number' is the expected return value in the CL field of the SIP response for an item matching a rule

NOTE: Specifying 'item_field_value' with a leading '\$' and an item field name will use the value of that field in the item for comparison:
i.e. \$holdingbranch

Examples:
CPL:itype:eq:BOOK:1 - Will return sort bin 1 for an item of itemtype 'BOOK' returned to CPL.
CPL:itemcallnumber:<:339.6:3 - Will return sort bin 3 for an item with a callnumber less than 339.6 returned to CPL .
CPL:homebranch:ne:\$holdingbranch:X - Will return sort bin 'X' for an item returned to CPL where the holdingbranch is not equal to the homebranch (i.e. any item belonging to a different branch than CPL).

### UseLocationAsAQInSIP
Use homebranch/permanent_location for AQ field in SIP protocol.

### SIP-konfiguraatiossa voi määrittää, jääkö varaus kiinni

SIP-tunnusten konfiguraatioon (palvelimella) on lisätty holds_get_captured-asetus, jolla voi jääkö varaukset kiinni palautettaessa SIPin kautta. SIP-laitteelle menee tieto, että niteeseen kohdistuu varaus, mutta nide ei jää kiinni varaukseen, eikä mene kuljetukseen. Varaukset jäävät kiinni vasta henkilökunnan palautettua niteen.

## Raportit

### Automaattisesti linkkejä raportin tuloksiin

Jos raportin sarakkeissa on borrowernumber, cardnumber, itemnumber tai biblionumber, tekee Koha automaattisesti linkin asiakkaaseen, niteeseen ja tietueeseen:

![kuva](https://user-images.githubusercontent.com/33121325/216981502-a27cee0e-a5d4-4bcc-8d4d-208b575cf9ba.png)

Tunnisteiden valikot:

![kuva](https://user-images.githubusercontent.com/33121325/216983388-3ba599e9-3911-4f33-bfb6-59899e97ed30.png)


## Kausijulkaisut

### Kausijulkaisutilaukselle voi määrittää kokoelmakoodin

Kausijulkaisutilaukselle voi määrittää myös kokoelmakoodin.

![kuva](https://user-images.githubusercontent.com/33121325/217204571-1f509509-67b1-489a-ad6e-a1ad3b16f3ae.png)

### Vastaanottopäivä täyttyy automaattisesti tallennettaessa

Kausijulkaisujen vastaanottoon on tehty muutos, että vastaanottopäivä (hankintapäivä) täyttyy automaattisesti tallennettaessa. Tähän liittyvässä [bugzilla-tiketissä](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29815) tuodaan esille sellainen ongelma, että toiminto aktivoituu myös esim. tietueen perustiedot-näytöltä niteitä lisätessä. Alkuperäisenä tarkoituksena on ilmeisesti ollut, että ne kentät, joihin on kytketty dateaccessioned.pl-liitännäinen täyttyy automaattisesti. Ilmeisesti joissain kirjastoissa samaa pluginia on käytetty myös muissa päivämääräkentissä ja se on aiheuttanut ongelmia.

Tätä kannattaa testata huolellisesti erilaisissa niteen muokkaus/lisäystoiminnoissa (esim. erämuokkaus).

## Muut toiminnot

### CurbsidePickup eli Noutopalvelu

Toiminnolla voi sopia asiakkaiden kanssa "noutoaikoja". Toiminto on todennäköisesti luotu korona-aikaan, jolloin kirjastoihin ei päästetty asiakkaita sisään. Järjestelmäasetuksella CurbsidePickup toiminnon saa päälle. Vaatinee toimiakseen Kohan oman opacin.

[Ollut aiemmin liitännäinen](https://bywatersolutions.com/education/curbside-pickup-plugin)

1. Toiminto laitetaan päälle järjestelmäasetuksella _CurbsidePickup_
2. Ylläpitoon tulee _Asiakkaat ja lainaus_ -osioon uusi kohta _Noutopalvelu_
3. Noutopalvelu laitetaan päälle kirjastokohtaisesti. Valitse kirjasto ja tee sille tarvittavat määritykset:
![kuva](https://user-images.githubusercontent.com/33121325/222735470-024641e4-1833-4254-87ca-c244ef777077.png)
4. _Noutopalvelu_-toimintoon pääsee joko _Lainaus ja palautus_ -sivulla tai asiakkaan tiedoista _Ajasta nouto_ -napin kautta.
![kuva](https://user-images.githubusercontent.com/33121325/222735846-dc0d99f4-7df0-4e04-a556-41a02acfc8ad.png)
tai
![kuva](https://user-images.githubusercontent.com/33121325/222735941-f580cb90-0773-4928-92c5-7383ae5dad03.png)
5. Ajasta nouto. Jos asiakkaalla on varauksia noudettavissa, näkyy ne ajastuksessa.
![kuva](https://user-images.githubusercontent.com/33121325/222736293-8615270d-181a-40b3-9cd8-eb803a09db65.png)
6. Ajastetut näkyvät _Valmisteltavat_-välilehdellä.
![kuva](https://user-images.githubusercontent.com/33121325/222736985-dcb251b7-b65b-4d33-a1c6-744840b4db22.png)




### e-Resource management (ERM)

Versioon 22.11 on lisätty ERM-tuki. Kuvaus [Koha-manuaalissa](https://koha-community.org/manual/22.11/en/html/erm.html).


###  ListOwnershipUponPatronDeletion ja ListOwnerDesignated

Asetuksilla voi määrittää, mitä tehdään julkisille listoille, kun niiden omistaja poistetaan. Jos listat siirretään toiselle käyttäjälle, voi asetukseen määrittää kenelle ne siirretään. Jos ListOwnerDesignated jätetään tyhjäksi, voi poistaja valita, kenelle lista siirretään.

### Nidehaun räätälöityjen kenttien hallinta

Nidehaun räätälöityjen kenttien hallintaa on muutettu niin, että osakenttää ei enää tarvitse valita alasvetovalikosta. Siihen voi nyt itse kirjoittaa kirjaimen, mikä sallii myös esim. isojen kirjaimien käytön.

![kuva](https://user-images.githubusercontent.com/33121325/217169046-a2c3bd9c-b522-466f-a8cf-e5851a3e8827.png)

### Taulujen asetukset -sivulla voi määrittää taulun rivien oletusmäärän ja -järjestyksen

Taulujen asetukset -sivulle ylläpidossa on lisätty osalle tauluista mahdollisuuden määrittää taulun rivien oletusmäärä ja minkä sarakkeen mukaan tiedot oletuksena järjestetään.

![kuva](https://user-images.githubusercontent.com/33121325/217244266-3cbe59b1-1f0c-4b16-bb0c-4de1c3f130aa.png)

### Niteen automaattinen muokkaus iän mukaan noudattamaan muitakin kuin dateaccessioned-kenttää

Niteen automaattiseen muokkaukseen iän mukaan on lisätty mahdollisuus määrittää, että ikä lasketaan muusta päivämääräkentästä kuin hankintapäivästä. Valittavana on niteen muut päivämääräkentät kuten datelastseen, replacementpricedate.

![kuva](https://user-images.githubusercontent.com/33121325/217254083-e18ef80c-682b-4388-835d-7adf42997010.png)

### AllowRenewalIfOtherItemsAvailable -asetuksen toimivuutta parannettu

Jos AllowRenewalIfOtherItemsAvailable -järjestelmäasetus on päällä, voi asiakas uusia varatun tietueen lainan, jos tietueessa on muita niteitä, jotka voi täyttää varauksen. Tämä asetus on kuitenkin aiheuttanut saatavuuslaskentaan suorituskykyongelmia ja se on jouduttu ottamaan pois päältä. Nyt sen toimivuutta on parannettu, joten tätä ehkä kannattaisi testata uudessa versiossa.


## Päivitysloki

Pvm | Muutos
--- | ---
27.4.2023 klo 13.08 | Lisätty Varaukset-osioon Oletussäännöt noudettavissa olevien varausten peruutukselle