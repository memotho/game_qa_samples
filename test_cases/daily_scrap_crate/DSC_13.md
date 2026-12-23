ID:             DSC-13
Title:          Scrap is not granted early when *Claim* is tapped repeatedly through the countdown's last 10 seconds
Feature:        Daily Scrap Crate
Type:           Boundary / Negative
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Countdown is at 00:01:00
Test data:      Scrap = 67
Steps:
   1. Start screen recording
   2. Open the game
   3. Wait for the countdown to reach 00:00:10
   4. Tap *Claim* repeatedly through countdown 00:00:00 then stop
   5. Stop recording; keep video as evidence 
Expected result: Scrap = 67 while the countdown runs; at 00:00:00 one claim succeeds and scrap = 167 (not more)
Postconditions: Restore the test save before the next case