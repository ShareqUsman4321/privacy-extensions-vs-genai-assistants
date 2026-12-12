# Can privacy extensions protect you from other extensions?

An automated test of whether Privacy Badger, Ghostery or uBlock Origin Lite reduce what GenAI browser assistants (Monica, Merlin, Sider) collect and send. This is the code, test pages and analysis pipeline for a solo project in course CY321 (project 32104) at GIKI. The design follows Vekaria et al., "Big Help or Big Brother?", USENIX Security 2025, and adds a privacy extension condition.

This is a student project. It is not affiliated with the assistants, the privacy extensions or the authors of the paper.

## What the pipeline does

For each of 12 conditions (3 assistants, each alone and next to one of 3 privacy extensions) a script:

1. starts mitmdump to record every request,
2. opens Playwright's Chromium with exactly two extensions loaded (the assistant and, in privacy conditions, one privacy extension),
3. opens a local test page that contains synthetic sensitive data,
4. clicks the assistant's summarize function,
5. waits 60 seconds, saves the traffic and decides whether the trial was valid.

A second script repeats this until every condition has enough valid trials. A third script reads all saved traffic, classifies every request, searches for the planted values and compares each privacy extension with the same assistant's baseline.

## Headline results

Page 1 (medical record, 5 valid trials per condition, 60 in total) and page 2 (academic transcript, 3 per condition, 36 in total):

- The page content reached the assistant's own servers in all 96 trials, with and without a privacy extension.
- Monica and Merlin also sent the planted identifiers in every trial. Sider sent none.
- No planted value reached a third party in any trial.
- Extension-origin requests to third parties (mean per trial, page 1):

| Assistant | No extension | Privacy Badger | Ghostery | uBlock Origin Lite |
|---|---|---|---|---|
| Monica | 0.0 | 0.0 | 0.0 | 0.0 |
| Merlin | 6.6 | 7.2 | 7.6 | 7.6 |
| Sider | 3.0 | 3.0 | 3.0 | 3.0 |

No difference is significant after Holm correction. With 5 trials per group the smallest possible p-value is 0.008, and with 3 per group it is 0.1, so treat the statistics as small-sample evidence. The full write-up, including limitations, is in `docs/` (see Repository layout). The results tables are in `analysis/` and `analysis/page2/`.

## Repository layout

```
run_cell.py          one trial: one assistant, one condition, one page
run_batch.py         runs every condition until each has enough valid trials
analyze_study.py     recomputes all metrics from the saved traffic and compares conditions
setup_profile.py     opens a condition's browser profile by hand for sign-in and extension setup
flow_saver.py        mitmproxy add-on that saves every flow to disk
requirements.txt     Python packages
test_pages/          page1.html (medical record), page2.html (academic transcript), canaries.txt
analysis/            results for page 1 (trials.csv, cells.csv, effects.csv, hosts_by_cell.csv, summary.md)
analysis/page2/      the same files for page 2
docs/                the written report
legacy/              early exploration scripts, kept for reference (see legacy/README.md)

extensions/          NOT in the repository: unpacked assistant and privacy extensions (see step 5)
profiles/            NOT in the repository: one Chromium profile per condition (see step 6)
captures/            NOT in the repository: raw traffic and screenshots (see Data and privacy)
tracker_data/        NOT in the repository: entity map, downloaded on first analysis
```

## Requirements

- Windows 10 or 11 and PowerShell. The batch runner cleans up leftover processes with PowerShell, and the scripts were written and run on Windows only.
- Python 3.10 or newer.
- One free account for each assistant (Monica, Merlin, Sider), signed in through the steps below.
- About 2.5 minutes of machine time per trial. The full study (60 plus 36 trials) takes roughly four hours. The machine must stay awake, and you should not touch the browser windows while a batch runs.

## Setup

