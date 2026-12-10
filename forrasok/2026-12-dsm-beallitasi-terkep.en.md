# Synology DS925+ – Settings Map for Network Video Editing

*Purpose: a full map of the DSM settings that matter, each with a recommended value for **our use case**, built from Synology's documentation without touching the server. The "Current" column is left empty: fill it in when someone with access walks through the NAS. Then compare it with the recommendation and add any changes to the change list for Zsolt / the IT provider.*

**Use case the recommendations assume:**
- The NAS's main job is video editing.
- DaVinci Resolve on a Mac edits **directly over the network** (SMB) from the NAS.
- Exports are also written to the NAS.
- The DaVinci project library is on Blackmagic Cloud, not on the NAS.
- Raw footage goes to the HDD volume; active projects and proxies go to the SSD volume.

**Markings:** **(verify)** = depends on what's currently installed or set, so check it before changing anything. Menu names can differ slightly between DSM 7.2, 7.3 and 7.4.

---

## 0. Hardware facts (from Synology spec sheet)

| Item | DS925+ | Note for us |
|---|---|---|
| CPU | AMD Ryzen V1500B, 4 cores / 8 threads | No hardware video transcoding; that doesn't matter for SMB file serving |
| RAM | 4 GB DDR4 ECC, max 32 GB (2 × 16 GB) | See §2: an upgrade is recommended |
| Drive bays | 4 × 3.5"/2.5" SATA (+5 with a DX525) | Currently 2 × HDD (RAID 1, 4 TB) + 2 × SSD (RAID 1, 2 TB) |
| M.2 | 2 × M.2 2280 NVMe | Currently 1 × 1 TB NVMe as SSD cache. M.2 pools/cache need drives on Synology's compatibility list |
| Network | 2 × 2.5GbE RJ-45 | ~280 MB/s max per port in practice; this is the real speed limit for editing |
| USB | 2 × USB 3.2 Gen 1, 1 × USB-C (expansion only) | |
| Max volume | 108 TB (200 TB with 32 GB RAM) | Not a constraint for us |

---

## 1. DSM & updates — *Control Panel → Update & Restore*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| DSM version | Latest stable (7.3 or 7.4) **(verify)** | 7.3 relaxed the drive-compatibility rules on Plus models; 7.4 is the current release | |
| Auto update | Install **important/security updates automatically**; install feature updates by hand, outside of projects | An update can reboot the NAS in the middle of an edit | |
| Update schedule | Night / weekend | | |
| Configuration backup | Turn on automatic config backup to a Synology Account, and/or export a .dss file after every change | Makes it quick to rebuild the settings | |

## 2. Hardware & power — *Control Panel → Hardware & Power*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| RAM | Upgrade to **16 GB** (or 2 × 8 GB) ECC | SSD cache metadata uses RAM, and more RAM leaves more room for the file cache when serving video | |
| HDD hibernation | **Off** (or only after several hours) | Waking the drives causes stalls in Resolve when it reaches for raw media | |
| Power schedule | None (always on) | | |
| Restart after power failure | On | | |
| Fan mode | Quiet or Cool mode | Cool if the room is warm | |
| UPS | Connect a UPS over USB and set it to safe-shutdown | A power cut during a write is the main corruption risk for the SSD cache and the volumes | |
| Beep control | Leave on for drive and volume failures | | |

