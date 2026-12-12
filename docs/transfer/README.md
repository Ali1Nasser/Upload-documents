# Moving the workspace to your desktop

The repo (code, specs, decisions, reports, approved components) lives on GitHub. `data/` is git-ignored and was transferred separately, as an **encrypted** tar stream: 8,151 files (7.46 GB) in 72 parts on x0.at (71 × 100 MiB plus one of 31 MB, 7,476,019,232 bytes in all), uploaded 2026-10-17 05:56–06:52 UTC. Each part was re-downloaded and SHA-256 verified after upload; the parts are listed in `data_parts.tsv`.

This repo is public, so the parts are AES-256 ciphertext. The passphrase is not stored in the repo. If you do not have it, the parts cannot be decrypted; rebuild `data/` from your own copies of the six source archives instead (see `docs/handoffs/PHASE-07.md` §4). (temp.sh refused files over about 4 MiB on 2026-10-17, so x0.at was used. Its 100 MiB files stay online for about 82 days.)

## 1. Machine

- **Recommended:** Ubuntu 22.04 or 24.04, or WSL2 Ubuntu on Windows. `harness/setup.sh` uses apt.
- **macOS works too**, but install the apt packages listed in `harness/setup.sh` with Homebrew instead: ffmpeg, task-spooler, sox, jq, parallel, tesseract with the Arabic language pack, and libraqm. Also install `openssl@3` and put it first on PATH; the built-in LibreSSL may not support `-pbkdf2`.
- **Disk:** at least 60 GB free. Data is about 7 GB, models about 7 GB, and renders plus the final mezzanine need 20–30 GB.
- **CPU and RAM:** more cores shorten the final render (about 23 h on 4 vCPU). 16 GB RAM or more.

## 2. Get the code

```bash
git clone https://github.com/Ali1Nasser/Upload-documents.git
cd Upload-documents
git checkout claude/da-camp-video-plan-qpf3tv
```

**Into `G:\Learning\DA Camp\Illustrative video\Claude2` on Windows** (the folder must not exist yet, or must be empty). In PowerShell, with Git for Windows:

```powershell
git clone -b claude/da-camp-video-plan-qpf3tv https://github.com/Ali1Nasser/Upload-documents.git "G:\Learning\DA Camp\Illustrative video\Claude2"
```

The same folder is `/mnt/g/Learning/DA Camp/Illustrative video/Claude2` inside WSL2. The toolchain (bash, apt, `tsp`, ffmpeg, Remotion renders) runs in WSL2 Ubuntu, not in PowerShell. Renders and `node_modules` are several times faster on the WSL ext4 disk (`~/`) than on `/mnt/g`. For the heavy phases, clone a second working copy at `~/Upload-documents` and push and pull between the two. Never let two Claude sessions commit on this branch at the same time.

## 3. Restore `data/` (the x0.at parts uploaded 2026-10-17 stay online until about 2027-01-07; x0.at answered 503 on 2026-12-12, so retry)

```bash
DATA_PASS='<passphrase>' bash tools/transfer/restore_data.sh
# downloads every part and checks each SHA-256, checks the whole ciphertext, decrypts and checks the tar SHA-256, then extracts data/
# (leave out DATA_PASS=... to be asked for it; start the line with a space so most shells keep it out of history)
```

The script ends by checking `data/derived/audio/master_vo_v1.flac` against the SHA-256 locked in `corpus/edl/lock.json`.

What is **not** in the transfer:

- `data/models` (re-downloaded by `harness/setup.sh models` from Hugging Face).
- `data/renders` (regenerated as needed).
- `data/raw` (the original source zips; their links expired 2026-10-10 and they stay only in the cloud container). Everything derived from them is in `data/extracted`, and their SHA-256s are in `data/raw.sha256`.

## 4. Install the toolchain and models

Prerequisites in WSL2 Ubuntu (the cloud container ran as root, so `setup.sh` calls `apt-get` without `sudo`):

```bash
sudo apt update && sudo apt install -y git curl
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs   # Node >= 22 is required
curl -LsSf https://astral.sh/uv/install.sh | sh && source ~/.bashrc                                # uv builds the Python 3.12 venv
sudo bash harness/setup.sh apt                                                                     # system packages (ffmpeg, tsp, tesseract-ara, ...)
bash harness/setup.sh python node fonts models verify                                             # the rest as your own user
```

Or everything in one go, if your user may run apt:

```bash
bash harness/setup.sh all        # system packages, Python venv, Node/Remotion studio, fonts, models; writes reports/perf/setup_last.txt
python3 tools/dc.py state brief  # should show G0-G6a pass and P7 in progress
```

## 5. Continue with Claude Code

Open Claude Code in the repo folder. Use the Claude Desktop app, or run `claude` (or `claude remote-control`) in a terminal there.

- The session reads `CLAUDE.md` automatically.
- Ask it to continue P7 from `docs/handoffs/PHASE-07.md` (the 2026-12-12 handoff: status, what was lost with the cloud container, next actions in order) and `python3 tools/dc.py state brief`.
- The P7 status is in `docs/p7/catalog_status/*.md` and the critic reviews in `reports/p7/review_*.md`.
- Components already `approved-critic` (in `studio/test/baselines/<Name>/meta.json`) do not need re-implementing. Their baseline PNGs were git-ignored, though, and are lost, so they must be re-rendered on the new machine and re-confirmed by a critic (PHASE-07 §4).

Run only one session at a time on this branch, cloud or desktop, so commits do not collide.
