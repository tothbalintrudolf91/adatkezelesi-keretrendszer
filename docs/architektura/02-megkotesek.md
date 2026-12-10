# 2. Megkötések

## Technikai

| # | Megkötés | Következmény |
|---|---|---|
| T1 | Egyetlen NAS (Synology DS925+) | Nincs szerverszintű redundancia; a NAS kiesése megállítja a munkát |
| T2 | Minden meghajtóhely foglalt (2 HDD + 2 SSD) | Nincs hot spare; bővítés csak DX525-tel vagy nagyobb lemezekkel |
| T3 | 1 db NVMe | Csak olvasási SSD cache biztonságos ([ADR-0008](../adr/0008-ssd-cache-csak-olvasas.md)) |
| T4 | 2 × 2,5GbE | Gyakorlatban ~280 MB/s portonként – ez a vágás valódi sebességkorlátja |
| T5 | 4 GB RAM (gyári) | Bővítés ajánlott (lásd [CR-005](../valtozasok/valtozasi-lista.md)) |
| T6 | Google Drive: néhány TB szabad hely | A nyers felvétel nem fér el ([ADR-0009](../adr/0009-nyers-felvetel-offsite.md)) |
| T7 | DaVinci projektkönyvtár: Blackmagic Cloud | Helyi mentésben nincs benne → `.drp` export kell ([ADR-0006](../adr/0006-davinci-drp-export.md)) |

## Szervezeti

| # | Megkötés |
|---|---|
| O1 | NAS-módosításról Zsolt dönt; megvalósítás a külső IT-szolgáltatón keresztül |
| O2 | Külső meghajtót telephelyen kívülre vinni jelenleg nem lehetséges |
| O3 | Ügyfélszerződés felülírja az alapértelmezett megőrzést |
| O4 | Törlésről Rudi és Zsolt közösen dönt |
| O5 | [NYITOTT] Költségkeret új hardverre / felhőre |

## Jogi

| # | Megkötés |
|---|---|
| J1 | Az ügyfélanyag személyes adatot tartalmazhat → GDPR ([ADV](../szabalyzatok/adatvedelem.md)) |
| J2 | Licencelt assetek (zene, stock): a licencfeltételek megőrzése |
