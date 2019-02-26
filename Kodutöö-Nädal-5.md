● Esimene iteratsioon on välja kirjutatud user storydena

● User storyd on jagatud taskideks

● Igal taskil on vastutaja, mahuhinnang ja tähtaeg

● Raport iga liikme tehtud tööde kohta alates aine algusest

● Lühike ülevaade projekti seisust ja tekkinud probleemidest, sh kas on valdkondi, kus vajate abi


## User storyd

Rakenduse nimi - CLOCKER

* Rakenduse kasutaja saab rakenduse esmasel avamisel valida sisselogimise ja uue kasutajakonto registreerimise vahel. Sisselogides saan ma juurdepääsu ülejäänud rakenduse funktsioonidele, kasutajakonto registreerimisel saan ma Kasutaja millega sisse logida.

* Sisselogimata kasutajana saan ma logida sisse sisestades oma konto kasutajanime ja parooli.

    * Tulemus: Saan juurdepääsu rakenduse funktsioonidele.

* Potentsiaalse kasutajana(ei ole registreerinud) saan ma registreerida kasutajakonto sisestades oma e-mail ja soovitud kasutajanime ja parooli. Olles seda teinud ja "Registreeri" nupule vajutanud, salvestab süsteem selle kasutaja kui kõik vajalikud tingimused on täidetud(Hilisemas iteratsioonis) ja ma saan sisse logida rakendusse.

     * Tulemus: Kasutaja millega rakendust kasutada.

* Sisseloginud kasutajana saan ma näha kõik enda eelmised taimerid.

    * Tulemus: Nimekiri tehtud taimerite kuupäaevade/kellaaegadega (kõige uuem üleval) , millele vajutades saab anda igale taimerile nime või gruppi .

* Sisseloginud kasutajana saan alustada uue taimeri vajutades PLAY nupule. Siis algab uus loendur,  kus ma saan sisestada taimeri pealkirja ja gruppi ja salvestada.

   * Tulemus: Uus taimer.

* Sisseloginud kasutajana saan jätkata olemasolevat taimerit . Valin vajaliku taimeri ja vajutades PLAY nupule. Täpselt sama taimer on loodud, kuid selle nimi ja rühm on juba täidetud. 

     * Tulemus: Loodud sama taimer.

* Sisseloginud kasutajana saan peatuda taimeri, vajutades STOP nuppu. Taimer jääb ajaloosse.
    * Tulemus: Taimer peatas.

* Sisseloginud kasutajana saab muuta lõpetatud taimeriandmeid ( algus, lõpp, pealkiri või gruppi) vajutades nuppule EDIT. 
    * Tulemus: Taimeri andmed on vahetatud.

* Sisseloginud kasutajana võib luua kasutajagruppe ja kutsuda neile teisi kasutajaid, kõik sama grupi kasutajad näevad teiste osalejate taimerit. Seda tehakse taimeri seadetes.
   * Tulemus: Rühmale kuuluvad taimerid kuvatakse üldnimekirjas (mitte ainult taimerite omanik).

* Sisseloginud kasutajana saab vaadata statistikat oma taimerite järgi, sorteerida neid nime / rühma / kuupäeva järgi  vajutades nupule SORT ja saada kogu kasutatud aja.
   * Tulemus: Sorteeritud taimeri nimikiri ja kulutatud aeg.

## Taskid on Issues tabi all githubis. Saab vaadata ka Projects tabi alt.

## Raport iga liikme tehtud tööde kohta alates aine algusest

* Nikita Popov
  * Tutvusin projekti tegemiseks vajaliku tarkvaraga(Java, Spring Boot, ReactJS, HTML, CSS, JQuery)
  * Github-i keskkonna tegemine projekti ja tiimi jaoks
  * Arutasin tiimis projekti ülesehitust

* Jelena Šibalova
  * Tarkvaraga tutvumine
  * User storyd registreerimise ja sisselogimise kohta, taskid
  * Kasutajaliidese prototüüpi loomine
  * Mõtisklenud projekti disaini ning otsinud potentsiaalseid ideid


