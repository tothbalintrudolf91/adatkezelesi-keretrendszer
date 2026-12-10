# MEG – Megőrzés és törlés

Kapcsolódó döntések: [ADR-0002](../adr/0002-ugyfelenkenti-megorzes.md), [ADR-0003](../adr/0003-ketszemelyes-torles.md).

## Megőrzési mátrix

| Állapot / adat | Hol él | Szabály |
|---|---|---|
| Aktív projekt | NAS (SSD: projekt + proxy, HDD: nyers) | A NAS-on marad, amíg munka folyik |
| Lezárt projekt | Archívum (külső HDD + offsite) | ~30 nappal lezárás után le a NAS-ról |
| Proxy / render cache | NAS SSD | Lezáráskor törlendő |
| Végleges export | Archívum + offsite | Határozatlan ideig *(javasolt)* |
| Ügyfélspecifikus | Szerződés szerint | Felülírja az alapértelmezést |

## Szabályok

| ID | Szabály |
|---|---|
| MEG-01 | A megőrzési időt minden projektre ClickUp-ban **KELL** rögzíteni. |
| MEG-02 | Ügyfélszerződésben rögzített megőrzési szabály az alapértelmezést **KÖTELEZŐEN** felülírja. |
| MEG-03 | Proxykat és render cache-t a projekt lezárásakor **AJÁNLOTT** törölni. |
| MEG-04 | Lezárt projektet a lezárás után kb. 30 nappal **AJÁNLOTT** a NAS-ról archiválni. *(javasolt)* |
| MEG-05 | Végleges exportokat **AJÁNLOTT** határozatlan ideig megőrizni, hacsak a szerződés másként nem rendelkezik. *(javasolt)* |
| MEG-06 | Végleges törlést Rudi és Zsolt közös jóváhagyása nélkül végrehajtani **TILOS**. |
| MEG-07 | Törléskor az adatot **minden** másolatról (NAS, külső HDD, Google Drive, snapshotok lejárata) **KELL** eltávolítani, és a törlést naplózni (mit, mikor, ki hagyta jóvá). |
| MEG-08 | Kiselejtezett adathordozót biztonságos adattörlés vagy fizikai megsemmisítés előtt a cégből kiadni **TILOS**. ([NIST SP 800-88](https://csrc.nist.gov/pubs/sp/800/88/r1/final)) |
| MEG-09 | Lejárt megőrzésű projekteket negyedévente **AJÁNLOTT** felülvizsgálni. *(javasolt)* |

## Nyitott

- Alapértelmezett megőrzési idő, ha nincs ügyfél-megállapodás.
- Törlési napló helye (ClickUp vagy ez a repó – ügyféladat nélkül).
