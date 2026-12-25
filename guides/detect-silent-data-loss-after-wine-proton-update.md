# How to detect silent data loss after a Wine or Proton update

The worst failure after a runtime update is not a crash. It is a file that opens without a single error and is one revision behind. You keep working on it, save over the newer copy somewhere else, and only notice days later.

This guide shows how to catch that with two short checks. It uses the measurements from our LibreCAD and OpenTTD lab runs and the example files in this repository.

## Why the loss is silent

A Windows program under Wine or Proton stores its files inside a prefix, a folder that holds the Windows side of your setup. Updates touch that folder in several ways:

- Wine upgrades the prefix the first time you start it on a new version.
- A launcher can switch you to a different prefix or runtime build after an update.
- A restore from backup can bring back an older prefix, or an older copy of the file next to the current one.

In every case the program starts and the file opens. Nothing tells you which revision you are looking at. The only reliable signal is the content: a change you made and can measure.

## The check in four steps

1. **Record the setup.** Application build, Linux distribution, and the exact Wine or Proton build (`wine --version` for Wine; the build name in your launcher for Proton or GE-Proton).
2. **Make one measurable change** on a disposable copy, save it, and write down what must stay the same.
3. **Do the update, rollback or restore** you want to test. Keep a copy of the prefix from before the update, so you can go back.
4. **Measure again, and run a control.** Open the file from the place you would actually use. Then open an older copy: it must fail the same check. If both copies pass, the check cannot tell them apart and proves nothing.

Step-by-step versions with example files: [drawing check](../drawing-radius.md) (two synthetic DXF files) and [saved-game check](../saved-game-route.md).

## What we measured

> **Engineering reference.** LibreCAD and OpenTTD have native Linux versions; on Linux, use those. We ran their Windows builds under Wine and Proton only as free, repeatable subjects for testing the check method. The results show how the check works. They are not a recommendation to run these applications under Wine and say nothing about other applications.

### A CAD drawing under Wine

[LibreCAD 2.2.1.6, Windows build, Wine 11.0](https://lingedox.com/lab/librecad?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-silent-loss). We changed one radius from 10 mm to 12 mm, then moved the drawing from WineHQ 11.0 to a Wine 11.0 Vanilla build and back.

- The radius read 12 mm after recovery. The centre (50, 25) and the four edges stayed the same.
- The restored and visible copies matched the last edit byte for byte.
- A separate control caught a deliberate 0.002 mm shift, a lost edge and a wrong layer.
- Four of seven cycles completed. The other three stopped because of incomplete observation or an editor exit failure. A crash of the display server while the application closed kept that release on hold.

### A saved game under GE-Proton

[OpenTTD 15.3, GE-Proton 11-17 → 11-19 → 11-17](https://lingedox.com/lab/openttd?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-silent-loss), in two separate runs.

- The game day advanced 712261 → 712268 → 712275 and the latest train route was preserved.
- Before the rollback, the check flagged an outdated visible save.
- In a separate fault test, a readable archive contained an older state. Only comparing the latest route exposed the missing progress.

The pattern is the same in both: **the older file was readable.** The check worked because it looked for a specific change, not for an error message.

## Limits

These results cover the listed builds and operations on disposable lab copies. They are not product qualification and do not certify any application or runtime version. Independent provenance of the Windows reference, offline observation, storage durability after remount, save timing and a hardware matrix remain open; the lab reports list them in full.

## If your result differs

Stop editing in the updated setup, restore your prefix copy and repeat the check on the old version. If the old version passes and the new one fails, the update changed the outcome. [Share the result](https://github.com/LinGeDox/lab-checks/issues/new?template=check-result.md) with both versions, the application build and the first step that differed. A failure on your machine is as useful to us as a pass. Keep customer files and personal details out of public issues.

---

Planning a move and worried about a specific application? [Check your apps in the browser](https://lingedox.com/switch-to-linux?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-silent-loss) · [All lab reports](https://lingedox.com/lab?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-silent-loss)

Text under [CC BY 4.0](../LICENSE).
