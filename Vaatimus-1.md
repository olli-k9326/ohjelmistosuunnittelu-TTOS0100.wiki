### Testitapaus ID  : TCID1

  * Testitapauksen suunnittelija: Olli Nikkonen
  * Testitapauksen hyväksyjä: -
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Olli Nikkonen - testitapaus luotu

### Testin kuvaus

Testataan kestääkö opinnäytetön arviointilomakkeen lähetys alle 5 sekuntia.

### Testin tavoite

Tavoitteena saada lähetettyä opinnäytetyön arviointilomake 5 sekunnissa järjestelmään JAMKin verkon ulkopuolelta.

### Linkit

  * Vaatimus: [REG0017](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/wiki/vaatimusmaarittely#suorituskyky-performance) Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [Use Case 2](Use-Case-2)
  * Ominaisuus: [Opinnäytetyön arviointi ominaisuus](Opinnäytetyön-arviointi-ominaisuus)

### Alkutilanne (Pre-state): 

Ennen testiä on ennakkoon luotu opiskelijan ja ohjaajat testitilit ja testiopinnäytetyö. Testiohjaajantilillä on hyväksytty opinnäytetyö

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Täytä opinnäytetyöarviointilomake ja lähetä | Arviointilomake alkaa siirtymään palvelimelle|
| 2. Mittaa lomakkeen siirtymiseen kuluva aika| < 5 sekuntia |

### Huomioitava testin aikana

 * *Huomioi:* Testiä ei tehdä yhteydellä, jonka lähetysnopeus on alle 256 KB/s

### Testin lopputilanne (End-State)

Jokainen mitattu aika oli alle 5 sekuntia

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Lomakkeen lataamiseen meni aikaa < 5 sekuntia

FAIL Lomakkeen lataamiseen meni aikaa > 5 sekuntia

