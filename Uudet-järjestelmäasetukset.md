Lista uusista järjestelmäasetuksista

## 22.05

* [AllowSetAutomaticRenewal](https://github.com/KohaSuomi/Koha-22x/wiki/Uutta#allowsetautomaticrenewal)
  * Suositus: Don't allow
* AuthorityXSLTResultsDisplay
  * Suositus: Ei täytetä asetukseen mitään
* EDIFACT
  * Suositus: Käytä
  * Tällä laitetaan päälle ja pois EDIFACT-ominaisuus, meillä hyödynnetään tätä EDItX-sanomien katseluun.
* EdifactLSQ
  * Suositus: ei merkitystä
* EmailOverduesNoEmail
  * Suositus: Älä lähetä
* EnableExpiredPasswordReset
  * Salasanan vanhentumistoiminto vaatii Kohan opacin, joten tätäkään ei voi käyttää.
* GenerateAuthorityField667
  * Suositus: Ei tarvittane tähän mitään, koska auktoriteettitietueita käytetään tosi vähäisesti
* GenerateAuthorityField670
  * Suositus: Ei tarvittane tähän mitään, koska auktoriteettitietueita käytetään tosi vähäisesti
* OPACMandatoryHoldDates
  * Ei vaikutusta Finnaan
  * Suositus: Ei varauspvm:ää
* OPACSuggestionAutoFill
  * Suositus: Disable, käyttää Googlen palvelua, jota ei ole meillä käytössä.
* OpacAdvancedSearchTypes
  * Suositus: ei tarvitse täyttää, Opac ei ole käytössä.
* PatronSelfModificationMandatoryField
  * Suositus: liittyy asiakkaiden itsenäiseen rekisteröitymiseen asiakkaaksi opacin kautta. Ei tarvetta valita mitään.
* RealTimeHoldsQueue
  * Selvitettävä, miten toimii
* RecallsLog
  * Suositus: Ei tarpeellinen
* RecallsMaxPickUpDelay
  * Suositus: Ei tarpeellinen
* RequireCashRegister
  * Ei merkitystä, jos Cash Register -toiminto ei ole päällä.
* RequirePaymentType
  * Suositus: harkinnan mukaan
* SIP2SortBinMapping
  * Selvitettävä, miten toimii.
* ShowHeadingUse
  * Suositus: ei liene tarpeen
* StaffHighlightedWords
  * Suositus: kimpan mieltymyksen mukaan
* TwoFactorAuthentication
  * Asiantuntijaryhmän suositus: superlibrarian-tunnuksilla olisi hyvä ottaa käyttöön kaksivaiheinen tunnistautuminen, jos se on mahdollista. Vaatii henkilökohtaisen älytyöpuhelimen. Asetukseen valinta "Salli".
* UseRecalls
  * Suositus: Ei käytetä. [Recalls](https://www.catalyst.net.nz/blog/how-to-do-recalls-with-koha) ovat jonkin sorttisia korkean prioriteetin varauksia lainassa olevaan aineistoon. Niillä voidaan keskeyttää toisen asiakkaan laina-aika ja vaatia nide takaisin ja noudettavaksi recallin tekijälle. Ei sovellu yleisten kirjastojen toimintaan.

## 22.11

* ApplyFrameworkDefaults
  * Asetuksella määritetään, milloin käytetään luettelointipohjan oletusarvoja.
  * Kuvailuryhmän päätös: ”uutta tietuetta kuvailtaessa” (when cataloguing new records)
* AuthorityXSLTOpacResultsDisplay
  * Suositus: ei tarpeellinen
* AutoLinkBiblios
  * Suositus: testattava
  * This system preference determines whether or not Koha will attempt to link terms in authority controlled field to existing authority records upon saving a new bibliographic record. If set to «Do», Koha will search in the thesaurus to find a matching authority record. If it finds one, it will link it. If it finds more than one, LinkerModule will determine which one is linked.
  * Tarpeellinen ehkä Tätissä?
* AutomaticWrongTransfer
  * Tällaista ei taida olla olemassa, koska tästä ei löydy mistään muualta mainintaa kuin release noteseista.
  * Kuuluisikohan olla AutomaticConfirmTransfer, jossa valitaan, vahvistetaanko kuljetus automaattisesti, jos kuljetuspoppari "ohitetaan".
* BundleLostValue
  * konversioskripti on lisännyt LOST-auktorisoituun arvoon uuden arvon tätä varten ja se on kirjattu tähän järjestelmäasetukseen. Käy muuttamassa arvon kuvaus suomenkieliseksi. Kentän voinee tyhjentää, jos toiminnallisuutta ei oteta käyttöön.
* BundleNotLoanValue
  * konversioskripti on lisännyt NOT_LOAN-auktorisoituun arvoon uuden arvon tätä varten ja se on kirjattu tähän järjestelmäasetukseen. Käy muuttamassa arvon kuvaus suomenkieliseksi. Kentän voinee tyhjentää, jos toiminnallisuutta ei oteta käyttöön.
* CircControlReturnsBranch
  * Suositus: niteen omistavan kirjaston laina- ja maksusääntöjä
* ComponentSortField
  * Suositus: tietuenumeron mukaan
* ComponentSortOrder
  * Suositus: Nousevassa järjestyksessä, jolloin osakohteet järjestyvät siihen järjestykseen, missä osakohteet on lisätty.
* CurbsidePickup
  * Suositus: kimpan oman päätöksen mukaan
* DefaultHoldPickupLocation
  * Suositus: kirjautunut kirjasto
* ERMModule
  * Suositus: Älä ota käyttöön
* ERMProviderEbscoApiKey
  * Suositus: Jätä tyhjäksi
* ERMProviderEbscoCustomerID
  * Suositus: Jätä tyhjäksi
* ERMProviders
  * Suositus: Jätä kuten on tai poista kaikki valinnat
* EmailAddressForPatronRegistrations
  * Suositus: Jätä tyhjäksi
* EmailPatronRegistrations
  * Suositus: Ei mihinkään, koska vaatii Kohan opacin käyttöön
* EnableItemGroupHolds
  * Suositus: Älä ota vielä käyttöön, luodaan ensin automaatiot ryhmien luontiin ja niteiden vientiin ryhmiin. **Suositus muuttunut**
* EnableItemGroups
  * Suositus: Älä ota vielä käyttöön, luodaan ensin automaatiot ryhmien luontiin ja niteiden vientiin ryhmiin. **Suositus muuttunut**
* ExpireReservesAutoFill
  * Suositus: Älä täytä
* ExpireReservesAutoFillEmail
  * Suositus: Jätä tyhjäksi
* HoldsSplitQueueNumbering
  * Suositus: Todellinen prioritetti
* IntranetAddMastheadLibraryPulldown
  * Suositus: Kimpan päätöksen mukaan 
* ListOwnerDesignated
  * Suositus: Kimpan päätöksen mukaan
* ListOwnershipUponPatronDeletion
  * Suositus: Kimpan päätöksen mukaan
* NotifyPasswordChange
  * Suositus: Kimpan päätöksen mukaan. Huom! Jos laitetaan päälle, tarkista [PASSWORD_CHANGE](https://github.com/KohaSuomi/Koha-22x/wiki/Kuitit-ja-tulosteet#password_change)-viestipohjan sisältö.
* OPACAllowUserToChangeBranch
  * Suositus: Finna ei noudata tätä. Ei merkitystä valinnoilla.
* OPACAuthorIdentifiers
  * Kohan OPACiin vaikuttava asetus, ei merkitystä.
* OverdueNoticeFrom
  * [Selvitetään](https://github.com/KohaSuomi/Koha-22x/issues/108)
* PatronRestrictionTypes
  * Suositus: Kimpan päätöksen mukaan. Jos halutaan sallia erilaisten rajotteiden lisääminen, tämä pitää sallia.
* RequireChoosingExistingAuthority
  * Suositus: Tämä oli periaatteessa hyvä olla "vaadi", mutta paikalliskantojen auktoriteettitietueet eivät ole kovin hyvässä kunnossa. Eli käytännössä suositus on "älä vaadi".
* RetainCatalogSearchTerms
  * Suositus: Kimpan päätöksen mukaan
* RetainPatronsSearchTerms
  * Suositus: Kimpan päätöksen mukaan
* SavedSearchFilters
  * Suositus: Salli. Näillä on tarkoitus lisätä rajaus emo/osakohteeseen fasettien yläpuolelle. [Lisäysohje](https://github.com/KohaSuomi/Koha-22x/wiki/Uutta#savedsearchfilters-eli-r%C3%A4%C3%A4t%C3%A4l%C3%B6idyt-rajaukset).
* SearchWithISSNVariations
  * Suositus: hae
* UseLocationAsAQInSIP
  * Testattu Vaskissa: kumpikin vaihtoehto toimii
  * Suositus: homebranch
* UseOCLCEncodingLevels
  * Suositus: Älä näytä. Suomessa ei ole käytössä tuollaisia OCLC-tasoja.
* autoControlNumber
  * Suositus: ei generoida tietuenumerona. Pakollinen. **HUOM!** Suositus muuttunut [tiketissä 171](https://github.com/KohaSuomi/Koha-22x/issues/171) huomatun ongelman vuoksi.
* suggestionPatronCategoryExceptions
  * Suositus: Ei merkitystä, tämä on Kohan OPACiin vaikuttava asetus.

Päivitysloki

Pvm | Muutos
--- | ---
28.3.2023 klo 8.37 | OPACAllowUserToChangeBranch ja ApplyFrameworkDefaults
3.4.2023 klo 15.34 | UseLocationAsAQInSIP, lisätty suositus
26.4.2023 klo 9.48 |  Suositukset: OPACMandatoryHoldDates ja ApplyFrameworkDefaults. Lisätietoja AutoLinkBiblios.
2.5.2023 klo 13.26 | autoControlNumber-asetuksen suositus muuttunut
11.5.2023 klo 12.58 | Suositus muuttunut EnableItemGroups ja EnableItemGroupHolds