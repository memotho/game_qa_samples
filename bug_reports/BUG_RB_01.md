Title:              [Repair Bay] "Not enough scrap" shown when scrap equals repair cost exactly
Build:              0.8.2
Platform:           Pixel 7, Android 15
Severity:           Major
Priority:           (suggested) High
Reproducibility:    3/3
Preconditions:      Bot HP = 40 (repair cost 180); scrap = 180
Steps to reproduce:
   1. Open the Repair Bay
   2. Tap *Repair*
Expected result:     Bot is repaired to HP 100; scrap = 0 
Actual result:        "Not enough scrap" is shown; HP = 40; scrap = 180
Evidence:            repairbay_exact_cost.mp4
Notes:               With scrap = 181 the repair succeeds and scrap = 1. Looks like an off-by-one (> used instead of >=). Workaround: earn 1 more scrap.