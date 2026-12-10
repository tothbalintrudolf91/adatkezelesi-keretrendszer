# 1. Bevezetés és célok

## 1.1 Feladat

Egységes, dokumentált keretrendszer a videóprodukció adataira: hol keletkeznek, hol élnek,
hogyan védjük őket, és mikor, ki döntése alapján szűnnek meg.

## 1.2 Fő célok

| # | Cél | Mérhető ismérv |
|---|---|---|
| C1 | Nyers felvétel nem vész el | Betöltés után azonnal ≥ 2 ellenőrzött másolat |
| C2 | Telephely-szintű katasztrófa túlélése | Minden nem-nyers adatról offsite másolat ([ADR-0004](../adr/0004-offsite-google-drive.md)) |
| C3 | Véletlen törlés és zsarolóvírus elleni védelem | Snapshotok, megváltoztathatatlan snapshot az archívumon ([ADR-0007](../adr/0007-snapshotok.md)) |
| C4 | Zavartalan hálózati vágás | Nincs leállás HDD-ébredés, indexelés vagy frissítés miatt munkaidőben |
| C5 | Ügyfélszerződésnek megfelelő megőrzés és törlés | Projektenként rögzített megőrzési idő ([ADR-0002](../adr/0002-ugyfelenkenti-megorzes.md)) |
| C6 | Átlátható változások | Minden NAS-módosítás a [változási listán](../valtozasok/valtozasi-lista.md) keresztül megy |

## 1.3 Érintettek

| Szerep | Személy | Elvárás |
|---|---|---|
| Adatgazda, napi üzemeltetés, vágó | Rudi | Gyors munka, kevés kézi lépés |
| Döntéshozó a NAS-on | Zsolt | Átlátható, indokolt, olcsó változások |
| Megvalósító | Külső IT-szolgáltató | Egyértelmű, ellenőrizhető változáskérések |
| Ügyfelek | – | Szerződés szerinti megőrzés, bizalmas kezelés |
| [NYITOTT] További felhasználók | ? | ? |
