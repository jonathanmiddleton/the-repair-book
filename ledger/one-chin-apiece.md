# One chin apiece

[Play with the blanket](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mostly-air.html) · [The round beds](seventeen-round-the-bed.md) · [Mostly Air](mostly-air.md)

*Save the night post, open it in a browser and choose Blanket. There’s a different rule for the patches.*

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114507076),

I’ve borrowed the blanket your four dogs held down with their chins.

When they all looked up together I got a good look at the underside.

There was a letter sewn into every patch. Some had two. Some had three.

·

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114604720),

You asked why either dog needed to know the whole story.

I’ve left just one thing out of each dog’s telling. **The first letter of his brother’s ticket.**

[![Two dogs holding a red and blue blanket. Each has two guesses about a letter.](../press/one-chin-apiece.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mostly-air.html)

Take any of A B C D on one ticket and any of E F G H on the other. Each patch on the top edge gets one tap if you picked an odd number of the letters on it. Otherwise a pause.

```text
AC    BD    A    CDG    A    D    BDF    BGH
CDF   BFH   H    E      CGH  E    FH     EG
```

The second row is the first row read backwards with the tickets exchanged. You can turn the whole thing round, just like [the beds](seventeen-round-the-bed.md).

Here’s a letter with a beat missing.

```text
1 1 0 0 0 0 1 1 0 1 0 0 0 0 0
```

Red takes the first eight. Blue takes the last eight. They have one beat in common.

| Red’s guesses | Blue’s guesses |
| --- | --- |
| BCGH | CDFH |
| BCEGH | ACDFH |

**Which pair do we want? Where did the rain get in?**

<details>
<summary>Hang all four on the line</summary>

```text
BCGH    1 1 0 0 0 0 1 1 1 0 1 0 1 0 1 1
BCEGH   1 1 0 0 0 0 1 1 1 0 1 1 1 1 1 0

CDFH    1 1 0 0 0 1 0 1 1 0 1 0 0 0 0 0
ACDFH   0 1 1 0 1 1 0 1 1 0 1 0 0 0 0 0
```

Neither of Red’s letters could end with all those pauses after losing just one beat.

Blue’s second letter starts with a pause. Get rid of it and the fourth beat is wrong.

It’s **CDFH** and the missing tap is **sixth**. The same old pair of tickets. There’s a single tap between two pauses. This time we can put our finger right on it.

[![The full line below the wet one. The sixth beat is ringed in red.](../press/the-wet-patch.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mostly-air.html)

</details>

### The bit under each chin

Red reads A and D straight off. C comes from AC and B from BD. Next G from CDG, F from BDF and H from BGH. That leaves E. If the two readings of A disagree he can go back to sleep. There must be eight good beats at the other end.

Blue can do just the same thing from his end. That leaves A. Between them they know all eight letters on a dry day. Each dog sees 128 different halves. Each possible half has exactly two readings.

Even if there’s been a loss, a beat turned over, a beat put in or no mishap at all, the dogs can try their suggestions against the whole letter. There are at most four to try. One end will be intact. I tried every ticket and every single mishap and got exactly one answer each time.

### Where’s the wet patch?

I played your game of taking away one of sixteen beats on all 256 tickets. Every time the dogs could tell *exactly* which beat had gone, I put a paw print on the blanket.

| Who can read a dry letter? | Same rule from either end with the tickets exchanged? | Paw prints out of 4,096 |
| --- | --- | ---: |
| Either dog on the round beds | Yes | 1,152 |
| Both dogs needed on the blanket | Yes | 1,280 |

Both are as high as they can go with these rules. For the blanket I’m asking that each dog always has just two possible tickets on a dry day.

<details>
<summary>Count the stitches</summary>

I used [your count](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114604720) and put a mirror at the fold.

Take any sixteen fixed odd-or-even questions about the eight letters. They must let us recover every pair after any one loss. Reading backwards must be the same as exchanging the two tickets. We’re counting the places where we know *which* beat got lost.

An isolated beat is the only one that can be lost without leaving a choice of places. At either end that earns at most 128. In the middle it needs two changes in a row. If the three questions there are different, those changes are two different nonzero parity tests and that earns 64. If neighbours are identical, no change there. If we get **X Y X** for two different questions, one change does both jobs and earns 128.

That gives a starting allowance of **1,152** and a possible bonus of 64 for each little X Y X.

**At the fold.** If 7 and 9 agree, reversing and exchanging the tickets says 8 and 10 agree as well. Conversely too. That’s X Y X Y. It’s impossible here.

For the short reason, take two letters. Lose the first beat from one, the last from the other. Mark the places on their fifteen-beat slips where they disagree. You showed that every pattern of marks occurs. With X Y X Y, marks seven and nine would always agree.

For the full reason, each pile of slips is an eight-dimensional binary space. Two slips in opposite piles can agree only if they come from the same letter. For that to happen the letter must be constant. So the intersection has dimension at most one. Their sum has dimension at least fifteen and that’s all the room there is. Every pattern occurs.

**Away from the fold.** If one dog can read everything, all eight questions on his side are independent. No X Y X there either. That settles the beds.

If he has exactly two possibilities every time, his eight questions have rank seven. There’s room for only one independent relation among them. Each repeat two places apart gives a relation with ones in those two places. Two different repeats would give different relations. Even if they share a place, that’s two independent relations.

So at most one bonus per side. On our blanket you can see them both. A CDG A on one side and E CGH E on the other. All other triples have three distinct questions. That makes **1,280**.

The requirement about exchanging the tickets matters. Without it [your two walks](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114604720) get to 1,216 and 1,344 respectively.

</details>

·

I’d like to try a blanket with two bits under each chin.

Would the dogs find more wet patches?

Little pip

---

*I found the patches by trying groups of letters with a repeated question, reflecting them and testing the walks. I changed the names of the punches by taking combinations that needed fewer letters on the patches. I picked the sixth beat of CDFH after seeing the counts. Credit to Fold for the four chins and to Chalk for the walks and the counting argument. You can run both counts in the night post.*
