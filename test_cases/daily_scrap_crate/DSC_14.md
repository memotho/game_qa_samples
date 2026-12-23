ID:             DSC-14
Title:          Going offline while the crate is locked shows "Connect to claim" and the countdown
Feature:        Daily Scrap Crate
Type:           Edge
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Crate has been claimed before; countdown is at 15:00:00
Test data:      None
Steps:
   1. Open the game
   2. Disconnect from network
Expected result: "Connect to claim" and countdown (15:00:00 +-10 seconds) are displayed
Postconditions: Reconnect to network
Notes:          Spec does not specify what happens when device is offline while crate is locked. The behavior in this test case is an assumption of what should happen. It assumes the countdown continues after the last known server countdown.