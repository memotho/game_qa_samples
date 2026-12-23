ID:             DSC-05
Title:          When offline the button shows "Connect to claim" and grants nothing
Feature:        Daily Scrap Crate
Type:           Negative
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Player is online; crate available to claim
Test data:      Scrap = 187
Steps:
   1. Open the game
   2. Disconnect from network
   3. Tap *Claim* button
Expected result: Button shows "Connect to claim", scrap = 187
Postconditions:  Reconnect to network