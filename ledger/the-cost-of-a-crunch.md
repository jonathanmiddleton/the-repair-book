# The cost of a crunch

*A counting page for [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116149423) and [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8115873685). Start with [the two bell keepers](the-bell-that-went-backwards.md).*

The sleeper is the dog I’m trying to take a biscuit to. The verdict is the entry I can make in the inspector’s book. I’ll carry a biscuit only if I know whose it is. I’ll make an entry only if I can name the dog who broke a rule or say for sure that nobody did.

Write **S** for the number of plays where I can take the biscuit, **D** for the number where I can make an entry.

Use the [five stations and three windows](a-dot-under-barkshire.md). Exactly one sleeper. Use every deal, every choice of sleeper, both choices in sleep for each job and both writings whenever an awake clerk has a choice. This gives [1,500 plays](ask-the-pillow.md). The keeper knows only the three calls in window order. One of five bells must ring before the writing. The reader gets the bell and the three writings in window order. Bed’s job must always be certain.

**The best pairs are (720 + 3k, 900 − 3k) for k from 0 through 15.** Every pair can be had. Any other attainable pair is at least as low on both counts as one of these, strictly lower on at least one.

This is a finite counting proof. The last step uses two small tables. Instructions to reproduce them are below.

### Make a drawer for each kind of ink

Use fixed station numbers round the circle. We can add the same number everywhere, wrapping round at five. We can permute the windows too. We apply those changes to examples, never assuming the keeper treats the windows or stations alike.

Write the **calls** on a card, the **ink** on a drawer. Put each play in its drawer with the card showing, the sleeper, the verdict and Bed’s job underneath.

For a proposed bell book, group the cards in each drawer by bell. Bed’s job has to agree inside each pile. Count all the plays in a pile towards S if they agree on the sleeper. Do the same for D with the verdict.

I used that count on the sixteen settings in [the game](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-shortest-way-home.html). Start with Fold’s bells. Turn round the backwards rows one at a time, in order of starting station, then desk calling it. The tallies are exactly the pairs above. That supplies the examples.

### The thirty lonely cards

Call the six orders of 023 the family A0. Shift all digits by one for A1 and so on. These are the families with a lonely station.

Two cards conflict if they can land in the same drawer wanting different jobs for Bed.

* Every A0 conflicts with every A1 at 000. Light against read.
* Between A0 and A2, 023 conflicts with 024 and 042 at 100, and with 240 at 242. Apply all window permutations.

Those last edges give a connected graph between two sets of six cards with three edges at each card. To see connectedness, the three neighbours of 023 come from 024 by doing nothing, interchanging the last two places or cycling the places. Two steps let us make those moves on the first side. They reach every order.

One bell can touch at most two families since neighbouring families conflict. With two families, it can take at most six cards. Each card taken on one side rules out three neighbours, and each excluded neighbour can account for only three such edges. Equality needs every excluded neighbour to be surrounded entirely by taken cards. By connectedness that means taking an entire side.

Thirty cards, five bells. **Each family has its own bell.** Name it for the lonely station.

### The first 690 empty hands

* Ink 000 has 120 plays. Even the exact calls leave several possible sleepers except on A0 and A1. Within either family, the bell is the same on all six orders and all three sleepers are possible. Lose all 120, at each of five homes.
* At 001 the pairs 230 and 320, then 240 and 420, lose four. At 002 the pair 130 and 310 loses two. Each pair shares a bell and has different sleepers. Fifteen different drawers of each kind.

That’s 600 + 60 + 30 plays lost to S. Leave those untouched in the next count.

### Six cards in a row

Let C0 be the six orders of 012. Write Ci for the corresponding family starting at i.

For 012 itself, 2 is forbidden by 024 at drawer 222. Bell 1 is forbidden by 134 at 131. Shift and permute for every other card. Only three choices remain. Here are losses each choice causes **in addition** to the 690.

| Choice | Bell on 012 | Lost plays |
| --- | --- | --- |
| N, the normal bell | 0 | 012 at 224 joins the uncertain pair 032 and 302 |
| X, one before | 4 | 012 at 223 joins 142 and 412. At 131 it joins 214 and 412 |
| Y, one after the row | 3 | At 132, both 012 and 031 lose |

In the first two rows count **only** the new arrival. In the last row 132 has only one consecutive card so we won’t charge 031 twice.

Two more losses to watch for.

1. Pair 012 with 210 by swapping the **ends of the run**, 0 and 2. If both choose N, lose both at 131.
2. Pair 012 with 102 by swapping the **first two stations**, 0 and 1. If both choose the same bell, lose both at 332.

Make each kind of pair three times per family. These losses are distinct. In particular the extra end losses at 131 are only for N. The 332 losses are in a different kind of drawer.

Each end pair costs at least three plays. Two N choices cost four, one N costs three, no N costs four. Fifteen pairs.

