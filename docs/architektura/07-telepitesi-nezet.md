# 7. Telepítési nézet – hardver és hálózat

```mermaid
flowchart LR
  subgraph Iroda[Telephely]
    MAC[Editáló Mac] ---|2,5GbE| SW[2,5GbE switch]
    SW ---|LAN 1| NAS[DS925+]
    SW ---|LAN 2| LAN[Irodai hálózat]
    MAC ---|USB dokk| EXT[2 × 8 TB HDD]
    UPS[[UPS]] -.->|USB| NAS
  end
  NAS -->|HTTPS| GD[(Google Drive)]
  MAC -->|HTTPS| BMC[(Blackmagic Cloud)]
```

| Elem | Részlet | Állapot |
|---|---|---|
| NAS | DS925+, Ryzen V1500B, 4 GB ECC RAM, 2 × 2,5GbE | Meglévő |
| Switch | 2,5GbE vagy gyorsabb | [NYITOTT] |
| Mac hálózati portok száma | 1 vagy 2 (SMB Multichannel) | [NYITOTT] |
| UPS | USB-n, biztonságos leállítás | [NYITOTT] van-e |
| Jumbo frame | Csak ha az útvonal minden eleme támogatja | [NYITOTT] |

Részletes beállítások: [DSM beállítási térkép](../referencia/dsm-beallitasi-terkep.md).
