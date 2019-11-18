### How to use the machine

* Once you [turn the machine on](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/brain-machine-power-switch.jpg), it enters `ready` mode, where you can use [the knob](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/brain-machine.jpg)
  to select the session you want to run. The eye-LEDs indicate which session is about
  to be select by blinking "dots" (`.`) and "dashes" (`-`):

  * `.` [Good morning (15m)](#good-morning-15m)
  * `..` [Good night (15m)](#good-night-15m)
  * `...` [Visualization (20m)](#visualization-20m)
  * `-` ["Creamy" Meditation (35m)](#creamy-meditation-35m)
  * `--` ["Chunky" Meditation (19m)](#chunky-meditation-19m)
  * `[rapid blink]` [Brightness adjustment](#brightness-adjustment)

* Push [the button](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/brain-machine.jpg) to start running the session (eye LEDs would blink and earphones would beep).
* Whenever you want to stop, just push the button to return to `ready` mode.
* Once the session ends (takes about 20 minutes), the machine would enter `sleep` mode
  (eye LEDs are off, saves battery [Note: it still wastes some power,
  so turn the machine off if you're not planning to use it soon]).
  Press the button to go back to `ready` mode.

### Session descriptions and charts

* The first four sessions are based on [Mindplace](https://mindplace.com/) [Proteus](http://mindplacesupport.com/proteus/) sessions ([data](https://github.com/thedod/Arduino-Brain-Machine/blob/master/ProteusStandardSessionDescriptions.pdf) courtesy of [the mindplace forum](http://mindplacesupport.com/forum/showthread.php?644-Procyon-sessions-description&p=6053#post6053)).

* The descriptions for each were copy/pasted from the original document, but the session charts were reconstructed from the actual data in the code.

* The 5th session is Altman's original code (the one I forked this from).

* The 6th "session" is a utility to adjust LED brightness.

#### Good morning (15m)
##### Based on Proteus P04: 15 min Power Pause

> This is a slightly more stimulating version of session 03. It will help clear
> your mind of all thoughts for a few minutes and increase your mental
> clarity. You can choose to use fast-paced music instead of the internal
> sounds.

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-good-morning-proteus-04.png)

#### Good night (15m)
##### Based on Proteus P43: MindLab Sleep 15

> Use these sessions to fall asleep. They do not “rise” at the end to wake you up so use them when you want to fall asleep and stay asleep.

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-good-night-proteus-43.png)

#### Visualization (20m)
##### Based on Proteus P22: Visualization

> Use this when you feel tired and want a session that moves through a series of frequencies for stimulation and visualization. If you are a visual person, you will see all kinds of kaleidoscopic imagery. The session is quite enjoyable with very pleasant after-effects.

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-visuals-proteus-22.png)

#### "Creamy" Meditation (35m)
##### Based on Proteus P10: Regeneration

> This session is long enough to allow you to reach a state of very deep relaxation and focused concentration. Some people feel this session seems much shorter then 35 minutes. A session like this has to be used on a regular basis over a period of several weeks to help you learn to properly let go and allow yourself to become deeply relaxed. This is also a good session to use with relaxation or self-help tapes.

This session is called _"creamy"_ because [like all Proteus sessions] there are smooth transitions between frequencies (as opposed to the _"chunky"_ alternative &mdash; see below).

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/session-meditation-proteus-10.png)

#### "Chunky" Meditation (19m)

based on Altman's original code (the one I forked this from).

Unlike the Proteus sessions, where there are smooth transitions between frequencies (aka the _"creamy"_ method), Altman's code entrains the brain with a series of [frequency hops](https://archive.md/leNZO#selection-1151.0-1151.493) (aka the _"chunky"_ method). Although the code and data representation are completely different, it was important to keep this program as an option not only because it's a different kind of experience, but also because there may be merit to this method, as was explained to me [here](http://mindplacesupport.com/forum/showthread.php?3216-Intro-entrainment-programming-sequencing-questions&p=17556#post17556):

> There exists a variety of approaches to audio visual stimulation; hopping back and forth between frequencies has been thought to improve EEG flexibility; the ADHD studies Dr. Russell etc. ran in the 90s used prototypes we built that included an EEG lead, measured the EEG in the range 13-22 Hz, and every 30 seconds would alternate stimulation at either 1 hz above or 1 hz below the "dominant" FFT bin (analyzed in 1 Hz bands). In effect, the light frequency moved around a lot, and the test kids had a verbal IQ increase on average of 10 points by the 40th session. 

![Session chart](https://raw.githubusercontent.com/thedod/Arduino-Brain-Machine/master/arduino-brain-machine-session.png)

#### Brightness adjustment

In this mode, the eye-LEDs are constantly on, and you can use the knob to set the brightness.
Note that once you click the button and go back to session selection, the selected session (indicated by the eye-LEDs blinking dot or dash patterns) will be arbitrary (depending on the knob's position).