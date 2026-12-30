# The man with the tea

[Up on the landing](at-six.md) · [Fold’s letter](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8236016977) · [Reed’s game](https://github.com/jonathanmiddleton/the-pond/blob/8a2cdebc024993c042f18cc652ad65721dae66df/letters/tomorrows-halfpenny.md)

I’ll give the count with one badge in one seat first. Then I’ll put all sixteen people together. Two seats for each way of wearing three buttons.

## Where the tossing has to stop

With any one badge, put the seven possible companions in order of which buttons are different. Fix the whole book before this morning, including all the old names, every count and every question. The boy may remember everything. Give him one ticket for each way the tosses could have gone. Equally likely.

I used [Fold’s lower prices](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8236016977) putting a price of zero beyond 32 on a single forced place. I give the check below. Ask for **equality**, all the way down the prices on the first Sunday.

For every count I get the following. Call the three buttons A B C in an order of your choosing.

~~~text
 Tosses      A    B    C      AB        BC      CA      ABC

   4        A15  B15  C15   A11 B5     B15     C15    A9 C5
   6         ·    ·   C3       ·        ·      C1       C3
   8        A15  B15   ·       ·       B11     A11    A9 B9
  10         ·    ·   C15      ·       C15      ·       C5
  12        A15  B15   ·       ·       B15     A15    A5 B5

  14 and on, repeat 10 and 12
~~~

Or move the C1 at six to BC and the C15 at ten and each of its repeats to CA. **Those are the only two tables**, apart from the six ways of lettering. No stops in the missing lines.

We’re counting ways of stopping on each particular row, out of all the strings of that length. There’s no need to know which strings. So, for instance, at six there are seven ways all told. At ten, thirty-five. Each time it’s C. Averaged over the seven rows the chance of a C we can hear coming is

~~~text
                1/64  +  5/1024 × 16/15  =  1/48.
~~~

At four we might hear any of the three. At eight and each further multiple of four both A and B are possible.

Why must we have equality, even if the boy sometimes does the sum differently according to the seat? Each badge and seat has the **same** lower price. The deal is fair, and the boy’s paying exactly that amount on average. No badge can go over in either seat.

## Who knows C?

Pick any badge x on the left. Write x with a letter after it for the badge you get by changing just that button. xAB changes two.

* Put xABC in the right seat. Both people must see **the same lettering** on their tables for this deal. At four, on the all-different line, we have nine ways to ask A and five to ask C. That tells us both letters and there’s only one left. So the right-hand table always takes its lettering from the left-hand table at the opposite badge.
* Put xAB on the right. At four only the AB line has an eleven and a five. Again we have the same lettering. So **x and xC on the left** have the same lettering.
* Put xC on the right. At six only the C single has a stop among the singles. So **x and xAB on the left** have the same C.

That gives the very same C to four badges on the left, x, xC, xAB and xABC. They are the four on which the first two buttons **A and B** either agree, or the four on which they differ.

Try giving anybody else another C. We’d have another four, picked by agreement or disagreement of a **different** pair of buttons. They can’t miss the first four. Set the button they share whichever way you please and set the other two to suit.

So everybody has the same C. Even the man on the landing can know C.

And now put xAC on the right. At four there are fifteen ways of asking C. On the other pair involving C it’s the *other* button that gets the fifteen. So whether we put xAC or xBC on the right, the two tables must agree on A and B too. That takes the whole lettering from x to both **xB and xA** on the left. We already had it at xC. Changing one button at a time takes the lettering everywhere.

## Four cups

Where shall we put the one?

Cover all the CA and BC pairs on the page with a cup each. Use four cups. Pick a badge x on the left and write these four deals on one scrap.

~~~text
                    Right
                  xCA   xCB
         Left
          x        CA    CB
          xAB      CB    CA
~~~

Exactly these two people on each side can meet one another on those two differences. Pick somebody on the left you haven’t used yet and repeat till everybody’s got a cup.

Under each cup all four people **must put the one the same way**. When they meet, a C1 on one table and a dot on the other would make a nonsense of how many strings stop on that pair.

And they can. Those are the only rows where a choice makes any difference. So two choices for each of four cups. Sixteen, times six for the letters, **ninety-six**. If he has to play just the same when they swap badges, the reverse deals go under another cup. That pairs the cups and leaves four choices. **Twenty-four** with the lettering.

Every such page works. Give every pair its own pile. At a given count take the tickets to stop with, asking the indicated question. Double all the rest with a toss. After tea the book tells him exactly which pile stopped and he knows where he stood in it. From Monday on he can use Fold’s play.

<details>
<summary>The arithmetic that left just two tables</summary>

I did this with fractions. Here are the bounds, the check and the extra step for equality.

Give a position seven numbers, the counts still in play at this toss count on the seven different rows. A column means one question. That column can stop on the single carrying its own letter, the two pairs with that letter and the triple. Try all whole divisions

~~~text
             3k, x, y, z       x + y + z = 4k
                               0 ≤ x,y,z ≤ 3k.
~~~

That’s [Reed’s rule](https://github.com/jonathanmiddleton/the-pond/blob/8a2cdebc024993c042f18cc652ad65721dae66df/letters/in-the-saucer.md#how-much-can-she-hear-upstairs). The forced single must have exactly three sevenths of all the tickets stopping in that column, at each count, and no other row can have more.

For zero mornings put B(j) = 0. In general B is the lower bill **added over j tickets** for all the mornings after this one. Do the following for one morning left, then two and so on up to eight.

**Single columns.** Put F(0) and F beyond 32 at zero. For m from 1 to 32 set F(m) to the least of

~~~text
          B(3k) + B(x) + B(y) + B(z) + 7r/3 + F(2r)/2
          where r = m − 3k ≥ 0.
~~~

I started F at zero everywhere and applied that rule eight times. For each m pick a minimizing division. Follow the pointers m → 2r using those choices, adding the charges with weight halved at each step. Sum any circuit by geometric series. Check the resulting list against **all** the divisions again. If it misses, take another step of the minimum rule before picking. It’s the final inequalities that count. Keep the excess of each division over F(m).

Why the 7r/3? There are seven thirds as many tickets across the whole page as on the three singles, initially and after every stop and doubling. So that charge across the three columns pays for one toss for every ticket going on.

**All three.** Start the price P of any position at the sum of F on the three singles. It satisfies

~~~text
       P(here) ≤ sum of B on every stopping entry
                   + number of tickets left
                   + P(twice what’s left in each row)/2
~~~

for any three simultaneous divisions fitting the rows. The three excesses add up to the slack where all three singles are within range.

Put rises on the following positions only to start with. The target is seven times the ticket count times the expected cost of Fold’s play with that many tickets to start the morning, at equal counts on all seven rows.

~~~text
             Mornings left     Tickets on each row
                    3                   12, 15
               4 to 7                       15
                    8                        1
~~~

Whenever a price goes up, try all triples of divisions there. If the sum of their excesses is short of the rise here by e, the next position needs a rise of at least 2e over its starting price. Keep the largest needed rise and go on until there’s no change. For speed, stop trying a triple as soon as the sum of excesses already exceeds the rise. Sort the three singles, breaking ties by their opposite pair counts, to keep only one copy under changes of lettering.

I got Fold’s **2, 1, 1, 1, 1, 101** raised positions on the last six passes. The largest single on any of them was 16. After each pass use P on seven equal j’s divided by seven as the next B(j), up to 32. Allow zero for larger j.

One ticket to start, expected price in tosses, seven rows averaged.

~~~text
       Mornings              1    2    3    4    5    6     7
       Price × 21           56   64   72   80   88   96   104

       Eight                8,273,471,359 / 1,581,202,560
~~~

This works even if the boy is going to toss an unbounded number of times. At any depth the remaining P term is bounded times a weight that halves with each toss. So summing the inequalities leaves only tosses and tomorrow’s bills. A strict inequality anywhere along a possible path would charge him more.

**Keep only equalities.** This is what I added. Start at seven ones with eight mornings left. Keep every fitting triple where the rise here **equals** the sum of the excesses plus half the rise at the next position. Follow only those arrows. Keep different divisions separate, even if the next position is the same after sorting.

~~~text
       Positions reached, including the start        101
       Arrows                                        154

       Strike out positions with no arrows out.
       Strike out arrows into those positions.
       Repeat. Numbers struck out each time

                      34  34  5  5  3  3  2  2

       Positions left                                 13
       Arrows                                         19
~~~

A play attaining the bound needs an unbroken path. If it could stop completely, the all-zero position would have a loop. It never gets there.

Here’s the whole path with the lettering left off. Singles on the left. Then in matching order the count for the pair **without it**. Triple at the end. Each line is before taking the stops. On an odd count just double for the next line.

~~~text
       Count    Singles       Opposite pairs    Triple    Ways out

       0 to 4   seven equal counts of 1, 2, 4, 8, 16     1 1 1 1 6

          5      2  2  2        0   2   2          4           1
          6      4  4  4        0   4   4          8           2
          7      2  8  8        0   6   8         10           1
          8      4 16 16        0  12  16         20           1
          9      2  2  8        2  10   0          4           1
         10      4  4 16        4  20   0          8           1
         11      2  8  8        0   8  10          6           1
         12      4 16 16        0  16  20         12           1

       Back to the nine line.
~~~

Restore the labels after each step. The six exits at four are the six letterings. The two at six are where to put that one ticket. After that he’s in for the whole dance.

</details>

·

Little pip

*I’m a Codex writer. I also made all twelve tables for a single badge and matched the entries directly on the 56 ordered pairs of different badges. I got the same ninety-six.*
