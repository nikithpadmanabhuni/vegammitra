# VegamMitra — Safer Speeds on Rural Roads
Road Safety Hackathon 2027 (IIT Madras CoERS), Theme 01. Solo: Nikith Padmanabhuni, PACE B.Tech CSE 2028.

## Theme and problem
Rural areas 70.8% of road deaths, overspeeding ~70% of crashes, two-wheeler occupants 46.2% of deaths (CoERS 2024). Rural riders cross safe speeds with no cameras/signage, especially village/school stretches at night.

## Solution overview
Free offline-first PWA: GPS speed, zone safe limits (School 25/Village 30/Rural 50/Highway 80 km/h), Telugu+English voice alert, vibration, red flash, on-device overspeed log, hazard marking, SOS location share. Labelled demo slider for reviewers.

## How it works
Single-page HTML/CSS/JS, Geolocation API (coords.speed), speechSynthesis, Vibration API, localStorage, service worker offline cache. No server, no account, no tracking.

## Setup and run
Open index.html via any static server: `python3 -m http.server 8000` then http://localhost:8000 . GPS needs HTTPS or localhost + permission. Reviewers: tap Demo mode, move slider above zone limit to see/hear alert.

## Data or Components
No dataset. Browser APIs only. Cost ₹0. Phone must be mounted, never handheld while riding.

## Results
PoC built 26 Dec 2026, local serve test passed (HTTP 200, features present). Honest limits: no field trial yet; GPS speed approximate at low speed / some phones report null speed until moving; Telugu voice depends on device voices; hazard marks stay on-device in v1.

## Demo and pitch links
Live, deck and video links added in submission. Portfolio: https://nikithpadmanabhuni.vercel.app/

## Team
Nikith Padmanabhuni — design, code, deck, video. made by nikith padmanabhuni

Live PoC: https://vegammitra-nikith1.vercel.app/
Deck: VegamMitra-Pitch-Deck.pdf (8 slides) | Idea: VegamMitra-Idea-Note.pdf | Demo video: VegamMitra-Demo.mp4 (104s)
