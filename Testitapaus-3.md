### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Veerti Pekonniemi
  * Testitapauksen hyväksyjä: EnMinäTiedä
  * Luontipvm : 28.03.2015

### Päivityshistoria

* versio 0.1 - 28.03.2015 - Veerti Pekonniemi - testitapaus luotu

### Testin kuvaus

esim 1: Tarkista että kirjautumiseen kuluva aika ei ylitä 5 sekunnin rajaa

esim 2: Testataan, että kirjautumisesta tulee ilmoitus Onnistui/Epäonnistui

### Testin tavoite

esim 1: Tarkistetaan, että palveluun kirjautuminen ei kestä yli 5(viittä) sekunttia.

esim2: Tarkistetaan, että järjestelmä ilmoittaa kirjautumisen onnistumisen.

### Linkit

  * Vaatimus: [XXXXX]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (5) sekuntia   
  * Käyttötapaus: [Use Case Kirjautuminen](https://github.com/K2447/TTOS0100/wiki/Use-case-Kirjautuminen)
  * Ominaisuus: [Kirjautumis ominaisuus](https://github.com/K2447/TTOS0100/wiki/Kirjautumis-ominaisuus)

### Alkutilanne (Pre-state): 

esim 1: Palvelu saavutettavissa, kirjautumistunnus luotu, ajanmittaus mahdollista

esim 2: Palvelu saavutettavissa, kirjautumis tunnukset luotu kirjautumista varten.

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta kirjautumis tunnukset palveluun ja kirjaudu sisään | Kirjautuminen onnistuu |
| 2. Mittaa kirjaantumiseen kuluva aika | |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta kirjautumis tunnukset palveluun ja kirjaudu sisään | Järjestelmä ilmoittaa kirjautumisen tuloksen onnistui/epäonnistui |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |


### Huomioitava testin aikana

esim
 * *Huomioi:* Kirjautumiseen ei mene yli 5 sekuntia.
 * *Huomioi:* Järjestelmä ilmoittaa välittömästi kirjautumisen tuloksen.

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Jokaisesta kirjautumisesta ilmoitettu lopputulos onnistui/epäonnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 5 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 5 sekuntia

esim 2:

PASS: Kirjautumisesta tuli onnistuneesti ilmoitus

FAIL: Ilmoitusta ei tullut