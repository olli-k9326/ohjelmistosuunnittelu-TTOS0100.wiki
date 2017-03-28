### Testitapaus ID  : TCID2

  * Testitapauksen suunnittelija: Olli Nikkonen
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Olli Nikkonen - testitapaus luotu

### Testin kuvaus

Testataan lähettääkö järjestelmä automaattisesti sähköpostiviestit ohjaajan hyväksyessä opinnäytetyön arviointiin.

### Testin tavoite

Tavoitteena on saada järjestelmä automaattisesti lähettämään sähköpostiviestit sen jälkeen, kun ohjaaja hyväksyy opinnäytetyön arviointiin. Viestin tulee saada ohjaaja 1, ohjaaja 2, opiskelija, vertaisopiskelija ja tilaaja.

### Linkit

  * Vaatimus: [REG004](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) Arvioinnin lähettämisen tulee kestää alle 5 sekuntia  
  * Käyttötapaus: [Use Case 2](Use-Case-2)
  * Ominaisuus: [Opinnäytetyön arviointi ominaisuus](Opinnäytetyön-arviointi-ominaisuus)

### Alkutilanne (Pre-state): 

Ennen testiä on ennakkoon luotu opiskelijan, vertaisopiskelijan ja kahden ohjaajan testitilit ja testiopinnäytetyö. Myöskin työnantajan testisähköpostiosoite on luotu. Testiohjaajan tilillä on hyväksymistä odottava opinnäytetyö

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Hyväksy ohjaajantestitilillä opiskelijan opinnäytetyö arvioitavaksi| Järjestelmä lähettää sähköpostiviestit vaadituille henkilöille|
| 2. Tarkista testihenkilöiden sähköpostitilit | Jokaisella tilillä on järjestelmästä lähetetty sähköpostiviesti oikealla sisällöllä|
| 3. Toistetaan 5 kertaa ||

### Huomioitava testin aikana

 * *Huomioi:* Tilaajan sähköposti tulee olla ulkopuoliselta palveluntarjoajalta.

### Testin lopputilanne (End-State)

ohjaaja 1, ohjaaja 2, opiskelija, vertaisopiskelija ja tilaaja ovat saaneet sähköpostiviestin, jossa on linkki arviointilomakkeeseen

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS ohjaaja 1, ohjaaja 2, opiskelija, vertaisopiskelija ja tilaaja ovat saaneet sähköpostiviestin, jossa on linkki arviointilomakkeeseen

FAIL ohjaaja 1, ohjaaja 2, opiskelija, vertaisopiskelija tai tilaaja ei ole saanut sähköpostiviestiä, jossa on linkki arviointilomakkeeseen

