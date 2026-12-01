# Twisted Wheel

A 3D name-picker wheel that refuses to behave. Paste in some names, hit **SPIN**, and brace for plot twists: bribery scandals, a pointer that goes on strike, an evil twin, a UFO abduction, and a wheel with an existential crisis.

## Run it

It's one file. Open `index.html` in a browser, or serve the folder:

```sh
npx serve .        # or: python3 -m http.server
```

Three.js (r160) loads from jsDelivr and the fonts load from Google Fonts. Sound effects are synthesized with the Web Audio API, so there are no asset files.

## How it works

- Every spin starts with a fair, crypto-random draw (`crypto.getRandomValues`).
- Depending on the **chaos level**, the wheel may then hijack the spin with a plot twist:

| Chaos     | Twist odds | What can happen |
|-----------|-----------:|-----------------|
| Honest    | 0%  | Nothing. Use this when the decision actually matters. |
| Mild      | 35% | Gentle drama. The winner is always a real person. |
| Spicy     | 60% | Bribes, hidden names, quizzes, hot potato, karaoke, courtroom objections, pizza. |
| Unhinged  | 90% | Aliens, gravity failures, strangers named Kevin, the wheel wins, nobody wins. |

A 1-in-70 **Golden Spin** can show up at any chaos level above Honest.

Twists are drawn from a shuffled bag, so you see all of them before any repeats.

### The twists

51 in total, plus the rare Golden Spin. There are also about 300 joke lines: wheel commentary, winner quips, idle chatter, quiz questions, horoscopes, fortunes and more.

**Mild:** Psych!, Out of Breath, Hold Please, Speedrun Any%, Respectfully No, Movie Trailer, Excessive Drumroll, Pop Quiz, 50 Questions, Letter by Letter, Autocorrect, The Wheel Is Typing..., Software Update, Horoscope, Fortune Cookie, Coin Toss

**Spicy:** Moonwalk, Bribery Scandal, Identity Theft, Pointer on Strike, Terms & Conditions, Prove You're Human, Sponsored Content, Evil Twin, Photo Finish, Time Traveler, The Sequel, Won't Stop, Pizza Time, On Hold, Name Tax, Shell Game, Envelope-ception, Spelling Bee, Rock Paper Scissors, Hot Potato, Power Outage, 50/50 Lifeline, Slow Motion, Karaoke Night, Objection!, Ask the Audience, Breaking News

**Unhinged:** Self-Nomination, Abducted, Gravity Failure, Everybody Wins, Existential Crisis, Reverse Card, Who's Kevin?, Mirror Universe

Some twists hide the names on the wheel (Letter by Letter, Envelope-ception, Shell Game, On Hold, Software Update, The Wheel Is Typing..., Fortune Cookie) so you can't read the winner off the pointer before the reveal. Some ask you something first: an easy pop quiz, 50 questions (it gives up after 4), a spelling test, or Rock Paper Scissors against the wheel. Your answers change the jokes, not the winner. The one exception is **Objection!**: if you rule "Sustained", the objector takes the win.

When a twist ends with an absurd result ("The Wheel", "Nobody", "Everyone!", "Kevin", a mirrored name), the card still tells you which name the pointer actually landed on.

### Other things to try

- Click the wheel's face. It does not like that.
- Leave it idle and it starts talking.
- Turn on **Remove the winner after each pick** to work through a list.
- Want a specific twist? Open the console and run `__twistedWheel.spin('ufo')`. `__twistedWheel.twists` lists the ids.

Names, chaos level and toggles are saved in `localStorage`.
