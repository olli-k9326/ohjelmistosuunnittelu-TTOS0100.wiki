## Opinnäytetyön hyväksyminen arviointiin

Yleiskuvaus	
Opiskelija palauttaa opinnäytetyön järjestelmään ja ohjaajat antavat siitä palautetta ja
mahdollisesti hyväksyvät työn arviointiin

## Kuva

![](https://github.com/olli-k9326/ohjelmistosuunnittelu-TTOS0100/blob/master/usecase1.png?raw=true)

###Laatija	Olli Nikkonen

  * 25.3.2017
  * Opinnäytetyön arviointiprosessi.
	
### Käyttäjäroolit	

  * rooli 1	Opiskelija      Kaikki oikeudet
  * rooli 2	Ohjaaja 1	Kaikki oikeudet
  * rooli 3	Ohjaaja 2       Kaikki oikeudet

### Esitiedot

  * Opiskelijalla ja ohjaajilla on tunnukset järjestelmään  ja opinnäytetyötä on työstetty pidemmän aikaa ja opiskelija on aikaisemmin pyytänyt ohjaajilta palautetta järjestelmän kautta. 

### Käyttötapauksen kuvaus

  * 1   Opiskelija kirjautuu järjestelmään
  * 2   Opiskelija lähettää opinnäytetyön palveluun
  * 3   Opiskelija lähettää ilmoituksen valmiista opinnäytetyöstä
  * 4   Ohjaaja 1 ja 2 kirjoittaa palautteen opinnäytetyöstä
  * 5.1   Molemmat hyväksyvät opinnäytetyön v0.99 => v1.0
  * 6.1   Opinnäytetyö valmis arvioitavaksi
  * 5.2	Jompikumpi ohjaaja ei hyväksy opinnäytetyötä arvioitavaksi
  * 6.2	Palautteen anto opiskelijalle
 			
(P1)
  * 2.1 Opiskelijan opinnäytetyön uploadaaminen epäonnistuu.

(P2)
  * 5.1 Ohjaaja vanhingossa hylkää opinnäytetyön hyväksymisen sijasta tai päinvastoin.



### Poikkeukset
 
   * P1	

Järjestelmä ilmoittaa ponnahdusikkunan kautta uploadauksen epäonnistuneen

  * P2	

Järjestelmä lähettää tiedotteen valinnasta eteenpäin vasta puolen tunnin kuluttua opinnäytetyöpäätöksestä, jona aikana ohjaaja voi korjata virheellisen valinnan.	

### Lopputulos	

Opiskelijan opinnäytetyö on hyväksytty arviointia varten ja tästä lähetetään tieto sidosryhmille. Jos opinnäytetyötä ei hyväksytty, opiskelija voi lukea kirjoitetun palautteen järjestelmästä

##

Muut vaatimukset 	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
v1 Opinnäytetyön koko ei saa olla yli 10 MB
v2 Järjestelmässä ilmoitus toisille osapuolille lähtee vasta 30 minuuttia käyttäjän päätöksen jälkeen

