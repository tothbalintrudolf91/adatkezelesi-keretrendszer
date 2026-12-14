# DSM beállítási térkép – Synology DS920+

> **Diátaxis: referencia.** Ajánlott értékek a mi felhasználási esetünkre, a Synology dokumentációja alapján, a szerver érintése nélkül.
> A **Jelenlegi** oszlopot az tölti ki, aki hozzáfér a NAS-hoz. Eltérés esetén új sor a [változási listán](../valtozasok/valtozasi-lista.md).
> **(ell.)** = a jelenlegi állapottól függ, módosítás előtt ellenőrizendő. A menünevek DSM 7.2 / 7.3 / 7.4 között kissé eltérhetnek.

**Feltételezett felhasználás:** a NAS fő feladata a videóvágás; a DaVinci Resolve Mac-ről, közvetlenül SMB-n
dolgozik a NAS-ról; az exportok is a NAS-ra kerülnek; a projektkönyvtár Blackmagic Cloudon van;
nyers anyag → HDD-kötet, aktív projekt és proxy → SSD-kötet.

## 0. Hardver (Synology adatlap)

| Elem | DS920+ | Megjegyzés |
|---|---|---|
| CPU | Intel Celeron J4125, 4 mag / 4 szál | SMB-kiszolgálásnál elegendő |
| RAM | 4 GB DDR4 non-ECC, 1 bővítőhely, max. 8 GB (4 + 4) | Bővítés ajánlott (§2) |
| Meghajtóhelyek | 4 × 3,5"/2,5" SATA (+5 DX517-tel, eSATA) | Jelenleg 2 × HDD (RAID 1, 4 TB) + 2 × SSD (RAID 1, 2 TB) |
| M.2 | 2 × M.2 2280 NVMe | Jelenleg 1 × 1 TB cache; kompatibilitási lista szükséges |
| Hálózat | 2 × 1GbE RJ-45 (Link Aggregation / failover) | Gyakorlatban ~110 MB/s portonként – ez a valódi korlát ([ADR-0010](../adr/0010-proxyalapu-vagas.md)) |
| USB | 2 × USB 3.2 Gen 1, 1 × USB-C (csak bővítő) | |
| Max. kötetméret | 108 TB (32 GB RAM-mal 200 TB) | Nem korlát |

## 1. DSM és frissítések – *Vezérlőpult → Frissítés és visszaállítás*

| Beállítás | Ajánlás | Indok | Jelenlegi |
|---|---|---|---|
| DSM verzió | Legújabb stabil (7.3 vagy 7.4) **(ell.)** | A 7.3 lazított a Plus modellek meghajtó-kompatibilitási szabályain | |
| Automatikus frissítés | Fontos/biztonsági automatikusan; funkciófrissítés kézzel, projekten kívül | Egy frissítés vágás közben újraindíthatja a NAS-t | |
| Ütemezés | Éjszaka / hétvégén | | |
| Konfiguráció mentése | Automatikus mentés Synology fiókba és/vagy `.dss` export minden változtatás után | Gyors újraépítés | |

## 2. Hardver és energia – *Vezérlőpult → Hardver és energia*

| Beállítás | Ajánlás | Indok | Jelenlegi |
|---|---|---|---|
| RAM | Bővítés **8 GB**-ra (hivatalos maximum), Synology-modullal | Az SSD cache metaadata RAM-ot használ; több fájlgyorsítótár. Nem Synology-modulnál a Synology nem ad teljes garanciát / támogatást | |
| HDD hibernálás | **Ki** (vagy csak több óra után) | Ébredéskor a Resolve megakad | |
| Energiaütemezés | Nincs (mindig be) | | |
| Újraindulás áramszünet után | Be | | |
| Ventilátor | Csendes vagy Hűvös | Meleg helyiségben Hűvös | |
| UPS | USB-n, biztonságos leállítással | Írás közbeni áramszünet a fő sérülési kockázat | |
| Hangjelzés | Meghajtó- és kötethibánál maradjon be | | |

## 3. Tárolás – *Tárolókezelő*

