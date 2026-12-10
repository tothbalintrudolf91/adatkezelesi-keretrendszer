# Data Retention & Storage Plan – Working Brief

*Status: draft, dictated quickly so work can start. Items marked **(proposed)** are suggestions not yet agreed. Items marked **(to confirm)** need checking.*

## 1. Current hardware

| Device | Configuration | Role |
|---|---|---|
| Synology NAS – HDD volume | 2 × HDD in RAID 1, 4 TB | Archive: raw footage from ingest |
| Synology NAS – SSD volume | 2 × SSD in RAID 1, 2 TB | Active project files and proxies (fast editing) |
| Synology NAS – NVMe | 1 TB | SSD cache (not a separate volume) |
| External drives | 2 × 8 TB HDD on a dock, permanently connected to the editing Mac – **not mirrored** (each holds different data, so each file exists on only one of them) | "Backup" copies |

There is only one server. Decisions on the NAS: Zsolt. Original setup and repairs: outside IT provider.

## 2. Current workflow

1. **Ingest:** footage is copied from the SD card to
   - the NAS HDD volume (archive), **and**
   - the external docked HDDs.
   → Raw footage exists in two places immediately after ingest.
2. **Editing:** project files and proxies live on the NAS SSD volume.
3. **Project close:** FreeFileSync copies everything belonging to the project (from SSD and HDD) to the external HDD, into one place.
4. Clients may have their own rules that differ from this.

## 3. Data categories

| Category | Contents | Notes |
|---|---|---|
| Raw footage | Camera originals from SD cards | Irreplaceable – highest protection |
| Assets | Visual assets and audio assets (music, SFX, graphics, stock, etc.) | Some may be licensed – keep license info with them **(proposed)** |
| DaVinci Resolve projects | The Resolve project library / database, plus exported project files (.drp) and archives (.dra) | Small but critical – the edit itself lives here. At project close export a .drp (and optionally a .dra archive with media) into the project folder **(proposed)**. The project library is on Blackmagic Cloud (the NAS-hosted library was unreliable over the network) |
| Other project files | Can be practically anything (documents, scripts, graphics project files, etc.) | Small but critical |
| Exports | Delivered/final renders | Final versions kept forever **(proposed)** |

Each category can also be tagged by status: **active project / closed project / final**.

## 4. Retention rules (proposed)

| Status | Where it lives | Rule |
|---|---|---|
| Active project | NAS (SSD for project + proxies, HDD for raw) | Stays on NAS while in work |
| Closed project | Archive (external HDD + offsite copy) | Move off the NAS ~30 days after close |
| Proxies / render cache | NAS SSD | Delete at project close – can be regenerated |
| Final exports | Archive + offsite | Keep indefinitely |
| Client-specific | As per contract | Client rule overrides the default; record it per project |

**Decided:** how long files are kept is agreed with each client. Record the agreed period per project. Deletion is decided jointly by Rudi and Zsolt.

## 5. Gaps and recommendations

1. **No offsite copy (highest priority).** NAS and both external drives are in the same building – fire, theft or flood loses everything. Add an offsite or cloud copy, at minimum of finals and closed projects. Target the 3-2-1 rule: 3 copies, 2 media types, 1 offsite.
   **Decided:** project files, DaVinci projects, assets and exports – everything except raw footage – get a cloud copy on the existing spare Google Drive space (a few TB). Raw footage doesn't fit. **(proposed)** Run it from the NAS with Synology Hyper Backup or Cloud Sync. Raw footage remains without an offsite copy for now (keeping an external drive elsewhere is not an option currently).
2. **External drives are always connected.** Ransomware or an accidental delete on the Mac can reach them too. Rotating a drive offsite is not an option for now, so at least connect them only during backup if practical.
3. **RAID 1 is not a backup.** It protects against a disk failure, not deletion, corruption or ransomware. Turn on **Synology snapshots** (Snapshot Replication) on both volumes.
4. **Verify copies.** Use FreeFileSync's verify option / checksums after ingest and archive copies.
5. **Health checks.** Scheduled S.M.A.R.T. tests and email alerts on the NAS for disk and RAID problems.
6. **Capacity.** 2 TB SSD for active work fills fast with proxies – set a cleanup rule and monitor usage.
7. **Naming & structure.** One folder template per project (e.g. `YYYY_Client_Project/01_Raw, 02_Assets, 03_DaVinci, 04_Project, 05_Export`) so FreeFileSync jobs and retention rules are simple.
8. **Client data.** Some material is client data – note who has access, and how it's deleted when a contract ends (GDPR).
9. **Document every change** in a change list so Zsolt / the IT provider can review before implementing.

## 6. Open questions

- [x] Retention period: agreed with each client
- [x] Deletion: Rudi and Zsolt decide together
- [x] Offsite: existing spare Google Drive space (a few TB) for everything except raw footage
- [ ] Offsite copy of raw footage – doesn't fit on Google Drive, and moving an external drive offsite is not an option for now. Still unsolved: raw footage exists only on the NAS and on one unmirrored external drive, both on site
- [x] Client retention rules are recorded in ClickUp
- [x] Remote access: QuickConnect is enabled (out of scope for this plan)
- [x] FreeFileSync jobs are run manually by Rudi; logs are not deliberately kept or deleted (out of scope)
- [x] DaVinci project library: Blackmagic Cloud (moved off the NAS because the network made it unreliable). **(proposed)** Since the cloud library isn't in any local backup, export a .drp of each project into its project folder at close so it is covered by the NAS, external drive and Google Drive copies
