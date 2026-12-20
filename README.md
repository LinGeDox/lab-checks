# LinGeDox lab checks

Plain-language checks you can repeat on your own machine. Each one answers a single question: **after an update or a recovery, is my latest work still in the file?**

An application that starts is not proof. A file that opens is not proof either: it may be an older copy. Each check therefore changes one measurable thing, records what must stay the same, and looks for that exact change afterwards.

| Check                                   | Question                               | Based on                                                    |
| --------------------------------------- | -------------------------------------- | ----------------------------------------------------------- |
| [drawing-radius](drawing-radius.md)     | Did the drawing keep my last edit?     | [LibreCAD under Wine](https://lingedox.com/lab/librecad)    |
| [saved-game-route](saved-game-route.md) | Does the save hold my latest progress? | [OpenTTD under GE-Proton](https://lingedox.com/lab/openttd) |

## Rules for every check

1. Work on a disposable copy. Never use customer files or the only copy of your work.
2. Write down the application build, the runtime (Wine or Proton build) and your distribution before you start.
3. Change one thing you can measure. Write down what must stay the same.
4. After the update, rollback or restore, open the copy and measure again.
5. A check that cannot tell a right file from a wrong one proves nothing. Run the "wrong file" control once.

## Report a result

Open an issue with: application build, runtime, operating system, the step where your result first differed, and what you measured. Do not attach private files; describe the change instead.

## Scope

These checks describe the method behind specific lab reports. A passing check covers your configuration and the operation you tested. It is not product qualification and does not certify an application.

The lab reports and the full method are at [lingedox.com/lab](https://lingedox.com/lab).

## Licence

Text is published under [CC BY 4.0](LICENSE). Questions: info@lingedox.com.
