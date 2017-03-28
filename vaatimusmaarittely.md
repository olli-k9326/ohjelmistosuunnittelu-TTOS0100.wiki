# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosjaprof)
* [Sidosryhmäkuva](#sidosryhmäkuva)
* [Asiakaspolku](#asiakaspolku)
* [Yleinen käyttötapaus](#käyttötapaukset)
* [Yleiset toiminnalliset vaatimukset](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#ominaisuudet)
* [Testaus ja laadunvarmistus](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#testauksen-vaatimukset-testing-requirements)
* [Lähteet](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#dokumentit-standardit-ja-l%C3%A4hteet)

## Johdatus



### Palvelukuvaus
Työkalu opinnäytteiden sujuvaan sähköiseen arvointiin. 


### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Olli Nikkonen, JAMK, ICT-alan opiskelija

## Asiakastarina

Tilanne kuvaus opiskelija näkökulmasta:
Opiskelijalla on neljäs opintovuosi käynnissä ja hänen olisi aika tehdä opinnäytetyö. Opiskelija on aikasemmin ollut harjoittelussa yrityksessä X ja on sopinut yrityksen kanssa opinnäytetyön tekemisestä yritykselle.
Opiskelija lähettää ensin opinnäytetyönsä koulutusvastaavalle ja tämä mahdollisesti hyväksyy aiheen.
Tämän jälkeen opiskelijalle/opinnäytetyölle määritellään Ohjaaja 1 ja Ohjaaja 2. Opinnäytetyötä kehitetään versioon 0.99 kunnes tehdään sen arviointi. Opinnäytetyöstä tehdään viisi arviontia: Opiskelija tekee yhden, vertaisopiskelija, ohjaaja 1, ohjaaja 2 ja mahdollinen toimeksiantaja. 
Tavoitteena poistaa nykyisessä prosessissa tarvittavat paperit. 


## <a name="sidosjaprof"></a>Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


# Profiili 1

Keksi näitä lisää!

<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/rejon-Rejon-s-Head-800px.png" width="250"/>

* Matti Mallikas
* Tieto- ja viestintä tekniikan opiskelija 
* Opiskelee neljättä vuotta tieto- ja viestintätekniikkaa ja on aloittamassa opinnäytetyön tekemisen. On ollut aikaisemmin yrityksessä työharjoittelussa ja keksinyt yhdessä työnantajan kanssa sopivan harjoitustyön aiheen. Harrastaa vapaa-ajallaan peliohjelmointia ja 3D-mallinnusta.

Arvo: Ura, kehitys

### Ryhmä/segmentti:

opiskelija

### Välineet ja vehkeet:

Kotona tehokas pöytäkone, kannettava kolme näyttöä eli kaikki olennaiset.

# Profiili 2

Keksi näitä lisää!

<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/1462057875-800px.png" width="400"/>

* Veikko Vallaton
* Logistiikka alan opiskelija 
* Opiskelee 5 vuotta ammattikorkeakoulussa ja on saanut kurssit niukin naukin läpi. On paljon toimintaa opiskeluelämän ulkopuolella, lapset ja kiinnostavaa harrastustoimintaa. 

Arvo: Vapaa-aika, ystävät, perhe

### Ryhmä/segmentti:

opiskelija

### Välineet ja vehkeet:

Perusläppäri.

# Profiili 3

<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/johnny-automatic-tough-guy-800px.png" width="200"/>

* Ossi Ohjaaja
* Opinnäytetyön ohjaaja 
* Työskentelee ammattikorkeakoulussa IT-alan opettajana. Ohjaajaa ei voisi vähempää kiinnostaa oppilaan ohjaus, 
mutta on saanut roolin hoitaakseen, koska nakki napsahti.

Arvo: Työnteko, sivistys

### Ryhmä/segmentti:

Opettaja/Ohjaaja

### Välineet ja vehkeet:

Perusläppäri.

# Profiili 4

<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/female-head-800px.png" width="200"/>

* Maija Sikanen
* Opinnäytetyön ohjaaja 
* Työskentelee ammattikorkeakoulussa matematiikan opettajana. On todella kiinnostunut oppilaiden ohjauksesta, erityisesti pienimuotoinen vinoilu virheistä on hänelle lempipuuhaa.

Arvo: Sivistys, perhe

### Ryhmä/segmentti:

Opettaja/Ohjaaja

### Välineet ja vehkeet:

Perusläppäri.

# Profiili 5

<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/hypermodern-avatar-final-800px.png" width="200"/>

* Ossi Työmies
* Opinnäytetyön tilaaja 
* Toimii aloittelevan Daisy-pelitalon toimitusjohtajana. On itsekin käynyt JAMK:ssa aikoinaan suorittamassa insinöörin tutkinnon.

Arvot: Ura, kehitys, raha

### Ryhmä/segmentti:

Työelämä

### Välineet ja vehkeet:

Perusläppäri.

# Profiili 6

<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/woman-head-with-flower-800px.png" width="200"/>

* Heli Helinäkeiju
* Vertaisopiskelija 
* Opiskelee Ohjelmistotekniikan-koulutusohjelmassa viimeistä vuotta. 

Arvo: Ura, ystävät

### Ryhmä/segmentti:

Opiskelija

### Välineet ja vehkeet:

Läppäri.

## Sidosryhmäkuva (Stakeholder map) <a name="sidosryhmäkuva"></a>

![](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/sidosryhma3.png)

## Asiakaspolku (Customer Journey) <a name="asiakaspolku"></a>


<img src="https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/asiakaspolku2.png" width="1600"/>


## Yleiset käyttötapaukset (General Use Cases) <a name="käyttötapaukset"></a>

[Use Case1](Use-Case-1) <br>
[Use Case2](Use-Case-2)

## Sekvenssikaavio

![](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/sekvenssikaavio.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Käyttäjä voi poistua ohjaajien arvonnasta tallettamatta arvonnan tuloksia.| Käytettävyys | Olli Nikkonen | 
| REQ002 | Ohjaajan tulee antaa palaute opinnäytetyöstä kahden viikon sisään, kun opiskelija on lähettänyt pyynnön | Yleinen | Olli Nikkonen | 
| REQ003 | Opinnäytetyön arviointilomake tulee täyttää kahden viikon sisään sen luomisesta. | Yleinen | Olli Nikkonen | 
| REQ004 | Opinnäytentyön hyväksymisestä arviointiin tulee lähettää sähköpostiviestit ohjaajille, tilaajalle, vertaisopiskelijalle ja opinnäytetyötä tehneelle opiskeljalle | Yleinen | Olli Nikkonen | 
| REQ005 | Opiskelijalla tulee olla valittuna vertaisarvioija ennen kuin opinnäytetyötä pyydetään arviointiin| Yleinen | Olli Nikkonen | 
| REQ006 | Opiskelijan tulee saada Ohjaaja 1 palautetta koska vain halutessaan | Yleinen | Olli Nikkonen | 
| REQ007 | Jos kaksi opiskelijaa tekee opinnäytetyötä, sille tehdään kaiken kaikkiaan vain kuusi arviota | Yleinen | Olli Nikkonen | 
| REQ008 | Opiskelija tai ohjaaja voi halutessaan ladata opinnäytetyön järjestelmästä | Yleinen| Olli Nikkonen | 
| REQ009 | Opiskelijalta vaaditaan kuittaus arviointityökalun käyttöohjeiden lukemisesta | Yleinen | Olli Nikkonen | 
| REQ010 | Koulutusvastaavalle voi ehdottaa opinnäytetyötä viikon välein | Yleinen | Olli Nikkonen | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ0011 | Opinnäytetyön koko saa olla korkeintaan 10 MB| Yleinen | Olli Nikkonen | 
| REQ0012 | Opinnäytetyö tulee olla talletettuna pdf-formaatissa| Yleinen | Olli Nikkonen | 
| REQ0013 | Jos arviointilomaketta ei ole täytetty määräaikaan mennessä, siitä lähetetään nuhtelu sähköpostitse. | Yleinen | Olli Nikkonen |
| REQ0014 | Sovelluksen tulee olla helppokäyttöinen | Käytettävyys| Olli Nikkonen |
| REQ0015 | Arviointityökalun tulisi sisältää kattavat ohjeet palvelun käytöstä| Yleinen | Olli Nikkonen |

### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ0016 | Ohjaajien arvonnan tulee kestää alle 2 sekuntia| Suorituskyky | Olli Nikkonen | 
| REQ0017 | Arvioinnin lähettämisen tulee kestää alle 5 sekuntia | Suorituskyky | Olli Nikkonen| 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ0018 | Järjestelmän tulee toimia vakaasti ruuhkahuipussakin| Luotettavuus | Olli Nikkonen | 

### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ0019 | Sovelluksen tulee käyttää salattua yhteyttä | Tietoturva | Olli Nikkonen | 
| REQ0020 | Opinnäytetyön ja arviointilomakkeen URL:ssa oleva id-tunnisteen tulee olla vaikeasti arvattava| Tietoturva | Olli Nikkonen | 


## Palvelu MockUp-prototyyppi

[MockUp-prototyyppi](https://www.fluidui.com/editor/live/livePreview/cF9hZWlFbU1LMnJJbGNtUE9zME9uVFFBeUQ2OUd3dE5xUg==)

![](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/MockUP.PNG)

## Tärkeimmät tunnistetut ominaisuudet (Features) <a name="ominaisuudet"></a>

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Opinnäytetyö palaute-ominaisuus](Opinnäytetyö-palaute-ominaisuus) | | |
| [Opinnäytetyön arviointi-ominaisuus](Opinnäytetyön-arviointi-ominaisuus) | | |
| [Ohjaajien ja vertaisarvioijan arvonta -ominaisuus](Ohjaajien-ja-vertaisarvioijan-arvonta-ominaisuus) | | |

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Testitapaus| Linkki | Muuta |
|:-:|:-:|:-:|
| Testataan kestääkö opinnäytetön arviointilomakkeen lähetys alle 5 sekuntia.| [Testitapaus 1](Testitapaus-1) | | 
| Testataan lähettääkö järjestelmä automaattisesti sähköpostiviestit ohjaajan hyväksyessä opinnäytetyön arviointiin. | [Testitapaus 2](Testitapaus-2) | | 
| Testataan Ohjaajien arvonta-ominaisuutta | [Testitapaus 3](Testitapaus-3) | | 
| Testataan miten järjestelmä kestää useita samanaikaisia käyttäjiä | [Testitapaus 4](Testitapaus-4) | | 
| Testataan kuinka helppoa opinnäytearvointityökalusovellusta on käyttää. | [Testitapaus 5](Testitapaus-5) | | 

### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely |