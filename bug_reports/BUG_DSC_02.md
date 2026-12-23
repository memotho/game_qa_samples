Title:              [Daily Scrap Crate] Moving the device clock forward 24 hours makes the crate available immediately
Build:              0.8.2
Platform:           Pixel 7, Android (version not recorded)
Severity:           Major
Priority:           (suggested) High
Reproducibility:    5/5
Preconditions:      *Claim* is greyed out, countdown is at 15:00:00, scrap = 32
Steps to reproduce: 
   1. Open the game
   2. Note the countdown
   3. Force close the game  
   4. Open device settings 
   5. Go to Date & time (path varies by device)
   6. Turn off automatic time 
   7. Move clock forward 24:00:00 hours 
   8. Reopen the game
   9. Tap *Claim*
   10. Repeat steps 4 - 9
Expected result:   Countdown is at 15:00:00 less the time elapsed (+- 10 seconds); *Claim* is greyed out
Actual result:     *Claim* is available, each claim grants 100 scrap (scrap = 232, after 2 claims), repeatable without limit
Evidence:          clock_exploit.mp4
Notes: Spec says countdown uses server time; it follows the device clock instead