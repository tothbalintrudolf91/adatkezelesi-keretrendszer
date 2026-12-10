# Felvétel betöltése (ingest)

> **Diátaxis: útmutató.** Szabályok: MEN-01 – MEN-03. *Az eszköz (checksumos másoló) még nyitott kérdés.*

**Előfeltétel:** a projektmappa létezik ([sablon](../referencia/projekt-mappasablon.md)); a külső meghajtó csatlakoztatva.

1. Helyezd be az SD-kártyát. **Ne** dolgozz közvetlenül róla.
2. Másold a kártya teljes tartalmát a NAS-on `Archive/<projekt>/01_Raw/<kártya-azonosító>/` alá.
3. Másold ugyanezt a külső meghajtóra, azonos mappanévvel.
4. Ellenőrizd mindkét másolatot az eredetivel (checksum vagy FreeFileSync „Összehasonlítás: fájltartalom”).
5. Ha bármelyik ellenőrzés eltér: ismételd meg a másolást. **Ne** formázd a kártyát.
6. Ha mindkettő egyezik: jegyezd fel a ClickUp-feladatba (dátum, kártya, méret, „ellenőrizve”).
7. Csak ezután formázhatod a kártyát – a kamerában.