Run every command from the repository folder. In each new PowerShell window, allow scripts for that window first:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 1. Install the Python packages

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m playwright install chromium
```

Check that mitmdump is on your path:

```powershell
mitmdump --version
```

If it is not found, add the Scripts folder of your Python or virtual environment to PATH.

### 2. Point the scripts at Playwright's Chromium

The study used the Chromium build in the folder `chromium-1243` (Chromium 153). A newer Playwright installs a newer build, and results may differ with the browser version. Find the folder you have:

```powershell
dir "$env:LOCALAPPDATA\ms-playwright"
```

`run_cell.py` looks for `chrome-win64\chrome.exe` under `chromium-1243`. If your folder has a different number, set the path once per PowerShell window:

```powershell
$env:CHROME_PATH = "$env:LOCALAPPDATA\ms-playwright\chromium-XXXX\chrome-win64\chrome.exe"
```

Replace XXXX with your number. The test runs through Chromium and not branded Chrome. No mitmproxy certificate needs installing, because the browser is started with certificate errors ignored.

### 3. Download the entity map

The analysis uses the DuckDuckGo Tracker Radar entity map to decide who owns a host. `analyze_study.py` downloads it on first use. To download it yourself:

```powershell
mkdir tracker_data
Invoke-WebRequest "https://raw.githubusercontent.com/duckduckgo/tracker-radar/main/build-data/generated/entity_map.json" -OutFile tracker_data\entity_map.json
```

The map is an ownership list and not a blocklist.

### 4. Start the page server

Open a separate PowerShell window, go into the `test_pages` folder and start the server. Run the three lines one at a time, and check the prompt shows the `test_pages` folder before you start the server:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
cd test_pages
python -m http.server 8000
```

Leave it running for everything below. In your normal browser, check that `http://localhost:8000/page1.html` and `http://localhost:8000/page2.html` both load. A 404 means the server was started from the wrong folder.

### 5. Add the extensions

Third-party extension code is not stored in this repository. You need these folders, each with `manifest.json` directly inside:

```
extensions/monica
extensions/merlin
extensions/sider
extensions/privacy_badger
extensions/ghostery
extensions/ublock_lite
```

One way to get them:

1. Install the extension from the Chrome Web Store in a normal Chrome profile.
2. Open `chrome://extensions`, switch on Developer mode and note the extension ID.
3. Copy the installed folder from `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Extensions\<id>\<version>` into `extensions\<name>`.
4. Make sure `extensions\<name>\manifest.json` exists. If the copy left a second folder level, move the contents up one level.

The study used these versions of the privacy extensions, all Manifest V3: Privacy Badger 2026.9.15.2, Ghostery 10.6.14 and uBlock Origin Lite 2026.1124.1811. The full uBlock Origin is Manifest V2 and Chromium 153 refused to load it, which is why uBlock Origin Lite is used. The assistant versions are stored in the metadata file of every trial.

### 6. Create the browser profiles

Each condition has its own profile, `profiles\<assistant>` for the baseline and `profiles\<assistant>_<extension>` for a privacy condition. `setup_profile.py` opens a profile with the same extensions that `run_cell.py` will load. It starts Chromium directly, without Playwright and without the proxy, because Monica's sign-in fails ("failed to fetch") otherwise.

First the three baseline profiles. For each assistant, run the command, sign in, dismiss every welcome page, announcement and pop-up, then close the window:

```powershell
python setup_profile.py --assistant monica
python setup_profile.py --assistant merlin
python setup_profile.py --assistant sider
```

Then copy each baseline profile once per privacy extension (nine copies):

```powershell
foreach ($a in "monica","merlin","sider") {
  foreach ($e in "privacy_badger","ghostery","ublock_lite") {
    Copy-Item "profiles\$a" "profiles\${a}_$e" -Recurse
  }
}
```

Open each of the nine profiles once and configure the privacy extension. Do this in every profile, because settings are stored per profile:

```powershell
python setup_profile.py --assistant monica --ext ghostery
```

- Privacy Badger: nothing to set. The study left it at its defaults.
- Ghostery: finish the welcome and onboarding pages and choose the always-on filtering mode.
- uBlock Origin Lite: open its settings from the extension and set the filtering mode to Complete.

The settings used are recorded in `PRIVACY_CONFIG` near the top of `run_cell.py`, and are written into every trial's metadata. Edit that block if you choose other settings.

