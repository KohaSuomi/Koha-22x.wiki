Nämä rimpsut on viety Koha-Suomen verkkosivuille [IntranetUserCSS](https://koha-suomi.fi/dokumentaatio/intranetusercss/)-kirjastoon.

## Vahvasti suositeltavat

```
/* Asiakastietoihin vaikuttavat muutokset * /

/* Säädä Viesti asiakkaalle -viestin väriä */
#messages.circmessage span { color:#009900; font-weight: bold;}
#messages.circmessage span.circ-hlt { color:#cc0000; }

/* Piilota Tiedot-sivulla Alternative contact / Vaihtoehtoinen yhteys -osio */ 
#patron-alternative-contact,
#patron-alternative-contact + div { display:none; }

/* Piilota asiakkaan tiedot -sivulta Alternate address/ Vaihtoehtoinen osoite -osio */
#patron-alternate-address,
#patron-alternate-address + div { display:none; }

/* Piilota Luo hyvitys -välilehti asiakkaan maksuista */
li.manualcredit { display: none; }
body#pat_paycollect.pat a[href*="/cgi-bin/koha/members/mancredit.pl"] {
  display: none;
}

/* Piilota asiakkaan muokkauksessa Yhteystiedot-boksista vihjeet näkyvistä */ 
fieldset#memberentry_contact.rows div.hint { display: none; }

/* Asiakkaan tiedot -sivulla lainat-taulu */
/* Piilota Poista myöhästymismaksut palautettaessa -täppä */
#pat_moremember #issues-table label[for="exemptfine"] { display:none; }
#pat_moremember #issues-table input#exemptfine { display:none; }

/* Lainaus-sivulla Asiakkaan lainat-taulu */
/* Piilota Poista myöhästymismaksut palautettaessa -täppä */
#circ_circulation #issues-table label[for="exemptfine"] { display:none; }
#circ_circulation #issues-table input#exemptfine { display:none; }

/* Piilota asiakkaan tiedot -näytöltä muokkaa-linkit. Jatkossa muokkaus onnistuu vain yläreunan Muokkaa-napista */
body#pat_moremember a[href*="&step="] { display: none; }

/* Kirjoitussuojaa sotu-avain kenttä. Vaihda patron_attr-kohtaan sopiva numero. */
body#pat_memberentrygen.pat textarea#patron_attr_4 { pointer-events: none; }

/* Piilota Ei asiakas -takaaja -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat fieldset#non_patron_guarantor.rows { display:none; }

/* Automatic renewal / Automaattinen uusinta -checkboxi piiloon */
body#circ_circulation #set-automatic-renewal { display: none; }

/* Piilota Näytä aina lainat reaaliaikaisesti / Always show checkouts immediately -täppä */
body#circ_circulation.circ input#issues-table-load-immediately { display: none; }
body#circ_circulation.circ label[for="issues-table-load-immediately"] { display: none; }
body#pat_moremember.pat input#issues-table-load-immediately { display: none; }
body#pat_moremember.pat label[for="issues-table-load-immediately"] { display: none; }

/* Säädä Lisää viesti -popupissa valikon leveys kapeammaksi lainaus- ja tiedot-näytöillä */
body#pat_moremember.pat.modal-open select#select_patron_messages { width: 556px; }
body#circ_circulation.circ.modal-open select#select_patron_messages { width: 556px; }


/* Piilota ennakkoilmoituksen valinnasta 0 päivän keston. Käy lisäksi valitsemassa asiakastyyppien ylläpidossa asiakastyyppien viestiasetuksiin jotain muuta kuin 0 oletukseksi. Valinta tehtävä kaikille asiakastyypeille erikseen. */
body#pat_memberentrygen.pat fieldset#memberentry_messaging_prefs.rows option[value='0'] { display:none; }

/* Piilota alennus, peruuta veloitus, luo hyvitys ja mitätöi maksutapahtuma -napit asiakkaan tilitapahtumat sivulta */
body#pat_borraccount button.discount-action { display: none; }
body#pat_borraccount button.cancel-action { display: none; }
body#pat_borraccount button.refund-action { display: none; }
body#pat_borraccount a.void-action { display: none; }

/* Piilota kirjautumistunnusosio asiakaslomakkeelta */ /* Toimii 16.5.2022 MLI */ /* BorrowerUnwantedFields-asetuksella saa userid:n ja passwordin piiloon, mutta ei salasanan vanhenemispäivä-kenttää. */
body#pat_memberentrygen.pat #memberentry_userid {display:none}

/*Käyttäjänimi-kentän piilotus salasananvaihto-sivulla*/
/* /cgi-bin/koha/members/member-password.pl?member=?????? */
/* Toimii 9.2.2023 */
form[action="/cgi-bin/koha/members/member-password.pl"] ol li:nth-child(1) {
  display: none;
}

/* Piilota Ensisijainen yhteydenottotapa -valinta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat select#primary_contact_method.noEnterSubmit { display: none; }
body#pat_memberentrygen.pat label[for="primary_contact_method"] { display: none; }


/* Asiakashaku */

/* Säädä Selaa sukunimen mukaan -kohdan kirjaimet isommaksi harvemmaksi */
#pcard_members_search .browse a,
#pat_member .browse a {
  padding:0 0.25em;
  font-size:larger;
}

/* Säädä Selaa sukunimen mukaan -kohdan kirjaimien taustaväri toiseksi, kun hiiri viedään kirjaimen kohdalle */
#pcard_members_search .browse a:hover,
#pat_member .browse a:hover {
  background-color: #f3f4f4;
}

/* Piilota asiakashaun "Kaikki"-valinta */
#memberresultst_length select option:last-child { display: none; }

/* Piilota Asiakkaan pikalisäys -nappi */
body#pat_member.pat div#quick-add-new-patron-button.btn-group { display: none; }

/* Palautukset */

/* Piilota Palautukset-sivulla palautusasetukset - varmista, ettei piilota muita vastaavia asetussäätöjä*/
body#circ_returns.circ i.fa.fa-sliders { display: none; }
body#circ_returns.circ div#forgive-overdue-fines.circ-setting { display: none; }
body#circ_returns.circ div#book-drop-mode.circ-setting { display: none; }
body#circ_returns.circ div.forgive-manual-hold-fees.circ-setting { display: none; }

/* Säädä Laskutettu-merkintä palautuksessa isommaksi */
p.problem.ret_nflupdate { font-weight: 500; font-size: 22px; }

/* Piilota varauksen palauttamisen yhteydessä popparista Älä huomioi -nappi (kun käytössä HoldsAutoFill-järjestelmäasetus) */
/* ja jo noudettavana olevan varauksen uudelleenpalautuksen yhteydessä popparista Poista varaus -nappi ja Peru kuljetus -nappi */
body#circ_returns.circ.modal-open button.btn.btn-default.deny { display: none; }

/* Piilota varauksen popparista asiakkaan yhteystiedot */
body#circ_returns.circ.modal-open ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ.modal-open ul li:nth-child(5) { display: none; }  /* Kuljetettava muualle, sähköpostiosoite piiloon */
body#circ_returns.circ.modal-open li.patronaddress1 { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open li.patroncity { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open a#boremail { display: none; } /* Varaus palautuskirjastossa, sähköpostiosoite piiloon */

/* Piilota varausruudusta asiakkaan yhteystiedot, kun käytössä automaattinen varauksen kiinni jääminen */ 
body#circ_returns.circ div.dialog.message.hold-auto-filled ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ li.patronaddress1 { display: none; } 
body#circ_returns.circ li.patroncity { display: none; } 
body#circ_returns.circ a#boremail { display: none; }

/* Perustiedot-näyttö */

/* Piilota perustiedot-näytöltä kentät 336-338 */
body#catalog_detail #content_type.results_summary { display: none; }

/* Rivien otsikot boldilla perustiedot-näytöllä */
.results_summary .label { color: #333; font-weight: bold }
body#catalog_detail.catalog h5.author { font-weight: bold }

/* Tasaa otsikko ja tieto perustiedot-näytöllä */
.label { vertical-align: inherit; }

/* Säädä perustiedotnäytön kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */
body#catalog_detail.catalog .bookcoverimg { width: 300px; }

/* Piilota Toimenpide-huomautus 583-kenttä perustiedot-näytöltä */
span.results_summary.actionnote { display: none; }

/* Hakutulokset */

/* Säädä hakutuloslistan kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */ 
body#catalog_results.catalog .bookcoverimg { width: 150px; }
  

/* Lainaus */


/* Varaukset */

/* Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus. */
body#circ_request.catalog div.top.pager:after {
  content: "Valitse noutokirjasto niteen kohdalta, jos teet nidevarauksen.";
  color:red;
}

/* Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan */
body#circ_request.catalog div.browse { display: none; }

/* Piilota varauksen teko -sivulta asiakashaun tulostaulukko, jotta käyttäjä ei saa haettua kaikkia asiakkaita näkyville. */
body#circ_request.catalog div#table_borrowers_wrapper.dataTables_wrapper.no-footer { display: none; }

/* Piilota "Näytä aina varaukset" -täppä varauksenteko-sivulla, koska se ei toimi Koha-Suomi-muutosten vuoksi. */
body#circ_request.catalog label[for="always_show_holds"] { display:none; }
body#circ_request.catalog input#always_show_holds { display:none; }

/* Säädetään sitä, kuinka leveä näytön pitää olla, että taulukoista piilotetaan siirtyminen sivulta toiselle sivunumeroiden perusteella esim. varaustenteko-sivulla. Eli piilotetaan numerolinkit. */
@media only screen and (min-width: 1000px) {
    .dataTables_wrapper
        .dataTables_paginate
            span
                .paginate_button,
    .dataTables_wrapper
        .dataTables_paginate
            span
                .ellipsis {
                    display: inline-block;
                }
}

/* Yleisiä */

/* Muuta kaikissa taulukoissa rivin taustaväri, kun hiiri viedään rivin kohdalle. */
tr:hover td { background-color:#f8fcf6 !important; }

/* Korjataan päivämääräkenttien leveys sopivaksi. Tiketit 111 ja 119 */
.flatpickr-input {width: auto}
```

### Päivitysloki

Aika | Muutos
--- | ---
2.3.2023 klo 12.15 | Varaukset -osioon lisätty asiakkaiden selauksen piilotus
6.3.2023 klo 13.15 | Piilota varauksen palauttamisen yhteydessä popparista Älä huomioi -nappi, noudettavana olevan varauksen palautuksen yhteydessä popparista Poista varaus -nappi ja Peru kuljetus -nappi -kohdasta otettu pois "epäaktivointi" rimpsun edestä.
6.3.2023 klo 14.12 | Täsmennetty Piilota varauksen palauttamisen yhteydessä... -kohdan kuvausta.
7.3.2023 klo 12.26 | Lisätty Piilota Luo hyvitys -välilehti asiakkaan maksuista -kohtaan toinenkin rimpsu, jolla saa [Tiketissä 115](https://github.com/KohaSuomi/Koha-22x/issues/115) mainitut kohdat piiloon.
7.3.2023 klo 13.11 | Lisätty Varaukset-osioon Piilota "Näytä aina varaukset" -täppä. Liittyy [tikettiin 109](https://github.com/KohaSuomi/Koha-22x/issues/109).
7.3.2023 klo 13.37 | Lisätty Varaukset-osioon Piilota varauksen teko -sivulta asiakashaun tulostaulukko. Liittyy [tikettiin 117](https://github.com/KohaSuomi/Koha-22x/issues/117).
9.3.2023 klo 15.07 | Lisätty Yleiset-osioon _Korjataan päivämääräkenttien leveys sopivaksi_. Liittyy [tikettiin 111](https://github.com/KohaSuomi/Koha-22x/issues/111) ja [tikettiin 119](https://github.com/KohaSuomi/Koha-22x/issues/119).
25.4.2023 klo 12.39 | Lisätty Varaukset-osioon rimpsu, jolla saa säädettyä, minkä levyiseltä näytöltä piilotetaan sivutusnumerointi.
25.4.2023 klo 12.54 | Päivitetty Piilota ennakkoilmoituksen valinnasta 0 päivän keston -rimpsu, koska se piilottii asiakkaan muokkauksessa/lisäyksessä kalentereista tammikuun, jolla oli myös 0-arvo. Liittyy [tikettiin 168](https://github.com/KohaSuomi/Koha-22x/issues/168).
25.4.2023 klo 13.03 | Korjattu klo 12.39 lisättyä näytönsäätörimpsua.

## Vapaaehtoiset

```
/* Asiakastiedot */

/* Piilota Näytä takaajalle lainat ja Näytä takaajalle maksut -tiedot */
#patron-privacyguarantor + li { display: none; }
#patron-privacyguarantor { display: none; }


/* Piilota asiakkaan ikä tiedot-näytöllä */
body#pat_moremember.pat span.age_years { display: none; }

/* Piilota maksutyyppejä asiakkaan lisää maksu -toiminnosta */
body#pat_maninvoice.pat option[value='NEW_CARD'] { display:none; }
body#pat_maninvoice.pat option[value='LOST'] { display:none; }

/* Asiakkaan viestiasetukset, ennakkoilmoituksen viive-vaihtoehdoista arvot 0 ja 8-30 piiloon */
/* Toimii 9.2.2023 */
body#pat_memberentrygen.pat [name="2-DAYS"] :is([value='0'], [value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }

/* Piilota Käyttäjätilin huomautukset asiakaslomakkeelta (Tarkista osoite ja Kadonnut kortti) */ 
/* Toimii 9.2.2023 */
#pat_memberentrygen #memberentry_account_flags { display:none; }

/* Piilota asiakastietojen tulosta-valikosta Asiakastietojen yhteenveto ja Tulosta erääntyneet valinnat */ 
/* Toimii 9.2.2023 */
#printsummary,
#print_overdues {display: none}

/* Piilota Tarkista edelliset lainat -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat label[for="checkprevcheckout"] { display:none; }
body#pat_memberentrygen.pat select#checkprevcheckout { display:none; }

/* Piilota asiakkaan tiedot -sivulta "Tarkista edelliset lainat" -kohta */
body#pat_moremember.pat li#patron-checkprev { display: none; }

/* Noutomuistutuksen piilotus asiakaslomakkeelta / / Toimii 9.3.2023 MLI */
body#pat_memberentrygen #memberentry_messaging_prefs table tbody tr:last-child { display:none; }

/* Noutomuistutuksen piilotus tiedot-sivulta / / Toimii 9.3.2023 MLI */
body#pat_moremember #patron-messaging-prefs table tbody tr:last-child { display:none; }

/* Asiakashaku */

/* Piilota asiakashausta valikosta Lajittelu-vaihtoehdot */ 
body#pat_member.pat select#searchfieldstype_filter option[value="sort1"] { display:none; } 
body#pat_member.pat select#searchfieldstype_filter option[value="sort2"] { display:none; }

/* Piilota Asiakkaat-sivulla hausta osoite-hakuvaihtoehto */
body#pat_member #searchfieldstype option[value='address'] { display:none; }
body#pat_member #searchfieldstype_filter option[value='address'] { display:none; }

/* Lainaus */

/* Piilota Älä lainaa ja tulosta kuitti -nappula 
*/ body#circ_circulation.circ button.print { display: none; }

/* Tiedonhaku */

/* Tarkan haun Lisärajuslaatikon piilotus */ /* Toimii 17.2.2023 MLI */ /* Jos tämän laittaa päälle, menettää valikoihin lisätyt hakuehdot */
#catalog_advsearch #subtype { display:none; }

/* Varaukset */

/* Varausten keskeytyksen korostus punaikseksi tietueen varaukset-sivulla */ 
#circ_request.catalog button[data-suspended="true"] + label { color:red; font-weight:bold !important;}

/* Kausijulkaisut */

/* Tasaa kausijulkaisujen vastaanotossa nidetiedot keskemmälle ruutua. */
body#ser_serials-edit.ser fieldset.rows ol li {display:block;}
body#ser_serials-edit.ser fieldset.rows ol li label {float: left; font-weight: 700; margin-right: 1rem; text-align: right;}

/* Muut */

/* OpenDocumentin piilotus raporteista */ /* Toimii 16.5.2022 MLI */
body#rep_guided_reports_start.rep button#format + ul li:nth-child(3){display: none;}

/* Kimpan logo näkyviin yläreunaan */
/* Vaihda kuvan osoite oikeaksi, logojen osoitteet löytyvät osoitteesta https://github.com/KohaSuomi/Koha-22x/commit/c55dbc5f6b4a721361bc42529e6aa7865d31cee6 Voit myös säätää kuvan kokoa tarvittaessa. */
/* Yläkulman logon pienennys sopimaan yläpalkin tilaan. Toimii 6.3.2023 MLI */
#logo.navbar-brand:after {
  background-image: url(/koha-suomi-images/vaski-images/vaski-logo-transparent-white.png);
  background-size: 103px 30px;  
  display: block;
  width: 103px; 
  height: 30px;
  content:"";
}

/* Yläkulman Koha-logon piilotus */
.navbar-brand > img {
    display:none;
}

/* Musta yläpalkki leveämmäksi - tarvittaessa vain */
.navbar {
  height: 45px;
}

```



### Päivitysloki

Aika | Muutos
--- | ---
3.3.2023 klo 12.18 | Lisätty rimpsut, joilla saa piilon Tarkista edelliset lainat -kohta asiakastietojen muokkauksessa ja tiedot-sivulla.
20.3.2023 klo 13.03 | Lisätty Asiakastiedot-osioon kaksi rimpsua, joilla saa piilotettua noutomuistutuksen
22.3.2023 klo 8.54 | Lisätty Kausijulkaisut-osio ja sinne vastaanotossa kenttien tasausrimpsu. Liittyy [tikettiin 134](https://github.com/KohaSuomi/Koha-22x/issues/134).
13.4.2023 klo 15.33 | Lisätty vapaaehtoisiin Kimpan logo näkyviin yläreunaan. Liittyy [tikettiin 18](https://github.com/KohaSuomi/Koha-22x/issues/18).