# 3. Kontextus és hatókör

## 3.1 Üzleti kontextus

```mermaid
flowchart LR
  SD[SD-kártya / kamera] -->|betöltés| NAS[(Synology NAS)]
  SD -->|betöltés| EXT[(Külső 8 TB HDD-k)]
  MAC[Editáló Mac<br/>DaVinci Resolve] <-->|SMB| NAS
  MAC <-->|projektkönyvtár| BMC[(Blackmagic Cloud)]
  NAS -->|Hyper Backup, éjszaka| GD[(Google Drive)]
  NAS -->|FreeFileSync lezáráskor| EXT
  CU[ClickUp] -.->|megőrzési szabályok| Rudi((Rudi))
  Rudi --- Zsolt((Zsolt))
  IT[Külső IT] -->|változtatások| NAS
  NAS -->|kész export| UGY[Ügyfél]
```

## 3.2 Hatókörön belül

- NAS (HDD-, SSD-kötet, NVMe cache) beállításai és adatai
- Külső 8 TB meghajtók mint másolati célok
- Offsite másolat Google Drive-on
- DaVinci projektek mentése (`.drp` / `.dra`)
- Projekt-életciklus: betöltés → vágás → lezárás → archiválás → törlés
- Ügyfélenkénti megőrzés és törlés nyilvántartása (ClickUp)

## 3.3 Hatókörön kívül

- Távoli elérés (QuickConnect) részletes kialakítása – csak biztonsági minimumok
- FreeFileSync naplók kezelése
- [NYITOTT] Céges e-mail, könyvelés, egyéb irodai dokumentumok?