## 3. Storage — *Storage Manager*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Pool 1: HDD | RAID 1 (SHR-1 with 2 drives is the same) – archive / raw footage | | |
| Pool 2: SSD | RAID 1 – active projects + proxies | Gives fast random I/O for edit timelines | |
| File system | **Btrfs** on both | Needed for snapshots, data checksums and immutable snapshots | |
| SSD cache (1 TB NVMe) | **Read-only** cache, on the **HDD** volume only **(verify which volume it's attached to)** | Read-write cache needs 2 NVMe drives in RAID 1. With a single drive, read-only is the only safe option. A cache on the SSD volume adds nothing | |
| Cache: "Skip sequential I/O" | **On** | Large video reads are sequential and fast on the HDDs anyway; the cache is better used for small random files (project files, thumbnails, metadata) | |
| Option: 2nd NVMe | Add a second identical NVMe drive → RAID 1 read-write cache, or (DSM 7.2+) an M.2 storage pool | Optional upgrade; read-write cache with a single drive is never recommended | |
| Data scrubbing | Scheduled, **every 3 months**, at night/weekend | Finds silent corruption; it slows the NAS while it runs | |
| S.M.A.R.T. tests | Quick test weekly, extended test monthly, outside of working hours | | |
| Drive health alerts | On (see §10 Notifications) | | |
| Hot spare | Not possible (all bays used) – keep a spare drive on the shelf | | |
| Space reclamation (SSD TRIM) | On for the SSD pool, scheduled at night | | |

## 4. Shared folders — *Control Panel → Shared Folder*

Suggested layout: `Archive` (HDD) · `Projects` (SSD) · `Proxies` (SSD) · `Exports` (SSD → moved to HDD at project close).

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Data checksum (advanced integrity) | **On** for Archive and Exports; on for Projects | Detects corruption on Btrfs. The performance cost is small for large files | |
| File compression | **Off** | Video is already compressed; compressing it only costs CPU | |
| Record file access time | **Never** | Saves a metadata write on every read | |
| Shared folder encryption | **Off** for editing shares | It costs CPU and throughput, and complicates recovery | |
| Recycle Bin | On, **auto-empty after 30 days** (scheduled) | Large deleted media otherwise eats the space | |
| Recycle Bin access | Administrators only | | |
| Hide from users without permission | On | | |
| Quota | Optional, on Proxies | Stops proxies from filling the 2 TB SSD | |
| Permissions | Groups (e.g. `editors`), read/write only where needed; no access for `guest` | | |

## 5. File services: SMB — *Control Panel → File Services → SMB*

The main area for editing performance from a Mac.

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| SMB service | On | | |
| Max protocol | SMB3 | | |
| Min protocol | **SMB2 and Large MTU** | Turns off SMB1 (insecure, slow). Don't set the minimum to SMB3: in DSM that means 3.1.1 only, which blocks some clients | |
| Transport encryption | **Client-defined / Off** on the trusted LAN | Encryption lowers SMB read/write speed (Synology spec) | |
| Server signing | **Auto/Disabled** on the trusted LAN | Signing lowers SMB read/write speed (Synology spec) | |
| Opportunistic locking (leasing) | **On** (default) – but must be off if transport encryption is forced on | Better caching. Synology advises disabling it with encryption to avoid app timeouts | |
| SMB durable handles | On | Survives short network drops without breaking open files | |
| Asynchronous read | On | | |
| SMB3 Multichannel | **On only if the Mac has 2 network ports** to the NAS (macOS 11.3+). Can't be combined with Link Aggregation | Doubles the bandwidth for a single Mac | |
| Mac: VFS module for special characters | **On** | Mac file names with special characters (e.g. ":" ) otherwise break | |
| Veto files | Optional: `/.DS_Store/._*/` on media shares **(test first)** | Less Mac metadata clutter. Test with Resolve before using it | |
| NTLMv1 | Off | Security | |
| WS-Discovery / Bonjour | Bonjour on (Macs find the NAS) | | |
| Transfer logs | Off normally (costs I/O); turn on temporarily for troubleshooting | | |
| AFP | **Off** | Deprecated by Apple; SMB is the supported path | |
| NFS | Off unless needed | | |

**Mac side (not NAS, but part of the same setup):**
- Connect with `smb://` (never `afp://`).
- Turn off SMB packet signing on the Mac in `/etc/nsmb.conf`, `[default]` → `signing_required=no`. This is Apple's documented step, for trusted networks only.
- Stop .DS_Store files on network shares: `defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool true`.
- In Resolve: put cache and optimized media on the SSD share (Projects/Proxies), never on the HDD archive.

## 6. Network — *Control Panel → Network*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| IP | **Static** (or a DHCP reservation) | Mounts and Resolve paths stay stable | |
| LAN 1 / LAN 2 | One port for the editing Mac (direct or via a 2.5GbE switch), one for the office LAN, **or** both for SMB Multichannel | | |
| Link Aggregation | **Not** for a single editor (doesn't speed up one client); excludes Multichannel | | |
| Jumbo frames (MTU 9000) | Only if **every** device in the path supports it (NAS, switch, Mac adapter); otherwise 1500 **(test)** | A mismatched MTU causes stalls and drops | |
| Switch | 2.5GbE (or 10GbE) switch, not 1GbE | 1GbE (~110 MB/s) is too slow for multi-stream footage | |
| DNS / gateway | Fixed, correct values | | |

## 7. Snapshots — *Snapshot Replication package*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Projects (SSD) | Snapshots **every hour during work hours**, keep 48 hourly + 14 daily | Undo for accidental deletes and overwrites | |
| Archive (HDD) | **Daily**, keep 30 days | | |
| Exports | Daily, keep 30 days | | |
| Immutable snapshots | **On for Archive** (e.g. 7 days) | Ransomware or an admin account can't delete them | |
| Show snapshot folder (#snapshot) | Off (or admins only) | | |
| Space | Watch it: snapshots of large deleted files keep using space | | |

*Note: RAID 1 is not a backup, and snapshots live on the same disks. They protect against deletion, not against losing the NAS itself.*

## 8. Backup — *Hyper Backup / Cloud Sync / USB Copy*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Offsite (decided) | **Hyper Backup → Google Drive** for Projects, Exports, assets (everything except raw footage) | Matches the retention plan. Hyper Backup keeps versions; Cloud Sync is only a mirror | |
| Hyper Backup schedule | Nightly | | |
| Versions | Smart Recycle on, e.g. 30 versions | | |
| Client-side encryption | On, **with the password/key stored safely in two places** | Client data in the cloud | |
| Integrity check | Monthly | | |
| Raw footage offsite | Still open (see the retention plan) | | |
| Local copies | Currently FreeFileSync from the Mac to the 8 TB externals (manual) | Alternative: USB Copy / Hyper Backup from the NAS to a USB drive | |

## 9. Security — *Control Panel → Security, User & Group*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Default `admin` account | Disabled | | |
| Personal admin accounts | One per admin, with **2-factor authentication** | | |
| Daily user accounts | Not in the administrators group | Limits damage from ransomware on a Mac | |
| Password policy | Strong passwords + expiry for admins | | |
| Auto Block | **On** (e.g. 5 attempts / 5 min) | QuickConnect exposes the login | |
| Account Protection | On | | |
| Firewall | On: allow the LAN subnet; from the internet only what's needed | | |
| DoS protection | On | | |
| QuickConnect | On today – keep it for DSM/file access only, turn off services that aren't needed in its advanced settings **(verify)** | Remote access is out of scope for the retention plan, but listed here for completeness | |
| SSH / Telnet | Telnet off; SSH off unless the IT provider needs it | | |
| HTTPS | Redirect HTTP → HTTPS; valid certificate (Let's Encrypt via the DDNS name) | | |
| Security Advisor | Run monthly scans; email the report | | |

## 10. Notifications & monitoring — *Control Panel → Notification, Resource Monitor*

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Email notifications | On, to Rudi + Zsolt | | |
| Events | Drive failure/warning, volume degraded/crashed, cache errors, space < 15%, UPS, backup/snapshot failures, login anomalies | | |
| Push (DS finder app) | Optional | | |
| Resource Monitor | Check during heavy editing: network near 280 MB/s = network-bound; high disk utilization = disk-bound | | |
| Log Center | Keep system logs 90 days | | |

## 11. Services and indexing to switch off on media shares

| Setting | Recommendation | Why | Current |
|---|---|---|---|
| Indexing Service / Universal Search | Don't index media shares (or limit to Projects documents) | Thumbnail/indexing jobs eat CPU and disk I/O while editing | |
| Synology Photos / Media Server / Video Station | Uninstall, or exclude the media shares | Same reason | |
| Unused packages | Remove | Less load, smaller attack surface | |
| Synology Drive | Only if actually used | | |

## 12. Other

| Setting | Recommendation | Current |
|---|---|---|
| Time (NTP) | Sync with pool.ntp.org, time zone Europe/Budapest | |
| Regional / codepage | Default | |
| Login Portal | Custom ports optional; no external access to DSM other than via QuickConnect | |
| Terminal & SNMP | Off unless needed | |
| Task Scheduler | Review existing tasks **(verify)** | |

---

## Biggest wins for editing, in order

1. Don't let HDD hibernation or indexing interrupt editing (§2, §11).
2. Set SMB minimum to SMB2, signing and encryption off on the LAN, turn on the Mac special-characters VFS module, and set `signing_required=no` on the Mac (§5).
3. Use a 2.5GbE path end to end; Multichannel if the Mac has two ports (§6).
4. Turn on hourly snapshots on Projects and immutable snapshots on Archive (§7).
5. Upgrade RAM to 16 GB; keep the single NVMe as a read-only cache on the HDD volume (§2, §3).

## Sources

- [Synology DS925+ product page and spec comparison](https://www.synology.com/en-us/products/compare/DS425%2B/DS925%2B)
- [Synology DSM 7.4 – File Services & Protocols spec (SMB options, Multichannel, encryption/signing performance notes)](https://www.synology.com/en-us/dsm/7.4/software_spec/file_services_protocols)
- [Synology DSM 7.3 press release (drive compatibility for Plus models)](https://www.synology.com/en-us/company/news/article/dsm73)
- [Synology DSM 7.4 press release](https://www.synology.com/en-us/company/news/article/dsm74)
- [Synology SSD cache considerations](https://kb.synology.com/vi-vn/DSM/tutorial/What_are_Some_Considerations_for_Creating_SSD_Cache)
- [Apple: SMB packet signing on macOS](https://support.apple.com/101442)
