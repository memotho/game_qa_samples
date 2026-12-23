ID:             DSC-12
Title:          12-hour device time format does not change countdown format *hh:mm:ss*
Feature:        Daily Scrap Crate
Type:           Negative / Edge
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Countdown is at 23:00:00; device clock format is set to 24 hour
Test data:      Device time format is 12-hour
Steps:
   1. Open the game
   2. Note the countdown time
   3. Force-close the game
   4. Go to device settings
   5. Go to Date & time
   6. Set time format to 12 hour 
   7. Open the game
Expected result: Countdown hours are above 12 shown in hh:mm:ss format with no AM/PM
Postconditions:  Change device time format to 24 hour