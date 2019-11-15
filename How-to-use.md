### How to use the machine

* Once you turn the machine on, it enters `ready` mode, where you can use the knob
  to select the session you want to run. The eye-LEDs indicate which session is about
  to be select by blinking "dots" (`.`) and "dashes" (`-`):

  * `.` [Good morning 15m](#good-morning-15m)
  * `..` [Good night 15m](#good-night-15m)
  * `...` [Visuals 20m](#visuals-20m)
  * `-` [Meditation 35m](#meditation-35m)
  * `--` [Meditation (Mitch Altman) 19m](#meditation-mitch-altman-19m)
  * `[rapid blink]` [Brightness adjustment](#brightness adjustment)

* Push the button to start running the session (eye LEDs would blink and earphones would beep).
* Whenever you want to stop, just push the button to return to `ready` mode.
* Once the session ends (takes about 20 minutes), the machine would enter `sleep` mode
  (eye LEDs are off, saves battery [Note: it still wastes some power,
  so turn the machine off if you're not planning to use it soon]).
  Press the button to go back to `ready` mode.

### Sessions

The first 4 sessions are based on Proteus ones (data courtesy of the mindplace forum). The 5th session is Altman's original code (the one I forked this from), and the last one is simply a utility to adjust brightness.

_To be continued..._

#### Good morning 15m

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-good-morning-proteus-04.png)

#### Good night 15m
![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-good-night-proteus-43.png)

#### Visuals 20m
![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-visuals-proteus-22.png)

#### Meditation 35m
![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-meditation-proteus-10.png)

#### Meditation (Mitch Altman) 19m

_To do: explain frequency hoping (aka chunky) vs smooth transition (aka creamy).

[According to Mitch Altman](https://archive.md/leNZO#selection-1151.0-1151.493) it helps you meditate (from experience: it *does*). _Note that although Altman says "14 minutes", the code has mutated over the years, and currently the session is about 19 minutes long_.

In a comment in the [code](https://github.com/thedod/Arduino-Brain-Machine/blob/master/Arduino_Brain_Machine/Arduino_Brain_Machine.ino), Altman writes:

```
Table of values for meditation start with lots of Beta (awake / conscious)
add Alpha (dreamy / trancy to connect with subconscious Theta that'll be coming up)
reduce Beta (less conscious)
start adding Theta (more subconscious)
pulse in some Delta (creativity)
and then reverse the above to come up refreshed
```

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/arduino-brain-machine-session.png)

#### Brightness adjustment
_To be continued_