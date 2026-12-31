# Did the latest edit survive?

A drawing can open perfectly and still have the wrong radius. A saved game can load with an entire train route missing. These two manual checks help you catch an older file after a Windows app update, a Wine or Proton change, or a restore on Linux.

> **Engineering reference.** LibreCAD and OpenTTD have native Linux versions; on Linux, use those. We ran their Windows builds under Wine and Proton only as free, repeatable subjects for testing the check method. The results show how the check works. They are not a recommendation to run these applications under Wine and say nothing about other applications.

| Pick a check | What to look for | Our lab notes |
| --- | --- | --- |
| [**Measure a DXF drawing**](drawing-radius.md) | The radius changed from 10 to 12 mm. Did the centre or any of the four edges move? | [LibreCAD (engineering reference)](https://lingedox.com/lab/librecad) |
| [**Follow a saved route**](saved-game-route.md) | Can you find the last route you built, on the day you saved it? | [OpenTTD (engineering reference)](https://lingedox.com/lab/openttd) |

**Guides**

- [How to detect silent data loss after a Wine or Proton update](guides/detect-silent-data-loss-after-wine-proton-update.md)
- [How to go back to an earlier GE-Proton build without losing track of your save](guides/go-back-to-an-earlier-ge-proton-build.md)

## Start with two files

Open the [original DXF](examples/radius-10.dxf) and the [edited DXF](examples/radius-12.dxf) in a CAD viewer. Use **Download raw file** on each file page. Both drawings have the same outline. Measure the circle in each one. If you can tell which file is older without reading the filename, you have a useful check for your next restore.

These are synthetic examples prepared for this exercise. They contain no customer data. You only need your usual application.

## Try it on your setup

1. Keep the original safe. Work on disposable copies in a separate location.
2. Record your application version, Linux distribution and exact Wine or Proton build. Mark native builds separately.
3. Make one change, confirm it was saved and write down what must stay the same.
4. After the update or recovery, open the file from the location you would normally use.
5. Check an older copy too. If both copies pass, the check is inconclusive.

## Share your result

[**Report a check**](https://github.com/LinGeDox/lab-checks/issues/new?template=check-result.md) with the versions, the expected result and what you observed. A different outcome is especially useful. Issues are public. Keep personal information, customer files and private logs out of the report.

A result applies to the operation and setup you tested. These exercises do not certify an application.

[Plan a move to Linux](https://lingedox.com/switch-to-linux?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-checks) · [Read the lab reports](https://lingedox.com/lab) · [Contact LinGeDox](mailto:info@lingedox.com)

Text and example drawings are available under [CC BY 4.0](LICENSE).
