# 7. Telepítési nézet – hardver és hálózat

```mermaid
flowchart LR
  subgraph Iroda[Telephely]
    MAC[Editáló Mac] ---|1GbE| SW[Switch]
    SW ---|LAN 1| NAS[DS920+]
    SW ---|LAN 2| LAN[Irodai hálózat]
    MAC ---|USB dokk| EXT[2 × 8 TB HDD]
    UPS[[UPS]] -.->|USB| NAS
  end
  NAS -->|HTTPS| GD[(Google Drive)]
  MAC -->|HTTPS| BMC[(Blackmagic Cloud)]
```

| Elem | Részlet | Állapot |
|---|---|---|
| NAS | DS920+, Celeron J4125, 4 GB non-ECC RAM (max. 8 GB), 2 × 1GbE | Meglévő |
| Switch | Legalább 1GbE; 2,5GbE csak NAS-csere esetén számít | [NYITOTT] |
| Mac hálózati portok száma | 1 vagy 2 (SMB Multichannel) | [NYITOTT] |
| UPS | USB-n, biztonságos leállítás | [NYITOTT] van-e |
| Jumbo frame | Csak ha az útvonal minden eleme támogatja | [NYITOTT] |

Részletes beállítások: [DSM beállítási térkép](../referencia/dsm-beallitasi-terkep.md).
