# 4. Megoldási stratégia

| Cél | Stratégia | Részletek |
|---|---|---|
| C1 Nyers felvétel védelme | Kettős betöltés ellenőrzéssel (NAS + külső HDD), checksum | [MEN](../szabalyzatok/mentes-es-helyreallitas.md), [útmutató](../utmutatok/felvetel-betoltese.md) |
| C2 Katasztrófa | 3-2-1: NAS + külső HDD + Google Drive (Hyper Backup, verziózott, titkosított) | [ADR-0004](../adr/0004-offsite-google-drive.md), [ADR-0005](../adr/0005-hyper-backup.md) |
| C3 Törlés / zsarolóvírus | Btrfs snapshotok, megváltoztathatatlan snapshot, külső HDD csak mentéskor csatlakoztatva | [ADR-0007](../adr/0007-snapshotok.md) |
| C4 Teljesítmény | SMB-hangolás, hibernálás ki, indexelés ki, RAM-bővítés, cache a HDD köteten | [DSM-térkép](../referencia/dsm-beallitasi-terkep.md) |
| C5 Megfelelés | Projektenkénti megőrzési idő ClickUp-ban, kétszemélyes törlés | [MEG](../szabalyzatok/megorzes-es-torles.md) |
| C6 Átláthatóság | Docs-as-code: ez a repó; változási lista; ADR-ek | [VAL](../szabalyzatok/valtozaskezeles.md) |

**Alapelv:** a keretrendszer a meglévő eszközökre épít (Synology-csomagok, FreeFileSync, ClickUp, Google Drive),
új eszközt csak akkor vezetünk be, ha egy meglévő nem fedi le a kockázatot.
