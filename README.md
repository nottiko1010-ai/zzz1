# ZZZ agent wheel

A spinning decision wheel of adult female agents from *Zenless Zone Zero*. Type your name, spin the wheel, and see which agent you got. Then compare picks with your friends on the "Who got who" board.

**Play it here: [nottiko1010-ai.github.io/zzz1](https://nottiko1010-ai.github.io/zzz1/)**

![The ZZZ agent wheel: a colorful prize wheel with agent names around it and a pink Spin button in the middle](thumb.png)

## How it works

1. Type your name and press **Spin**, or tap the pink button in the middle of the wheel.
2. The wheel ticks as it slows down, then lands on an agent with a burst of sparks.
3. Your pick appears with the agent's element, role and rank.
4. Your spin goes on the **Who got who** board for everyone to see. If someone re-spins to get their favorite, the board shows "rerolled 2×" next to their name.

Other things you can do:

- **Copy result** puts your result on the clipboard so you can paste it into a group chat, for example "Kai got Hoshimi Miyabi on the ZZZ agent wheel!"
- **Sound** turns the ticking sound on or off.
- The owner of the page also gets **Edit wheel**, to add or remove names, and **Clear board**, to start a fresh round.

Every spin is random, and each agent has the same chance of coming up.

## Who's on the wheel

The wheel starts with 22 agents, all adults:

Miyabi, Jane Doe, Nicole, Evelyn, Yanagi, Caesar, Astra Yao, Soldier 11, Grace, Yidhari, Zhu Yuan, Rina, Pulchra, Sunbringer, Yixuan, Promeia, Trigger, Orphie & Magus, Velina, Kafka, Sigrid and Robin.

Characters who are kids, look like kids, or are students are left out on purpose. So are a few whose age couldn't be confirmed. Who counts as an adult was decided from the game's own character data, which marks each character's body type, along with who is clearly a grown-up in the story. The character list comes from [EnkaNetwork's community game data](https://github.com/EnkaNetwork/API-docs/blob/master/store/zzz/avatars.json), checked in December 2026.

## Where to play

The whole wheel is one file, `index.html`, and it runs in three places:

- **The website**, at [nottiko1010-ai.github.io/zzz1](https://nottiko1010-ai.github.io/zzz1/), is hosted free by GitHub Pages from this repository. Anyone can open it with no account. Spinning and **Copy result** work there, but the **Who got who** board doesn't.
- **On claude.ai**, the wheel is a Claude artifact. That's where the shared **Who got who** board and the wheel editor work, because they save to the artifact's built-in database. Everyone can spin, but a spin only saves to the board if the person can write to the page. The owner always can, and so can friends invited by email with edit access. Everyone else can use **Copy result** to share their pick.
- **On your own computer**, open `index.html` in any web browser. Like the website, it spins and copies results but has no board.

Changes pushed to the `main` branch show up on the website a minute or two later.

## Also here: ZZZ smash or pass

`smash/index.html` is a second game. First you add character photos and give each one a name. Then each player types their name and swipes right to smash or left to pass, using the buttons or the arrow keys if they prefer. The results page ranks the characters by how often they got smashed and shows who picked what.

- **On claude.ai**, the deck and everyone's picks are shared. The owner and Editors add the photos. A player's picks save if they can write to the page. Everyone else can still play, but their picks only show on their own device.
- **On the website**, at [nottiko1010-ai.github.io/zzz1/smash](https://nottiko1010-ai.github.io/zzz1/smash/), it works on one device. Photos you add stay on that device until you close the page, so pass the phone around.

Grown-up characters only, and no photos of real people.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The wheel page, with all of its code and styles in one file |
| `thumb.png` | The 1200×630 preview picture that shows when the link is shared |
| `smash/index.html` | The smash or pass game, also in one file |
| `smash/thumb.png` | The game's 1200×630 preview picture |

## Credits

This is a fan-made project for fun. It is not affiliated with or endorsed by HoYoverse. *Zenless Zone Zero* and its character names belong to their owners. No official game art is used: the wheel, colors and preview picture were all made for this project.
