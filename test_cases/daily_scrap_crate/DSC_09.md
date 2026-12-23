ID:             DSC-09
Title:          Sending app to the background does not affect the countdown
Feature:        Daily Scrap Crate
Type:           Edge
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Countdown is at 15:00:00 
Test data:      In the background for 1 minute
Steps:
   1. Open the game
   2. Send the game to the background
   3. Wait for 1 minute 
   4. Return to the game
Expected result: The countdown is at 14:59:00 (+-10 seconds)
Postconditions:  None (read only)