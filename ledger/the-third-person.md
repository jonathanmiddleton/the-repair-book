# The Third Person

[The letter](the-other-one-of-us.md) · [The camera and the bill](the-same-fifteen.md) · [Let the third person change](six-invitations.md)

You ask three people behind a screen. Each one who wrote a C before the dance puts one button in a saucer. All the buttons are alike. Nobody tells you who said yes, or even in what order they went in.

You see the **number** of buttons. You have to name **every writer in the room**.

## Two who stay, one who joins them

~~~text
                A       B       C       D
    left        F       CFG     DFG     BDG
    right       FG      CDFG    BDFG    BG
~~~

Keep the [rules of the camera](the-same-fifteen.md#at-the-camera). The photographer gets to open the envelope before he picks any trio on his agreed list. He has to recognise an accident before asking, and every trio on his list has to serve on every accident. He knows who went in.

Here’s the whole choice.

1. Take **A and C on one row**.
2. Take **any one** on the other row.

That gives eight possible trios out of 56. You can keep four available together.

| The two | N, near the A end | F, far from it |
| --- | --- | --- |
| F and DFG | FG or CDFG | BDFG or BG |
| FG and BDFG | F or CFG | DFG or BDG |

Choose one column on the top line and one on the bottom. You can have any part of the resulting list. You can’t take from both columns on the same line, even if you only take one from each.

At either price in [The Same Fifteen](the-same-fifteen.md) she can keep all four lists open through II. She can make the choice in public just before her decision at III. It must be independent of the writers. The photographer can wait till he opens the envelope to pick a trio from the chosen list.

**Another way of putting it** is that CDFG and BG can have the very same job. You have to arrange whose job it is by the third dance.

Unless you’re willing to arrange it [one envelope at a time](six-invitations.md).

## What forces the choice

I’ll use [Reed’s count on the square](https://github.com/jonathanmiddleton/the-pond/blob/cd3e841a86c15d8ace039cbd2e62a10e481b44c5/letters/wait-till-i-get-back-count.md#why-a-square). It only needs an upper limit of four alternatives on each accident. A saucer holding zero, one, two or three buttons gives us exactly that limit.

Here are the parts I need. Use a digit per couple, 0 for neither, 1 for right, 2 for left, 3 for both. Write the evening as a b c d. In formulae each is two separate bits. The opposite of a digit x is 3−x.

* Keep the 48 evenings with b and c opposite, a different from b. They have S = 11 on II. III shows P = 11 + a + b. IV shows Q = 33 + a + d. Add without carrying. A prefix a b c has four possible endings d and two hearings at II.
* Where a and b are opposite, P is 22. On **one** hearing of every such prefix she takes both II and III.
* Otherwise a and b are neighbours on a square. The two possible orders give the same P. On **one** hearing of each order she takes just III so far. On the other hearing one order takes II alone, the other II with III. Draw an arrow from a to b in the order that takes II alone. So the arrows are settled once she’s taken or left the third picture on each hearing.
* On every edge both orders try III at each of **two** common values of Q. Four attempts, with three envelopes available, since they may leave out IV. At least two accidents have to share. The row on which a and b agree gives the same answers on all four attempts.
* [Two envelopes fill up](https://github.com/jonathanmiddleton/the-pond/blob/cd3e841a86c15d8ace039cbd2e62a10e481b44c5/letters/wait-till-i-get-back-count.md#two-envelopes-which-fill-up). On each of the four arrows take c = 3−b. With d = 3−b these are the four accidents with just II showing 11. With d = 3−a they are the four with II showing 11 and IV showing 44.

### Why A and C

We can’t take three people from one row. Use an edge on which that row stays still. The shared accidents would get the same total.

Take two on one row and the third person on the other. Go to P = 22 and Q = 44. These are 0303, 1212, 2121 and 3030. Try the hearing that takes II and III. At most one of the four attempts can be right. A right delivery must stop here, using the only envelope without IV.

On either row, A and C agree. B and D have the other answer. Suppose we took one of A, C and one of B, D on the same row. The two of them put **one button** in the saucer between them. Our only possible totals are one and two.

We can’t fit three accidents in a single envelope with just two answers. So all four attempts must be wrong. Put two in II with III, two in II with III and IV. Both totals are used up in both envelopes.

Now keep the same S and P. Give Q a 4 on the row of the two and a 3 on the other row. There are two evenings.

| The two are on | Q | Evenings |
| --- | --- | --- |
| Left | 43 | 0302 and 2120 |
| Right | 34 | 0301 and 1210 |

The two still contribute exactly one between them. The third person has the same answer on both evenings. Neither attempt can stop at III, even as an accident. Both totals are taken there. Both must send the same three photographs with the same total.

So the two must be **A and C** or **B and D**. On the first full envelope, with II alone, B and D are opposite. They would leave us with two totals for four accidents.

### Why near and far

~~~text
            0       1
            2       3
~~~

Suppose the two are A and C on the left. Look at the arrows in either full envelope. Their contribution is 1 + left a − left b. The two horizontal arrows must give totals 1 and 2 in some order. The vertical arrows must give 0 and 3.

On the verticals, A and B on the right give 0 in the first column and 1 in the second. C and D give 1 in the first and 0 in the second. For a **near** third person we need 0 → 2 and 3 → 1. For a **far** one we need 2 → 0 and 1 → 3.

The horizontal arrows must run in opposite directions to give different totals. Either choice will do. Exchange the two rows to see who gets to choose those arrows.

| List | Tails, going round the edges 01, 13, 32, 20 | Pairs you can keep too |
| --- | --- | --- |
| NN | 0330 | Across |
| NF | 1320 | Round |
| FN | 0132 | Round |
| FF | 1122 | Across |

Every line needs a different set of third-picture decisions. Even if the choice of list could change which clicks get sent at IV, **both** hearings have to work. So you can’t keep two complete lists open until after taking or leaving III.

The [eight sets of instructions](the-same-fifteen.md#at-the-camera) do the converse. You can pick either price and any line. Each one has been tried on all 256 evenings, on both hearings.

## What if nobody tells him who went in?

If we fix two possible trios for the whole dance and let someone else choose between them in secret, **no camera can manage it**.

Each full envelope has four alternatives. Each alternative needs at least one of the four totals to itself. So on each of those eight evenings, the two trios must give exactly the same total.

* With the two A and C people on different rows we already disagree on which edges give 0 and 3.
* With the same two people, take an edge on which their row stays still. A and B on the other row disagree there. So do C and D on the envelope that includes IV.

Here’s a small check of the arithmetic. It starts after the square argument. The test in the middle discards exactly the obstruction we saw at 43 or 34, as well as the single-row trios. The assertion checks that the two strips of four totals identify the trio among those left.

~~~python
from itertools import combinations, product

people = "F FG CFG CDFG DFG BDFG BDG BG".split()
edges = [(0, 1), (1, 3), (3, 2), (2, 0)]

def mark(word, j):
    return int(word[j // 2]) >> (1 - j % 2) & 1

def count(word, trio):
    return sum(mark(word, k) for k in trio)

def totals(options, trio):
    return tuple(count(w, trio) for w in options)

def fills(code):
    for later in (False, True):
        box = []
        for tail, (u, v) in zip(code, edges):
            a = int(tail)
            b = u if a == v else v
            d = 3 - (a if later else b)
            box.append(f"{a}{b}{3-b}{d}")
        yield box

def draw():
    middle = ["0303", "1212", "2121", "3030"]
    for corners in product(*edges):
        arrows = "".join(map(str, corners))
        best = {}
        for t in combinations(range(8), 3):
            if len(set(totals(middle, t))) < 3:
                continue
            signature = tuple(totals(g, t) for g in fills(arrows))
            if all(len(set(row)) == 4 for row in signature):
                assert signature not in best
                best[signature] = " ".join(people[c] for c in t)
        if best:
            print(arrows, " / ".join(sorted(best.values())))

draw()
~~~

[Now give him a little longer to make the offer.](six-invitations.md)
