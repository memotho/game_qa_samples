# Daily Scrap Crate - Test Suite

**Spec.** Once every **24 hours**, Sprocket can tap **Claim** on the Daily Scrap Crate to receive **100 scrap**. After claiming, the button grays out and shows a countdown (hh:mm:ss) to the next claim. The countdown uses **server time**, not the device clock. Claiming needs a connection. Offline, the button shows *"Connect to claim"* and nothing is granted. The crate is in a mobile game on iOS and Android.

**Requirements**
- R1: A claim is allowed once every 24 hours
- R2: A claim grants 100 scrap
- R3: After claiming the *Claim* button is greyed out
- R4: After claiming the countdown is shown in hh:mm:ss format
- R5: The countdown is tied to the server time not the device clock
- R6a: Device must be connected to a network to claim
- R6b: When device is offline the *Claim* button shows "Connect to claim"
- R7: Tapping *Claim* when offline grants nothing
- C1: The crate is in a mobile game on iOS and Android

**Coverage:**
- Equivalence partitions (R1): 
    - claimable - not claimed before (DSC-01)
    - available again (DSC-11)
    - locked - mid-countdown (DSC-02)

- Boundary value analysis (R1): 
    - locked side, last seconds before 00:00:00 (DSC-13)
    - claimable side countdown exactly at 00:00:00 (DSC-03)

- Decision table (R1, R6a, R6b, R7):
```
                 Never claimed    Available again          Locked
Online             DSC-01             DSC-04               DSC-02
           (100 scrap granted,   (100 scrap granted,    (no scrap is granted,
            countdown starts at  countdown starts at    countdown continues
            24:00:00)            24:00:00)              running)

Offline            DSC-15              DSC-05               DSC-14
           (no scrap is granted, (no scrap is granted,  (no scrap is granted,
           "Connect to claim"    "Connect to claim"     "Connect to claim"
           is displayed)         is displayed)          is displayed,
                                                        countdown continues
                                                        using the last known
                                                        server time)
```

- State transition testing (R1, R3, R4, R6a, R7):
```
Valid: 
Not claimed before -> Locked        | (claim)                      | DSC-01
Locked -> Available again           | (countdown reaches 00:00:00) | DSC-03
Available again -> Locked           | (claim)                      | DSC-08
Invalid:
Locked -> claim refused             | (tap during countdown)       | DSC-02 
Available (offline) -> claim refused| (tap with no connection)     | DSC-05
```

- Error guessing (R1, R2, R5, C1):
- DSC-04 (double tap exploit) 
- DSC-06 (device clock changed) 
- DSC-07 (app closed) 
- DSC-08 (phone call interruption) 
- DSC-09 (app sent to the background) 
- DSC-10 (screen locked) 
- DSC-12 (device time format changed)

**Assumptions and questions for design:**
- No scrap maximum is stated, so claiming at a cap is not tested
- DSC-01 assumes the crate is available from the start of the game. The spec gives no unlock condition.
- DSC-08 assumes declining or not picking up the phone call does not interrupt the game.
- DSC-11 assumes the timer is tied to claim time. The spec doesn't say. Confirm with design.
- DSC-14 assumes that when device is offline while crate is locked the countdown is using the last known server time, also the spec does not say which display wins (countdown or "Connect to claim")