# Mac-oldali beállítások

> **Diátaxis: referencia.**

| Beállítás | Érték | Megjegyzés |
|---|---|---|
| Csatolás | `smb://<NAS>/<megosztás>` | `afp://` soha |
| SMB csomagaláírás | `/etc/nsmb.conf` → `[default]` → `signing_required=no` | Csak megbízható hálózaton ([Apple](https://support.apple.com/101442)) |
| `.DS_Store` hálózati megosztáson | `defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool true` | Kijelentkezés után él |
| Resolve cache és optimalizált média | SSD-megosztáson (`Projects` / `Proxies`) | Soha a HDD-archívumon |
| Resolve projektkönyvtár | Blackmagic Cloud | [ADR-0006](../adr/0006-davinci-drp-export.md) |
