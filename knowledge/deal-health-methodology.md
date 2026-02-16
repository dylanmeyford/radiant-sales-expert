# Deal Health Methodology

This document describes the algorithmic methodology for calculating deal health indicators: temperature, momentum, and health trend. These metrics aggregate individual contact engagement scores into deal-level health signals.

## Role-Weight System

Each contact's engagement score is weighted by their assigned deal role before aggregation. This ensures that signals from high-influence contacts (like Economic Buyers or Champions) have proportionally more impact on deal health than signals from peripheral contacts.

| Role | Weight | Rationale |
|---|---|---|
| Economic Buyer | 3.0 | Controls budget -- their engagement is the strongest signal |
| Champion | 2.0 | Actively advocates internally -- critical for deal momentum |
| Influencer | 1.5 | Shapes evaluation criteria and process |
| Decision Maker | 1.0 | Has authority but may delegate evaluation |
| User | 1.0 | End user, limited buying power but important for adoption signals |
| Other | 0.5 | Tangential involvement, low signal weight |
| Blocker | -2.0 | Negative weight -- high engagement from a blocker is a warning sign, not a positive signal |
| Uninvolved | 0.0 | No signal contribution |

## Deal Temperature (0-100)

Deal temperature represents the current "heat" of a deal on a 0-100 scale, where 100 is extremely hot and 0 is stone cold. 50 is neutral.

### Calculation

1. **Total Weighted Influence** = Sum of (each contact's engagement score * their role weight)
2. **Normalization**: Clamp total influence to [-300, +300] range (300 represents a reasonable cap for a hot deal)
3. **Scale to 0-100**: `temperature = (clampedInfluence / 300 + 1) * 50`

### Interpretation

- **75-100**: Very hot deal. Strong buying signals from key players.
- **55-75**: Warm deal. Positive engagement but not yet decisive.
- **45-55**: Neutral. Insufficient signal to determine direction.
- **25-45**: Cool deal. Negative signals or disengagement from key contacts.
- **0-25**: Cold deal. Active resistance or complete disengagement.

## Deal Momentum

Momentum measures whether a deal is accelerating or decelerating by comparing recent engagement trends to prior engagement trends.

### Calculation

For each contact:
1. Calculate **recent score change**: the net engagement score change over the last 14 days
2. Calculate **previous score change**: the net engagement score change over the 14 days before that (days 15-28)
3. **Contact momentum** = recent change - previous change
4. Weight by role: `weighted momentum = contact momentum * role weight`

**Total Momentum** = Sum of all weighted contact momentums

### Interpretation

- **Momentum > 5**: Accelerating -- the deal is gaining positive energy faster than before
- **Momentum < -5**: Decelerating -- the deal is losing energy or stalling
- **-5 to 5**: Stable -- no significant change in trajectory

## Deal Health Trend

The health trend provides a smoothed assessment of whether the deal is improving, declining, or stable, resistant to short-term noise.

### Calculation

**With sufficient data (5+ temperature readings):**

1. Take the most recent 30 temperature readings (or all if fewer than 30)
2. Calculate a **linear regression** of temperature over time (in days)
3. If the slope > 0.25 degrees/day: **Improving**
4. If the slope < -0.25 degrees/day: **Declining**
5. Otherwise, fall back to overall delta:
   - If delta across window > 5 degrees: **Improving**
   - If delta across window < -5 degrees: **Declining**
   - Otherwise: **Stable**

**With limited data (fewer than 5 temperature readings):**

1. Compare the first temperature reading to the current temperature
2. If delta > 5 degrees: **Improving**
3. If delta < -5 degrees: **Declining**
4. Otherwise: **Stable**

### Threshold Rationale

- The 0.25 degrees/day slope threshold translates to roughly 7.5 degrees over a 30-day month, which is meaningful enough to be actionable without triggering on noise.
- The 5-degree delta threshold ensures that only substantial shifts are flagged, preventing false signals from minor fluctuations.
