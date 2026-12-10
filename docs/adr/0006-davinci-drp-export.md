# ADR-0006: DaVinci projektek: `.drp` export lezáráskor

- **Állapot:** Javasolt
- **Dátum:** 2026-12-10
- **Érintett szabályok:** MEN-09

## Kontextus és probléma

A DaVinci projektkönyvtár a Blackmagic Cloudon van (elfogadott – a NAS-on futó könyvtár hálózaton
megbízhatatlan volt). Így a vágás maga egyik helyi mentésben sincs benne.

## Megfontolt lehetőségek

1. Csak a Blackmagic Cloudra hagyatkozni
2. `.drp` export minden projekt lezárásakor a projektmappába (opcionálisan `.dra` archívum médiával)
3. Rendszeres `.drp` export munka közben is

## Döntés

2. lehetőség kötelezően, 3. ajánlottan nagyobb mérföldköveknél. A `.drp` a projektmappába kerül,
így a NAS-, külső HDD- és Google Drive-másolatok automatikusan tartalmazzák.

## Következmények

- **Jó:** a vágás független a Blackmagic Cloud elérhetőségétől.
- **Ár:** egy kézi lépés lezáráskor.
- **Teendő:** [NYITOTT] van-e Blackmagic Cloud saját mentés/export lehetőség, amit ütemezni lehet.
