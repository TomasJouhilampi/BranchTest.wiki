# Funktiokirjasto

kirjaston funktioilla luodaan ja puretaan sanomia.

## Pura_sanoma-funktio

Funktion syntaksi
`Luo sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja)`

* arvot lista sanomaan kuuluvista mittaus tuloksista
* alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki, jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jolla varmisteena toimiva jakojäännös lasketaan

Funktion toiminta

Esimerkkejä funktion käytöstä
```python
 sanoma = luo_sanoma([3000, 4000, 5000, 0],'<','>' '|',127)
 print(sanoma)

<3000|4000|5000|0|116>

```

## Pura_sanoma-funktio

Funktion syntaksi
`Luo sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja)`

* arvot lista sanomaan kuuluvista mittaus tuloksista
* alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki, jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jolla varmisteena toimiva jakojäännös lasketaan

Funktio palauttaa arvolistan, virhekoodin ja virheilmoituksen

Funktion toiminta


