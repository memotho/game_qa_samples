ID:             DSC-11
Title:          Late claim starts a full 24:00:00 countdown
Feature:        Daily Scrap Crate
Type:           Edge
Priority:       Low
Platform:       iOS and Android
Preconditions:  Crate became available 10 minutes ago (countdown reached 00:00:00 10 minutes ago)
Test data:      None
Steps:
   1. Open the game
   2. Tap *Claim*
Expected result: Countdown starts at 24:00:00 (+-10 seconds)
Postconditions:  None (read only)
Notes: Assumes the timer is tied to claim time. The spec doesn't say. Confirm with design.