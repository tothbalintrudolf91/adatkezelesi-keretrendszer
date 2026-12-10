# ADR-0008: Egyetlen NVMe: csak olvasási cache a HDD köteten

- **Állapot:** Javasolt
- **Dátum:** 2026-12-10
- **Érintett CR-ek:** CR-007

## Kontextus és probléma

Egy darab 1 TB-os NVMe van SSD cache-ként. Nem ismert, melyik kötethez és milyen módban van csatolva.

## Megfontolt lehetőségek

1. Írás-olvasás cache egy meghajtóval – a Synology nem ajánlja: a meghajtó hibája adatvesztést okozhat
2. Csak olvasási cache a HDD köteten, „szekvenciális I/O kihagyása” bekapcsolva
3. Cache az SSD köteten – gyakorlatilag nem gyorsít
4. Második NVMe → RAID 1 írás-olvasás cache vagy M.2 tárolókészlet (kompatibilitási lista!)

## Döntés

2. lehetőség most; 4. opcionális bővítés később.

## Következmények

- **Jó:** biztonságos; a kis véletlen olvasások (metaadat, bélyegképek) gyorsulnak.
- **Ár:** az írás nem gyorsul.
- **Teendő:** ellenőrizni, melyik kötethez van most csatolva.

## Hivatkozások

- [Synology: SSD cache megfontolások](https://kb.synology.com/en-global/DSM/tutorial/What_are_Some_Considerations_for_Creating_SSD_Cache)
