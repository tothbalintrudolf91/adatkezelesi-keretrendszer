# 8. Átfogó koncepciók

## 8.1 Elnevezés és mappastruktúra

Egy projekt = egy mappa, egységes sablonnal: [projekt mappasablon](../referencia/projekt-mappasablon.md).
Minden folyamat (FreeFileSync, snapshot, megőrzés) erre a struktúrára épül.

## 8.2 Védelmi rétegek

| Réteg | Mi ellen véd | Mi ellen **nem** |
|---|---|---|
| RAID 1 | Egy lemez meghibásodása | Törlés, sérülés, zsarolóvírus, tűz |
| Btrfs checksum + scrubbing | Csendes adatsérülés | Törlés, tűz |
| Snapshot | Törlés, felülírás | NAS elvesztése |
| Megváltoztathatatlan snapshot | Zsarolóvírus, rosszindulatú admin | NAS elvesztése |
| Külső HDD | NAS elvesztése | Tűz/lopás a telephelyen |
| Google Drive (Hyper Backup) | Telephely elvesztése | – (a nyers felvételt nem tartalmazza) |

Bővebben: [Miért nem mentés a RAID és a snapshot](../magyarazatok/raid-snapshot-mentes.md).

## 8.3 Ellenőrzés

Egy másolat csak akkor számít, ha ellenőriztük (checksum vagy visszaállítási próba). Lásd [INT](../szabalyzatok/integritas-es-felugyelet.md).

## 8.4 Négy szem elv

Törlés és NAS-módosítás két ember tudtával történik (Rudi + Zsolt).

## 8.5 Docs-as-code

A keretrendszer ez a repó: verziózott, áttekinthető, és minden változásnak van indoka (ADR) és nyoma (commit, CHANGELOG).
