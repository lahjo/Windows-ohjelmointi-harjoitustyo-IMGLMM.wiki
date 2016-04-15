## Harjoitustyö suunnitelma
Harjoitustyönä on tarkoitus toteuttaa Esport seuranta ohjelma joka kerää turnaus sekä ottelu tietoja League of legends nimisestä pelistä joka on yksi suosituimpia esport pelejä.

Ohjelman on tarkoitus hakea omasta tietokannasta pelin eri turnauksien tietoja joita käytetään hyväksi perus tödennäköisyyksien laskemiseen sekä helpottaa tilastoseurantaa loppukäyttäjälle jotka ovat kiinnostuneita pelin joukkueiden suorituksista. Lopuksi ohjelma hakee eri veikkaus sivustoilta mahdollisia vedonlyöntikertoimia ja näyttää ne ottelun statiikka näyttö ikkunassa.

Harjoitustyöhön kuluva aika on laskettu menevän yhden viikon verran kummaltakin ryhmän jäseneltä.

## Tärkeimmät toiminnallisuudet & Ohjelmistoarkkitehtuuri kaavio
Ohjelman tärkeimpänä toiminnallisuutena on tiedon hakeminen sekä sen käsitteleminen omasta tietokannasta. Tietokanta hakun ominaisuus toteutetaan mahdollisesti LINQ kirjastolla. Kun tieto on saatua haettua tietokannasta onnistuneesti ohjelma analysoi ja laskee jokaiselle tulevalle ottelulle yleisimpien vedonlyönti kohteiden todennälöisyyskisä jotka on saatu laskettua aiemmista otteluiden tilastoista.

Viimeisinpänä toimintona ohjelman on tarkoitus osata hakea tietyiltä vedonlyönti sivustoilta valitun ottelun kertoimia. Vedonlyönti sivuston web crawlaus toteutetaan selenium kirjatolla joka on suunniteltu web pohjaiset ohjelmien testaukseen.

Alla olevassa kuvassa on kuvattu Ohjelmiston arkkitehtuuri toteutuksesta.

<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/esportBook.png">

### Tietokanta
Alla olevassa kuvassa on alustava suunitelma tietokanta ratkaisusta.

<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/EER.PNG" width="450">

### Mockup
Käyttöliittymä on pyritty pitämään yksinkertaisen ja helposti käytettävissä.

<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/1.PNG" width="400">
<img src="https://github.com/lahjo/Windows-ohjelmointi-harjoitustyo-IMGLMM/blob/master/kuvat/2.PNG" width="400">




