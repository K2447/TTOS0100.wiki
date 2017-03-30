# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/K2447/TTOS0100/wiki/vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)


## Johdatus
Tilaaja on tehnyt tilauksen, jossa hän pyytää suunniteltavaksi opinnäytetyön arviointityökalun. 


### Palvelukuvaus
Tilaaja haluaa, automatisoidun ohjelman, jossa opiskelija pääsee jakamaan koulutusvastaavalla hyväksytetyn  opinnäytetyönsä palveluun, jonka kautta ohjaajaopettaja_1 pääsee katselemaan työtä ja lisäämään kommentteja opinnäytetyöstä. Kun opinnäytetyö on tarpeeksi hyvä ohjaajaopettaja_1:lle, siirtyy se ohjaajaopettaja_2 tutkittavaksi, joka kommentoi viimeiset parannusmuutokset työtä koskien. 

Tämän jälkeen kun opiskelija on tehnyt kyseiset muutokset, siirtyy työ arviointi vaiheeseen eli lähetetään linkki jokaisella arvioijalle, jonka takaa löytyy opinnäytetyö (pdf:nä?) joka on voimassa tietyn ajan.(Jokin tarkastus menetelmä, että linkki on lähtenyt oikeille henkilöille?). Työn luettuaan arvioijat käyvät antamassa oman arvionsa työstä työkalua käyttämällä. Kaikki tarvittavat arviot saatua, tekee työkalu koosteen arvioista ja lähettää tiedot eteenpäin lautakunnalle.


### Vaatimusmäärittelytyön tilaaja
Karo Saharinen

### Vaatimusmäärittelyn toimittaja
Veerti Pekonniemi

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
[Tilaaja (Welho)](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-3)  
[EVILHACKER](https://github.com/K2447/TTOS0100/wiki/Asiakasprofiili-6)  
## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/K2447/TTOS0100/blob/master/stakeholder.PNG)



## Asiakaspolku (Customer Journey)

![](https://github.com/K2447/TTOS0100/blob/master/Asiakaspolku.PNG)


## Yleiset käyttötapaukset (General Use Cases)

![](https://github.com/K2447/TTOS0100/blob/master/Usecase_V3.PNG)

* [Use case Arviointi](https://github.com/K2447/TTOS0100/wiki/Use-case-Arviointi)

* [Use case Kirjautuminen](https://github.com/K2447/TTOS0100/wiki/Use-case-Kirjautuminen)


* [Use case Kommentointi](https://github.com/K2447/TTOS0100/wiki/Use-Case-Kommentointi)

## Touchpoint
### Opiskelija 

![](https://github.com/K2447/TTOS0100/blob/master/TouchpointByOpiskelija2.PNG)

### "Kaikki"
## V1
![](https://github.com/K2447/TTOS0100/blob/master/touchpoint_kokonaan.PNG)  
## V2
![](https://github.com/K2447/TTOS0100/blob/master/TouchpointV2.PNG)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| TV01 | Järjestelmän pitää alkuvaiheessa ilmoittaa jokaiselle osapuolelle ja näiden kuitattava ilmotus   | 
| TV02 | Järjestelmän pitää vaatia kirjautumista jokaiselta käyttäjältä   |  
| TV03 | Järjestelmän pitää vaatia tallentamaan muutokset |
| TV04 | Järjestelmän pitää ilmoittaa, jos järjestelmässä tapahtuu muutoksia  |
| TV05 | Järjestelmän pitää ilmoittaa/muistuttaa jos joku osapuolista jättää tekemättä/unohtaa tehdä vaadittavat toiminpiteet | 
| TV06 |   Järjestelmään pitää voida määrittää uusi ohjaaja, vertaisopiskelija, KV, jos vanha potkaisee tyhjää tms.        |               |             |
| TV07 |  Järjestelmän pitää pitää sisällään tarpeeksi tallenustilaa tms. vaadituille dokumenteille |
| TV08 | Järjestelmän pitää lähettää ilmoitus tietyille osapuolille jos dokumenttia/dokumentteja on muokattu          |               |             |
| TV09 | Järjestelmän pitää poistaa vanhat ei aktiiviset käyttäjät          |               |             |
| TV10 |Järjestelmässä pitää olla jonkinlainen tukipalvelu           |               |             |



## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
|ET01| Palvelun käytössä, dokumenttien tallennus, oppilaiden/opettajien välisessä kuittauksessa, kommenttien tallennuksessa ei saa mennä yli 15s|  
|ET02| Pitää toimia eri alustoilla tabletti, puhelin, PC|  
|ET03| Pitää toimia yleisimmillä selaimilla|  
|ET04| Järjestelmän pitää pystyä suoriutumaan useasta yhdenaikaisesta yhteydestä|  
|ET05| Järjestelmään pitää pysty tallentamaan dokumentteja eri tallennusmuodoissa|

### Suorituskyky? (Performance)


### Luotettavuus?
| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
|ET01L| Järjestelmän pitää palautua vikatilasta alle 15min|
|ET02L| Järjestelmästä oltava backup tiedostot ja nämä pidettävä ajantasalla|


### Tietoturva?
| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
|ET01T| Järjestelmässä käytettävä aina salattua yhteyttä  |
|ET02T| Järjestelmässä oltava kaksiosainen tunnistautumisjärjestelmä  |
|ET03T| Järjestelmässä olevat dokumentit oltava myös salattuja  |
|ET04T| Järjestelmästä ulos lähtevät linkit vanhentuvat ajan myötä  |

### Käytettävyys


## Palvelu MockUp-prototyyppi

### [Prototyyppi](https://www.fluidui.com/editor/live/preview/p_sEMp8hlkNp4BylLXBNyyxUenicChJbcJ.1487258487348) 



## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus |
| :-: |
| [Huomautus ominaisuus](https://github.com/K2447/TTOS0100/wiki/Huomautus-ominaisuus) | | |
| [Kirjautumis ominaisuus](https://github.com/K2447/TTOS0100/wiki/Kirjautumis-ominaisuus) | | |
| [Arviointi ominaisuus](https://github.com/K2447/TTOS0100/wiki/Arviointi-ominaisuus) | | |

