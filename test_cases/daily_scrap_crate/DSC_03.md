ID:             DSC-03
Title:          Tapping *Claim* when the countdown ends exactly adds 100 scrap
Feature:        Daily Scrap Crate
Type:           Positive / Boundary
Priority:       High
Platform:       iOS and Android
Preconditions:  Countdown is at 00:00:05
Test data:      Scrap = 78
Steps:
   1. Open the game
   2. Wait until countdown reaches 00:00:00
   3. Tap *Claim*
Expected result: Scrap = 178, *Claim* is greyed out and countdown starts at 24:00:00
Postconditions:  Restore the test save before the next case