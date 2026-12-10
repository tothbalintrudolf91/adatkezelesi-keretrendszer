# BIZ – Hozzáférés és biztonság

| ID | Szabály |
|---|---|
| BIZ-01 | Az alapértelmezett `admin` fiókot **KELL** letiltani. |
| BIZ-02 | Minden adminisztrátornak saját fiók **KELL**, kétfaktoros hitelesítéssel. |
| BIZ-03 | Napi munkára használt fiókot az administrators csoportba tenni **TILOS**. |
| BIZ-04 | Megosztott mappához csoport alapon (pl. `editors`) **KELL** jogot adni, csak a szükséges mértékben; a `guest` fióknak hozzáférést adni **TILOS**. |
| BIZ-05 | Auto Block és Account Protection **KELL**, hogy be legyen kapcsolva. |
| BIZ-06 | A tűzfalat **KELL** használni: a LAN engedélyezett, internet felől a ténylegesen szükségesen kívül más szolgáltatást engedni **TILOS**. |
| BIZ-07 | SMB1, AFP, Telnet és NTLMv1 **TILOS**. SSH csak az IT-szolgáltató kérésére, ideiglenesen **LEHET** bekapcsolva. |
| BIZ-08 | QuickConnecten nem használt szolgáltatást elérhetővé tenni **TILOS**. |
| BIZ-09 | A DSM-et biztonsági frissítéseknél automatikusan, funkciófrissítéseknél kézzel, projekten kívüli időben **AJÁNLOTT** frissíteni. |
| BIZ-10 | Jelszót, titkosítási kulcsot vagy ügyféladatot ebbe a repóba tenni **TILOS**. |
| BIZ-11 | A DSM konfigurációról minden változtatás után mentést (`.dss`) **AJÁNLOTT** készíteni, a repón kívül tárolva. |
