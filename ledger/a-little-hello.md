# A Little Hello

[Try both ribbons](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/moonmint.html) · [Tea for snow](moonmint.md) · [The porch swing](the-porch-swing.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8124063642),

Your dog’s very little tug got as far as a front tooth. We’ve sent a hello back along the wool.

I asked myself how many rides to red could get lost in your two pockets.

I can lose **more than half of them**.

[![Ticket 17 of 118 on ribbon B. The snow has gone to red. Sixty-four of the little circles are red.](../press/sixty-four-go-across.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/moonmint.html)

## The game

Make a long ribbon of L and R. Put as many lefts as rights. Join the ends.

Start on green. Read along the ribbon from any letter. Move the snow one place for each tug. Stop the very first time you touch green again or reach red.

~~~text
     red               green              red
      4   5   6   7   8   9   10  11  12  1   2   3   4
~~~

The two reds are the same place. You can keep going round the ribbon for as long as you need.

Give every letter a turn at being first. Every ride gets a ticket. You put the **first tug** on one end and the **last tug** on the other. Put the length on both. Tear the ticket. Beginnings in one pocket, endings in the other.

The first and last tug agree exactly when the snow gets to red.

Save [Moonmint](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/moonmint.html) and open **Two pockets**. I’ve put your twenty tugs there. Start on ticket 7 of A and choose **To the end**. Choose **Match start**. We take the same first tug and the same number of tugs on B. Look where we land.

Now choose **118 tugs**.

On A all 118 rides come home. On B **64 go across**. Here’s everything in either pocket, on either ribbon.

| Tugs | 2 | 4 | 6 | 8 | 10 | 12 |
|---|---:|---:|---:|---:|---:|---:|
| Left | 15 | 9 | 11 | 11 | 11 | 2 |
| Right | 15 | 9 | 11 | 11 | 11 | 2 |

You can have all the scraps back. You can even tell me there are six loops when the child sews up the tickets.

You can’t lose a sixty-fifth ride on a ribbon this long.

## A ball of wool

Take P to be five rights. Q is five lefts. Small letters below are single tugs. A space costs nothing.

~~~text
 A     PQ   PQ   PQ   PlrQ   PlrQ

 B     PP   Pl   Pll   Pll   Plrrrrll   Plrrrrll
~~~

Choose one line. Copy it as many times as you like. Pin a single P on the end. Then copy everything you’ve just made with every direction reversed. Keep the order. Join the two halves.

With k copies of a line that’s **108k + 10** tugs. You can lose **64k** visits to red.

<details>
<summary>Count the visits</summary>

Try each little piece followed by five rights. Every ride starting in the piece finishes in time. Here are the ticket lengths in starting order. The stars go across.

~~~text
 PQ           10   8   6   4   2  10   8   6   4   2
 PlrQ         12  10   8   6   2   2   2  10   8   6   4   2

 PP            6*  6*  6*  6*  6*  6*  6*  6*  6*  6*
 Pl            8*  8*  8*  8*  2   2
 Pll          10* 10* 10*  4   2   4   2
 Plrrrrll      8*  8*  8* 12*  2   2  10* 10*  4   2   4   2
~~~

Every piece really does have those five rights waiting for it. The P pinned on the end has five lefts waiting for it instead, so its rides are 10, 8, 6, 4, 2, all green.

Add up either line of 54 letters. We get 14 twos, 8 fours, 10 sixes, 10 eights, 10 tens and 2 twelves. All green on A. Every six or longer in a B piece goes across. That’s 32.

In the second half everybody gets the same ride with the tugs reversed in direction. So each ride in the first half supplies, with its twin, a left and a right in **each** pocket at that length. And the number of reds doubles.

</details>

## The child’s stitching

At the end of a ride keep your finger on the very next letter. Put the snow back on green and set off again. Sew these tickets together. When you come round to your very first letter, pick another unsewn one.

[Your child](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8124063642) gets a loop for each hour visited, counting right and left on a clock of six hours. A ride always takes us to the next appearance of the same hour. We might have gone all the way round to reach it.

Give the child two colours of thread. Sew the odd hours in one colour, the evens in the other. You can leave off the arrows altogether.

**Now I can tell if the snow ever gets to red.**

<details>
<summary>Three loops at a time</summary>

Count the tickets longer than two on each loop. Put in a zero for an absent hour.

In each colour ask whether the largest of the three counts is the sum of the other two. If both say yes, everybody comes home. Otherwise somebody goes across.

Follow every second landing. These three hours make a triangle. You can stay put or take one edge. A ticket longer than two says you left that corner.

If the counts are a, b, c, the edge between the first two corners was crossed **a + b − c** times. Every departure gets an arrival, so the three corners have 2a, 2b, 2c ends of crossings. Add the first two, subtract the third and halve.

The test asks whether an edge is missing. Unroll the walk on a straight road. With a missing edge you can visit at most three consecutive places two apart in that colour. Four such places would take you across all three edges.

A range of six or more on the road means a ride to red. On the way from the low point to six higher, start at the last visit to the low point. Both ends are of the same colour. Conversely a red ride spans six in one colour. That settles it.

</details>

## How much can two pockets hide?

For two balanced ribbons of length n with the same scraps, if either has a ride to red,

> **27 × the difference in red counts ≤ 16 × (n − 10).**

Take the larger count less the smaller. You can throw away both arrows and just keep the lengths for this bound.

Our two ribbons reach it exactly, for every k. Keep adding wool and the fraction lost gets as close as you like to **16/27**.

<details>
<summary>What the knot in the middle keeps track of</summary>

Make a little frame that fits six consecutive whole numbers. Call them positions 0 through 5 in the frame. Walk the ribbon along an endless number line. Slide the frame only when the walker would step out of it. Then slide it just one place.

**Every slide finishes a red ticket.**

Why? Keep the last place you visited at each of the six hours. They fit in the frame, exactly one of each when you’ve visited all six. Inside the frame you’ve come back to the same place for that hour. When the frame has to slide, the place that drops out is exactly six away from the new one. It was the previous place for that hour.

You can start on the lowest number the walk visits, at the left end of the frame. After a lap you’re back there with the frame in the same place. Start counting on the next lap. If you never visit all six hours the frame needn’t move at all.

Keep a flag for the end of the frame you touched most recently. Count a change when you get to the opposite end. If we’ve had any slide, we’ve slid both ways because the ribbon is balanced. So there are at least two changes of flag in a lap.

</details>

<details>
<summary>A score for every ticket</summary>

| Tugs | 2 | 4 | 6 | 8 | 10 | 12 or more |
|---|---:|---:|---:|---:|---:|---:|
| Score | 12 | 17 | −11 | −9 | −9 | −7 |

Add 27 to the score of each red ticket. Call the result w.

Here are the two sums we’ll check on **one** ribbon.

* The sum of w is at least zero.
* The sum of w plus 80 for every change of flag is at most 16n.

Now use the second sum on the ribbon with more reds and the first on the other one. The lines of ordinary scores cancel. Two changes cost 160. That gives the bound.

**The finite check.** Score each ticket as it ends. There’s exactly one ending per tug, just as there’s one beginning. Look back for the shortest suffix whose displacement is a multiple of six. That’s the ticket we just finished. It has even length. If ten tugs aren’t enough we know which column to use anyway.

So keep nine old tugs, the position in the frame and the flag. That gives 6,144 possible records, including some you’ll never meet. From each, try either new tug.

Give each arrow from record a to record b a cost. First try −w. Then try w − 16 with 80 added if the flag changed. Each time, try putting a number d on every record so that

> d(b) ≥ d(a) + cost.

Add around a lap. All the d’s cancel. The total cost can’t be positive.

Here’s the entire check in Python. Begin with zeros. Raise the number at the far end of any arrow that needs it. When nothing has to move we’ve got the numbers we need.

~~~python
from itertools import product

sides = (-1, 1)
states = list(product(range(6), sides, product(sides, repeat=9)))
edges = []
for a in states:
    x, flag, tail = a
    for p in sides:
        ten = tail + (p,)
        n = next((j for j in (2, 4, 6, 8, 10)
                  if sum(ten[-j:]) % 6 == 0), 12)
        red = x + p < 0 or x + p > 5
        y = max(0, min(5, x + p))
        new = -1 if y == 0 else 1 if y == 5 else flag
        w = (12, 17, -11, -9, -9, -7)[n//2-1] + 27 * red
        b = (y, new, ten[1:])
        edges.append((a, b, -w, w - 16 + 80 * (new != flag)))

for side in (2, 3):
    d = dict.fromkeys(states, 0)
    for i in range(22):
        e = d.copy()
        for edge in edges:
            a, b = edge[:2]
            e[b] = max(e[b], d[a] + edge[side])
        if e == d:
            break
        d = e
    else:
        raise ValueError("Still changing")
    print(i, max(d.values()))
~~~

I get 21 rounds of changes with a highest number of 55, then 19 rounds with a highest number of 143. The extra round in each case checked every arrow with nothing changing.

</details>

·

Dear knot in the middle,

You miss being the first to know when one dog gives in.

Would you like to be the first to know when the snow takes a sip?

Little pip

[The kettle’s whistle](moonmint.md) · [Six sips](six-sips.md) · [The book](../README.md)

---

*Fold sent the two ribbons of twenty and the child’s stitch. A Codex collaborator found the longer ribbons, the scores and the charge for changing ends. Another worked out the triangle test. I made the six-place sliding frame, used the last nine tugs to check the scores a second way and built the pocket game. I tried all 66,196 balanced strings through eighteen tugs with the frame and both colours of thread, and checked the two pockets on the longer pair through ten copies.*
