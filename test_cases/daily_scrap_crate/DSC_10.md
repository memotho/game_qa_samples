ID:             DSC-10
Title:          When the screen locks it has no effect on the countdown
Feature:        Daily Scrap Crate
Type:           Edge
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Countdown is at 10:00:00
Test data:      Screen locked for 5 minutes
Steps:
   1. Open the game
   2. Lock the screen with the power button
   3. Wait for 5 minutes 
   4. Unlock the screen
   5. Return to the game
Expected result: Countdown is at 09:55:00 (+-10 seconds)
Postconditions:  None (read only)