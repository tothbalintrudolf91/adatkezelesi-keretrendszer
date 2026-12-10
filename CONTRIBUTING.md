# Közreműködési útmutató

## Melyik dokumentumtípusba írjak?

| Ha ezt akarod leírni… | …ide kerül | Forma |
|---|---|---|
| Döntést és annak okát | `docs/adr/` | ADR, új sorszámmal, a [sablon](docs/adr/0000-sablon.md) alapján |
| Kötelező / ajánlott szabályt | `docs/szabalyzatok/` | RFC 2119 kulcsszó + szabályazonosító (pl. `MEN-04`) |
| Hogyan tanulja meg valaki a rendszert | `docs/oktatoanyagok/` | Diátaxis tutorial |
| Hogyan végezz el egy feladatot | `docs/utmutatok/` | Diátaxis how-to, számozott lépések |
| Beállítást, sablont, táblázatot | `docs/referencia/` | Diátaxis reference, száraz tények |
| Miért működik így | `docs/magyarazatok/` | Diátaxis explanation, folyó szöveg |
| A rendszer egészét érintő tervet | `docs/architektura/` | arc42 megfelelő fejezete |
| NAS-on végrehajtandó módosítást | `docs/valtozasok/valtozasi-lista.md` | Új `CR-` sor |

## Szabályok

- A szabályok szövege a [kulcsszó-táblázatot](docs/szabalyzatok/README.md) követi. Kulcsszót **csak csupa nagybetűvel** és csak normatív értelemben használunk.
- Egy szabályazonosítót **soha nem** használunk újra; megszűnt szabálynál a sor marad, „Visszavonva” jelöléssel.
- Elfogadott ADR-t nem írunk át; új ADR-rel **felváltjuk**, és mindkettő állapotát frissítjük.
- Jelszó, kulcs, IP-cím + jelszó párosa, ügyfélnevek listája **nem kerülhet** a repóba.
- Fájlnevek: kisbetű, ékezet nélkül, kötőjellel (`projekt-lezarasa.md`). A tartalom magyar, ékezetes.

## Git

- Commit üzenetek: [Conventional Commits](https://www.conventionalcommits.org/) (`docs:`, `feat:`, `fix:`, `chore:`).
- A `CHANGELOG.md` a [Keep a Changelog](https://keepachangelog.com/hu/1.1.0/) formát követi.
- Kiadások: szemantikus verzió (`v0.1.0` = első tervezet, `v1.0.0` = Zsolt által jóváhagyott keretrendszer).
