ID:             DSC-04
Title:          Tapping *Claim* twice when the countdown is at 00:00:00 adds only 100 scrap
Feature:        Daily Scrap Crate
Type:           Edge
Priority:       High
Platform:       iOS and Android
Preconditions:  Crate available to claim
Test data:      Scrap = 540
Steps:
   1. Open the game
   2. Tap *Claim* twice quickly
Expected result: Scrap = 640, *Claim* is greyed out, the countdown starts at 24:00:00
Postconditions:  Restore the test save before the next case