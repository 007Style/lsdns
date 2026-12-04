<div align="center">

# 🌐 lsdns

### *See which processes are doing DNS lookups*

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)
![POSIX](https://img.shields.io/badge/shell-POSIX%20sh-orange)

</div>

---

## ✨ What is lsdns?

`lsdns` answers a question the OS makes surprisingly hard to ask:

> **"Which app on my Mac is resolving which hostnames — and how often?"**

[`lsports`](https://github.com/007Style/lsports) shows who is *listening*. `lsdns` shows who is *asking*: a per-process breakdown of DNS activity, a live feed of lookups, and (with root) the real hostnames.

- 📊 **Per-process summary** — queries, distinct names, record types, the most-asked name
- 📜 **Lookup history** — look back 30 seconds or a day, no root required
- 📡 **Live watch** — stream lookups as they happen
- 🔍 **Real hostnames** — packet-capture mode (`sudo lsdns -n`) with the actual names
- 🧪 **Offline analysis** — feed it a saved log or capture with `-f`
- 📦 One POSIX `sh` file, built-in macOS tools only. No dependencies.

---

## ⚡ Quick Install

```sh
curl -fsSL https://raw.githubusercontent.com/007Style/lsdns/main/lsdns \
  -o /usr/local/bin/lsdns && chmod +x /usr/local/bin/lsdns
```

Or clone and copy:

```sh
git clone https://github.com/007Style/lsdns.git
cp lsdns/lsdns /usr/local/bin/ && chmod +x /usr/local/bin/lsdns
```

---

## 🛠️ Usage

```
lsdns [-l DUR] [-c NAME] [-p PID]          summary per process
lsdns -e [-l DUR] [-c NAME] [-p PID]       individual lookups
lsdns -w [-c NAME] [-p PID]                live stream of lookups
sudo lsdns -n [-c NAME] [-p PID]           live stream WITH real hostnames
lsdns [-e] -f FILE                         analyse a saved log / capture
```

| Flag | Description |
|---|---|
| `-e` | List individual lookups instead of the per-process summary |
| `-w` | Watch live (Ctrl-C to stop) |
| `-l DUR` | How far back to look: `30s`, `5m`, `2h`, `1d` (default `5m`) |
| `-c NAME` | Only processes whose name contains `NAME` (case-insensitive) |
| `-p PID` | Only this process id |
| `-n` | Packet-capture mode with **real hostnames** (needs root) |
| `-f FILE` | Read a saved `log show` or `tcpdump -k A` text file |
| `-h` / `-V` | Help / version |

---

## 🔒 The one thing to understand: hostnames are redacted

macOS **deliberately redacts hostnames** in the system log (they show up as `<private>`), and that is the only place a normal user can see *which process* asked. `lsdns` works around this honestly rather than pretending:

| Mode | Root? | Process | Hostname |
|---|---|---|---|
| default / `-e` / `-w` | no | ✅ pid + name | `#AbCdEf` — a **stable id** for the hostname |
| `sudo lsdns -n` | yes | ✅ pid + name | ✅ real hostname |

The `#id` is a hash macOS provides, and it is **stable**: the same id is always the same hostname. So even without root you can see that *"this process asked for one name 559 times"* or *"these two apps resolve the same host"* — you just can't read the name. When you want the name, run `sudo lsdns -n` and reproduce the activity.

---

## 📋 Examples

**Who has been doing DNS in the last 5 minutes?**
```sh
lsdns
```
```
PID    PROCESS          QUERIES  NAMES  TYPES     TOP NAME
90655  lsiagentd            686     68  PTR,ADDR  #7m2GDg (x109)
1800   Google Chrome H       18      8  A,AAAA    #MNQ1jA (x4)
1929   IBM Bob Helper         8      1  A,AAAA    #Hofzug (x8)
65027  dataaccessd            6      1  ADDR      #if0nwg (x6)
# macOS redacts hostnames: #id = one hostname.  sudo lsdns -n shows real names.
```

A process with a huge `QUERIES` count but few `NAMES` is hammering the resolver — usually a retry loop or polling bug.

**One app's lookups over the last hour:**
```sh
lsdns -e -l 1h -c chrome
```
```
TIME      PID      PROCESS                   TYPE    NAME
15:40:29  1800     Google Chrome Helper      A       #jOhIcQ
15:40:29  1800     Google Chrome Helper      AAAA    #jOhIcQ
```

**Watch live:**
```sh
lsdns -w
```

**Watch live, with real hostnames:**
```sh
sudo lsdns -n -c curl
```
```
TIME      PID      PROCESS                   TYPE    NAME
15:42:01  4321     dig                       A       example.com
15:42:02  1800     Google Chrome Helper      AAAA    www.wikipedia.org
15:42:03  7777     curl                      HTTPS   github.com
```

**Analyse a saved log (works on any machine):**
```sh
log show --last 1h --info --debug --style compact \
  --predicate 'process == "mDNSResponder" AND eventMessage CONTAINS "client pid"' > dns.log
lsdns -f dns.log
```

---

## 🔍 How It Works

```
lsdns
  │
  ├─ default / -e   /usr/bin/log show --last DUR       (history, no root)
  ├─ -w             /usr/bin/log stream                 (live,    no root)
  ├─ -n             tcpdump -k A -i pktap,all port 53   (live,    root)
  └─ -f FILE        a saved capture of either of the above
        │
        ▼
  parse → time | pid | process | type | name
        │
        ▼
  filter (-c / -p)  →  summary table  or  lookup list
```

The log source reads `mDNSResponder`'s own bookkeeping — every `getaddrinfo` and `DNSServiceQueryRecord` call it receives carries the **client pid and name of the app that asked**. The packet source uses Apple's `pktap` pseudo-interface, which tags every packet with the originating process.

---

## ⚠️ Limits (read these)

- **macOS only** for live data. `-f` analysis of a saved file works anywhere `sh` and `awk` do.
- **Hostnames are redacted without root** — see above.
- **Process names from the system log are truncated** by macOS to ~16 characters (`Google Chrome H`). The pid is exact.
- **Encrypted DNS is invisible to `-n`.** DNS-over-HTTPS / TLS / ODoH travels inside normal encrypted traffic. The log source still sees the app's request to the resolver.
- **`-n` attribution.** Packets are attributed to the sending process; when that is `mDNSResponder` the *effective process* that asked is shown if the kernel provides it.
- **Cache hits** can be answered by the system resolver without any packet leaving the machine, so `-n` (which watches the wire) will see fewer lookups than the log sources.
- **Volume.** Some system daemons are extremely chatty (thousands of lookups per 10 minutes). Use `-c` / `-p` to focus.
- **Testing status.** The log source (`default`, `-e`, `-w`) was exercised against a live macOS system. The packet source (`-n`) needs root, and its parser was verified against a hand-written fixture in `tests/sample-pcap.txt` that follows Apple's documented `tcpdump -k` metadata fields (`proc`, `eproc`) — if your macOS version formats the metadata differently, please open an issue with a few lines of `sudo tcpdump -k A -n -i pktap,all port 53`.

---

## 📦 Requirements

| Tool | Purpose |
|---|---|
| `sh`, `awk`, `sort`, `grep` | POSIX standard |
| `/usr/bin/log` | Unified-log history and streaming (built into macOS) |
| `tcpdump` | Only for `-n` (built into macOS) |

---

## 🧪 Testing

```sh
lsdns -h
lsdns -V
lsdns -f tests/sample-log.txt          # log-format fixture
lsdns -f tests/sample-pcap.txt         # tcpdump-format fixture
lsdns -e -f tests/sample-pcap.txt -c chrome
lsdns -l 1m                            # live system, last minute
lsdns -l xx; echo "exit: $?"           # bad duration → exit 1
lsdns -n; echo "exit: $?"              # needs root → exit 1
```

---

## 📁 Project Structure

```
lsdns/
├── lsdns                   ← the executable (single file, POSIX sh)
├── tests/
│   ├── sample-log.txt      ← mDNSResponder log fixture
│   └── sample-pcap.txt     ← tcpdump -k A fixture
├── LICENSE                 ← MIT
└── README.md               ← you are here
```

---

## 🔗 See Also

| Tool | What it does |
|---|---|
| [`lsports`](https://github.com/007Style/lsports) | List all open TCP and UDP ports with owning process |
| [`lsfd`](https://github.com/007Style/lsfd) | List open files and file descriptors per process |
| [`lsenv`](https://github.com/007Style/lsenv) | Inspect and diff process environment variables |
| [`netBee`](https://github.com/007Style/netBee) | Network monitoring in the menu bar |

---

## 📄 License

MIT © 2026 Daneyand. See [LICENSE](LICENSE).

---

<div align="center">

> *From the minds of IBM Bob & Daneyand*

</div>
