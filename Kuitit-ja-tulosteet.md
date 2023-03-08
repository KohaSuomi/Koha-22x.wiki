Koottuna uudet kuittipohjat

## ACCOUNTS_SUMMARY eli asiakkaan maksut

Koha-yhteisössä on toteutettu asiakkaan maksukuitti, joka korvaa aiemman Koha-Suomen oman FINESLIP-kuittipohjan. FINESLIP-kuittipohjan saa poistaa.

### Suomeksi

Viestityyppi: Tulosta<br />
HTML-viesti: kyllä<br />
Viestin aihe: Maksukuitti<br />
Viestin sisältö:
```
[% USE Branches %]
[% USE Koha %]
[% USE KohaDates %]
[% USE Price %]
[% PROCESS 'accounts.inc' %]
<table>
  [% IF ( Koha.Preference('LibraryName') ) %]
    <tr>
      <th colspan='4' class='centerednames'>
        <h1>[% Koha.Preference('LibraryName') | html %]</h1>
      </th>
    </tr>
  [% END %]

  <tr>
    <th colspan='4' class='centerednames'>
      <h2>[% Branches.GetName( borrower.branchcode ) | html %]</h2>
    </th>
  </tr>

  <tr>
    <th colspan='4' class='centerednames'>
      <h3>Voimassa olevat maksut</h3>
    </th>
  </tr>

  [% IF borrower.account.outstanding_debits.total_outstanding %]
  <tr>
    <th>Päivämäärä</th>
    <th>Maksu</th>
    <th>Määrä</th>
    <th>Maksamatta</th>
  </tr>
  [% FOREACH debit IN borrower.account.outstanding_debits %]
  <tr>
    <td>[% debit.date | $KohaDates %]</td>
    <td>
      [% PROCESS account_type_description account=debit %]
      [%- IF debit.description %], [% debit.description | html %][% END %]
    </td>
    <td class='debit'>[% debit.amount | $Price %]</td>
    <td class='debit'>[% debit.amountoutstanding | $Price %]</td>
  </tr>
  [% END %]
  [% ELSE %]
  <tr>
    <td colspan='4'>Sinulla ei ole maksamattomia maksuja.</td>
  </tr>
  [% END %]

    <tfoot>
    <tr>
      <td colspan='3'>
        [% IF borrower.account.balance < 0 %]
         Creditiä yhteensä [% today | $KohaDates %]:
        [% ELSE %]
          Maksamattomia maksuja yhteensä [% today | $KohaDates %]:
        [% END %]
      </td>
      [% IF ( borrower.account.balance <= 0 ) %]<td class='credit'>[% borrower.account.balance * -1 | $Price %]</td>
      [% ELSE %]<td class='debit'>[% borrower.account.balance | $Price %]</td>[% END %]
    </tr>
  </tfoot>
</table>
```
### Englanniksi

```
[% USE Branches %]
[% USE Koha %]
[% USE KohaDates %]
[% USE Price %]
[% PROCESS 'accounts.inc' %]
<table>
  [% IF ( Koha.Preference('LibraryName') ) %]
    <tr>
      <th colspan='4' class='centerednames'>
        <h1>[% Koha.Preference('LibraryName') | html %]</h1>
      </th>
    </tr>
  [% END %]

  <tr>
    <th colspan='4' class='centerednames'>
      <h2>[% Branches.GetName( borrower.branchcode ) | html %]</h2>
    </th>
  </tr>

  <tr>
    <th colspan='4' class='centerednames'>
      <h3>Outstanding accounts</h3>
    </th>
  </tr>

  [% IF borrower.account.outstanding_debits.total_outstanding %]
  <tr>
    <th>Date</th>
    <th>Charge</th>
    <th>Amount</th>
    <th>Amount outstanding</th>
  </tr>
  [% FOREACH debit IN borrower.account.outstanding_debits %]
  <tr>
    <td>[% debit.date | $KohaDates %]</td>
    <td>
      [% PROCESS account_type_description account=debit %]
      [%- IF debit.description %], [% debit.description | html %][% END %]
    </td>
    <td class='debit'>[% debit.amount | $Price %]</td>
    <td class='debit'>[% debit.amountoutstanding | $Price %]</td>
  </tr>
  [% END %]
  [% ELSE %]
  <tr>
    <td colspan='4'>There are no outstanding debts on your account.</td>
  </tr>
  [% END %]

    <tfoot>
    <tr>
      <td colspan='3'>
        [% IF borrower.account.balance < 0 %]
         Total credit as of [% today | $KohaDates %]:
        [% ELSE %]
          Total outstanding dues as of  [% today | $KohaDates %]:
        [% END %]
      </td>
      [% IF ( borrower.account.balance <= 0 ) %]<td class='credit'>[% borrower.account.balance * -1 | $Price %]</td>
      [% ELSE %]<td class='debit'>[% borrower.account.balance | $Price %]</td>[% END %]
    </tr>
  </tfoot>
</table>
```

## 2FA_OTP_TOKEN

### Suomeksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Kaksivaiheisen kirjautumisen tunniste<br />
Viestin sisältö:
```
Hei,

Kaksivaiheisen kirjautumisen tunnisteesi on [% otp_token %]. 

Se on voimassa minuutin.
```
### Englanniksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Two-authentication step token<br />
Viestin sisältö:
```
Your authentication token is [% otp_token %].

It is valid one minute.
```

## 2FA_ENABLE

### Suomeksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Kaksivaiheinen kirjautuminen päällä<br />
Viestin sisältö:
```
Koha-käyttäjätunnuksellesi laitettiin juuri päälle kaksivaiheinen tunnistautuminen. Jos et tehnyt sitä itse, ota yhteys ylläpitoon.
```

### Englanniksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Confirmation of enabling two factor authentication<br />
Viestin sisältö:
```
Two factor authentication was enabled for your Koha account. If you did not do this yourself please contact your administrator.
```
## 2FA_DISABLE 

### Suomeksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Kaksivaiheinen kirjautuminen pois päältä<br />
Viestin sisältö:
```
Koha-käyttäjätunnuksesi kaksivaiheinen kirjautuminen otettiin pois päältä. Jos et tehnyt sitä itse, ota yhteys ylläpitoon.
```

### Englanniksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Two factor authentication disabled<br />
Viestin sisältö:
```
Two factor authentication was disabled for your Koha account. If you did not do this yourself please contact your administrator.
```

## PASSWORD_CHANGE

Tämän viestin lähettäminen vaatii, että se sallitaan järjestelmäasetuksessa NotifyPasswordChange.

### Suomeksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Kirjastokorttisi salasana vaihdettiin<br />
Viestin sisältö:
```
Kirjastokorttisi salasana vaihdettiin. Jos et tehnyt sitä itse tai et pyytänyt vaihtoa, ole yhteydessä kirjastoosi.

Ystävällisin terveisin

Vaara-kirjastot
```

### Englanniksi

Viestityyppi: Sähköposti<br />
HTML-viesti: ei<br />
Viestin aihe: Notification of password change<br />
Viestin sisältö:
```
The password of your librarycard has been changed. If you did not change it yourself (or requested that change), please contact your library.

Best regards

Vaara-kirjastot



```
## STAFF_PASSWORD_RESET 

Tätä ei voi käyttää, koska vaatii Kohan oman verkkokirjaston käyttöön.

#### Päivitysloki

Pvm | Muutos
--- | ---
7.3.2023 klo 14.49 | Kaikkiin pohjiin lisätty tieto, mitä viestityyppiä se koskee.
8.3.2023 klo 9.51 | Lisätty kaikkiin pohjiin englanninkielinen versio.