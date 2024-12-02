# Ülevaade
See repositoorium sisaldab `tudengitoit.ee` veebilehe lähtefaile. `tudengitoit.ee` on platvorm, kust tudengid leiavad taskukohaseid retsepte ja lihtsaid juhiseid nende valmistamiseks. Veebileht on loodud selleks, et tudengitel oleks võimalik valmistada maitsvaid roogasid ilma suure eelarveta.

## Repositooriumi Struktuur
Alljärgnevalt on toodud ülevaade kaustade ja failide struktuurist ning nende sisust:
### 1. CSS Kaust (`css/`)
* `style.css` - Siin failis asuvad kõik veebilehe kujundusreeglid, sealhulgas paigutus, värvid, fondid ja muud visuaalsed elemendid

### 2. Andmed Kaust (`data/`)
* `recipes.json`:

  JSON-fail, mis sisaldab kogu retseptide infot. Iga retsepti kohta on:
   * Id
   * Retsepti nimi
   * Retsepti lühikirjeldus
   * Pilt
   * Koostisosade nimekiri
   * Valmistamisjuhend

### 3. Piltide Kaust (`img/`)
* Kaust sisaldab retseptide juurde kuuluvaid pilte
   * `retsept1.jpg, retsept2.jpg, ...`  Need pildid illustreerivad vastavaid roogasid ja on seotud `recipes.json` failis olevate retseptidega

### 4. JavaScript Kaust (`js/`)
* `script.js`

  See fail sisaldab veebilehe dünaamilisi funktsionaalsusi, näiteks:
  * Retseptide laadimine `recipes.json` failist
  * Retseptide kuvamine veebilehel
  * Interaktiivsete elementide haldamine

### 5. HTML Failid
* `index.html`: Veebilehe avaleht, kus asuvad retseptid ning pakub navigeerimist teistele lehtedele
* `meist.html`: "Meist" leht, kus on kirjeldatud tudengitoit.ee eesmärk ja visioon
* `retsept.html`: Leht avab laeb `script.js` abil `recipes.json` failist vastava indeksiga retsepti

## Tuleviku Täiustused
* Lisada retseptide **kataloog**, et kasutajad saaksid kiiremini leida retsepte kategooriate alusel
* Lisada iga retsepti juurde toitumisalane teave
* Luua rohkem retseptide kategooriaid, näiteks taimetoidu- või veganvalikud
* Rakendada **kasutajate tagasisidesüsteem**, mis lubab külastajatel retsepte hinnata ja kommenteerida.