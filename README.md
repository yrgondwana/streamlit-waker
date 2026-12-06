# streamlit-waker

Keeps Streamlit cloud app awake by clicking its wake-up button on a GitHub Actions schedule. 
The app may still occasionally sleep: GitHub can delay or skip scheduled runs, and Streamlit, Chrome, or Selenium updates can break the script.
Free-tier Streamlit apps go to sleep after a period without visitors and show a
"Yes, get this app back up!" button. This repo runs a scheduled GitHub Actions
workflow that opens the app in a headless browser and clicks that button if it appears.

It was built to keep the **CyberGrass 2.0 Potential Winter Kill Dashboard** reachable:
https://potential-winterkill-dashboard.streamlit.app/

## How it works
1. GitHub Actions runs the workflow on a schedule (`.github/workflows/wake.yml`).
2. The workflow installs the dependencies and runs `main.py`.
3. `main.py` opens the app in headless Chrome using Selenium.
4. If the wake-up button is found, it is clicked and the script checks that the
   button disappears.
5. If no button is found, the app is assumed to be awake and the script exits.

## Files
| File                         | Purpose                                                          |
|---                           |---                                                               |
| `main.py`                    | Selenium script that opens the app and clicks the wake-up button |
| `requirements.txt`           | Python dependencies (`selenium`, `webdriver-manager`)            |
| `.github/workflows/wake.yml` | GitHub Actions workflow and schedule                             |

## Schedule
The workflow runs every 2 hours at minute 17 (`17 */2 * * *`). It can also be run
manually from the **Actions** tab via **Run workflow**.

## Configuration
The app URL is set in `main.py`. To point the script at a different app without
editing the code, set the `STREAMLIT_APP_URL` environment variable in the workflow.

## Run locally
```bash
pip install -r requirements.txt
python main.py
```

This needs Google Chrome installed.

## Limitations

- GitHub does not guarantee scheduled runs. They can be delayed or skipped when
  GitHub is busy, so the app can still occasionally sleep between runs.
- If no wake-up button is found, the script assumes the app is awake. It does not
  check that the app's own content has loaded, so a green run does not prove the app is up.
- GitHub disables scheduled workflows in a repo with no activity for 60 days.
  If runs stop, re-enable the workflow in the **Actions** tab or push a commit.

