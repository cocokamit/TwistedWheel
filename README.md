# Twisted Wheel

A prank name picker. On screen it calls itself **Lucky Spin** and looks like an ordinary wheel: paste in names, press **SPIN**, get a winner.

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

### The gags (60, plus Golden Spin)

**The arrow misbehaves:** Changed Its Mind (eeny-meeny around the rim), Role Reversal (the wheel refuses, the arrow spins instead), It Points at You, Two Arrows (they fight; the loser falls off), Pointer on Strike

**The wheel breaks:** Off the Axle (rolls off-screen and back), Kaboom (explodes and reassembles in a new order), Cracked (splits in half, the arrow falls in), Flat Tire (you have to pump it back up), Wrong Axis, Upside Down, Gravity Failure, Not Responding, Too Close

**Fake-outs:** Psych!, Still Moving, Bounce Back, Respectfully No, Autocorrect, Who's Kevin?, Moonwalk, Photo Finish, Time Traveler, Identity Theft, Evil Twin, Name Tax, Mirror Universe, Reverse Card, Self-Nomination, Everybody Wins, Existential Crisis

**Hidden names:** Letter by Letter, Envelope-ception, Shell Game, Fortune Cookie, On Hold, Software Update, The Wheel Is Typing...

**Questions and games:** Pop Quiz, 50 Questions (it gives up after 4), Spelling Bee, Rock Paper Scissors, Prove You're Human, Ask the Audience, Objection!, Hot Potato, Coin Toss, 50/50 Lifeline

**Everything else:** Out of Breath, Hold Please, Speedrun Any%, Movie Trailer, Excessive Drumroll, Karaoke Night, Slow Motion, Won't Stop, Bribery Scandal, Pizza Time, Power Outage, Abducted

Your answers to questions change the jokes, not the winner. The exception is **Objection!**: rule "Sustained" and the objector takes the win.

When a gag ends with an absurd result ("The Wheel", "Nobody", "Kevin", a mirrored name), the card still says which name the arrow actually landed on.

### For testing

Open the console and run `__twistedWheel.spin('flat')` to force a gag. `__twistedWheel.twists` lists the ids. Add `+creep`, `+slide` or `+bounce` to force a second surprise after the result, for example `__twistedWheel.spin('psych+slide')`.

</details>
