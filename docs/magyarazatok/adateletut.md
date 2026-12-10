# Az adatok életútja

> **Diátaxis: magyarázat.**

Egy videóprojekt adatai nem egyformán értékesek, és nem is egyformán sokáig. A nyers felvétel a legértékesebb:
ha elveszik, a forgatást nem lehet megismételni. A proxyk a legkevésbé: bármikor újragenerálhatók. A keretrendszer
ezért nem „mindent mindenhova” elven működik, hanem minden adatot a pótolhatósága szerint véd.

Az életút négy szakasza – **betöltés, aktív munka, lezárás, archiválás** – mind más igényt támaszt. Betöltéskor a gyorsaság
másodlagos, a két ellenőrzött másolat a lényeg. Aktív munkánál a sebesség számít, ezért van a projekt SSD-n, és ezért
kell a snapshot: a legtöbb adatvesztés véletlen törlésből vagy felülírásból fakad, nem hardverhibából. Lezáráskor
a projekt egy helyre kerül, hogy később egyben lehessen visszahozni vagy törölni. Archiválva az adat lekerül a NAS-ról,
hogy az aktív munkának legyen helye.

A törlés is az életút része, nem kudarc. Az ügyféladat korlátlan tárolása tárhelybe kerül, és adatvédelmi kockázat;
ezért van ügyfelenkénti megőrzési idő ([ADR-0002](../adr/0002-ugyfelenkenti-megorzes.md)) és kétszemélyes törlés
([ADR-0003](../adr/0003-ketszemelyes-torles.md)).

Az állapotgépet és a részletes lépéseket lásd az [arc42 futásidejű nézetében](../architektura/06-futasideju-nezet.md).
