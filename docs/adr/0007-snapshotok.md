# ADR-0007: Snapshotok és megváltoztathatatlan snapshot

- **Állapot:** Javasolt
- **Dátum:** 2026-12-10
- **Érintett szabályok / CR-ek:** MEN-10 – MEN-12, CR-003, CR-004

## Kontextus és probléma

A RAID 1 csak lemezhiba ellen véd. Véletlen törlés, felülírás vagy zsarolóvírus ellen jelenleg nincs gyors visszaút.

## Döntés

Snapshot Replication bekapcsolása Btrfs köteteken:

| Mappa | Gyakoriság | Megőrzés |
|---|---|---|
| `Projects` | Óránként munkaidőben | 48 óránkénti + 14 napi |
| `Archive` | Naponta | 30 nap, ebből 7 nap megváltoztathatatlan |
| `Exports` | Naponta | 30 nap |

A `#snapshot` mappa csak adminisztrátoroknak látható.

## Következmények

- **Jó:** percek alatti visszaállítás; zsarolóvírus nem törölheti a megváltoztathatatlan snapshotot.
- **Ár:** a törölt nagy fájlok a snapshot lejártáig foglalják a helyet; a megváltoztathatatlan snapshot alatt a hely nem szabadítható fel.
- **Nem helyettesíti** a mentést: ugyanazon a lemezen van.
