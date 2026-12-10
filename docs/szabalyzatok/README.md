# Szabályzatok

## Kulcsszavak

A szabályzatokban a kulcsszavak a [BCP 14](https://www.rfc-editor.org/info/bcp14)
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174))
szerinti jelentéssel bírnak, **kizárólag csupa nagybetűs** alakban. Kisbetűs előfordulásuk köznapi értelmű.

| Magyar kulcsszó | RFC 2119 | Jelentés |
|---|---|---|
| **KELL**, **KÖTELEZŐ** | MUST, REQUIRED, SHALL | Feltétel nélküli követelmény |
| **TILOS**, **NEM SZABAD** | MUST NOT, SHALL NOT | Feltétel nélküli tiltás |
| **AJÁNLOTT** | SHOULD, RECOMMENDED | Eltérni csak indokkal, dokumentáltan lehet |
| **NEM AJÁNLOTT** | SHOULD NOT, NOT RECOMMENDED | Megtenni csak indokkal, dokumentáltan lehet |
| **LEHET**, **OPCIONÁLIS** | MAY, OPTIONAL | Valóban szabadon választható |

## Szabályazonosítók

`<ELŐTAG>-<sorszám>`, pl. `MEN-04`. Az azonosító soha nem kerül újrafelhasználásra.

| Előtag | Szabályzat |
|---|---|
| ADO | [Adatosztályozás](adatosztalyozas.md) |
| MEG | [Megőrzés és törlés](megorzes-es-torles.md) |
| MEN | [Mentés és helyreállítás](mentes-es-helyreallitas.md) |
| INT | [Adatintegritás és felügyelet](integritas-es-felugyelet.md) |
| BIZ | [Hozzáférés és biztonság](hozzaferes-es-biztonsag.md) |
| ADV | [Ügyféladat és adatvédelem](adatvedelem.md) |
| VAL | [Változáskezelés](valtozaskezeles.md) |

## Állapot

Minden szabályzat **tervezet**, amíg Zsolt jóvá nem hagyja (`v1.0.0` kiadás).
A még meg nem állapodott szabályok mellett *(javasolt)* jelölés áll.
