* käytetään vaihtoehtoista työjärjestystä

# Työjärjestys (alustava)
* Vaihdetaan vanhan version hakemiston nimi -> Koha-old (tms.)
* Kloonataan GitHubista uusi repo -> git clone https://github.com/KohaSuomi/Koha-22x.git Koha
  * Kaiken järjen mukaan Koha-22x repon kloonaamisella Kohana vältytään mm. koha-confin polkujen uudelleennimeämiseltä
* Asennetaan ja päivitetään moduulit 
  * Cryptit eivät asennu cpanmilla, käytä apt-install 
  * API:n moduulit myös käsin, koska vaativat tietyt versiot, kts. [täältä](https://wiki.koha-community.org/wiki/REST_API_Debug) 
* Päivitetään tietokanta
* Varmistetaan, että konfissa on asetus <bcrypt_setting>
  * jos ei, luodaan avain `htpasswd -bnBC 10 "" password | tr -d ':\n' | sed 's/y/a/'` ja lisätään konfiin <bcrypt_setting>

# Vaihtoehtoinen työjärjestys
* Disabloidaan tuotannon cronit ettei ne yritä pinkoa pysytyn liian aikaisin kontin noston jälkeen
* Otetaan checksum pois päältä
* Pysäytetään prod-roolissa olevat kontit
* Kopioidaan koha-next rootfs uudeksi koha-prod:iksi (koha-prod-next)
* Nimetään vanha koha-prod rootfs uudelleen esimerkiksi koha-prod.21x
* Nimetään koha-prod-next koha-prod:iksi
* Nostetaan prod-kontit
* Päivitetään tietokanta
* Varmistetaan, että konfissa on asetus <bcrypt_setting> sekä <encryption_key>
  * jos ei, luodaan avain `htpasswd -bnBC 10 "" password | tr -d ':\n' | sed 's/y/a/'` ja lisätään konfiin <bcrypt_setting>/<encryption_key>
  * Varmistettu 8.5. ja samalla tarkistettu myös <elasticsearch_index_mappings> sijainti / KK
* Resetoidaan mäppäykset ja ajetaan uudelleenindeksoinnit.

# Testikantojen luonti

# Tietokantamuutokset

Tehdään seuraavat muutokset:

## Ajot

* [othernames-kentästä varaustunnus HOLDID-asiakasmääreeseen](https://github.com/KohaSuomi/Koha-22x/issues/36)
* [päivitetään kaikkien asiakkaiden kieliasetus fi-FI -> default](https://github.com/KohaSuomi/Koha-22x/issues/151)
* Asetetaan cardnumberiksi userid, jos cardnumber on tyhjä

## Tiputetaan seuraavat taulut (kantojen päivityksen yhteydessä)

* okm_statistics
* okm_statistics_logs
* biblio_data_elements
* holdings
* holdings_metadata

## Tiputetaan seuraavat sarakkeet (kantojen päivityksen yhteydessä)

* statistics.usercode
* biblioitems.datereceived
* deletedbiblioitems.datereceived 

## Tehdään seuraavat muutokset (kantojen päivityksen yhteydessä)

* aqorders.replacementprice AFTER aqorders.rrp
* course_items.holdingbranch_storage AFTER course_items.holdingbranch_enabled
* need_merge_authorities.done AFTER need_merge_authorities.timestamp
* accountlines ADD KEY manager_id
* borrowers DROP KEY othernames_3

## Huomioitavaa tietokannoissa

* Bug 31086: Reserves.branchcode ei voi olla enää NULL. Päivitys ajaa näille varauksille ensimmäisen löytämänsä kirjaston. Tarkistetaan ennen vaihtoa, ettei kimpoista löydy tällaisiä varauksia.
* Bug 30483: issues.borrowernumber ja issues.itemnumber ei voi olla enää NULL. Jos tällaisiä löytyy, ajo kaatuu. Tarkistetaan/korjataan kimpoista ennen vaihtoa.
* Bug 30944: Branchtransfers.cancellation_reason muutos. Tässä voi kestää, pyritään pitämään huoli että taulut on siivottu ennen vaihtoa.

## Tietokantapäivityksiin testeillä kuluneet ajat

* helle-test: 8 minuuttia, 14 sekuntia
* kirkes-test: 9 minuuttia, 10 sekuntia
* kyyti-test: 23 minuuttia, 11 sekuntia
* lappi-test: 10 minuuttia, 2 sekuntia
* lumme-test: 5 minuuttia, 8 sekuntia
* outi-test: 30 minuuttia, 16 sekuntia
* siili-test: 1 minuutti, 50 sekuntia
* tati-test: 50 sekuntia
* vaara-test: 28 minuuttia, 9 sekuntia

Vaskin data puuttuu johtuen erilaisesta päivitystavasta (tietokanta päivitettiin buildin yhteydessä), mutta päivitykseen meni noin 15 minuuttia.

# Cronit

* pysäytetään viestiliikenne ma-iltana
* ajetaan ODUE:t, PREDUEDGST ja DUEDGST viestijonoon valmiiksi tiistaina -> lähetys sitten kun viestiliikenne taas käynnistetään
* ajetaan maksut
* muistetaan tarkistaa että pluginien ym. cronjobit on linkitettu oikein cronjobs-hakemistoon

# Triggerit

* asetetaan [tietokantatriggerit](https://github.com/KohaSuomi/Koha-22x/issues/137) toimintaan

# ElasticSearch

* Minimiversio 6.8, tällä hetkellä kontainereissa asennettuna 6.8.9
* Osakohteiden linkitys vaatii indeksimäppäysten resetoinnin tuotannoissa + uuden indeksoinnin
* Indeksointeihin kuluva aika testillä oli kimpoittain seuraava:
  * Helle 19:46 - 23:46 ~4h
  * Kirkes 23:44 - 03:30 ~4h
  * Kyyti 21:39 - 02:05 ~4.5h
  * Lappi 17:54 - 23:40 ~5h
  * Lumme 01:41 - 07:23 ~5.5h
  * Outi 21:37 - 03:35 ~6h
  * Siili 01:42 - 02:47 ~1h
  * Tati 01:44 - 06:44 ~5h
  * Vaara 23:40 - 05:17 ~5.5h
  * Vaski 17:54 - 03:26 ~9.5h

# Huomioitavaa

* timestampit eivät saa päivittyä versionvaihdon ajankohdaksi ainakaan seuraavissa tauluissa:
  * deleteditems
  * old_issues
* testikannoista on käytävä purkamassa kellutus, muuten palautus ei toimi
  * poistetaan circulation_rules-taulusta rivit, joissa rule_value = "returnbylibrarygroup"
  * poistetaan library_groups-taulusta sarake ft_local_float_group
* Muistetaan vaihtaa **nexteissä** _staffClientBaseURL_-asetukseen oikea virkailijaliittymän polku. Muuten kielen vaihtaminen heittää etusivulle.
* Poistetaan koha-httpd.confista ProxyPassit mm. erämuokkaus sivulle
  * voi tehdä valmiiksi  /var/lib/lxc-shards/etc/*-next/koha alla

# Nextiltä tuotantoon

Kopioidaan versionvaihdon aikaan nextiltä tuotantoon seuraavat tiedot:
* järjestelmäasetukset
* kuittipohjat
* asiakasmääreet - tätä ei tehtykään vaan skripti hoiti HOLDID-asiakasmääreen luonnin ja tietojen siirron. Vanhat määreet siivotaan kimppakohtaisesti versionvaihdon jälkeen.

# Pääkäyttäjien muistilista

Muistilistaa asioista, mitkä pitää muistaa tehdä versionvaihtopäivänä 16.5.2023.

* käy lisäämässä _Voi olla taattava_ -valinta niille asiakastyypeille, joilla pitää olla takaaja (esim. lapsiasiakkaat ja huollettava muu kuin lapsi)
* jos käytössä on [IntranetUserCSS](https://github.com/KohaSuomi/Koha-22x/wiki/IntranetUserCSS)-rimpsu, jolla piilotetaan viestiasetuksista 0-vaihtoehto, käy lisäämässä asiakastyyppien oletusviestiasetuksiin Päivää etukäteen -vaihtoehtoon jokin muu arvo kuin 0.
* jos käytössä on huollettava muu kuin lapsi / holhottava -asiakastyyppi, käy vaihtamassa asiakastyypin tyypiksi _Aikuinen_.
* Muistetaan vaihtaa nexteissä staffClientBaseURL-asetukseen oikea virkailijaliittymän polku. Muuten kielen vaihtaminen heittää etusivulle.
* Tee hakurajaukset. [Lisäysohje](https://github.com/KohaSuomi/Koha-22x/wiki/Uutta#savedsearchfilters-eli-r%C3%A4%C3%A4t%C3%A4l%C3%B6idyt-rajaukset) (huomioi, että ohjeeseen lisätty laajempikin vaihtoehto)
* poista tarvittaessa bundle/nidepaketteihin liittyvät not_loan ja lost-arvot, jotka syntyvät automaattisesti päivityksessä.