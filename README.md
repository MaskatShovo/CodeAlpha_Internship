# CodeAlpha internship workspace

Four independent project repositories live below this folder. See [PLAN.md](PLAN.md) for the December 10 target, acceptance criteria and environment status.

| Folder | Current status |
| --- | --- |
| CodeAlpha_NetworkSniffer | Offline/live loopback verified; 6 tests pass; demo evidence preparation remains |
| CodeAlpha_NetworkIDS | Configuration, offline detection, live batch monitoring and incident recording verified; 4 tests pass |
| CodeAlpha_SecureCodingReview | Scoped; audit target selection pending |
| CodeAlpha_PhishingAwareness | Scoped; authoring pending |

## Run the first demo locally

From PowerShell in this workspace:

```powershell
Set-Location .\CodeAlpha_NetworkSniffer
..\.venv\Scripts\python.exe sniffer.py --read output/demo.pcap --payload-bytes 16
..\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

If the sample does not exist, generate it first:

```powershell
..\.venv\Scripts\python.exe generate_demo.py output/demo.pcap
```

The shared `.venv` is only a local convenience. Each repository must support standalone setup using its own README and dependency manifest.

## Git identity and publication

The workspace and four projects are published as private repositories owned by `MaskatShovo`. Each project retains its own repository and `main` branch; the workspace links them as Git submodules.

Clone the workspace and all four projects together:

```shell
git clone --recurse-submodules https://github.com/MaskatShovo/CodeAlpha_Internship.git
```

Repository-local commits use the owner's GitHub noreply email. Existing ignore rules exclude local virtual environments, downloaded tools, environment secrets, runtime output and packet captures. LinkedIn posting and form submission have not been performed.

## Current environment

Npcap 1.90 is installed and running. Interface enumeration, controlled live loopback packets and sniffer timeout behavior are verified. Both Python repositories also passed tests from fresh source copies and a clean virtual environment.

Suricata 8.0.8 is extracted at `tools/suricata/PFiles/Suricata/suricata.exe`. Configuration/replay work. Direct live capture crashes on this Windows build; the verified IDS workflow instead feeds Scapy's closed packet batches into Suricata's continuous directory watcher. Read `CodeAlpha_NetworkIDS/README.md` for reproducible commands and shutdown limitations. WSL/Docker are unnecessary. Downloaded installers/runtime stay outside submission repositories.

Next project: select and audit a small application for Secure Coding Review. Screenshots, recordings and final delivery review remain separate work.
