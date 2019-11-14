### How to use the machine

* Once you turn the machine on, it enters `ready` mode (both eye LEDs are on).
* Push the button to start running the session (eye LEDs would blink and earphones would beep).
* Whenever you want to stop, just push the button to return to `ready` mode.
* Once the session ends (takes about 20 minutes), the machine would enter `sleep` mode
  (eye LEDs are off, saves battery [Note: it still wastes some power,
  so turn the machine off if you're not planning to use it soon]).
  Press the button to go back to `ready` mode.

#### So what does it do?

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

Here's the [Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/arduino-brain-machine-session.png):

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/arduino-brain-machine-session.png)