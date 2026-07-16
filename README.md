# NodeGUI

Terminal UI for downloading the **FidoNet Zone 1 daily nodelist** (`Z1DAILY`) and browsing it in SQLite.

ServiceMonitor-style layout (Bubble Tea + lipgloss):

- **Left** — nodes (address + BBS name), filterable  
- **Right** — details for the selection (sysop, location, phone, flags, role)

## Requirements

- Go 1.26+
- Windows / macOS / Linux (pure Go; no CGO, no external `wget`/`unzip`)

## Quick start

```powershell
cd NodeGUI
go build -o nodegui.exe .
.\nodegui.exe
```

```bash
cd NodeGUI
go build -o nodegui .
./nodegui
```

On first run the database is created under `data/nodelist.sqlite3` (override with `-db` or `NODEGUI_DB`).

### Keyboard

| Key | Action |
|-----|--------|
| ↑ / ↓ · j / k | Select node |
| `i` | Download & import latest Z1DAILY |
| `o` | Import a local nodelist or `.zip` |
| `/` · `f` | Filter (address, name, sysop, location, flags) |
| `esc` | Clear filter |
| `c` | Edit download base URL |
| `r` | Reload from database |
| `?` | About (slide-out drawer) |
| `q` | Quit |

In About: `esc` / `?` / `q` close · ↑↓ scroll.

### Headless import

```powershell
# Download latest daily list into the DB, then exit
.\nodegui.exe -import

# Import a local file
.\nodegui.exe -import-file .\Z1DAILY.197

# Custom source / DB
.\nodegui.exe -db D:\fido\nodes.db -url "https://example/path/" -import
```

## Default source

The pre-filled download base URL is the Zone 1 hub at Darkrealms:

```text
https://fido-z1.darkrealms.ca/$webfile.send.ZC1./
```

NodeGUI appends `Z1DAILY.Zjj` where `jj` is the last two digits of the julian day (e.g. day 197 → `Z1DAILY.Z97`). If today’s file is missing it walks backward up to 14 days.

Change the base URL in the TUI with `c`, or pass `-url`. Settings are stored next to the DB as `*.settings.json`.

## Layout

```text
NodeGUI/
  main.go
  internal/
    config/      # defaults + settings JSON
    nodelist/    # HTTP download, unzip, FTS-style parse
    store/       # SQLite schema + queries
    ui/          # Bubble Tea TUI
  data/          # created at runtime (gitignored)
```

## License

GNU General Public License v3 — see [LICENSE](LICENSE).
