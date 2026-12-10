# ADR-0004: Offsite másolat Google Drive-on, nyers felvétel nélkül

- **Állapot:** Elfogadott
- **Dátum:** 2026-12-10
- **Döntéshozók:** Rudi, Zsolt
- **Érintett szabályok:** MEN-05 – MEN-08

## Kontextus és probléma

A NAS és mindkét külső meghajtó ugyanabban az épületben van: tűz, lopás vagy beázás mindent visz.
Van meglévő, kihasználatlan Google Drive tárhely (néhány TB), de a nyers felvétel nem fér el rajta.

## Megfontolt lehetőségek

1. Google Drive a meglévő tárhelyen – mindenről, kivéve nyers felvétel
2. Új fizetős felhőtárhely mindenre
3. Külső meghajtó rotációja telephelyen kívülre (jelenleg nem lehetséges)

## Döntés

1. lehetőség: projektfájlok, DaVinci projektek, assetek és exportok kerülnek Google Drive-ra.
A nyers felvétel offsite kérdése külön döntés: [ADR-0009](0009-nyers-felvetel-offsite.md).

## Következmények

- **Jó:** nincs új költség; a legkisebb, de kritikus adatok (a vágás maga) védve vannak.
- **Ár:** a nyers felvétel továbbra is csak a telephelyen van.
- **Teendő:** eszközválasztás ([ADR-0005](0005-hyper-backup.md)), ügyféladat felhőbe kerülésének ellenőrzése a szerződésekkel ([ADV](../szabalyzatok/adatvedelem.md)).
