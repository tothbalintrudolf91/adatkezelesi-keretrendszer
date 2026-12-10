# Adatkezelési keretrendszer – videóprodukció

> **Állapot:** tervezet (v0.1) · **Tulajdonos:** Rudi · **Döntéshozó a NAS-on:** Zsolt · **Megvalósító:** külső IT-szolgáltató

Ez a repó a videóprodukciós munka adatkezelési keretrendszerét tartalmazza: az adatok **életútját**
(felvételtől a törlésig), **biztonságát** (mentés, integritás, hozzáférés) és a hozzájuk tartozó
**protokollokat** (szabályzatok, eljárások, változáskezelés).

A keretrendszer egyetlen Synology DS925+ NAS-ra, az editáló Mac-hez kötött külső meghajtókra és
egy Google Drive offsite másolatra épül.

## Hogyan épül fel a dokumentáció

| Rész | Szabvány / módszer | Mire való | Hol |
|---|---|---|---|
| Architektúra-terv | [arc42](https://arc42.org/) | A rendszer egésze: célok, kontextus, felépítés, kockázatok | [`docs/architektura/`](docs/architektura/README.md) |
| Döntések | ADR ([MADR](https://adr.github.io/madr/) alapján) | Miért döntöttünk így – egy döntés, egy fájl | [`docs/adr/`](docs/adr/README.md) |
| Szabályzatok | [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) / [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) kulcsszavak | Kötelező és ajánlott szabályok, azonosítóval | [`docs/szabalyzatok/`](docs/szabalyzatok/README.md) |
| Oktatóanyagok | [Diátaxis](https://diataxis.fr/) – tutorial | Tanulás végigcsinálással | [`docs/oktatoanyagok/`](docs/oktatoanyagok/README.md) |
| Útmutatók | Diátaxis – how-to | Konkrét feladat lépésről lépésre | [`docs/utmutatok/`](docs/utmutatok/README.md) |
| Referencia | Diátaxis – reference | Beállítások, sablonok, táblázatok | [`docs/referencia/`](docs/referencia/README.md) |
| Magyarázatok | Diátaxis – explanation | Háttér és indoklás | [`docs/magyarazatok/`](docs/magyarazatok/README.md) |
| Változási lista | – | Zsoltnak / az IT-nak jóváhagyásra | [`docs/valtozasok/`](docs/valtozasok/valtozasi-lista.md) |

A teljes tartalomjegyzék: [`docs/README.md`](docs/README.md).

## Forrásanyagok

A projekt két kiinduló briefből indult; ezek változatlanul, angolul a [`forrasok/`](forrasok/) mappában vannak.
A dokumentáció ezekből lett szétbontva és lefordítva – ha eltérés van, a `docs/` a mérvadó.

## Közreműködés

Lásd: [CONTRIBUTING.md](CONTRIBUTING.md). Változások naplója: [CHANGELOG.md](CHANGELOG.md).

## Bizalmasság

A repó **privát**. Jelszó, kulcs, ügyfélnév-lista vagy ügyféladat **nem kerülhet** bele
(lásd [BIZ-10](docs/szabalyzatok/hozzaferes-es-biztonsag.md)).
