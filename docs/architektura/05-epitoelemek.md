# 5. Építőelemek nézete

## 5.1 Tárolási elemek

| Elem | Konfiguráció | Szerep | Megosztott mappák |
|---|---|---|---|
| HDD-kötet | 2 × HDD, RAID 1, 4 TB, Btrfs | Archívum, nyers felvétel | `Archive` |
| SSD-kötet | 2 × SSD, RAID 1, 2 TB, Btrfs | Aktív projektek, proxyk, exportok | `Projects`, `Proxies`, `Exports` |
| NVMe | 1 TB | Csak olvasási cache a HDD köteten | – |
| Külső HDD A/B | 2 × 8 TB, **nem tükrözött** | Betöltési és lezárási másolat | – |
| Google Drive | néhány TB | Offsite, verziózott | Hyper Backup célmappa |
| Blackmagic Cloud | – | DaVinci projektkönyvtár | – |
| ClickUp | – | Ügyfélenkénti megőrzés nyilvántartása | – |

## 5.2 Adatkategóriák

Lásd [ADO – Adatosztályozás](../szabalyzatok/adatosztalyozas.md): nyers felvétel, assetek,
DaVinci projektek, egyéb projektfájlok, exportok, proxyk/gyorsítótár.

## 5.3 Folyamatelemek

| Folyamat | Eszköz | Indítás |
|---|---|---|
| Betöltés | Finder / [NYITOTT: eszköz checksummal] | Kézi |
| Lezárási másolat | FreeFileSync | Kézi (Rudi) |
| Offsite mentés | Hyper Backup | Ütemezett, éjszaka |
| Snapshot | Snapshot Replication | Ütemezett |
| Integritás | Adattisztítás (scrubbing), S.M.A.R.T. | Ütemezett |
| Riasztás | DSM értesítések | Eseményvezérelt |
