ID:             DSC-02
Title:          Tapping *Claim* in the middle of a countdown does not add scrap
Feature:        Daily Scrap Crate
Type:           Negative
Priority:       High
Platform:       iOS and Android
Preconditions:  Countdown is at 12:00:00
Test data:      Scrap = 256
Steps:
   1. Open the game
   2. Tap *Claim*
Expected result: Scrap = 256; countdown still running
Postconditions:  None (read only)