# Did the drawing keep the last edit?

Use a spare DXF drawing to check whether a restore or a runtime change brought back the right revision. In the example, the only intentional change is the circle radius.

## Get the example drawings

| File | Radius | Role |
| --- | --- | --- |
| [radius-10.dxf](examples/radius-10.dxf) | 10 mm | Original and older control |
| [radius-12.dxf](examples/radius-12.dxf) | 12 mm | Expected geometry after editing |

Choose **Download raw file** on each file page. These are new, synthetic DXF examples. The coordinates are unitless. Interpret one drawing unit as one millimetre. Both rectangles have corners at (0, 0), (100, 0), (100, 50) and (0, 50). The circle centre is (50, 25).

## Run the check

1. Record your CAD application build, operating system and runtime version. Keep both reference files untouched.
2. Open a copy of the original. Measure the radius, centre and four edges.
3. Change only the radius to **12 mm**. Save under a new name, close the editor and reopen the saved copy. Verify the edit before proceeding.
4. In a disposable environment, perform the update, rollback or restore you want to test. For a restore, use a backup made after the edit.
5. Open the recovered file from the destination you would actually use. Measure it again. Record whether the editor closes normally.
6. Repeat the measurement on the older original. This control must fail the 12 mm test.

**Pass** when the recovered radius is 12 mm, the centre and all four edges are unchanged, the editor exits normally and the older copy is rejected. Record any missing observations or abnormal exit as incomplete. Record a wrong dimension or missing edge as a mismatch. A simple reopen without step 4 only checks the save.

## What we observed

> **Engineering reference.** LibreCAD and OpenTTD have native Linux versions; on Linux, use those. We ran their Windows builds under Wine and Proton only as free, repeatable subjects for testing the check method. The results show how the check works. They are not a recommendation to run these applications under Wine and say nothing about other applications.

In the [LibreCAD 2.2.1.6 lab report](https://lingedox.com/lab/librecad), the Windows build ran under Wine 11.0. Four of seven cycles completed. The others stopped because of incomplete observation or an exit failure. A separate control caught a deliberate 0.002 mm shift, a missing edge and a wrong layer. That shift was a test input, not a manufacturing tolerance.

[Report your measurement](https://github.com/LinGeDox/lab-checks/issues/new?template=check-result.md) · [Back to both checks](README.md)
