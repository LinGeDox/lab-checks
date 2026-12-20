# Check: does the save hold my latest progress?

Lab report: [OpenTTD 15.3 on GE-Proton 11-17 and 11-19](https://lingedox.com/lab/openttd) · Lab tested, not product qualification.

## What you need

- A game or application that saves progress to a file (the lab used OpenTTD 15.3 under GE-Proton).
- A disposable save you can afford to lose.

## Steps

1. Record the game build, the Proton or Wine build and your distribution.
2. Load the save. Make one change you can see later (lab: build one new train route). Note the in-game date.
3. Save, then close the game.
4. Do the change you want to test: switch to a newer Proton build, switch back, or restore the save from a backup.
5. Load the save you would actually continue from. Check that the in-game date and your new route are there.

**Pass:** the latest change is present. A save that merely loads is not enough.

## The "wrong file" control

Keep an older save from before step 2 and load it once. It will open without errors, but the route will be missing. Your check must notice this. In the lab, a readable archive held an older state and only the missing route exposed it.

## What the lab result does not say

The lab ran two update-and-rollback runs (GE-Proton 11-17 → 11-19 → 11-17) and preserved the latest route in both. It covers the observed sessions only. Wider runtime qualification and independent Windows verification remain open.
