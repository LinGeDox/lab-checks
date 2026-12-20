# Check: did the drawing keep my last edit?

Lab report: [LibreCAD 2.2.1.6 on Wine 11.0](https://lingedox.com/lab/librecad) · Lab tested, not product qualification.

## What you need

- A CAD application you use (the lab used the Windows build of LibreCAD 2.2.1.6 under Wine 11.0).
- A disposable DXF drawing with one circle or arc and a few straight edges.

## Steps

1. Record the application build, the Wine or Proton build and your distribution.
2. Open the drawing. Note the circle's radius, its centre and the coordinates of four edges. In the lab: radius 10 mm, centre (50, 25).
3. Change only the radius (lab: 10 mm → 12 mm). Save.
4. Do the change you want to test: update the runtime, roll it back, or restore the drawing from your backup.
5. Reopen the copy you would actually work from. Measure the radius, the centre and the four edges again.

**Pass:** the radius shows your last edit and everything you wrote down in step 2 is unchanged.

## The "wrong file" control

Make a second copy and move one edge by a tiny amount, or open an older copy instead. Run step 5 on it. Your check must flag the difference. In the lab, the comparison caught a 0.002 mm shift, a lost edge and a wrong layer.

## What the lab result does not say

Four of seven lab cycles completed; the others stopped with incomplete observation or an editor exit failure. The result applies to the tested Windows build under Wine. It does not assess the native Linux build or other CAD packages. See the report for the open items.
