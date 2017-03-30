### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Veerti Pekonniemi
  * Testitapauksen hyväksyjä: JokuÄijä
  * Luontipvm : 23.03.2017

### Päivityshistoria

* versio 0.1 - 23.03.2017 - Veerti - testitapaus luotu

### Testin kuvaus

esim 1: Tarkista että huomautus lähetetään määrä ajan kuluttua automaattisesti

esim 2: Testataan että huomautus lähtee käyttäjille/käyttäjälle kun järjestelmään on tehty vaadittavat muutokset

### Testin tavoite

esim 1: Tarkistetaan, että palvelu lähettää huomautuksen oikeille henkilöille määräajan kuluttua, ja että huomautus menee perille

esim2: Tarkistetaan, että järjestelmä osaa lähettää huomautuksen käyttäjille/käyttäjälle kun ym. muutoksia on tehty

### Linkit

  * Vaatimus: [Vaatimukset](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) 
  * Käyttötapaus: []()
  * Ominaisuus: [Huomautus ominaisuus]()

### Alkutilanne (Pre-state): 

esim 1: Palvelu saavutettavissa, kirjautumistunnukset luotu, huomautuksen lähettäminen mahdollista


### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palveluun, että käyttäjällä on arvosana antamatta | Palvelu lähettää huomautuksen käyttäjälle |
| 2. Varmista että käyttäjä saa huomautuksen | Käyttäjä on saanut huomautuksen |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palveluun, uusi versio opinnäytetyöstä| Palvelu lähettää huomautuksen käyttäjille|
| 2. Varmista että käyttäjät saa huomautuksen | Käyttäjät on saanut huomautuksen |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |


### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Huomautuksen lähtettämiseen kuluva aika ei ylitä viittä minuuttia
 * *Huomioi:* esim. Huomautus on oikea

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen huomautus onnistui

esim 2:
 - Järjestelmässä ei ole lähettämättömiä huomautuksia

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Huomautus lähti

FAIL Huomautus ei lähtenyt tai se kesti yli 5min

esim 2:

PASS: Huomautukset lähti oikeille käyttäjille 

FAIL: Huomautusta ei lähtenyt oikeille käyttäjille tai se kesti yli 5min