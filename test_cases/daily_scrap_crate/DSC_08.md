ID:             DSC-08
Title:          Phone call during claim animation grants 100 scrap
Feature:        Daily Scrap Crate
Type:           Positive / Edge
Priority:       Medium
Platform:       iOS and Android
Preconditions:  Crate available to claim; another device available to make the phone call
Test data:      Call duration = 1 minute; scrap = 46
Steps:
   1. Open the game 
   2. From the second device , call the test phone 
   3. As it starts ringing tap *Claim*
   4. Answer the call; hang up after 1 minute 
   5. Reopen the game
Expected result: Scrap = 146, and the countdown is at 23:59:00 (+-10 seconds)
Postconditions:   Restore the test save before the next case
Notes: Assuming declining or not picking up does not interrupt the game