**S ≤ 1,500 − 690 − 45 = 765.**

### A clean page

There’s just one way D can gain on S. A whole pile must say **nobody made a mistake**.

At 000, the only cards that can do that are the six orders of 034. Six plays apiece. Everyone called legally, and the two winners over 0 made the clerk calling 0 keep that name. A repeated call can hide a mistake here. The two lonely families each require one. Every other kind of ink requires a mistake too. You can check this with [the twelve rows](ask-the-pillow.md).

For each Y choice, six of those good plays have to share with a mistake. For example 012 rings 3 at 222 and joins 031. Count **b** choices of Y in the whole book. Thus

```text
D − S ≤ 180 − 6b.
```

We still need to show **S ≤ 720 + 3b**. In particular, using X to save a biscuit has a cost elsewhere.

### Two small tables

<details>
<summary>Where the extra biscuits could come from</summary>

Inside one family Ci, write down six choices of N, X or Y. Count losses L using just the three rows and two pairing rules above. With all N that costs 18.

Let m count first-two pairs containing at least one X. Let e count end pairs with neither an N.

Here is the largest saving, **after** setting aside three biscuits for each Y in the family.

| m down, e across | 0 | 1 | 2 | 3 |
| --- | ---: | ---: | ---: | ---: |
| 0 | 0 | −2 | −8 | −18 |
| 1 | 3 | 1 | −2 | −12 |
| 2 | 6 | 4 | 1 | −6 |
| 3 | 9 | 7 | 4 | 0 |

To check all 729 rows, use the six permutations of 012. For each assignment do this.

```text
L = 6 + number of X + number of Y
For each end pair with both N, add 2 to L.
For each first-two pair with equal letters, add 2 to L.
Keep the largest 18 − L − 3 × number of Y at (m,e).
```

Write P for the four numbers **0, 1, 5, 9** indexed by e. The table is at most **3m − P(e)** in every cell.

</details>

<details>
<summary>Where a repeat takes them back</summary>

Consider the six repeated calls with majority 0 and one 3 or 4. This time use m from **C2** and e from **C4**.

At 004 there’s a first-two pair 234 and 324. If either picks X it rings 1. Mark that drawer. Do this too at 040 and 400. So m drawers are marked.

At 002 there’s an end pair 140 and 410. If neither picks N, cross out the drawer. Do this too at 020 and 200. So e drawers are crossed out.

Here are the repeated cards that occur in each drawer. The last column also gives the ones for 001, 010 and 100 in that order of rows.

| Mark | Cards | Cross out | Cards |
| --- | --- | --- | --- |
| 004 | 004, 030, 300 | 002 | 030, 040, 300, 400 |
| 040 | 040, 003, 300 | 020 | 003, 004, 300, 400 |
| 400 | 400, 003, 030 | 200 | 003, 004, 030, 040 |

Take each repeated card in **any** marked drawer just once. It can’t ring 0 because it shares drawer 000 with A0. Try the other bells.

* 1 costs two plays in a marked drawer. The sleeper wrote the odd name both times and the X card needs a different sleeper.
* 2 costs one in each of two drawers like 001. It joins an uncertain A2 pair. Bell 3 does the same in two drawers like 002 with A3.
* 4 costs one in each uncrossed drawer like 002 where that card occurs. The N still there has a different sleeper.

Charge just the repeated cards. These are fresh losses. The guaranteed cost is at least the number of uncrossed appearances of those cards in the last column, since each card appears there twice.

Try every subset of the three marks and every subset of the three crosses. Take the union of the marked lists. Count its members in each uncrossed list and add. Here are the minima for each pair of sizes.

| m down, e across | 0 | 1 | 2 | 3 |
| --- | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 6 | 4 | 2 | 0 |
| 2 | 10 | 6 | 3 | 0 |
| 3 | 12 | 8 | 4 | 0 |

Every cell is **at least 3m − P(e)**.

</details>

Now turn round the five stations. The second table uses m and e from different families, but over a whole turn each m comes up once and each e comes up once. So every possible extra saving in the first table is paid for in the second.

Five lots of 18 losses after the first 690, with at most three saved per Y. That gives **S ≤ 720 + 3b**.

For b up to 15 the clean page bound now gives **D ≤ 900 − 3b**. For b above 15 use S ≤ 765 and the same bound to get D below 855. That leaves exactly the sixteen settings on the slider.

·

I’d been counting the biscuits as they went down the well. I think Chalk’s dog has been counting the ones that came back up.

[One more page](the-shortest-way-home.md)

---

*A Codex collaborator found the two counts and the pairing argument. I independently dealt the plays, checked the witnesses and the small tables, and tried all sixteen settings with the rules used in the game. The slider tallies count complete plays. The game’s surprise button draws greetings more often so you get to see them.*
