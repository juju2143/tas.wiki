Functions to put in your script. Some arguments has default values, you can omit them. Don't forget to include the library at the beginning:
```
from taslib import *
```
# Utilities

## debugMode(d)

* **d** _(boolean)_: Whether Debug Mode is enabled

Enables debug mode. Does not currently work.

## dprint(str)

* **str** _(string)_: A string.

Prints **str** if debug mode is enabled. Does not currently work.

## keyCodeFromString(keyString)

* **keyString** _(string)_: A character.
* **returns** _integer_

Converts **keyString** to the appropriate key code.

# Loading

## openAndWait(app, process, window)

* **app** _(string)_: Path of file to open
* **process** _(string)_: Name of process
* **window** _(string)_: Name of window

Opens **app** using OS calls, then waits for the window to show up.

# Mouse

## mEvent(type, posx, posy)

## mMove(posx, posy, delay=0)

## mDown(posx, posy, delay=0)

## mUp(posx, posy, delay=0)

## mClick(posx, posy, delay=0, reps=1)

## mHold(posx, posy, delay=0, reps=1)

## mCurPos()

## mClickHere(delay=0, reps=1)

## mDownHere(delay=0)

## mUpHere(delay=0)

# Keyboard

## kEvent(key, isDown)

## kDown(key, delay=0)

## kUp(key, delay=0)

## kPress(key, delay=0, reps=1)

## kHold(key, delay=0, reps=1)

## kType(keys, delay=0, delay2=0, reps=1)

## kHolds(keys, delay=0, reps=1)