# 10. Minőségi követelmények

## 10.1 Minőségi fa

| Minőségi jellemző | Alcél | Prioritás |
|---|---|---|
| Megbízhatóság | Adatvesztés nélküli működés | 1 |
| Helyreállíthatóság | Gyors visszaállítás törlés vagy hiba után | 2 |
| Teljesítmény | Akadásmentes hálózati vágás | 3 |
| Bizalmasság | Ügyféladat illetéktelen kézbe nem kerül | 4 |
| Kezelhetőség | Kevés kézi lépés, egyértelmű eljárások | 5 |

## 10.2 Célértékek (RPO / RTO)

**RPO** – mennyi munka veszhet el legfeljebb; **RTO** – mennyi idő alatt kell újra dolgozni tudni.

| Adat | RPO (javasolt) | RTO (javasolt) | Állapot |
|---|---|---|---|
| Nyers felvétel | 0 (betöltéskor 2 másolat) | 1 munkanap | [NYITOTT] |
| Aktív projekt (`Projects`) | 1 óra (snapshot) | 1 óra | [NYITOTT] |
| Exportok | 24 óra | 1 munkanap | [NYITOTT] |
| Teljes NAS-kiesés | 24 óra | [NYITOTT] | [NYITOTT] |

## 10.3 Minőségi forgatókönyvek

| # | Forgatókönyv | Elvárt válasz |
|---|---|---|
| Q1 | Rudi véletlenül töröl egy projektmappát | Snapshotból visszaállítható 15 percen belül |
| Q2 | Egy HDD meghibásodik | E-mail riasztás; munka folytatódik; csere a polcról |
| Q3 | Zsarolóvírus titkosítja a Mac-ről elérhető megosztásokat | Megváltoztathatatlan snapshotból és offsite másolatból helyreáll |
| Q4 | 4K multistream vágás | Nincs akadás HDD-ébredés vagy indexelés miatt |
