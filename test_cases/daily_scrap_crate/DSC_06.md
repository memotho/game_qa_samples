ID:             DSC-06
Title:          Changing the device clock does not affect the countdown
Feature:        Daily Scrap Crate
Type:           Negative / Edge
Priority:       High
Platform:       Android (repeat on iOS)
Preconditions:  Countdown is at 14:00:00
Test data:      Device clock moved forward 24 hours
Steps:
   1. Open the game 
   2. Note the countdown 
   3. Force close the game 
   4. Open device settings 
   5. Go to Date & time (path varies by device)
   6. Turn off automatic time 
   7. Move clock forward 24:00:00 hours 
   8. Reopen the game
Expected result: The countdown is at 14:00:00 less the time to change device clock (+- 10 seconds), *Claim* is greyed out
Postconditions:  Turn automatic time on