| Beállítás | Ajánlás | Indok | Jelenlegi |
|---|---|---|---|
| 1. készlet: HDD | RAID 1 (2 lemezes SHR-1 ugyanaz) – archívum / nyers | | |
| 2. készlet: SSD | RAID 1 – aktív projekt + proxy | Gyors véletlen I/O | |
| Fájlrendszer | **Btrfs** mindkettőn | Snapshot, checksum, megváltoztathatatlan snapshot | |
| SSD cache (1 TB NVMe) | **Csak olvasási**, **csak a HDD** köteten **(ell.)** | Írás-olvasás cache-hez 2 NVMe kell RAID 1-ben ([ADR-0008](../adr/0008-ssd-cache-csak-olvasas.md)) | |
| „Szekvenciális I/O kihagyása” | **Be** | A nagy videóolvasás szekvenciális; a cache a kis fájloknak kell | |
| 2. NVMe (opció) | Azonos NVMe → RAID 1 írás-olvasás cache vagy M.2 tárolókészlet | Opcionális bővítés | |
| Adattisztítás | Ütemezve, **negyedévente**, éjszaka/hétvégén | Csendes sérülés felderítése | |
| S.M.A.R.T. | Gyorsteszt hetente, kiterjesztett havonta | | |
| Meghajtó-riasztások | Be (§10) | | |
| Hot spare | Nem lehetséges – tartalék lemez a polcon | | |
| Helyvisszanyerés (TRIM) | Be az SSD-készleten, éjszaka | | |

## 4. Megosztott mappák – *Vezérlőpult → Megosztott mappa*

Javasolt felosztás: `Archive` (HDD) · `Projects` (SSD) · `Proxies` (SSD) · `Exports` (SSD → lezáráskor HDD).

| Beállítás | Ajánlás | Indok | Jelenlegi |
|---|---|---|---|
| Adat-checksum | **Be** az Archive, Exports, Projects mappán | Btrfs sérülésészlelés; nagy fájloknál kis költség | |
| Fájltömörítés | **Ki** | A videó már tömörített | |
| Hozzáférési idő rögzítése | **Soha** | Minden olvasásnál megspórol egy írást | |
| Mappatitkosítás | **Ki** a vágási megosztásokon | CPU- és sávszélesség-költség, nehezebb helyreállítás | |
| Lomtár | Be, **30 nap után ürül** | Különben a törölt média foglalja a helyet | |
| Lomtár hozzáférés | Csak adminisztrátorok | | |
| Elrejtés jogosulatlanok elől | Be | | |
| Kvóta | Opcionális a Proxies-on | Ne töltse meg a 2 TB SSD-t | |
| Jogosultságok | Csoportok (pl. `editors`), `guest` nélkül | | |

## 5. SMB – *Vezérlőpult → Fájlszolgáltatások → SMB*

| Beállítás | Ajánlás | Indok | Jelenlegi |
|---|---|---|---|
| SMB szolgáltatás | Be | | |
| Max. protokoll | SMB3 | | |
| Min. protokoll | **SMB2 és Large MTU** | SMB1 ki; az „SMB3” minimum DSM-ben csak 3.1.1-et jelent, ami kliensek blokkolhat | |
| Átviteli titkosítás | **Kliens által meghatározott / Ki** a megbízható LAN-on | Csökkenti az SMB sebességet (Synology) | |
| Szerver-aláírás | **Auto / Ki** a LAN-on | Csökkenti az SMB sebességet (Synology) | |
| Opportunista zárolás | **Be** – de ki, ha a titkosítás kényszerített | Jobb gyorsítótárazás | |
| Tartós leírók (durable handles) | Be | Rövid hálózati kiesést túlél | |
| Aszinkron olvasás | Be | | |
| SMB3 Multichannel | **Csak ha a Mac 2 porttal** csatlakozik (macOS 11.3+); Link Aggregationnel nem kombinálható | Kétszeres sávszélesség | |
| Mac VFS modul speciális karakterekhez | **Be** | Különben a „:” stb. elrontja a fájlneveket | |
| Veto files | Opcionális: `/.DS_Store/._*/` **(előbb teszt)** | Kevesebb Mac-metaadat | |
| NTLMv1 | Ki | Biztonság | |
| Bonjour | Be | A Mac megtalálja a NAS-t | |
| Átviteli napló | Normálisan ki; hibakereséshez ideiglenesen be | I/O-költség | |
| AFP | **Ki** | Az Apple elavultnak tekinti | |
| NFS | Ki, ha nem kell | | |

