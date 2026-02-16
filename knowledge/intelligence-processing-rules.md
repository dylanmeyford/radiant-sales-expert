# Intelligence Processing Rules

Background context for why the activity-triage and activity-pipeline processes work the way they do. The processes themselves contain the orchestration logic — this file explains the reasoning behind it.

## Why Chronological Ordering Matters

Intelligence is cumulative. Each activity builds on the intelligence from prior activities — engagement scores stack, behavioral signals evolve, relationship stories grow. If activities are processed out of order, later intelligence is built on an incomplete foundation.

For example: if a contact's engagement score is +15 after processing 10 activities in order, but you process activity #7 out of sequence, the scores from activities #8-10 were calculated against a state that didn't include #7. The numbers will be wrong. Relationship stories will miss context. MEDDPICC entries may be duplicated or contradictory.

This is why the triage process treats first-time opportunities as "historical" — to force a full chronological build from scratch, guaranteeing a correct foundation.

## Why the 5-Minute Grace Period

Email delivery is not instant. An email sent at 2:00pm might arrive at 2:03pm and get synced at 2:04pm. If the last intelligence update was at 2:02pm (from a different activity), the email looks "historical" by timestamp alone even though it's effectively real-time.

The 5-minute grace period prevents false-positive historical classification for activities that are simply delayed in delivery.

## Why Batch Reprocessing Restarts

When a historical activity arrives while a batch is already running (Scenario B), the batch must restart rather than simply adding the new activity. This is because the batch has already processed some activities without this historical one in the sequence. Since intelligence is cumulative, every activity processed after the historical activity's date is now based on an incomplete state. Only a full restart from the beginning guarantees correctness.

## Engagement Score Bounds

Contact engagement scores are clamped to the range **-50 to +50**. This prevents runaway scores in either direction — a contact who sends 50 emails doesn't accumulate a score of +500. The bounds keep scores meaningful and comparable across contacts.

Formula: `new_score = clamp(current_score + impact_score, -50, +50)`

## Atomicity

All intelligence updates from a single activity processing run should be committed atomically. This prevents partial states where some contacts are updated but others aren't — which would make deal-level aggregations (temperature, momentum, MEDDPICC) inconsistent with their underlying contact intelligence.
