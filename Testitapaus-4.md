### Testitapaus ID  : TCID3

  * Testitapauksen suunnittelija: Olli Nikkonen
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Olli Nikkonen - testitapaus luotu

### Testin kuvaus

Testataan Ohjaajien arvonta-ominaisuutta

### Testin tavoite

Koulutusvastaavan suorittaman Ohjaajien ja vertaisarvioijan arvonnan suoritusaika pyritään pitämään alle 2 sekunnissa

### Linkit

  * Vaatimus: [REQ0016](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#suorituskyky-performance) Arvioinnin lähettämisen tulee kestää alle 5 sekuntia 
  * Ominaisuus: [Ohjaajien ja vertaisarvioijan arvonta -ominaisuus](Ohjaajien-ja-vertaisarvioijan-arvonta-ominaisuus)

### Alkutilanne (Pre-state): 

Koulutusvastaavan, ohjaajien ja opiskelijoiden testitilit on laadittu. Ohjaajia on 20 kpl ja opiskelijoita 20 kpl.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjaudu järjestelmään koulutusvastaavan testitunnuksilla | Kirjautuminen onnistui |
| 2. Arvo arvontaikkunassa uusi ohjaaja 1, ohjaaja 2 ja vertaisopiskelija ja mittaa aika | kesto < 2 sekuntia |
| 3. Kirjaudu ulos järjestelmästä | Uloskirjautuminen onnistui |
| 4. Toista 20 kertaa | |


### Testin lopputilanne (End-State)

Jokainen mitattu aika oli alle 2 sekuntia

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Arvonnan suorittamiseen mennyt aika < 2 sekuntia

FAIL Arvonnan suorittamiseen mennyt aika > 2 sekuntia

