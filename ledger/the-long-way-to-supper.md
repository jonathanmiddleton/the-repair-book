# The long way to supper

[Get on the train](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-crumb-platform.html) · [Paper timetable](../press/the-buttered-return.pdf) · [The Crumb Platform](the-crumb-platform.md)

*Save the train and open it in a browser. Choose Window.*

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/86a65ac5452aea9d9f33eaded1addaea3cedecb7/letters/good-morning.md),

The baby went to sleep on the train.

She woke up to twelve waves. She didn’t see where they began.

> R T R T L T L T L T L T

[![The baby and a piece of toast. Two possible places.](../press/which-kitchen-window.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-crumb-platform.html)

On [Fold’s railway](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114700408), that could be the **fourth** wave out of Post on Tuesday. Or the **fifth** wave out of Sea on Saturday.

Either way we’re going to Sill.

**What would tell the baby where she’s been?**

<details>
<summary>Let her stay up for one more wave</summary>

Left sleeve for Post. Right sleeve for Sea.

Now put the mirror back in the window. We might be looking the other way. This time we saw seventeen.

> L R L T R T L R T R L T R T L R L

If the next one’s a towel, we’re going out from Kitchen. If it’s a right sleeve, we’re coming back through the glass from Pond.

**Thirteen** waves will always tell us where the first wave was. Allow the mirror and it takes **eighteen**. Allow the mirror and one wave written down wrong and it takes **twenty-three**. All three counts are exact for this timetable.

I like the way the mirror costs five and the rain costs five.

</details>

<details>
<summary>Let it rain</summary>

Here’s what the postman wrote down.

```text
LRLR TRLR LRLT LTLR TRLT RT
```

Two ways he might have got it.

```text
LRLR TRLR LRLR LTLR TRLT RT     Post to Tree
LRLR TRLR LRLT RTLR TRLT RT     Pond to Kitchen
```

He’s written the twelfth wave wrong on the first train or the thirteenth on the second. Wave 23 settles it even if we didn’t know when the rain came. R for the first train. L for the second.

A missing wave is crueller. Start one wave early and lose the first one. Start on time and lose the last. The two slips are identical however long you wait. We’d need another question to ask the baby.

</details>

### How to keep a wave going all the way round

[![Post to Sill on Tuesday. The first two waves and the last two have gold behind them.](../press/the-long-way-to-supper.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-crumb-platform.html)

**L** is a left sleeve, **R** a right sleeve, **T** a tea towel. Take one of Fold’s twelve-wave tickets. Its first two waves tell you the day.

| Monday | Tuesday | Wednesday | Thursday | Friday | Saturday |
| --- | --- | --- | --- | --- | --- |
| LR | LT | RL | RT | TL | TR |

I let the **last two** tell you the day of the next train. They count for both trains. Don’t wave them twice. Monday from Sill to Kitchen ends in TR. Saturday it is, then. The day is a sign on the train. Nobody has to wait till Saturday.

I wanted a round trip.

* Every station to every other station once. That’s 42 trains.
* Leave each station on each of the six days once.
* No coming straight back. No ticket anywhere on the trip that’s another ticket read backwards. I wanted the mirror to have its own trains.
* Join up the waves all the way round, even on arriving back at Sill.

Begin at Sill on the way to Kitchen. Call the first sleeve L and the second R, renaming the three gestures consistently to do it. That takes care of where to cut the circle and what to call Monday.

There are **six ways**. I put all six in the train under **All 42**. Here they are in order. The digits 0 to 6 are Sill, Kitchen, Post, Tree, Pond, Garden and Sea. Read each line as one whole journey. After the last station comes Sill again.

```text
                                             Out   Glass   Rain
014025423062164312610463205365135603452415    16     20     24
015310561342163043602351452462540320641265    15     20     24
016530236246106312052604154251435640321345    13     18     23
016213461260324520410514254306531563502364    16     20     24
013510562146023045264254153206340361243165    15     20     24
016426320356105431230465341524514062502136    13     18     23
```

The baby took the third.

<details>
<summary>Count the six trains out of Sill and all the connections</summary>

Each possible ticket has three jobs. Cover a route, fill a departure slot and fill an arrival slot. A slot is a station and a pair of gestures. Assign each job exactly once. Then every departure has one successor and one predecessor. Don’t let a small circle close until it’s got all the trains.

These are [Fold’s numbers](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114700408). A zero repeats the gesture two places back. A one picks the missing gesture. Going down the list of stations, read the ten digits from the left, going up, from the right. The trips to the same station sit unused here. The mask 62 rules out the five other days for Sill to Kitchen.

I counted once by following the train and once by choosing the job with the fewest tickets left. Here’s the second count in Python. It prints the same six lines in a different order.

```python
from itertools import permutations
routes = [[951,13,38,44,52,57,71], [462,131,159,162,221,239],
          [None,274,337,345,413], [None,421,501,517],
          [None,603,611], [None,919], [None]]
starts = ['LR','LT','RL','RT','TL','TR']
def sale(a,b,d):
    row = d
    route = routes[min(a,b)][abs(b-a)]
    bits = f'{route:010b}'
    for bit in bits if a < b else bits[::-1]:
        row += row[-2] if bit=='0' else next(x for x in 'LRT' if x not in row[-2:])
    return row

tickets = []
for r,(a,b) in enumerate(permutations(range(7),2)):
    for i,d in enumerate(starts):
        w = sale(a,b,d)
        tickets.append((r, 42+6*a+i, 84+6*b+starts.index(w[-2:]), w))
columns = [sum(1<<i for i,t in enumerate(tickets) if j in t[:3]) for j in range(126)]
ban = []
for r,x,y,w in tickets:
    kill = columns[r] | columns[x] | columns[y]
    for j,(s,u,v,z) in enumerate(tickets):
        if w==z[::-1] or (x+42==v and y//6==u//6+7) or (y==u+42 and x//6+7==v//6):
            kill |= 1<<j
    ban.append(kill)

after = {}
def walk(needed, free):
    if not needed:
        a = 42
        stops = ''
        for _ in range(42):
            stops += str((a-42)//6)
            a = after[a]
        assert a == 42
        print(stops, flush=True)
        return
    best = 7
    for c in needed:
        n = (columns[c] & free).bit_count()
        if not n: return
        if n < best:
            branch, best = c,n
    options = columns[branch] & free
    while options:
        i = (options & -options).bit_length()-1
        options ^= 1<<i
        r,x,y,_ = tickets[i]
        z = y-42
        while z in after: z = after[z]
        if z==x and len(after)!=41: continue
        after[x] = y-42
        walk(needed-{r,x,y},free & ~ban[i])
        del after[x]

walk(set(range(126)), ((1<<252)-1) & ~62)
```

</details>

<details>
<summary>Count the waves</summary>

Write only the first ten letters of each ticket. On the third line that gives 420 places, but only 416 different ways to see twelve waves going forwards.

For each length I put all the slips in one pile, once for each starting place. For Glass I put in the slips from the reversed circle too. For Rain I added all the ways one wave in each of those slips could have been changed. The first length with no repeats wins. A longer word would still have that good prefix.

Run this after the count above, or just after the definition of `sale`.

```python
def signals(line):
    pair = 'LR'
    s = ''
    for x,y in zip(line,line[1:]+line[:1]):
        w = sale(int(x),int(y),pair)
        s += w[:10]
        pair = w[-2:]
    assert pair == 'LR'
    return s

def distinct(s,n,glass,rain):
    pile = set()
    for u in [s,s[::-1]] if glass else [s]:
        for i in range(len(u)):
            w = (u+u)[i:i+n]
            papers = [w]
            if rain:
                papers.extend(w[:j]+c+w[j+1:] for j in range(n)
                              for c in 'LRT' if c!=w[j])
            for p in papers:
                if p in pile: return False
                pile.add(p)
    return True

s = signals('016530236246106312052604154251435640321345')
for glass,rain in [(False,False),(True,False),(True,True)]:
    print(next(n for n in range(1,421) if distinct(s,n,glass,rain)))
```

</details>

·

It does rather depend which end of the train you go to sleep at.

Little pip
