Core Early Game Structure (0–30 Minutes)

## 1. DESIGN PRINCIPLES

One new system at a time

Pressure increases gradually

Growth must compete with survival

Hunger must always matter

Player must always see the next goal

## 2. GAME START STATE
## Initial Conditions

Followers: 0

Faith: 0

Food: 0

Wood: 0

Stone: 0

Hunger: Hidden

Only visible button: Pray

## 3. PHASE 1 – FAITH GENERATION (Minute 0–5)
## Pray

Gives +1 Faith

No cost

No automation

Unlock Condition

At X Faith:

→ Unlock Preach

Goal: Teach basic resource loop.

## 4. PHASE 2 – FIRST FOLLOWERS
## First Preach

Costs Faith only

Converts 1–X followers (1d4)

Unlocks Hunger system

Hunger becomes visible at 100%

Hunger Rules (Initial)

Followers drain hunger per second

Hunger does NOT instantly kill growth

Low hunger reduces conversion effectiveness

Hunger must:

Be visible

Tick down clearly

Create tension within 60–90 seconds

## 5. PHASE 3 – RITUAL CIRCLE (Minute 8–12)
## Unlock Ritual Circle

Condition:

Reach X followers OR X faith total generated

Building Ritual Circle unlocks:

Gather Wood

Gather Stone

Gather Food (locked until shelter OR first preach lvl 2 depending on pacing)

Goal:
Introduce permanent infrastructure.

## 6. PHASE 4 – RESOURCE LAYER (Minute 12–18)
## Resource Gathering

Wood & Stone:

Manual click-based

Faith cost OR cooldown-based

Food:

Must be slightly inefficient early

Should barely offset hunger

Unlock Food Tab

On first food gathered:

Show food resource panel

Show food production breakdown

Goal:
Player sees survival layer forming.

## 7. PHASE 5 – SHELTER SYSTEM
## Build Shelter

Cost:

Wood + Stone

Effects:

Increase follower cap

Slight hunger efficiency bonus

Shelter creates first expansion milestone.

## 8. PREACH LEVEL 2 (Growth Escalation)

After Shelter:

Preach now:

Costs Faith + Food

Converts more followers (1d4)

Increased hunger drain risk

Now growth competes directly with survival.

This is the first meaningful pressure spike.

## 9. HUNGER SYSTEM REQUIREMENTS

Hunger must:

Drain per follower

Cap at 100%

Affect performance at thresholds

Threshold effects:

75%+: No penalty

50–75%: Slight faith gain reduction

25–50%: Conversion penalty

Below 10%: Followers may leave

0%: Severe instability

Hunger must feel dangerous by 10+ followers.

## 10. PLAYER LOOP BY MINUTE 20

The loop should now be:

Pray → Preach → Gather → Build → Feed → Expand → Stabilise

The player must juggle:

Faith

Hunger

Follower cap

Resource stock

Growth pacing

## 11. CLEAR NEXT GOAL SYSTEM

At all times, show:

Next Unlock:

This creates direction

## 12. KNOWN CURRENT ISSUES TO FIX

Hunger pressure not impactful enough

Resource rate display unclear

Linear progression too rigid

Player unclear what to prioritise

Systems mixed in codebase

## 13. NEXT DEVELOPMENT PRIORITIES

Add resource breakdown tooltips

Balance hunger drain vs food gain

## 14. FUTURE SYSTEM PLACEHOLDERS (Do Not Implement Yet)

Stability

Morality

External Villages

Doctrine tree

Ritual abilities

Events

These begin AFTER early loop is solid.

## 15. BALANCING TARGETS 

Example baseline:

Hunger drain per follower: 0.2/s

Food gain early: 0.15 per click OR 0.3/s with hunter

Faith gain: 1 per pray

Preach cost: 10 faith early, 10 faith + 5 food later

## 16. STRUCTURAL REFACTOR ROADMAP

Phase A:
Extract GameState

Phase B:
Create HungerSystem (begun)

Phase C:
Create ResourceSystem (begun)

Phase D:
Create FollowerSystem (begun)

Phase E:
Rewrite UI layer to only display state

No new features until Phase E complete.
