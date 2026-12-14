The "Loop" [macro](Macros) action repeats a list of actions while a set of conditions is met.

## Configuration

The Loop action contains its own condition and action sections, similar to a regular macro:
* **Conditions**: The loop continues as long as these conditions are true. They are checked before each iteration.
* **Actions**: The actions performed in each iteration.
* **Max iterations**: The maximum number of iterations. The loop stops once this limit is reached, even if the conditions are still true. This protects against loops that would never end.

The loop also stops if one of its actions fails or if the macro containing the Loop action is stopped.

The actions following the Loop action in the macro are only executed once the loop has finished.  
If the loop can take a long time, consider enabling "Run macro in parallel to other macros" in the [macro settings](Macros#run-macro-in-parallel-to-other-macros), so other macros are not blocked in the meantime.

## Macro properties

The number of completed iterations is available as the [macro property](Macro-properties#loop) "Iteration count" once the loop has finished.

## Example

To count down a [variable](Variables) "Countdown" from 10 to 0 and display it in a text source:
* Add a Variable condition to the loop checking if "Countdown" is greater than 0.
* Add actions to the loop to set the text of the text source to `${Countdown}`, wait for one second, and decrement "Countdown".
* Set "Max iterations" to a value larger than 10.
