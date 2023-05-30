1. Käynnistä Windows 10 työasema, Linux SRV1 ja Linux SRV2
2. SRV1 ja SRV2 ei tarvitse muuten koskea.
3. Windows 10 työasemasta avaa selain ja sieltä webodm aukeaa etusivulle, sen pitäisi riittää. Jos portaineria tarvitsee siihen on kirjanmerkki.
4. Kirjaudu sisään webodm käyttäjätunnuksella: administrator  , Salasana: Q2werty
5. Kun olet sisällä webodm paina etusivun oikeassa rerunassa olevaa nappia, "+ ADD PROJECT"
6. Anna Projektille nimi ja sitten paina "+ Create Project".
7. Sitten paina "select images" projektin kohdalla oikealla, jonka jälkeen valitset kuvat (ctrl pohjaan valitaksesi useamman kerallaan) ja paina "OPEN"
8. Option kohdasta voit valita miten kuva prosessoidaan, valitse oikea. (esim fast orthophoto)
9. Sitten paina oikealla "review", jonka jälkeen "Start Processing" ja odota että kuva on prosessoinut.
10. Kun kuva on prosessoinut kohtien "Tasks", "viewmap" ja "Edit" alla on plusmerkki (+), kun paina sitä aukeaa vaihtoehtoja lisää.
11. Paina Download assets vierestä olevaa nuolen väkäistä ja sieltä paina "ALL ASSETS". Tämä lataa zipin downloads kansioon.
12. pura zippi tiedosto.
13. Avaa Qgis työpöydän pikakuvakkeesta.
14. paina oikealla isolla lukeva "New Projekt" tai vasen yläkulma "Project" ja sieltä "New"
15. avaa tiedostonhallinta ja sieltä sinne mihin purit zippitiedoston, avaa se kansio ja vedä vasemmassa alakulmassa qgis ruutua olevaan layer ruutuun kaikki .json loppuiset tiedostot
16. Kun haluat tallentaa qgissitä postgresql palvelimelleon kaksi tapaa, tapa yksi kohta 17, tapa kaksi on kohdat 18-20
17. Tallennat painamalla "project" yläpalkista ja sieltä "save to" ja sieltä postgresql, ja iseltä ok
18. paina tehtäväpalkista database, se avaa DB managerin. Sieltä valitse postgis, mahdollisesti oikealla hiiren näppäimellä "connect" johon käyttäjätunnus "postgres" salasana "Q2werty"
19. Kun kiiinteistö on sinisellä valittu, paina import layer/file.
20. Good luck