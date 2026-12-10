# ADR-0005: Offsite eszköz: Hyper Backup (nem Cloud Sync)

- **Állapot:** Javasolt
- **Dátum:** 2026-12-10
- **Érintett szabályok / CR-ek:** MEN-05 – MEN-08, CR-008

## Kontextus és probléma

A Google Drive-ra a NAS-ról kell menteni ([ADR-0004](0004-offsite-google-drive.md)). Két Synology eszköz jöhet szóba.

## Megfontolt lehetőségek

1. **Hyper Backup** – verziózott mentés, Smart Recycle megőrzés, kliensoldali titkosítás, integritás-ellenőrzés
2. **Cloud Sync** – mappatükrözés; a törlés vagy titkosítás a felhőbe is átszinkronizálódhat

## Döntés

Hyper Backup, mert egy tükör nem mentés: a zsarolóvírus által titkosított fájl a tükörben is felülíródik,
míg a verziózott mentés korábbi állapotot is őriz.

Javasolt beállítás: éjszakai futás, Smart Recycle (pl. 30 verzió), kliensoldali titkosítás,
havi integritás-ellenőrzés.

## Következmények

- **Jó:** verziók, titkosítás, ellenőrizhetőség.
- **Ár:** a mentés csak Hyper Backuppal (vagy a Hyper Backup Explorerrel) olvasható vissza; a titkosítási kulcs elvesztése = a mentés elvesztése.
- **Teendő:** a kulcs tárolása két helyen (MEN-07).
