# 6. Futásidejű nézet – adatéletút

## 6.1 Életciklus-állapotok

```mermaid
stateDiagram-v2
  [*] --> Betoltve: SD-kártyáról
  Betoltve --> Aktiv: projekt indul
  Aktiv --> Lezart: átadás az ügyfélnek
  Lezart --> Archivalt: ~30 nap után le a NAS-ról
  Archivalt --> Torolve: megőrzési idő lejárt + Rudi és Zsolt jóváhagyása
  Torolve --> [*]
```

## 6.2 Forgatókönyvek

### F1 – Betöltés

1. SD-kártya → NAS `Archive/<projekt>/01_Raw` és külső HDD.
2. Ellenőrzés checksummal (MEN-02).
3. SD-kártya csak sikeres ellenőrzés után formázható (MEN-03).

### F2 – Vágás

- Projektfájlok, proxyk: SSD-kötet; nyers anyag a HDD-ről SMB-n.
- Óránkénti snapshot munkaidőben a `Projects` mappán.
- Éjszakai Hyper Backup Google Drive-ra.

### F3 – Lezárás

1. `.drp` (és opcionálisan `.dra`) export a projektmappába.
2. Exportok véglegesítése.
3. FreeFileSync: a projekt összes része egy helyre a külső HDD-re, ellenőrzéssel.
4. Proxyk és render cache törlése.
5. Megőrzési idő rögzítése ClickUp-ban.

### F4 – Archiválás és törlés

- ~30 nappal a lezárás után a projekt lekerül a NAS-ról (MEG-04).
- Lejárt megőrzés → törlési javaslat → Rudi és Zsolt jóváhagyása → törlés minden másolatról, naplózva (MEG-07).

### F5 – Helyreállítás

Lásd [visszaállítás snapshotból](../utmutatok/visszaallitas-snapshotbol.md). [NYITOTT] Teljes NAS-kiesés forgatókönyve.
