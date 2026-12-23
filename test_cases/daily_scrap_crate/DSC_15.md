ID:             DSC-15
Title:          Going offline when the crate has not been claimed before shows "Connect to claim"
Feature:        Daily Scrap Crate
Type:           Edge / Negative
Priority:       Low
Platform:       iOS and Android
Preconditions:  Crate is available to claim; crate has not been claimed before
Test data:      Scrap = 124
Steps:
   1. Open the game
   2. Confirm the crate shows *Claim*
   3. Disconnect from network
   4. Tap *Claim*
Expected result: "Connect to claim" is displayed and scrap = 124
Postconditions:  Reconnect to network