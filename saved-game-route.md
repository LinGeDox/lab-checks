# Check: does the save hold my latest progress?

Lab report: [OpenTTD 15.3 on GE-Proton 11-17 and 11-19](https://lingedox.com/lab/openttd) · Lab tested, not product qualification.

> **Engineering reference.** LibreCAD and OpenTTD have native Linux versions; on Linux, use those. We ran their Windows builds under Wine and Proton only as free, repeatable subjects for testing the check method. The results show how the check works. They are not a recommendation to run these applications under Wine and say nothing about other applications.

## What you need

- A game or application that saves progress to a file (the lab used the Windows build of OpenTTD 15.3 under GE-Proton as a reference subject).
- A disposable save you can afford to lose.

## Steps

1. Record the game build, the Proton or Wine build and your distribution. Keep an untouched copy of the older save in a separate test folder.
2. Load the save. Make one change you can see later (lab: build one new train route). Note the in-game date.
3. Save to a new slot. Record the date at save time and the two stops on the new route. Close the game and confirm that this slot contains the change before testing recovery.
4. Do the change you want to test: switch to a newer Proton build, switch back, or restore the save from a backup.
5. Load the save you would actually continue from. Pause immediately and compare the date and route endpoints against your notes.

**Pass** when the latest route and saved date match and your check rejects the older control. If you cannot verify the date, record the check as incomplete.

## The "wrong file" control

Load the earlier copy from step 1. It may open without errors even though the new route is missing. Your check must notice this. In the lab, a readable archive held an older state and only the missing route exposed it.

## What the lab result does not say

The lab ran two update-and-rollback runs (GE-Proton 11-17 → 11-19 → 11-17) and preserved the latest route in both. It covers the observed sessions only. Wider runtime qualification and independent Windows verification remain open.

[Report your result](https://github.com/LinGeDox/lab-checks/issues/new?template=check-result.md) · [Back to both checks](README.md)
