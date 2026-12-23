Title:              [Repair Bay] Scrap counter shows the old value after rotating the device during the repair animation
Build:              0.8.2
Platform:           Galaxy A54, Android 14
Severity:           Minor
Priority:           (suggested) Medium
Reproducibility:    4/5
Preconditions:      Bot HP = 70 (repair cost 90); scrap = 200; phone in portrait mode
Steps to reproduce:
   1. Open the Repair Bay 
   2. Tap *Repair*
   3. While the animation is playing, rotate to landscape mode
Expected result:     Bot HP = 100; scrap counter shows 110
Actual result:       Bot HP = 100; scrap counter still shows 200
Evidence:            repairbay_counter_200_after_rotate.png, repairbay_counter_110_after_reenter.png
Notes: After leaving North Yard and returning, the counter shows 110, so the deduction itself is correct (200 - 90). Only display counter has a bug. Not reproduced without rotation.