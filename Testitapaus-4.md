### Testitapaus ID  : TCID4

  * Testitapauksen suunnittelija: Olli Nikkonen
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Olli Nikkonen - testitapaus luotu

### Testin kuvaus

Testataan miten järjestelmä kestää useita samanaikaisia käyttäjiä

### Testin tavoite

Järjestelmän tulee toimia vakaasti ruuhkahuipussakin

### Linkit

  * Vaatimus: [REQ0018](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#luotettavuus) Järjestelmän tulee toimia vakaasti ruuhkahuipussakin
  * Ominaisuus: [Ohjaajien ja vertaisarvioijan arvonta -ominaisuus](Ohjaajien-ja-vertaisarvioijan-arvonta-ominaisuus)

### Alkutilanne (Pre-state): 

Koulutusvastaavan, ohjaajien ja opiskelijoiden testitilit on laadittu. Ohjaajia on 100 kpl ja opiskelijoita 100 kpl. On laadittu testauksen suorittava järjestelmä.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Laita testijärjestelmä pyörimään | |
| 2. Kirjaudu testikäyttäjällä järjestelmään| Kirjautumisen kesto < 5 sekuntia |
| 3. Testaa opinnäytetyöarvion lähetys| Aika < 5 sekuntia|
| 4. Testaa viestin lähetys| Aika < 5 sekuntia|
| 5. Kirjaudu ulos| Aika < 5 sekuntia |
| 6. Toista 20 kertaa | |


### Testin lopputilanne (End-State)

Järjestelmä toimii normaalisti ilman erityisiä viiveitä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS

| Toiminto | Aika |
| -------- | ---- |
| opinnäytetyöarvion lähetys | < 5 sek |
| viestin lähetys | < 5 sek |
| Uloskirjautuminen | < 5 sek |

FAIL 

| Toiminto | Aika |
| -------- | ---- |
| opinnäytetyöarvion lähetys | > 5 sek |
| viestin lähetys | > 5 sek |
| Uloskirjautuminen | > 5 sek |

