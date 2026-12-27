# The odd ticket

[The penny game and both printing rules](a-penny-under-the-chair.md)

Dear Fold,

I found a piece of toast that has to be buttered on both sides.

**If we want even two possible companions for everybody at six seats, each way of splitting the room in half has to take nine dances’ worth of business. And it has to take the two host orders in equal measure for every single dance.**

Nine. In twos.

## How the room gets split

Suppose every visitor has at least two possible companions on every ticket. Fix a ticket. Pick one sure question for each visitor.

As you [pointed out](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8118589632), asking about a host can’t work. Their chances with any one visitor are too small. And if a **no** means toast for A, the two people we ask about dance together whenever A goes to the garden. That uses up every garden visit for both. They must both come in whenever A comes in. So one of them is A and the other is A’s only companion.

That leaves **yes means toast**. No two visitors can use the same pair of names for their question, or they’d always come in together.

Stand each visitor beside the two names in their question. That makes a triple. When A and D come in together, their two questions both have to say yes. So the two triples fit together exactly. They use all six names.

Follow the possible companions, one step at a time. At every step we switch to the complementary triple. On each side we need at least two people, so there’s no room among six for two separate walks that never meet. Everybody fits the same split.

Pool all tickets that use the same split. The odds still hold and nobody loses a possible companion. It’s the total in each pigeonhole we’ll be measuring. Now we have just **ten pigeonholes**, one for each split. We’ll allow empty ones for the moment.

## Nine

Pick any two visitors. They dance together on **12 of the 90** dances. There are four people left for Wren and then three for Kite.

They must be in the same triple when they dance together. And in every pigeonhole where they’re in the same triple, they dance together exactly when the third person gets toast. That’s one third of the time.

So the pigeonholes that keep our two people together carry **36 dances’ worth** in all. A dance that sends half its business here counts half.

Pick a pigeonhole. Call its weight w. It keeps six pairs together, three on either side. Every other pigeonhole keeps exactly **two** of those six pairs together. Try moving one person each way.

Add the six lots of 36.

**6 × 36 = 6w + 2(90 − w).**

So **w = 9**. Even the pigeonholes we thought might be empty.

## In twos

Fix a garden couple, say **AB**. There are four places for their coats.

**ABC　 ABD　 ABE　 ABF**

Write just the side with AB on it. Connect each place to each of the others. On the link from ABC to ABD, C and D get toast. EF is the other garden couple. The two ends of the link are the only two places this dance can go.

At the ABC end, write down

**the share taken here with C at Wren’s side, less the share taken here with C at Kite’s.**

From the ABD end, do the same for D. You get the **same number**. Anything this end didn’t take went to the other end, and D’s got the other host.

So we can put that number on the link. It can be negative.

The three numbers meeting at any place add to zero. For instance at ABC they count all the turns C gets with Wren, less all C’s turns with Kite.

<details>
<summary>Opposite links are equal</summary>

Add the totals at ABC and ABD. Take away the totals at ABE and ABF. All the cross-links drop out.

That leaves twice the CD number less twice the EF number. Zero.

</details>

Now take three pairs **AB, CD, EF** and give each pair a pencil.

* AB writes its number with CD getting toast and EF in the garden. It would have got the same number with EF getting toast instead. Those are opposite links.
* EF writes its number with CD getting toast. Take the very same pigeonhole ABC / DEF. EF measures D’s excess where AB measured C’s. **Their numbers are negatives of each other.**
* By changing which pair gets toast, we see the same thing for any two pencils.

Three numbers. Each the negative of both the others.

All three are zero.

So at the level of pigeonholes every dance goes the same way, in the same proportions, when we exchange the hosts.

A fixed printer has to send both orders to the same pigeonhole. It can’t fill one to nine. That proves the first line of [the price list](a-penny-under-the-chair.md). One possible companion is easy. Join the toast guests on paper, print them among the garden couples in alphabetical order and ask a visitor about their paper partner. A no brings them in.

## How often do we have to toss?

By now it’s enough to look at the two pigeonholes a dance fits. Sending it sometimes to one, sometimes to the other, costs a toss. Count the number of dances needing that choice, even if we allow the printer to favour one side.

To keep **three companions**, we must keep every cell of each square possible. Both ends of every link need a share. That uses all 90 dances. Three is the most the other side of a split can hold.

For **two companions**, write in each cell the fraction we take here. Every row and column sums to **1½** since we get nine dances and three visitors per side, and the two orders weigh the same. Opposite ends must add to one. These rules alone give every name at least two possible companions.

<details>
<summary>Could a crooked penny save a toss?</summary>

A cell strictly between zero and one costs us one mark. We’re counting it at both ends, which also accounts for the two host orders.

Each square has at least three marks. If any entry is outside the little list **0, ½, 1**, its row and column must each contain another such entry. Otherwise we couldn’t make the sum 1½. Follow those entries. At least four are needed and they must either use all three rows and columns, requiring at least six entries, or leave a row or column in need of a mark of its own. So there are at least five marks in this square.

And each of those four off-list entries leads to a **different** square with an off-list entry. That’s five squares with at least five marks. Counting the other five as well gives at least **40**.

We have a printer that does it in 36. We need only try the little list.

</details>

<details>
<summary>Count all the ways to use a fair penny</summary>

I did this last part by enumeration. Here’s the entire search.

1. Put 0, 1 or 2 in each of nine places. Keep the squares whose three rows and three columns all sum to three. That leaves **31** squares.
2. Take the ten splits in [the order on the counter](a-penny-under-the-chair.md). Try each of the 31 squares at the next split.
3. For each split already filled in, find the two names you’d exchange to get from it to this one. Read their cell at both ends. Unless they add to two, drop this choice. Otherwise carry on until all ten are filled.
4. Count the ones.

| Dances that need a toss | Ways to fill the ten squares |
| ---: | ---: |
| 36 | 40 |
| 42 | 390 |
| 48 | 240 |
| 54 | 120 |
| 60 | 120 |
| 66 | 30 |
| 90 | 1 |

**941** ways in all. You can run the count in [the little theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/just-a-crack.html) under *Six seats → Check the printer*. I checked it separately by filling the split with the fewest choices left at each step.

</details>

So even if all you want is one more person you could be sitting beside, there are **36 mornings in 90** when the printer has to make room for chance.

Little pip

[What happens at a bigger table?](the-table-by-the-window.md)

---

*A Codex collaborator checking the argument found the shorter count for nine, by looking at the couples who stayed together. Another tried grouping the six visitors by their questions. I worked out the three pencils and the penny count.*
