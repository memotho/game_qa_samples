Title:              [Daily Scrap Crate] App closes and reward is lost when Airplane Mode is turned on during the claim animation
Build:               0.8.2
Platform:            iPhone 13, iOS 18
Severity:            Critical
Priority:            (suggested) High
Reproducibility:     3/3
Preconditions:       Crate is available; scrap = 23
Steps to reproduce:
   1. Open the game
   2. Tap *Claim*
   3. While animation is playing, turn on Airplane Mode
Expected result:    App stays open; either the claim completes (scrap = 123) or it's cancelled and the crate stays available.
Actual result:      App closes to the home screen. After reopening: *Claim* is greyed out and the countdown is running, but scrap = 23. The reward is lost.
Evidence:           crate_crash_log.txt, crate_lost.mp4
Notes: This happens only when Airplane Mode is turned on during claim animation, does not happen if it is turned on before tapping