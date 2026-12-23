ID:             DSC-07
Title:          Closing and reopening the app during countdown does not affect the countdown
Feature:        Daily Scrap Crate
Type:           Edge
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Countdown is at 05:00:00
Test data:      Closed for 5 minutes
Steps:
   1. Open the game 
   2. Force close the game 
   3. Wait for 5 minutes 
   4. Return to the game
Expected result: Countdown is at 04:55:00 (+-10 seconds)
Postconditions:  None (read only)