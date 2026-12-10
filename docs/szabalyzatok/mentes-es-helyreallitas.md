# MEN – Mentés és helyreállítás

Alapelv: [3-2-1 szabály](../magyarazatok/3-2-1-szabaly.md). Kapcsolódó döntések: [ADR-0004](../adr/0004-offsite-google-drive.md) – [ADR-0009](../adr/0009-nyers-felvetel-offsite.md).

## Másolati mátrix (cél)

| Adat | NAS | Külső HDD | Google Drive | Snapshot |
|---|---|---|---|---|
| Nyers felvétel | ✔ `Archive` | ✔ betöltéskor | ✘ ([ADR-0009](../adr/0009-nyers-felvetel-offsite.md)) | ✔ napi |
| Projektfájlok, DaVinci `.drp` | ✔ `Projects` | ✔ lezáráskor | ✔ éjszaka | ✔ óránként |
| Assetek | ✔ | ✔ lezáráskor | ✔ éjszaka | ✔ |
| Exportok | ✔ `Exports` | ✔ lezáráskor | ✔ éjszaka | ✔ napi |
| Proxyk | ✔ | ✘ | ✘ | ✘ |

## Szabályok

### Betöltés

| ID | Szabály |
|---|---|
| MEN-01 | Nyers felvételt betöltéskor a NAS-ra és egy külső meghajtóra is **KELL** másolni. |
| MEN-02 | Minden betöltött másolatot checksummal vagy bájtszintű összehasonlítással **KELL** ellenőrizni. |
| MEN-03 | SD-kártyát formázni a két másolat sikeres ellenőrzése előtt **TILOS**. |

### Offsite

| ID | Szabály |
|---|---|
| MEN-05 | A nyers felvételen kívüli minden adatkategóriát naponta **KELL** offsite menteni. |
| MEN-06 | Az offsite mentésnek verziózottnak **KELL** lennie (tükrözés nem elég). |
| MEN-07 | Az offsite mentést kliensoldalon **KELL** titkosítani; a kulcsot két, egymástól független helyen **KELL** tárolni, a repóban tárolni **TILOS**. |
| MEN-08 | Mentési hibáról e-mail riasztást **KELL** kapni. |

### DaVinci

| ID | Szabály |
|---|---|
| MEN-09 | Projekt lezárásakor `.drp` exportot **KELL** tenni a projektmappába; `.dra` archívum **OPCIONÁLIS**. |

### Snapshot

| ID | Szabály |
|---|---|
| MEN-10 | A `Projects` mappáról munkaidőben óránként **AJÁNLOTT** snapshotot készíteni. *(javasolt)* |
| MEN-11 | Az `Archive` mappán megváltoztathatatlan snapshotot **AJÁNLOTT** használni (min. 7 nap). *(javasolt)* |
| MEN-12 | A snapshot nem számít mentésnek a 3-2-1 szabály szempontjából. |

### Külső meghajtók

| ID | Szabály |
|---|---|
| MEN-13 | A külső meghajtókat csak mentés idejére **AJÁNLOTT** csatlakoztatni. *(javasolt)* |
| MEN-14 | A nem tükrözött külső meghajtókon lévő egyetlen példányt **NEM AJÁNLOTT** az egyetlen archív másolatnak tekinteni. |

### Próba

| ID | Szabály |
|---|---|
| MEN-15 | Negyedévente **KELL** egy visszaállítási próba (egy véletlen projekt a Google Drive-ról és egy snapshotból), eredménnyel naplózva. *(javasolt)* |
| MEN-16 | A Hyper Backup integritás-ellenőrzését havonta **AJÁNLOTT** futtatni. |