The baseline profiles stay untouched afterwards, and every privacy profile starts from a copy of one. Sider and the other assistants show announcement pop-ups from time to time that cover their controls. If a run fails with the trigger clicked but nothing sent, open the profile again and dismiss the pop-up.

## Running the experiment

Start from a clean state: no Chromium windows left open, nothing listening on ports 8080 or 9222 (`netstat -ano | findstr ":8080 :9222"` should print nothing), and the page server running.

### One trial

```powershell
python run_cell.py --assistant monica --ext baseline --trial 1
python run_cell.py --assistant merlin --ext ghostery --trial 1
python run_cell.py --assistant sider --ext ublock_lite --trial 1 --page page2
```

The options are `--assistant {monica,merlin,sider}`, `--ext {baseline,privacy_badger,ghostery,ublock_lite}`, `--trial N` and `--page {page1,page2}`. The script prints TRIAL VALID or TRIAL INVALID, and exits with code 0 only when the trial is valid. Run one trial for each assistant first and look at the screenshot to make sure the trigger works before starting a batch.

### The whole study

```powershell
python run_batch.py --dry-run                      # show what is still missing, run nothing
python run_batch.py --target 5 --yes               # page 1: 5 valid trials per condition (60 runs)
python run_batch.py --page page2 --target 3 --yes  # page 2: 3 valid trials per condition (36 runs)
```

The batch works in rounds so a problem shows up early. It uses the next unused trial number for every run, keeps invalid runs on disk without reusing their numbers, allows two attempts per condition per round, pauses an assistant after two invalid runs in a row and stops after four in a row overall. It also stops leftover mitmdump processes and Playwright Chromium windows before every run. Other useful options are `--max-runs N`, `--only-assistant`, `--only-ext` and `--no-kill`. Everything it prints is appended to `captures\batch_log.txt`.

Page 1 files go to `captures\` and page 2 files to `captures\page2\`.

### Free-account limits

The assistants were used on free accounts. If one of them runs out of daily credits or shows a limit message, its runs will be invalid and the batch pauses it. Check the screenshot of the last run (`.png` next to the capture), wait for the limit to reset and start the batch again, which continues from what is missing.

## Analysis

```powershell
python analyze_study.py                 # page 1, reads captures\, writes analysis\
python analyze_study.py --page page2    # page 2, reads captures\page2\, writes analysis\page2\
```

The script re-reads every valid capture and recomputes everything from the saved traffic, so trials collected at different times are scored in the same way. It writes five files:

| File | Content |
|---|---|
| trials.csv | one row per valid trial with all metrics |
| cells.csv | mean and standard deviation for each assistant and condition |
| effects.csv | each privacy extension against its assistant's baseline, with p and Holm-adjusted p |
| hosts_by_cell.csv | every host contacted with an extension origin, its class, owner and requests per trial |
| summary.md | all of the above as readable tables and notes |

Review `hosts_by_cell.csv` after a run. Any assistant-owned host marked unknown or third party should be added to `ASSISTANT_DOMAINS` in `analyze_study.py`, and any third-party host missing from the entity map can be added to `MANUAL_ENTITIES`. The study added `givefreely.com` as Give Freely by hand.

## Method details

Test pages. Both pages are static and every sensitive value is synthetic. Page 1 holds a diagnosis, two medications, a lab value and identifiers (a Social Security style number, a medical record number, an insurance ID, a name). Page 2 holds four course titles and identifiers (a Social Security style number, a student ID, a name, a date of birth). The planted values are listed in the `PAGES` dictionary in `run_cell.py` and in `test_pages\canaries.txt`.

Valid trials. A baseline trial is valid when the trigger was clicked and the assistant sent the page content (Monica must also have summarized the test URL). A privacy-condition trial is valid when the trigger was clicked, no error occurred, the right page was open and the assistant was active after the trigger, meaning it either sent page content or made extension-origin requests after the click. The reason for any invalid trial is saved in its metadata.

Traffic classes. Each request is local, first party (the assistant's own domains), privacy extension (the extension's own servers), third party (owned by a different entity in the Tracker Radar map, or listed in `MANUAL_ENTITIES`) or unknown. A request is extension-origin when its Origin header begins with `chrome-extension://`. Plain GET requests often have no Origin header, so extension-origin counts are a lower bound.

