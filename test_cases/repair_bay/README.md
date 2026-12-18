# Reapair Bay - Test Suite

**Spec.** A bot's HP runs from **0 to 100**. Tapping **Repair** restores it to 100. Cost = **(100 − HP) × 3 scrap**. At HP 100 the **Repair** button is disabled with the tooltip *"Fully repaired"*. If the player's scrap is less than the cost, the cost is shown in red, tapping **Repair** shows *"Not enough scrap"*, and nothing is deducted. After a repair, scrap goes down by exactly the cost.

**Coverage:**
- Cost boundaries: HP 99 (min cost, RB-01), HP 0 (max cost RB-02)
- Disabled at full HP: RB-03
- Scrap boundaries: scrap = cost (RB-04), scrap = cost - 1 (RB-05)
- Mid-range positive: RB-06
- Red cost display: RB-07