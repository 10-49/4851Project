# Strength of Arm

Browserbased phone app to measure and compare maximum accelerations (m/s²) by users and displays them on a leaderboard

## Overview

- Uses the browser DeviceMotionEvent API to obtain acceleration data (using accelerationIncludingGravity if linear acceleration information is not available) and calculate the acceleration norm using `sqrt(x²+y²+z²)`.
- During data capture, both instantaneous and maximum acceleration values are monitored. After data capture, each user’s maximum acceleration value is stored and added to a ranked leaderboard.
- Runs as a standalone single-file web app (`index.html`) no compilation is required and there are no external dependencies.

## Usage

1. Host `index.html` over **HTTPS** (for example, via GitHub Pages) and open the URL on a mobile browser. (For the project's submission, it will be hosted on Pages)
2. Provide a name and press ‘Start’ (On iOS 13+ you will also need to allow access to the device motion sensor prompt when asked).
3. Shake the phone to record peak acceleration, then tap **Stop & Save** to add the result to the leaderboard.
4. To remove previously collected data, press ‘Clear Leaderboard’ (when not capturing data).

## Repository Structure

- `index.html` — UI styling, motion sensor listener, peak tracking, and leaderboard logic.
- `README.md` — Project documentation.
