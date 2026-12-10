# ADR-0009: Nyers felvétel offsite másolata

- **Állapot:** Javasolt (nyitott – döntés szükséges)
- **Dátum:** 2026-12-10

## Kontextus és probléma

A nyers felvétel pótolhatatlan, mégis csak két helyen van: a NAS-on és **egyetlen**, nem tükrözött
külső meghajtón, ugyanabban az épületben. Google Drive-ra nem fér ([ADR-0004](0004-offsite-google-drive.md)),
meghajtót elvinni jelenleg nem lehet.

## Megfontolt lehetőségek (értékelés az interjú után)

1. Kockázat tudatos vállalása, dokumentálva, időszakos felülvizsgálattal
2. Fizetős felhőtárhely csak a nyers felvételre (pl. Synology C2 Storage, S3-kompatibilis tárhely) Hyper Backuppal
3. Második NAS másik helyszínen (Hyper Backup / Snapshot Replication)
4. Külső meghajtó rotáció, ha a szervezeti akadály megszűnik
5. Csak lezárt projektek nyers anyaga offsite, a megőrzési idő végéig

## Döntés

[NYITOTT] – az interjú és költségbecslés után.

## Következmények

Döntés után kitöltendő.
