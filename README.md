# ZZZ agent wheel

A spinning decision wheel of adult female agents from *Zenless Zone Zero*. Type your name, spin the wheel, and see which agent you got. Then compare picks with your friends on the "Who got who" board.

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

## Running it

The whole wheel is one file, `index.html`. Open it in any web browser and you can spin and copy results right away.

The shared **Who got who** board and the wheel editor need the page to be hosted as a Claude artifact on claude.ai, because they save to the artifact's built-in database. Opened anywhere else, the page still works, and the board shows a note saying it isn't available there.

On claude.ai, everyone can spin. A spin is only saved to the board if the person has permission to write to the page: the owner always does, and so do friends invited by email with edit access. Everyone else can use **Copy result** to share their pick.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The wheel page, with all of its code and styles in one file |
| `thumb.png` | The 1200×630 preview picture that shows when the link is shared |

## Credits

This is a fan-made project for fun. It is not affiliated with or endorsed by HoYoverse. *Zenless Zone Zero* and its character names belong to their owners. No official game art is used: the wheel, colors and preview picture were all made for this project.