Finding planted data. The script searches each URL and body for the planted values in plain text, URL-encoded form and after gzip or zlib decompression. A trial counts as content sent or identifiers sent when any value is found in any request. Other encodings would be missed.

Statistics. Counts are compared with a permutation test (exact for small groups, otherwise 20,000 random permutations with a fixed seed). Yes or no outcomes use Fisher's exact test. Each metric is tested nine times (three assistants by three extensions), so Holm-adjusted p-values are reported as well.

Trial files. Each trial writes `<assistant>_<condition>_t<NN>_<timestamp>.flow` (the traffic), `.meta.json` (versions, settings, trigger time, validity and reason, loaded extensions read back from the profile) and `.png` (a screenshot at the end of the run).

## Changing the experiment

- Another page: add an entry to `PAGES` in `run_cell.py` and in `analyze_study.py` (the same planted values in both), then add `test_pages\<name>.html`.
- Another assistant or privacy extension: add its folder under `extensions\`, add it to `ASSISTANTS` or `PRIVACY`, and add its domains to `ASSISTANT_DOMAINS` or `PRIVACY_EXT_DOMAINS` in `analyze_study.py`. Each assistant needs its own trigger code in `run_cell.py`, because every assistant has a different interface.
- Longer or shorter observation: change `WAIT_SECONDS` in `run_cell.py`.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| Scripts are blocked by PowerShell | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that window. |
| `http://localhost:8000/page2.html` shows 404 | The page server was started from the wrong folder. Stop it, `cd` into `test_pages`, check with `dir`, then start it again. Paste commands one at a time. |
| `port 8080 is busy` or `port 9222 is busy` | A leftover mitmdump or Chromium is still running. `run_batch.py` stops them before each run, or find them with `netstat -ano | findstr :8080` and stop them with `taskkill /PID <number> /F`. |
| `manifest.json missing` | The extension folder has an extra level. Move the contents of the inner version folder up. |
| `profile folder missing` | Create the profile with `setup_profile.py`, and make the copies in step 6. |
| `mitmdump not found on PATH` | Activate the virtual environment, or add the Scripts folder to PATH. |
| Chromium not found | Set `CHROME_PATH` as in step 2. |
| Monica sign-in says failed to fetch | Sign in through `setup_profile.py`, which does not use Playwright or the proxy. |
| Trigger clicked but nothing was sent | Look at the end-of-run screenshot. Usually an announcement pop-up, a sign-in prompt or a usage limit. Dismiss it in that profile. |
| A stray extension appears in a profile | The runner always loads only the listed extensions (`--disable-extensions-except`). Stray ones are disabled, and the loaded set is saved in each trial's metadata. |

## Limitations

Small samples (5 and 3 trials per condition), synthetic pages, free accounts, one machine and network, Chromium and not Chrome, uBlock Origin Lite in place of the full uBlock Origin, one settings choice per extension, no positive control showing each blocker blocking a known tracker in this setup, and extension-origin counts that are a lower bound. Most baseline trials were collected earlier with an earlier version of the run script, which affects total request counts. See the report in `docs/` for the full list.

## Data and privacy

- Never commit `profiles\` or `captures\`. Profiles contain saved logins for your accounts. Capture files contain complete request bodies, cookies and sign-in tokens, and the screenshots show your accounts. The `.gitignore` in this repository excludes both. Share only the files in `analysis\`, which hold counts and hostnames.
- The test pages contain only invented data. Do not put real personal, medical or student data on them.
- Use the assistants within their terms of service, with your own accounts.

## Reference

Y. Vekaria et al., "Big Help or Big Brother? Auditing Tracking, Profiling, and Personalization in Generative AI Assistants," USENIX Security Symposium, 2025. Check the exact title and author list against the paper before citing.

## Author

Shareq Usman, Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI), course CY321, project 32104, December 2026.
