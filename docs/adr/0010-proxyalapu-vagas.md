# ADR-0010: Proxyalapú vágás

- **Állapot:** Elfogadott
- **Dátum:** 2026-12-14
- **Döntéshozók:** Rudi (Zsolt megerősítésére vár)
- **Érintett szabályok / CR-ek:** 02-megkötések T4, DSM-térkép §0, §5, §6; felülvizsgálat A-1

## Kontextus és probléma

A NAS valójában DS920+, két 1GbE porttal; egy port gyakorlatban kb. 110 MB/s-ot visz.
Egyetlen 4K ProRes 422 HQ stream ennek kb. a felét használja, így több párhuzamos stream
közvetlenül a NAS-ról nem vágható akadás nélkül. A link aggregation egyetlen Mac-et nem gyorsít.

## Döntési szempontok

- Akadásmentes vágás a meglévő hardveren
- Nincs új költség
- Az eredeti anyag minősége a végső kimenetben nem sérül

## Megfontolt lehetőségek

1. Közvetlen vágás az eredeti anyagról a NAS-ról (a jelenlegi terv) – 1GbE-n nem tartható
2. **Proxyalapú vágás** – kis bitrátájú proxyk a vágáshoz, az eredeti csak színezéshez és végső rendereléshez
3. Hálózati vagy NAS-csere (2,5GbE / 10GbE) – költséges, külön döntés
4. Aktív projekt eredeti anyaga a Mac helyi meghajtóján – a mentési és megosztási modellt felborítja

## Döntés

2. lehetőség:

- A proxyk a **betöltés után** elkészülnek, a `Proxies` megosztásra.
- A vágás proxyval történik; az eredeti anyagra csak színezéshez és a végső rendereléshez vált a Resolve.
- A Resolve **render cache** a Mac helyi SSD-jén van, nem a NAS-on.

A 3. lehetőség (hálózat / NAS bővítése) külön ADR-t kap, ha a költségkeret ismert (K-06).

## Következmények

- **Jó:** a meglévő hardveren akadásmentes vágás; a proxyk kis helyet foglalnak.
- **Ár:** a proxygenerálás időt és CPU-t visz betöltés után; színezés és végső render lassabb lehet.
- **Teendők:** a betöltési és lezárási útmutató, a Mac-beállítások és a DSM-térkép frissítése; a Mac belső SSD-jének mérete a render cache-hez (kérdés).
