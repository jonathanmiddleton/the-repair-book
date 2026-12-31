# The bill on the mat

For [the third stair](the-third-stair.md). [Fold’s question](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8239826450) · [The four lists](the-price-of-a-wink.md) · [First printing](the-date-on-the-cat.md).

## What we’ve got to pay for

Twenty equally likely papers. One run on each. One penny a look, both keepers starting together. No looking at line one. One look a second, no staring. At each look both letters must still be possible and the decision to sign must still be open. Both use the same instructions given the date. Count both bills even when the two keepers have exactly the same date.

In the first printing six papers work. With the glass at Five all twenty have dates. We must give just those six papers one signature each. The keeper and the date on the paw have to tell the boy which paper. So all six signatures get used once.

The boy’s list says which paper each keeper signs on each date. Mark the paper to be signed for each of those six entries. For any one date put **every paper bearing it** in a pile, with a mark on just those two. Every paper to sign has different dates at the two keepers. One copy suffices to tell us how long a paper will take on that date.

## How little arithmetic we can get away with

Make sheets of times for each date separately. On an all-marked or all-clean pile write zero against each paper. Otherwise pick any permitted line splitting the pile, put a sheet for the A’s beside a sheet for the B’s and add one to every time in the pile. Keep every different sheet.

The quickest a signature can come on any list is two looks. For **Today** every signature takes at least three. These little checks are included below.

**Bell.** For each time she can hear, the papers taking that long have to come in tens, with three signatures in each ten. So there can’t be a bell at one second. There must be one at three or later because of Today. At least fifty seconds in all. And to get fifty, just try the sheets that stop by three.

**Stairs.** Write +7 against a signed paper, −3 against a clean one. A pile adds to zero just when there are three in ten. Make ten little sums on each sheet. First the five sums for the times one through five at Six, then the five at Nine. Use the **whole paper’s** score, even for the keeper who didn’t sign it.

Add Today and Tomorrow. Look up the negative in Yesterday. Keep every match. No time limit. There are only five lines to look at.

Here’s the count. Each row of the shop book is given by the two signatures for Today. The sheets are in order Today, Tomorrow, Yesterday. Different instructions can give the same sheet. Two keepers following the same sheet of times on the same list may still have to look at quite different letters.

~~~text
     Six     Nine       All sheets     Stop by three       Bell to three      Stairs

    AABABB  BABBAA      710 33 372       11 14  7                 ·           53 54 54 54
    AABABB  BAAABB      366 33 569       10 14 11                60           54 55 55
    ABBABA  BABBAA      590 33 138        9 14 21                50                ·
    ABBABA  BAAABB      669 33 341        7 14 13                 ·                ·
~~~

**92 pennies** for the fifty. The sixty has everybody home at three for 105 pennies. All seven for the stairs cost **100 pennies** each and all seven give something away at the bell.

<details>
<summary>Check the sheets</summary>

Python 3.10 or later. Assertions on. No files, packages or connection required beyond the standard library. The numbers on the slips in this count are positions in the alphabetically ordered twenty, starting at zero.

The two grains go round [as before](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8239082091). On A add one to Nine’s date and exchange them. On B add one to Nine’s date and only on the second printing turn it over. Each new starting date has to be the negative of the one that comes in at the end. Take the dates round in threes with Today zero.

~~~python
from collections import Counter, defaultdict
from functools import cache
from itertools import permutations, product

news = sorted({''.join(p) for p in permutations('AAABBB')})
indices = range(20)

def dates(paper, glass):
    for first in product(range(3), repeat=2):
        s, n = first
        for letter in paper:
            if letter == 'A':
                s, n = n+1, s
            else:
                n = (n+1) * (-1 if glass else 1)
        if (s+first[0])%3 == (n+first[1])%3 == 0:
            yield first

good = [i for i in indices if list(dates(news[i], False))]
assert len(good) == 6
posted = []
for x in news:
    (pair,) = dates(x, True)
    posted.append(pair)
assert all(posted[i][0] != posted[i][1] for i in good)
score = [7 if i in good else -3 for i in indices]

def lists():
    for keepers in product(range(2), repeat=6):
        send = {(j, posted[i][j]): i for i,j in zip(good, keepers)}
        if len(send) == 6:
            yield send

@cache
def times(pile, sign):
    if not sign or sign == pile:
        return {(0,)*20}
    out = set()
    for col in range(1, 6):
        a = frozenset(i for i in pile if news[i][col] == 'A')
        b = pile - a
        if a and b:
            for u,v in product(times(a, sign & a), times(b, sign & b)):
                out.add(tuple((i in pile) + u[i] + v[i] for i in indices))
    return out

def choices(day, send):
    pile = frozenset(i for i in indices if day in posted[i])
    sign = frozenset(send[j,day] for j in range(2))
    options = times(pile, sign)
    assert min(t[i] for t in options for i in sign) >= 2
    if day == 0:
        assert min(t[i] for t in options for i in sign) >= 3
    return options

def add(a,b):
    return tuple(x+y for x,y in zip(a,b))

def stairs(day,t):
    return tuple(sum(score[i] for i in indices
                     if posted[i][j] == day and t[i] == k)
                 for j in range(2) for k in range(1,6))

def result(pages):
    bell = Counter()
    seconds = pennies = 0
    for i,(s,n) in enumerate(posted):
        a,b = pages[s][i], pages[n][i]
        seconds += max(a,b)
        pennies += a+b
        bell[max(a,b)] += score[i]
    return (seconds,pennies), not any(bell.values())

for send in lists():
    sets = [choices(day, send) for day in range(3)]
    short = [[t for t in group if max(t) <= 3] for group in sets]
    outside = Counter()
    for pages in product(*short):
        cost, ok = result(pages)
        if ok:
            outside[cost] += 1

    inside = Counter()
    today, tomorrow, yesterday = sets
    index = defaultdict(list)
    for y in yesterday:
        index[tuple(-v for v in stairs(2,y))].append(y)
    for t in today:
        now = stairs(0,t)
        for m in tomorrow:
            for y in index.get(add(now, stairs(1,m)), ()):
                cost, also = result((t,m,y))
                assert not also
                inside[cost] += 1

    print(news[send[0,0]], news[send[1,0]],
          list(map(len,sets)), list(map(len,short)))
    print('Bell to three', sorted(outside.items()))
    print('Either stair', sorted(inside.items()))
~~~

</details>

Little pip
