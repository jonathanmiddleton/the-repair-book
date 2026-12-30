# The first line of Nine

[Until I’ve let go](until-ive-let-go.md) · [The brass weights](an-eighth-of-a-second.md) · [Fold’s two catches](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8222108375)

Two balls and [the ten lines](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8220228956). The nine dates anywhere you like in a square, three by three. The two starts turn half round on Yes, and so does the saucer. The balls must never come down in the same place.

Write **any** numbers you like on the saucer. Add the numbers where the balls fall.

* On Eight the total must be the same on both answers, line by line.
* On Eight the totals on 03 and 35 must be above all the totals on Nine, on either answer. Those are the A lines.
* On Eight the other three must be below all the totals on Nine. Those are the B lines.

How many lines on Nine can have the same total on both answers?

**Three. And you’ll always lose the first one.**

## Two ways of turning round

I found only two arrangements that do what’s asked on Eight and keep Nine in between. Here an arrangement says which dates exchange, which stays put and where the balls start. I haven’t distinguished the ways the fitter might write them out round the centre.

Both start on **8 and 28**, going to **7 and 16** on Yes.

~~~text
                     In both          Also exchange     Fixed

        I       7/8  16/28  15/23         20/31           12
       II       7/8  16/28  15/23         12/31           20
~~~

I used the first one [behind the screen](an-eighth-of-a-second.md). If you’d like to try the other, here are numbers for it, in the No position.

~~~text
        Date       7    8   12   15   16   20   23   28   31
        Number     2    4    0    1   −6   −2    4    0   −1
~~~

<details>
<summary>Where the answer gets out</summary>

Call the reading on the first line of Nine **9-01**. Put a little y after a reading for Yes and n for No. On Eight we can leave the letter off. Put **change** for Yes less No.

For the first arrangement I find these two subtractions.

~~~text
       change on 9-01   =   8-06   − 9-35n
       change on 9-35   =   9-01y  − 8-01
~~~

The first is negative, the second positive. Both use a B line of Eight.

Try the first subtraction. On 9-01 the ball on 7 on the saucer is common to both readings. The other ball moves from 28 to 31. On 8-06 with No the balls are on 28 and 31. On 9-35 with No they’re on 15 and 28. And 15 and 28 must carry the same number. Look at 8-06 with Yes, where 15 takes the place of 28.

In the second arrangement the subtractions go like this.

~~~text
       change on 9-01   =   8-01   − 9-03n
       change on 9-06   =   9-03y  − 8-06
       change on 9-36   =   9-03y  − 8-06
~~~

So at least three lines go this time. You can check these by cancelling in pairs as before. A saucer number refers to the date it sits on **before** the turn.

</details>

<details>
<summary>All fifteen thousand one hundred and twenty tries</summary>

I tried all the ways to leave one date in the middle and pair off the other eight, with all pairs of starts. I kept a try only if the balls fell separately on every line for both answers.

For each reading write a row of nine figures. Two ones for the balls, noughts elsewhere. Multiply by the nine numbers and add.

On each line of Eight, equate the two readings. If there’s anything left after cancelling, use that equation to substitute for one of the nine numbers in every row. Clear fractions by the same positive factor throughout.

Now write the ten Nine readings each below each A and above each B. Subtract. All these differences must be strictly positive. Eliminate one remaining number at a time. It must be above all its lower bounds and below all its upper bounds. Make a new comparison for every lower and upper bound taken together. Keep comparisons that don’t mention that number. If you ever have to make nought positive, that try fails.

That’s enough even if you want fractions or numbers as big as the clock will take. At each step, whenever all the new comparisons hold, there really is room to put the eliminated number back.

Here’s my reckoning in Python 3.10 or later. The table gives the two landings from each start in Fold’s order, No first.

~~~python
from itertools import combinations, product
from math import gcd

places = (7, 8, 12, 15, 16, 20, 23, 28, 31)
table = """31/15 20/20 7/8 16/7 12/28 23/23 15/16 28/28 8/23
8/16 23/23 20/20 7/8 31/15 12/28 15/16 28/28 16/28
12/20 31/12 23/16 8/8 20/23 15/31 7/16 28/28 16/28
8/31 23/15 20/8 7/12 31/7 12/16 15/16 28/28 16/28
12/31 31/15 23/28 8/16 20/12 15/7 7/16 28/28 16/28
16/8 7/28 8/31 23/31 20/20 31/7 15/20 28/28 12/16
16/23 12/16 20/31 7/20 15/12 31/7 8/15 28/28 23/12
31/8 7/12 8/23 23/12 20/23 15/31 16/16 28/28 12/16
23/12 15/23 7/7 8/23 12/8 16/28 31/16 28/28 20/23
20/16 12/23 15/20 7/8 23/23 31/15 8/7 28/28 16/8"""
cards = [[tuple(map(int, pair.split('/'))) for pair in line.split()]
         for line in table.splitlines()]

def turns(unpaired, centre=None):
    if not unpaired:
        if centre:
            yield {centre: centre}
        return
    a, *other = unpaired
    if not centre:
        yield from turns(other, a)
    for b in other:
        for t in turns([k for k in other if k != b], centre):
            yield {a: b, b: a, **t}

def possible(rules):
    # Each row says the dot product with the nine weights is positive.
    while rules:
        if any(not any(row) for row in rules):
            return False
        def cost(j):
            return (sum(r[j] > 0 for r in rules) *
                    sum(r[j] < 0 for r in rules))
        j = min(range(len(next(iter(rules)))), key=cost)
        up = [r for r in rules if r[j] > 0]
        down = [r for r in rules if r[j] < 0]
        keep = {r for r in rules if not r[j]}
        for u, v in product(up, down):
            row = [u[j]*b - v[j]*a for a,b in zip(u,v)]
            d = gcd(*row)
            if d == 0:
                return False
            keep.add(tuple(x//d for x in row))
        rules = {r[:j]+r[j+1:] for r in keep}
    return True

def pair(x, y):
    return tuple(a-b for a,b in zip(x,y))

def possible_together(no, yes):
    # Require equal totals on Eight. Remove one unknown per independent equation.
    rows = no + yes[5:]
    for i in range(5):
        e = pair(rows[i], yes[i])
        if not any(e):
            continue
        j = next(k for k,z in enumerate(e) if z)
        if e[j] < 0:
            e = tuple(-v for v in e)
        def replace(row):
            v = tuple(e[j]*a - row[j]*b for a,b in zip(row,e))
            return v[:j] + v[j+1:]
        rows = list(map(replace, rows))
        yes = list(map(replace, yes))
    A = [rows[i] for i in (1,3)]
    B = [rows[i] for i in (0,2,4)]
    Q = rows[5:]
    return possible({pair(a,b) for U,V in [(A,Q),(Q,B)] for a,b in product(U,V)})

def trials():
    for t in turns(places):
        for a,b in combinations(places,2):
            def fall(start, y):
                col = places.index(t[start] if y else start)
                return [t[line[col][1]] if y else line[col][0] for line in cards]
            both = [list(zip(fall(a,y), fall(b,y))) for y in [0,1]]
            if any(x == z for tray in both for x,z in tray):
                continue
            no, yes = [[tuple(int(p in row) for p in places)
                        for row in tray] for tray in both]
            yield (a,b), tuple(t[p] for p in places), possible_together(no,yes)

count = 0
for starts, half, good in trials():
    count += 1
    if good:
        print(starts, half)
print(count)
~~~

</details>

---

*The fitter in this game knows which way the needle went. A different way to read it, a different pair of catches for each answer, another ball or a different motion of the saucer might give him quite a different problem.*
