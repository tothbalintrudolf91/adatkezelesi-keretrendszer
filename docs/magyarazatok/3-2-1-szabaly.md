# A 3-2-1 szabály

> **Diátaxis: magyarázat.**

A 3-2-1 szabály a mentés legelterjedtebb ökölszabálya: **3** másolat (az eredetivel együtt), **2** különböző
adathordozón, ebből **1** telephelyen kívül. Egy újabb változata (3-2-1-1-0) ehhez hozzáteszi, hogy egy másolat
legyen offline vagy megváltoztathatatlan, és a visszaállítási próbák **0** hibával fussanak le.

Miért pont ez? Mert minden szám egy-egy kockázattípus ellen véd. A három másolat a véletlen egyidejű hibák ellen,
a két adathordozó-típus az azonos okból (pl. egy hibás lemezszéria) bekövetkező hibák ellen, a telephelyen kívüli
másolat a tűz, lopás, beázás ellen.

## Hol tartunk

| Adat | Másolatok | Adathordozók | Offsite | Megfelel? |
|---|---|---|---|---|
| Projektfájlok, DaVinci, assetek, exportok | NAS + külső HDD + Google Drive | HDD/SSD + felhő | ✔ | ✔ (a Hyper Backup bevezetése után) |
| Nyers felvétel | NAS + 1 külső HDD | HDD | ✘ | ✘ – [ADR-0009](../adr/0009-nyers-felvetel-offsite.md) |

## Hivatkozások

- [CISA: Data Backup Options](https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf) (3-2-1 szabály)
