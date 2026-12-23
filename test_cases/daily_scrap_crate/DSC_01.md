ID:             DSC-01
Title:          The first claim grants 100 scrap and starts a 24:00:00 countdown
Feature:        Daily Scrap Crate
Type:           Positive
Priority:       High
Platform:       iOS and Android
Preconditions:  Crate has not been claimed before
Test data:      Scrap = 0
Steps: 
   1. Open the game
   2. Tap *Claim*
Expected result: Scrap = 100, *Claim* is greyed out, the countdown starts at 24:00:00
Postconditions:  Restore the test save before the next case
Notes: Assumes the crate is available from the start of the game. The spec gives no unlock condition. Confirm with design.