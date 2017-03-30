### Testitapaus ID  : TCID2

  * Testitapauksen suunnittelija: Veerti Pekonniemi
  * Testitapauksen hyväksyjä: JokuÄijä
  * Luontipvm : 23.03.2017

### Päivityshistoria

* versio 0.1 - 23.03.2017 - Veerti - testitapaus luotu

### Testin kuvaus

 1: Tarkistetaan että arviointi kirjautuu järjestelmään

 2: Testataan että arviointi näkyy vaadittaville käyttäjille.

### Testin tavoite

 1: Tarkistetaan, että annettu arvio jää järjestelmään ja että se on oikein.

 2: Tarkistetaan, että arviointi näkyy järjestelmässä vaadittaville käyttäjille.

### Linkit

  * Vaatimus: [Vaatimukset](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) 
  * Käyttötapaus: [Use case Kirjautuminen](https://github.com/K2447/TTOS0100/wiki/Use-case-Kirjautuminen)
  * Ominaisuus: [Arviointi ominaisuus](https://github.com/K2447/TTOS0100/wiki/Use-case-Arviointi)

### Alkutilanne (Pre-state): 

 1: Palvelu saavutettavissa, kirjautumistunnukset luotu, arvioinnin antaminen mahdollista


### Testiaskeleet (Test Steps)


Toista seuraavat testiaskeleet

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu palveluun ja anna arvosana työlle | Palvelu rekisteröi arvioinnin |
| 2. Varmista että käyttäjä näkee arvion | Käyttäjä näkee kyseisen arvion |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |



### Huomioitava testin aikana

 * *Huomio* Arvion rekisteröimiseen kuluva aika ei ylitä viittä minuuttia
 * *Huomioi:* Arviointi on oikea

### Testin lopputilanne (End-State)

 1:
 - Arviointi onnistui

 2:
 - Järjestelmässä ei ole arvioimattomia töitä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

 1:

PASS Arviointi onnistui

FAIL Arviointia ei näy tai se kesti yli 5min

