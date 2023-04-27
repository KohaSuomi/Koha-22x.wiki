# Työjärjestys (alustava)
* Kopiodaan uuden version repo, Koha-22x
* Vaihdetaan vanhan version hakemiston nimi -> Koha-old (tms.)
* Vaihdetaan Koha-22x -> Koha (näin oletettavasti vältytään asetusten polkujen uudelleen nimeämiseltä)
* Asennetaan ja päivitetään moodulit 
  * Cryptit eivät asennu cpanmilla, käytä apt-install 
  * API:n moduulit myös käsin, koska vaativat tietyt versiot, kts. [täältä](https://wiki.koha-community.org/wiki/REST_API_Debug) 
* Päivitetään tietokanta
* Varmistetaan, että konfissa on asetus <bcrypt_setting>
  * jos ei, luodaan avain `htpasswd -bnBC 10 "" password | tr -d ':\n' | sed 's/y/a/'` ja lisätään konfiin <bcrypt_setting>

# Testikantojen luonti

# Tietokantamuutokset

Tehdään seuraavat muutokset:

* usercode sarakkeen tiputus statistics-taulusta

## Ajot

* [othernames-kentästä varaustunnus HOLDID-asiakasmääreeseen](https://github.com/KohaSuomi/Koha-22x/issues/36)

## Tiputetaan seuraavat taulut:

* okm_statistics
* okm_statistics_logs
* biblio_data_elements

## Huomioitavaa:

* Bug 31086: Reserves.branchcode ei voi olla enää NULL. Päivitys ajaa näille varauksille ensimmäisen löytämänsä kirjaston. Tarkistetaan ennen vaihtoa, ettei kimpoista löydy tällaisiä varauksia.
* Bug 30483: issues.borrowernumber ja issues.itemnumber ei voi olla enää NULL. Jos tällaisiä löytyy, ajo kaatuu. Tarkistetaan/korjataan kimpoista ennen vaihtoa.
* Bug 30944: Branchtransfers.cancellation_reason muutos. Tässä voi kestää, pyritään pitämään huoli että taulut on siivottu ennen vaihtoa.

# ElasticSearch

Minimiversio 6.8, tällä hetkellä kontainereissa asennettuna 6.8.9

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
* asiakasmääreet

# Pääkäyttäjien muistilista

Muistilistaa asioista, mitkä pitää muistaa tehdä versionvaihtopäivänä 16.5.2023.

* käy lisäämässä _Voi olla taattava_ -valinta niille asiakastyypeille, joilla pitää olla takaaja (esim. lapsiasiakkaat ja huollettava muu kuin lapsi)
* jos käytössä on [IntranetUserCSS](https://github.com/KohaSuomi/Koha-22x/wiki/IntranetUserCSS)-rimpsu, jolla piilotetaan viestiasetuksista 0-vaihtoehto, käy lisäämässä asiakastyyppien oletusviestiasetuksiin Päivää etukäteen -vaihtoehtoon jokin muu arvo kuin 0.
* jos käytössä on huollettava muu kuin lapsi / holhottava -asiakastyyppi, käy vaihtamassa asiakastyypin tyypiksi _Aikuinen_.
* Muistetaan vaihtaa nexteissä staffClientBaseURL-asetukseen oikea virkailijaliittymän polku. Muuten kielen vaihtaminen heittää etusivulle.