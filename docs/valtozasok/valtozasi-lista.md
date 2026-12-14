# Változási lista

> Zsoltnak és a külső IT-szolgáltatónak. Szabályok: [VAL](../szabalyzatok/valtozaskezeles.md). Beadás: [útmutató](../utmutatok/valtozasi-kerelem.md).
> **Prioritás (Eisenhower):** F+S = fontos és sürgős · F = fontos, nem sürgős · S = sürgős, nem fontos · – = nem fontos, nem sürgős · ? = még nincs besorolva
> **Állapotok:** Tervezet → Jóváhagyásra vár → Jóváhagyva → Végrehajtva → Ellenőrizve · Elutasítva

| CR | Változás | Indok | Kockázat | Visszaállítás | Prioritás | Állapot |
|---|---|---|---|---|---|---|
| CR-001 | DSM-állapot felmérése: „Jelenlegi” oszlop kitöltése | Minden további CR alapja | Nincs (csak olvasás) | – | ? | Tervezet |
| CR-002 | HDD hibernálás ki; indexelés ki a média-megosztásokon | Akadásmentes vágás | Kis többletfogyasztás | Visszakapcsolás | ? | Tervezet |
| CR-003 | Snapshot Replication: Projects óránként, Archive/Exports naponta | [ADR-0007](../adr/0007-snapshotok.md) | Tárhelyhasználat | Ütemezés törlése | ? | Tervezet |
| CR-004 | Megváltoztathatatlan snapshot az Archive-on (7 nap) | Zsarolóvírus | 7 napig nem szabadítható fel hely | Lejárat után kikapcsolás | ? | Tervezet |
| CR-005 | RAM bővítés 8 GB-ra (gyári 4 GB + 1 × 4 GB Synology-modul; típus rendelés előtt ellenőrizendő) | Cache és fájlgyorsítótár | Leállás a beszereléskor | Modul eltávolítása; csak akkor, ha az Erőforrásfigyelő tartósan magas memóriahasználatot mutat | – | Tervezet |
| CR-006 | UPS csatlakoztatása, biztonságos leállítás | Áramszünet | – | – | ? | Tervezet |
| CR-007 | NVMe cache: csak olvasás, HDD köteten, szekvenciális I/O kihagyása | [ADR-0008](../adr/0008-ssd-cache-csak-olvasas.md) | Rövid cache-újraépítés | Eredeti mód | ? | Tervezet |
| CR-008 | Hyper Backup → Google Drive, éjszaka, titkosítva | [ADR-0004](../adr/0004-offsite-google-drive.md), [ADR-0005](../adr/0005-hyper-backup.md) | Sávszélesség éjszaka | Feladat törlése | ? | Tervezet |
| CR-009 | SMB: min. SMB2+Large MTU, aláírás/titkosítás ki LAN-on, Mac VFS modul be, AFP ki | Teljesítmény | Régi kliens kieshet | Előző értékek | ? | Tervezet |
| CR-010 | Értesítések: e-mail Rudinak és Zsoltnak (INT-05) | Korai riasztás | – | – | ? | Tervezet |
| CR-011 | Adattisztítás negyedévente, S.M.A.R.T. hetente/havonta | Integritás | Lassulás futás közben | Ütemezés törlése | ? | Tervezet |
| CR-012 | Biztonsági alapok: admin ki, 2FA, Auto Block, QuickConnect szűkítés | [BIZ](../szabalyzatok/hozzaferes-es-biztonsag.md) | Kizárás, ha a 2FA elvész | Helyreállító kódok | ? | Tervezet |
