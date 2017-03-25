## Opinnäytetyön arviointi

Yleiskuvaus	

Opinnäytetyön arviointiin hyväksymisen jälkeen opinnäytetyön arvioi kaksi työhön nimettyä ohjaajaa, vertaisopiskelija ja opinnäytetyön tilaaja. Tämän lisäksi opiskelija täyttää itsearviontilomakkeen.

## Kuva

![](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/usecase2.png)

### Laatija	Olli Nikkonen

  * 25.3.2017
  * Opinnäytetyön arviointiprosessi.
	
### Käyttäjäroolit	

  * rooli 1	Opiskelija             lukuoikeudet
  * rooli 2	Ohjaaja 1	       lukuoikeudet
  * rooli 3	Ohjaaja 2              lukuoikeudet
  * rooli 4	Opinnäytetyön tilaaja  lukuoikeudet
  * rooli 5	Vertaisopiskelija      lukuoikeudet


### Esitiedot

  * Opiskelija on ladannut opinnäytetyönsä opinnäytearviointijärjestelmään ja pyytänyt ohjaajilta hyväksyntää arviointiin. 

### Käyttötapauksen kuvaus

  * 1   Ohjaaja kirjautuu järjestelmään
  * 2   Ohjaaja hyväksyy opinnäytetyön arvioitavaksi
  * 3.1   Ohjaaja 1, ohjaaja 2, opiskelija, vertaisopiskelija ja opinnäytetyön tilaaja saavat sähköpostitse ilmoituksen arvioitavasta opinnäytetyöstä.
  * 3.2   Sähköpostiviesti sisältää linkin opinnäytetyöhön sekä linkin arviointilomakkeseen.
  * 4   Kaikki osapuolet arvioivat opinnäytetyön
  * 5   Opinnäytetyö käsitellään arviointipalaverissa   
 			
(P1)
  *   3.3 Sähköposti ei saavu osapuolelle

(P2)
  *   4.1 Arviointilomakkeen palatus ei onnistu, serveriin ei saa yhteyttä.



### Poikkeukset
 
   * P1	

Järjestelmä odottaa vastausta kahden viikon sisään ja lähettää muistutusviestin ajan ylittyessä. Tai järjestelmä ilmoittaa ohjaajille vastauksen uupumisesta.

  * P2	

Järjestelmä ilmoittaa lomakkeessa, että arviointia ei voi lähettää ja pyytää ottamaan yhteyttä oppilaitoksen henkilökuntaan. Kirjoitetun arvioinnnin voi tallettaa arvoijan kiintolevylle.

### Lopputulos	

Opiskeijan opinnäytetyö on arvioitu ja lopullinen arviointi tapahtuu arviointipalaverissa, jonka tulos talletetaan arviointijärjestelmään.

## Käyttötiheys

Vaikea arvioida

### Muut vaatimukset 	
v1 Arvioinnilla on määräaika, jonka ylittyessä arvioinnin tekemättä jättänyt henkilö saa automaattisen muistutuksen ja opinnäytetyön ohjaajille tulee tästä viesti.


