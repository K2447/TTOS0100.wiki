# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tilaaja on tehnyt tilauksen, jossa hän pyytää suunniteltavaksi opinnäytetyön arviointityökalun. 


### Palvelukuvaus
Tilaaja haluaa, automatisoidun ohjelman, jossa opiskelija pääsee jakamaan koulutusvastaavalla hyväksytetyn  opinnäytetyönsä palveluun, jonka kautta ohjaajaopettaja_1 pääsee katselemaan työtä ja lisäämään kommentteja opinnäytetyöstä. Kun opinnäytetyö on tarpeeksi hyvä ohjaajaopettaja_1:lle, siirtyy se ohjaajaopettaja_2 tutkittavaksi, joka kommentoi viimeiset parannusmuutokset työtä koskien. 

Tämän jälkeen kun opiskelija on tehnyt kyseiset muutokset, siirtyy työ arviointi vaiheeseen eli lähetetään linkki jokaisella arvioijalle, jonka takaa löytyy opinnäytetyö (pdf:nä?) joka on voimassa tietyn ajan.(Jokin tarkastus menetelmä, että linkki on lähtenyt oikeille henkilöille?). Työn luettuaan arvioijat käyvät antamassa oman arvionsa työstä työkalua käyttämällä. Kaikki tarvittavat arviot saatua, tekee työkalu koosteen arvioista ja lähettää tiedot eteenpäin lautakunnalle.


### Vaatimusmäärittelytyön tilaaja
Karo

### Vaatimusmäärittelyn toimittaja
Minä?

## Asiakastarina
Ohjaajaopettaja_1

Opettajalle tulee tieto ylemmältä taholta, että olisi taas yksi mosa ohjeistettavana opinnäytetyön saralla. Ohjaaja saa viestin isommalta taholta sähköpostin välityksellä, että ketä mosaa tulisi ohjata yms metatietoja. 

Jonkin ajan kuluttua saa ohjaaja viestin järjestelmässä(arviointityökalussa), että olisi yksi opinnäytetyön raakile lueskeltavana. Ohjaaja lukasee työn läpi ja lisää parannuskommentit.

Yllä oleva tapahtuu niin kauan kun työ on valmis annettavaksi toisen ohjaajan haukuttavaksi, tai kun aika loppuu. Ennen tätä vaihetta tekee ohjaaja vielä viimeiset parannnukset ennen työn siirtymistä seuraavalla ohjaajalle. 

Myöhemmässä vaiheessa, siis kun ohjaajaopettaja_2 on läksyttänyt mosaa tarpeeksi ja työ siirtyy arvointi vaiheeseen, niin ohjaajaopettaja_1 arvioi vielä työn.  

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
[Opiskelija](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-1)  
[Ohjaaja_1](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-2)  
[Ohjaaja_2](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-5)  
[Vertaiopiskelija](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-4)  
[Welho](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-3)  

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/K2447/TTOS0100/blob/master/stakeholder.PNG)



## Asiakaspolku (Customer Journey)

![](https://github.com/K2447/TTOS0100/blob/master/Asiakaspolku.PNG)


## Yleiset käyttötapaukset (General Use Cases)


![](https://github.com/K2447/TTOS0100/blob/master/UseCase.PNG)

## Touchpoint
### Opiskelija 
![](https://github.com/K2447/TTOS0100/blob/master/TouchpointByOpiskelija2.PNG)

### "Kaikki"

![](https://github.com/K2447/TTOS0100/blob/master/touchpoint_kokonaan.PNG)

<img src="https://github.com/K2447/TTOS0100/blob/master/touchpoint_kokonaan.PNG" data-canonical-src="https://github.com/K2447/TTOS0100/blob/master/touchpoint_kokonaan.PNG" width="1100" height="300" />

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

TV01 Järjestelmän pitää alkuvaiheessa ilmoittaa jokaiselle osapuolelle ja näiden kuitattava ilmotus  
TV02 Järjestelmän pitää vaatia kirjautumista jokaiselta käyttäjältä  
TV03 Järjestelmän pitää vaatia tallentamaan muutokset kaikkien nähtäväksi  
TV04 Järjestelmän pitää ilmoittaa/muistuttaa jos joku osapuolista jättää tekemättä/unohtaa tehdä vaadittavat toiminpiteet.    
TV05 Järjestelmään pitää voida määrittää uusi ohjaaja, vertaisopiskelija, KV, jos vanha potkaisee tyhjää tms.  
TV06 Järjestelmän pitää pitää sisällään tarpeeksi tallenustilaa tms. vaadituille dokumenteille  
TV07 Järjestelmän pitää lähettää ilmoitus kaikille osapuolille jos dokumenttia/dokumentteja on muokattu  


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

ET01 Palvelun käytössä, dokumenttien tallennus, oppilaiden/opettajien välisessä kuittauksessa, kommenttien tallennuksessa ei saa mennä yli 15s  
ET02 Pitää toimia eri alustoilla tabletti, puhelin, PC  
ET03 Pitää toimia yleisimmillä selaimilla  
ET04 Järjestelmän pitää pystyä suoriutumaan useasta yhdenaikaisesta yhteydestä  
ET05 Järjestelmään pitää pysty tallentamaan dokumentteja eri tallennusmuodoissa

### Suorituskyky? (Performance)


### Luotettavuus?
ET01L Järjestelmän pitää palautua vikatilasta alle 15min

ET02L Järjestelmästä oltava backup tiedostot ja nämä pidettävä ajantasalla


### Tietoturva?

ET01T Järjestelmässä käytettävä aina salattua yhteyttä  
ET02T Järjestelmässä oltava kaksiosainen tunnistautumisjärjestelmä  
ET03T Järjestelmässä olevat dokumentit oltava myös salattuja  
ET04T Järjestelmästä ulos lähtevät linkit vanhentuvat ajan myötä  

### Käytettävyys




## Palvelu MockUp-prototyyppi

### [Prototyyppi](https://www.fluidui.com/editor/live/preview/p_sEMp8hlkNp4BylLXBNyyxUenicChJbcJ.1487258487348) 



## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )



# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



## Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

