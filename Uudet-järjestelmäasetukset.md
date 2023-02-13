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
  * Testattava, vaikuttaako Finnaan.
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
  * käsitellään asiantuntijaryhmässä
* UseRecalls
  * Suositus: Ei käytetä

## 22.11

* ApplyFrameworkDefaults
  * Asetuksella määritetään, milloin käytetään luettelointipohjan oletusarvoja.
  * Suositus: testattava vielä
* AuthorityXSLTOpacResultsDisplay
  * Suositus: ei tarpeellinen
* AutoLinkBiblios
  * Suositus: testattava
* AutomaticWrongTransfer
  * Tällaista ei taida olla olemassa, koska tästä ei löydy mistään muualta mainintaa kuin release noteseista.
  * Kuuluisikohan olla AutomaticConfirmTransfer, jossa valitaan, vahvistetaanko kuljetus automaattisesti, jos kuljetuspoppari "ohitetaan".
* BundleLostValue
* BundleNotLoanValue
* CircControlReturnsBranch
* ComponentSortField
* ComponentSortOrder
* CurbsidePickup
* DefaultHoldPickupLocation
* ERMModule
* ERMProviderEbscoApiKey
* ERMProviderEbscoCustomerID
* ERMProviders
* EmailAddressForPatronRegistrations
* EmailPatronRegistrations
* EnableItemGroupHolds
* EnableItemGroups
* ExpireReservesAutoFill
* ExpireReservesAutoFillEmail
* HoldsSplitQueueNumbering
* IntranetAddMastheadLibraryPulldown
* ListOwnerDesignated
* ListOwnershipUponPatronDeletion
* NotifyPasswordChange
* OPACAllowUserToChangeBranch
* OPACAuthorIdentifiers
* OverdueNoticeFrom
* PatronRestrictionTypes
* RequireChoosingExistingAuthority
* RetainCatalogSearchTerms
* RetainPatronsSearchTerms
* SavedSearchFilters
* SearchWithISSNVariations
* UseLocationAsAQInSIP
* UseOCLCEncodingLevels
* autoControlNumber
* suggestionPatronCategoryExceptions