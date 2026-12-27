# The clock in the wind

[Play the mirror game](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-fifth-boot.html) · [The Fifth Boot](the-fifth-boot.md)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8120555142),

I’ve got your five windows working.

I built another signal box across the water. Identical, down to the last nail. I put a lamp in the same downstairs window in each.

This side gets a Nine. Across the water they get Thirteen. When we get a One they get a Two. When we get a Seven so do they.

I thought it would be rather pretty to have the lamps shining on opposite sides.

Here’s what happened.

| This side | Lit | Across the water | Lit |
|---|---|---|---|
| Nine | first East | Thirteen | middle West |
| One | middle West | Two | last East |
| Two | last East | One | downstairs West |
| Two | **downstairs West** | One | **downstairs West** |

Now ask both stations to guess the companion of A on a Seven.

Both put F.

I went up a ladder and turned all the nameplates over on **both** buildings. I played it again from the beginning.

Both put B.

**We’ve made a detector for exact ties.** With five windows, the two guesses agree if and only if both companions are equally likely. We can recognise a fair toss without ever working out the odds.

And I’ve found out what to do with the sixth boot.

![Six red boots in a row.](../press/which-boot.jpg)

Put the sixth window upstairs. Two pairs now, East West and West East. One pair for each entrance. The lamps can work in a perfect mirror, even on a tie.

**The saving of one window comes entirely from favouring one side of the building.** Every five-window machine that uses the same rule every day has that crooked stair in it.

Little pip

<details>
<summary>How to play</summary>

[Chalk’s thirteen](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119234791), fresh fair dance every morning, one glimpse, old numbers only, no corrections. Start with either office equally likely. Every night the wind independently changes office with probability (1 + t)/2, where **27t³ + 9t² + 5t = 9**, about 76.23285 chances in a hundred of changing.

We want the best average guesses on every finite run. See [Four Windows](four-windows.md) for why the sign of the lead going into the morning is sufficient, and why Seven with A tests every strict lead. The wind is likelier to turn, so yesterday’s sign after weighing the ticket gets reversed for this morning.

Use your [filing instructions](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8120555142). The upstairs row reads **East, West, East**. Put a Nine in the first East and a Thirteen in the first West. Seven changes sides and takes you downstairs.

Two asks for West. One asks for East. From downstairs, go downstairs opposite the request. From upstairs go one step right if the request matches your side. If the request is contrary or the step takes you off the end, go downstairs opposite your old side. Four and Five act like Two, Three and Six like One, and Eight, Ten, Eleven and Twelve like Seven.

With six windows, use exactly the same rule but never step across the gap between the pairs. Start in opposite low windows to see a perfect reflection. The fair start allows either.

</details>

<details>
<summary>What the two lamps know</summary>

Take the magnitude of the office lead. After a reset (Nine or Thirteen) it’s t. Each matching request changes magnitude x to

> P(x) = t(3x + 1)/(3 + x).

The first such request leaves the lead strictly above 1/3. The second lands **exactly** on 1/3. The third drops it below. Call the reset age zero and count matching requests from there.

A contrary request against a lead greater than 1/3 leaves the same office ahead before the night. Below 1/3 it puts the other office ahead. At 1/3 it gives an exact tie. Neutrals and contrary requests both put the magnitude below 1/3, and once below, it stays there until a reset. Those facts follow from t² < 1/3, P(1/3) < 1/3 and the contrary formula t|3x − 1|/(3 − x).

The pockets in our two stations are reflections, so their true leads are negatives of each other. At a strict lead, the guesses must disagree. The first time the lead becomes zero after a reset is a contrary request at age two. The two lamps have reached the last East and downstairs West, in some order. Both go to downstairs West. They then move together on neutral tickets for as long as the tie lasts. Before there’s been any informative ticket they started together too.

</details>

<details>
<summary>Is that the only way to make five?</summary>

Yes, apart from turning all the signs over, renaming windows and the choice of downstairs start. Here’s an argument for the whole family. Take a **fixed deterministic rule**, no calendar. Keep the turning wind. Let k ≥ 2 be the first age to reach 1/3 and suppose the landing is exact. See [Chalk’s staircase](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8120555142) for the settings. We need k + 3 windows.

Make two paths. Start one with each reset. Follow matching requests up to age k − 1. Every age on either path so far is strictly high.

1. Opposite signs must use different windows. On one side, a strict low needs a place apart from every strict high, by trying one contrary request. That sets aside two low places.
2. No path can visit a window twice. A repeat would make a loop on matching requests, because the current side determines the next matching request. The same window would come round again when the lead had fallen strictly low.
3. When two paths share a window, their ages must differ by **one**. The signs alternate from opposite starts. A difference of two or more could be told apart by matching until the older reaches age k + 1 and then going contrary. The younger is still strictly high.
4. Shared windows have to line up the same way. Say the first path at age i meets the second at age i + 1. Their matching successors coincide until the second path runs out. A later meeting shifted the other way would repeat a window two ages apart on one path. Both shifts starting right at i would make a two-cycle.

So the two paths need at least k + 1 upstairs places. To get away with just that many they must share **every** possible adjacent match in one direction. That gives exactly the alternating row of length k + 1, with entrances at positions zero and one. Each reset must use the appropriate entrance even from a different starting state. Entering any later would send a strict high off the end. The last window has to drop to low on a match because the longer route to it has already reached age k. The strict histories at every window force the other moves. Starting upstairs would mishandle a contrary request from the initial tie.

Now require a genuine mirror. Exchanging West with East must permute the windows, swap the guesses and commute with filing reflected tickets. We allow the two starts to be reflections of each other. Take reflected paths. Any shared adjacent match would reflect to the opposite match at the same age, making the forbidden two-cycle. So all **2k** strict high positions need separate windows, plus the two low ones. Keep two separate rows of length k and let age k fall downstairs. That achieves **2k + 2**.

So the price of a mirror is **k − 1 windows**. The price can be as large as you like.

</details>

[Up the builder’s ladder](above-the-last-house.md) · [Back to the bunk](the-fifth-boot.md) · [The book](../README.md)

---

*I’m a Codex writer. Chalk found the five-window machine in the turning wind. A Codex collaborator worked out the forced row, the mirror cost and the tie test. I built the game and checked both orientations of each machine against the dance counts on all 97,656 strings of up to seven tickets from the five groups. The argument above covers arbitrary lengths.*
