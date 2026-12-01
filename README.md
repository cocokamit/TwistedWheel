# Twisted Wheel

A prank name picker. On screen it calls itself **Lucky Spin** and looks like an ordinary wheel: paste in up to 100 names, press **SPIN**, get a winner.

It never just picks a winner.

## Run it

It's one file. Open `index.html` in a browser, or serve the folder:

```sh
npx serve .        # or: python3 -m http.server
```

Three.js (r160) loads from jsDelivr and the fonts load from Google Fonts. Sound effects are synthesized with the Web Audio API, so there are no asset files.

To host it on GitHub Pages: **Settings → Pages → Deploy from a branch**, pick the branch and `/ (root)`.

## Spoilers

Don't open this if you're about to be the victim.

<details>
<summary>What actually happens</summary>

- Every spin starts with a fair, crypto-random draw (`crypto.getRandomValues`). Then the wheel turns it into a gag. Every spin, no exceptions.
- The wheel's hub looks plain until the first gag. Then it opens its eyes, starts talking, and never stops.
- Gags come from a shuffled bag, so you see all of them before any repeats.
- After a gag finishes, there's a 28% chance the result card isn't final either: the wheel creeps onto the next name, bounces back, or the arrow wanders off.
- A 1-in-70 **Golden Spin** can show up at any time.

### The gags (50, plus Golden Spin)

**Big animated ones (25):** Out of Breath (it heaves, sweats, and face-plants), Victory Lap (crowns itself and runs laps around the stage), Money Rain, Earthquake (light bulbs fall off), Liftoff (spins into orbit and crash-lands), Black Hole, Size Issues (huge, then tiny), Catch Me (it runs away; click it to catch it), Disco Fever, Hypnosis, Stadium Wave, Off the Axle, Kaboom, Cracked, Flat Tire, Wrong Axis, Upside Down, Two Arrows, Role Reversal, It Points at You, Too Close, Gravity Failure, Abducted, Pizza Time, Hot Potato

**The arrow misbehaves:** Changed Its Mind, Pointer on Strike (plus Two Arrows, Role Reversal, It Points at You above)

**Fake-outs:** Psych!, Still Moving, Bounce Back, Who's Kevin?, Moonwalk, Photo Finish, Time Traveler, Identity Theft, Mirror Universe, Not Responding

**Hidden names:** Letter by Letter, Envelope-ception, Shell Game, The Wheel Is Typing...

**Questions and games:** Pop Quiz, 50 Questions (it gives up after 4), Objection!, 50/50 Lifeline

**Everything else:** Movie Trailer, Karaoke Night, Slow Motion, Won't Stop, Power Outage

Your answers to questions change the jokes, not the winner. The exception is **Objection!**: rule "Sustained" and the objector takes the win.

When a gag ends with an absurd result ("The Wheel", "Kevin", a mirrored name), the card still says which name the arrow actually landed on.

### For testing

Open the console and run `__twistedWheel.spin('flat')` to force a gag. `__twistedWheel.twists` lists the ids. Add `+creep`, `+slide` or `+bounce` to force a second surprise after the result, for example `__twistedWheel.spin('psych+slide')`.

</details>
