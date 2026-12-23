# 🏆 DINNER JUDGER 🏆

**Enterprise-grade, peer-to-peer, distributed gravy assessment.**

Five judges. Thirteen dishes. Marks out of seven, because ten was too many and five was too kind.
One leaderboard, which should not be viewed by anyone holding a full plate.

👉 **[Judge a dinner](https://canoemoose.github.io/dinner-judger/)** 👈

---

## Why?

For centuries, families have told the cook that everything was "lovely".
This was a data quality problem. We have solved it, and nobody is speaking to each other.

## Features

- 🥔 **A calm, tasteful scorecard**, to lull you into a false sense of security
- 🚨 **A leaderboard**, which is neither of those things
- 🔥 The leading dish is on fire
- 🥄 The losing dish gets a wooden spoon and some flies
- 🌀 Dishes barrel-roll up the table and stagger back down it
- 📰 Breaking news. All of it is about parsnips
- 😈 A **Judges' League of Shame**, naming your harshest critic in front of their own family
- 🚜 A tractor
- 🛑 A button marked **Make it stop**

## Frequently disputed questions

**Why can't I give dessert less than 5?**
The dessert is excellent. This has been independently verified. Your 4 has been noted and the chef has been informed.

**Is that a bug?**
It is the only part of the system with a formal specification.

**What if I rename "Dessert" to "Brussels sprouts"?**
Then the sprouts are excellent. The rule follows the thirteenth row, not the pudding. Use this power wisely.

**Can I score as somebody else?**
Yes. Security is provided by everyone being in the same room and able to throw things.

**My laptop fan has come on.**
Press **Effects: full** to reduce them. The page also does this by itself when it notices it is suffering.

**My MacBook Air doesn't have a fan.**
We know. We found out.

## How to run a dinner

1. Open the page on whatever is showing the leaderboard. **Do this first**: that device becomes the hub, so it should be one that stays awake.
2. Press **Invite judges**, and share the link or let people scan the code.
3. Each judge picks a name and starts being unreasonable.
4. Serve dessert. Observe the scores. Act surprised.

Practise with **Rehearse with fake scores**, which saves nothing and hurts nobody.

## Architecture

```
   👩‍⚖️ phone ───┐
   👨‍⚖️ phone ───┤
   🧑‍⚖️ phone ───┼──► 📺 the hub (a laptop near the gravy)
   👵 phone ───┤
   🧒 phone ───┘
```

There is no database. There is no backend. There is only trust, and WebRTC.

- Devices find each other through the free public [PeerJS](https://peerjs.com) broker, then talk directly. The scores don't go through the broker.
- Every device keeps a full copy of the scores in its own browser. If the hub is dropped in the trifle, another device takes over.
- When two scores disagree, the newest one wins. This is also how arguments work.

### Known limitations

- Some mobile and guest Wi-Fi networks block direct connections. Your scores wait safely on your phone, seething.
- Anyone with the room link can score, rename dishes, or clear everything. Choose your guests accordingly.
- "Newest wins" believes your phone's clock. Time travellers have an unfair advantage.

### Knobs

| Add to the address | What it does |
| --- | --- |
| `?room=gravy1` | Joins a room by name (4 to 12 letters and numbers) |
| `&fx=lite` | Fewer effects, for screens or people under strain |
| `&fx=full` | All the effects, always, no matter who begs |
| `&broker=host:port` | Uses your own PeerServer, if dinner has compliance requirements |

## Installation

It is an HTML file. Put it somewhere. You have installed it.

For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` → `/ (root)`**.

## Contributing

Bring a side dish.

## Acknowledgements

- [PeerJS](https://github.com/peers/peerjs), for connecting people who are already sitting at the same table
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), for the squares
- The cook, who deserved better than this
