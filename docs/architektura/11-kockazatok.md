# 11. Kockázatok és technikai adósság

| # | Kockázat | Valószínűség | Hatás | Kezelés | Állapot |
|---|---|---|---|---|---|
| K1 | Nyers felvételnek nincs offsite másolata | Alacsony | Kritikus | [ADR-0009](../adr/0009-nyers-felvetel-offsite.md) | Nyitott |
| K2 | Külső HDD-k nincsenek tükrözve: minden fájl csak az egyiken van | Közepes | Magas | Második másolat vagy tükrözés | Nyitott |
| K3 | Külső HDD-k folyamatosan csatlakoztatva (zsarolóvírus eléri) | Közepes | Magas | Csak mentéskor csatlakoztatni | Javasolt |
| K4 | Nincs snapshot | Magas | Magas | [ADR-0007](../adr/0007-snapshotok.md), CR-003 | Javasolt |
| K5 | Áramkimaradás írás közben | Közepes | Magas | UPS + biztonságos leállítás (CR-006) | [NYITOTT] van-e UPS |
| K6 | 2 TB SSD megtelik proxykkal | Magas | Közepes | Kvóta, takarítási szabály, riasztás <15% | Javasolt |
| K7 | DaVinci projekt csak a felhőben (Blackmagic Cloud) | Alacsony | Magas | [ADR-0006](../adr/0006-davinci-drp-export.md) | Javasolt |
| K8 | Egy ember tudása (bus factor) | Közepes | Magas | Ez a dokumentáció + útmutatók | Folyamatban |
| K9 | QuickConnect kiteszi a bejelentkezést | Alacsony | Magas | 2FA, Auto Block, felesleges szolgáltatások ki | Javasolt |

## Technikai adósság

- A jelenlegi DSM-beállítások ismeretlenek: a [DSM-térkép](../referencia/dsm-beallitasi-terkep.md) „Jelenlegi” oszlopa kitöltendő.
