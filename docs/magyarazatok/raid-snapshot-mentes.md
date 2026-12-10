# Miért nem mentés a RAID és a snapshot

> **Diátaxis: magyarázat.**

A RAID 1 két lemezre írja ugyanazt. Ha az egyik lemez meghal, a másik viszi tovább a munkát – ez **rendelkezésre állás**, nem mentés.
Ha törölsz egy fájlt, a RAID mindkét lemezről azonnal törli. Ha egy zsarolóvírus titkosít, mindkét lemezen titkosít.

A snapshot ennél többet tud: egy korábbi állapotot őriz, így a törlés és a felülírás visszafordítható. Btrfs-en ráadásul
olcsó, mert csak a változásokat tárolja. De **ugyanazokon a lemezeken** van, mint az eredeti. Ha a NAS leég, ellopják,
vagy a tárolókészlet tönkremegy, a snapshot is vele megy.

A megváltoztathatatlan snapshot a zsarolóvírus és a feltört adminfiók ellen is véd, mert a megőrzési ideje alatt senki
nem törölheti – de a NAS elvesztése ellen ez sem.

Mentés az, ami **másik eszközön**, ideális esetben **másik helyen** van, és **korábbi verziókat** is őriz. Nálunk ez
a külső meghajtó és a Google Drive-on lévő Hyper Backup. A rétegek nem helyettesítik, hanem kiegészítik egymást
– az összefoglaló táblázat az [átfogó koncepciók](../architektura/08-atfogo-koncepciok.md) között van.