Mac-oldali lépések: [Mac-beállítások](mac-beallitasok.md).

## 6. Hálózat – *Vezérlőpult → Hálózat*

| Beállítás | Ajánlás | Indok | Jelenlegi |
|---|---|---|---|
| IP | **Statikus** vagy DHCP-foglalás | Stabil csatolások és Resolve-útvonalak | |
| LAN 1 / LAN 2 | Egy port a Mac-nek, egy az irodának – **vagy** mindkettő Multichannelre | | |
| Link Aggregation | **Nem** egy vágónál (egy kliensnél nem gyorsít); kizárja a Multichannelt | | |
| Jumbo frame (MTU 9000) | Csak ha az útvonal minden eleme támogatja; különben 1500 **(teszt)** | Eltérő MTU akadást okoz | |
| Switch | Legalább 1GbE; gyorsabb switch a NAS 1GbE portjai miatt nem gyorsít | | |
| DNS / átjáró | Rögzített, helyes értékek | | |

## 7. Snapshotok – *Snapshot Replication*

| Beállítás | Ajánlás | Jelenlegi |
|---|---|---|
| Projects | Óránként munkaidőben; 48 óránkénti + 14 napi | |
| Archive | Naponta, 30 nap | |
| Exports | Naponta, 30 nap | |
| Megváltoztathatatlan | Archive-on, 7 nap | |
| `#snapshot` mappa | Rejtve vagy csak adminnak | |

## 8. Mentés – *Hyper Backup*

| Beállítás | Ajánlás | Jelenlegi |
|---|---|---|
| Cél | Google Drive: Projects, Exports, assetek (nyers kivételével) | |
| Ütemezés | Éjszaka | |
| Verziók | Smart Recycle, pl. 30 verzió | |
| Kliensoldali titkosítás | Be, kulcs két helyen | |
| Integritás-ellenőrzés | Havonta | |

## 9. Biztonság – *Vezérlőpult → Biztonság, Felhasználó és csoport*

Lásd [BIZ szabályzat](../szabalyzatok/hozzaferes-es-biztonsag.md). Kiegészítők:

| Beállítás | Ajánlás | Jelenlegi |
|---|---|---|
| Auto Block | Be, pl. 5 próbálkozás / 5 perc | |
| DoS-védelem | Be | |
| HTTPS | HTTP → HTTPS átirányítás; érvényes tanúsítvány (Let's Encrypt) | |
| QuickConnect | Be – csak DSM/fájl elérés, a többi ki **(ell.)** | |

## 10. Értesítések és felügyelet

Lásd [INT-05](../szabalyzatok/integritas-es-felugyelet.md). Erőforrásfigyelő vágás közben: ~110 MB/s hálózat = hálózati korlát; magas lemezkihasználtság = lemezkorlát.

## 11. Kikapcsolandó szolgáltatások a média-megosztásokon

| Beállítás | Ajánlás | Jelenlegi |
|---|---|---|
| Indexelés / Universal Search | Média-megosztásokat ne indexeljen | |
| Synology Photos / Media Server / Video Station | Eltávolítás vagy kizárás | |
| Nem használt csomagok | Eltávolítás | |
| Synology Drive | Csak ha használjuk | |

## 12. Egyéb

| Beállítás | Ajánlás | Jelenlegi |
|---|---|---|
| Idő (NTP) | pool.ntp.org, Europe/Budapest | |
| Terminál és SNMP | Ki, ha nem kell | |
| Feladatütemező | Meglévő feladatok áttekintése **(ell.)** | |

## Források

- [DS920+ adatlap](https://www.synology.com/en-uk/store/Refurbished%20DS920+)
- [DSM 7.4 – Fájlszolgáltatások és protokollok](https://www.synology.com/en-us/dsm/7.4/software_spec/file_services_protocols)
- [DSM 7.3 sajtóközlemény](https://www.synology.com/en-us/company/news/article/dsm73) · [DSM 7.4 sajtóközlemény](https://www.synology.com/en-us/company/news/article/dsm74)
- [Synology: SSD cache megfontolások](https://kb.synology.com/en-global/DSM/tutorial/What_are_Some_Considerations_for_Creating_SSD_Cache)
