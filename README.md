# Remote worker clock-in on Windows Python

Clocks a remote worker in with a live face check. Built for Windows Python in Python.

The worker captures from their laptop; liveness plus a match decides whether the punch counts.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Going further

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Lift whatever's useful here into your own project.
