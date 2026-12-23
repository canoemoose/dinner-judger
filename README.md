# 🏆 DINNER JUDGER 🏆

**Enterprise-grade, peer-to-peer, distributed gravy assessment.**

Up to sixteen judges. Two rounds. Twenty dishes in each. Mains are marked out of seven, because ten was too many and five was too kind.
Dessert is marked out of ten, because dessert is excellent. One leaderboard, which should not be viewed by anyone holding a full plate.

👉 **[Judge a dinner](https://canoemoose.github.io/dinner-judger/)** 👈

---

## Why?

For centuries, families have told the cook that everything was "lovely".
This was a data quality problem. We have solved it, and nobody is speaking to each other.

## Features

- 🍮 **Two rounds**, Main and Dessert, each with its own winner, wooden spoon and grudges
- 🥁 **Reveal winner**, for a drumroll the parsnips did not earn, and a cracker joke nobody asked for
- 🙅 **Didn't have it**, so the nut roast is judged only by those brave enough to try it
- 🥔 **A calm, tasteful scorecard**, which nobody will ever see unless they press **Make it boring**
- 🥬 **Sprouty**, an assistant nobody can switch off
- 🥧 **A mince pie consent banner**, for legal reasons
- 👨‍🍳 **Live chef mood monitoring**, so you know exactly what your 3 has done
- 🚨 **A leaderboard**, which is neither of those things
- 🔥 The leading dish is on fire
- 🥄 The losing dish gets a wooden spoon, a fly and a lump of coal
- 🌀 Dishes barrel-roll up the table and stagger back down it
- 📰 Breaking news. All of it is about parsnips
- 😈 A **Judges' League of Shame**, putting your harshest critic on the naughty list in front of their own family
- 🎶 Jingle Bells, played by what sounds like a smoke alarm
- 🚜 A tractor. It is towing Santa. The reindeer are in talks
- 🛑 A button marked **Make it stop**

## Frequently disputed questions

**Why can't I give dessert less than 5?**
The dessert is excellent. This has been independently verified. Your 4 has been noted and the chef has been informed.

**Is that a bug?**
It is the only part of the system with a formal specification.

**Can I turn that off by renaming the round?**
No. The rule follows the second round, not the pudding. Rename it "Brussels sprouts" and the sprouts are excellent. Use this power wisely.

**Why isn't my dish on the podium? It has a perfect average.**
Dishes are ranked by average, and need at least three scores to win or lose. One doting grandparent is not a sample size.

**Can I score as somebody else?**
Yes. Security is provided by everyone being in the same room and able to throw things.

**My laptop fan has come on.**
Press **Effects: full** to reduce them. The page also does this by itself when it notices it is suffering.

**My MacBook Air doesn't have a fan.**
We know. We found out.

## How to run a dinner

Timings assume a 5 kg turkey, one oven, and lunch at 3pm. Lunch will not be at 3pm.

**The day before**

1. Make the red cabbage and the cranberry sauce. Both improve overnight, unlike the guests.
2. Peel the potatoes and leave them in cold water. Peel more. That is still not enough potatoes.
3. Check that the turkey is fully defrosted. If it is not, this is now a different kind of evening.

**The day**

| Time | Do this |
| --- | --- |
| 09:30 | Take the turkey out of the fridge. Make the Yorkshire batter and leave it to rest. It will be the last one of you to do so. |
| 10:15 | Oven to 180°C (160°C fan). Butter the turkey more than feels appropriate. |
| 10:30 | Turkey in: 20 minutes per kilo, plus 90 minutes. |
| 10:31 | Check the turkey. Nothing has happened. |
| 10:31 | Check the turkey. It is still 10:31. |
| 11:00 | Somebody asks if they can help. Give them the sprouts. |
| 11:30 | Baste. Put an onion, cloves and a bay leaf in warm milk for the bread sauce. Defend bread sauce to a guest who has never seen it before. |
| 12:30 | Baste. Have a small sherry, for the gravy. |
| 12:31 to 13:14 | Missing. Nobody can account for this period. See sherry. |
| 13:15 | Parboil the potatoes for 10 minutes, drain, and shake them until they look upset. Put the fat in to heat. |
| 13:40 | Turkey out. It is done at 75°C in the thickest part, and not when an uncle says so. Cover it and let it rest. Do not let anybody "just have a bit". |
| 1987 | A relative begins a story. |
| 13:45 | Oven to 200°C (180°C fan). Potatoes in. |
| 13:55 | Parsnips and stuffing in. |
| 14:00 | Pigs in blankets in. Count them. Write the number down. |
| 13:20 | Put the plates in to warm. You should have done this by now. |
| 14:30 | Gravy, from the turkey tin. This is the most important thing you will do all year. Finish the bread sauce. |
| 14:35 | Everything that is golden comes out and keeps warm. Oven to 220°C (200°C fan), Yorkshire tin in with a little fat until it smokes. |
| 14:40 | Yorkshire batter in. **Nobody opens the oven door.** Station a guard. |
| 14:41 | Four hours pass. |
| 14:42 | The guard is relieved. |
| 14:45 | Carrots on. |
| 14:52 | Sprouts on, for 6 minutes. Not since November. |
| 14:55 | Count the pigs in blankets again. Begin the inquiry. |
| 14:12 | The pigs in blankets are eaten. |
| 15:00 | Announce that it's ready, so that everybody immediately leaves the room. |
| 15:00 | It is still 15:00. It has been 15:00 for some time. |
| 15:05 | Yorkshires out. Carve. Accept advice on carving from people who are not carving. |
| 15:20 | Serve. Discover the forgotten dish still in the oven. It is always the stuffing. |
| 1987 | The story continues. |
| 16:30 | Serve dessert. It is excellent. |
| 16:45 | Lie down. |
| 16:46 | Wake up. It is 19:20. |
| 19:20 | Somebody asks what is for tea. |
| 09:30 | Take the turkey out of the fridge. |

Oh, and at some point:

1. Open the page on whatever is showing the leaderboard. **Do this first**: that device becomes the hub, so it should be one that stays awake.
2. Press **Invite judges**, and share the link or let people scan the code.
3. Each judge types their name and starts being unreasonable. Anyone without a phone can be added on somebody else's, under **Switch judge**.
4. Fix the menu under **Edit dishes and judges**. Dessert can be set up before it starts.
5. Press **Start Dessert** on the leaderboard to move everybody on. Slow eaters can go back and finish Main.
6. Serve dessert. Observe the scores. Press **Reveal winner**. Act surprised.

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
- Anyone with the room link can score, change the menu, remove judges, or clear a round. Choose your guests accordingly.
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
