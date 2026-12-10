# ADO – Adatosztályozás

## Adatkategóriák

| Kategória | Tartalom | Pótolhatóság | Védelmi szint |
|---|---|---|---|
| Nyers felvétel | Kamera-eredetik SD-kártyáról | Pótolhatatlan | Legmagasabb |
| Assetek | Zene, SFX, grafika, stock | Részben (újra licencelhető) | Magas |
| DaVinci projektek | `.drp`, `.dra`, Blackmagic Cloud könyvtár | Pótolhatatlan (a vágás maga) | Legmagasabb |
| Egyéb projektfájlok | Dokumentumok, forgatókönyvek, grafikai projektek | Nehezen | Magas |
| Exportok | Leadott / végleges renderek | Újrarenderelhető, de drága | Magas |
| Proxyk, render cache | Munkamásolatok | Teljesen | Alacsony |

## Állapotok

`aktív` · `lezárt` · `végleges` (lásd [adatéletút](../magyarazatok/adateletut.md)).

## Bizalmassági szintek *(javasolt)*

| Szint | Példa |
|---|---|
| Ügyfél-bizalmas | Kiadatlan ügyfélanyag, személyes adatot tartalmazó felvétel |
| Belső | Saját projektek, assetek |
| Nyilvános | Publikált exportok |

## Szabályok

| ID | Szabály |
|---|---|
| ADO-01 | Minden projektnek **KELL** egy egyedi azonosítóval ellátott mappája a [mappasablon](../referencia/projekt-mappasablon.md) szerint. |
| ADO-02 | A projekt bizalmassági szintjét és megőrzési idejét a projekt indításakor ClickUp-ban **KELL** rögzíteni. |
| ADO-03 | Licencelt assetek mellé a licencdokumentumot **AJÁNLOTT** ugyanabba a mappába tenni. *(javasolt)* |
| ADO-04 | Az adat kategóriáját a mappa helye határozza meg; kategórián kívüli helyre adatot tenni **NEM AJÁNLOTT**. |
