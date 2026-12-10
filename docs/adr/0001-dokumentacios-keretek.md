# ADR-0001: Dokumentációs keretek: arc42, ADR, RFC 2119, Diátaxis

- **Állapot:** Elfogadott
- **Dátum:** 2026-12-10
- **Döntéshozók:** Rudi

## Kontextus és probléma

A NAS-ról és az adatokról szóló tudás eddig két gyors briefben és fejekben élt. Zsoltnak és a külső
IT-szolgáltatónak ellenőrizhető, egyértelmű anyag kell, Rudinak pedig olyan, ami karbantartható.

## Megfontolt lehetőségek

1. Egyetlen hosszú dokumentum (Word / Google Docs)
2. Docs-as-code git repóban, bevett szabványokkal

## Döntés

2. lehetőség, a következő felosztással:

- **arc42** a rendszer tervéhez,
- **ADR** (MADR alapú) minden döntéshez,
- **RFC 2119 / RFC 8174** kulcsszavak a szabályokban, magyar megfeleltetéssel,
- **Diátaxis** minden tanító jellegű anyaghoz (oktatóanyag, útmutató, referencia, magyarázat).

Nyelv: magyar. Repó: privát GitHub.

## Következmények

- **Jó:** verziózás, indokolt döntések, egyértelmű kötelezettségek, a dokumentumok egy célt szolgálnak.
- **Ár:** Zsoltnak/IT-nak a markdown olvasása szokatlan lehet → igény esetén PDF export.

## Hivatkozások

- [arc42](https://arc42.org/overview) · [MADR](https://adr.github.io/madr/) · [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) · [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) · [Diátaxis](https://diataxis.fr/)
