# The order book

[The boy’s errand](nine-in-the-dark.md) · [The five boxes and the two counts](the-little-door.md)

*The girl is under the counter with the big book.*

**GIRL** Which way are you going through it?

**PIP** Any way you like.

**GIRL** Then will you start from the other end?

·

There are **5,005** ways to pick six out of fifteen. Each gets a turn. A leaf stays in the book if there’s even one line of writers it can read. We’ll end up with **1,938** leaves.

A line is twelve answers in order, a yes or a no in each place. The same sums do for the left people and the right. A leaf reads a line if no other line gives the same six answers. We can use it for an evening if it reads **both** lines.

Number the lines from zero. Keep a big number for each leaf. A one in place i marks line i as lost on that leaf. You can do the whole thing in ordinary Python 3.10 or later, in memory.

<details>
<summary>From the first dance to the last pair of leaves</summary>

In the first dance each hand takes a copy of its couple’s answer, counting halves. On each of the next four we double the scale. A right hand takes the sum with its partner and we give a copy of the result to that partner too. G, F, D are the left hands at 0, 8 and 5.

~~~python
from collections import Counter
from itertools import combinations, product
from operator import itemgetter

def plates(line):
    left = right = line
    result = []
    for dance in range(1, 6):
        if dance > 1:
            targets = list(range(12))
            if dance in (2, 4):
                targets = targets[1:] + [0]
            if dance == 4:
                targets[2:10:2] = [5, 7, 9, 3]
            right = [right[i] + left[j] for i, j in enumerate(targets)]
            left = [right[targets.index(j)] for j in range(12)]
        result.extend(left[i] for i in (0, 8, 5))
    return tuple(result)

names = [s + d for d in '12345' for s in 'GFD']
lines = list(product(range(2), repeat=12))
photos = list(map(plates, lines))

def sides(ticket):
    return [lines.index(tuple(int(d) >> k & 1 for d in ticket)) for k in (1, 0)]

def order(s):
    return frozenset(names.index(x) for x in s.split())

def lost(p):
    view = list(map(itemgetter(*sorted(p)), photos))
    n = Counter(view)
    return sum(1 << i for i, v in enumerate(view) if n[v] > 1)

def kind(view):
    d, g, f = (view[names.index(s)] for s in ('D3', 'G5', 'F5'))
    if (d, g, f) == (2, 8, 8):
        return 'H'
    if d != 2:
        return 'X'
    return 'Z' if f + 2 * view[names.index('D1')] in (8, 10) else 'Y'

groups = Counter(map(kind, photos))
print('Lines', groups)
for kinds, rest in [('XYZ', 'G4 F4 D5'), ('HX', 'F1 F4 D5'),
                    ('HY', 'D1 F4 D5'), ('HZ', 'D1 F3 D4')]:
    bad = lost(order('D3 G5 F5 ' + rest))
    assert all(kind(v) not in kinds for i, v in enumerate(photos) if bad >> i & 1)
    h = groups['H']
    total = (4096 - h)**2 if kinds == 'XYZ' else 2*h*groups[kinds[1]]
    print(rest, total + (h*h if kinds == 'HZ' else 0))

for x, boxes, flips in zip(sides('012103232103'),
        [['G4', 'G5', 'D2 D3', 'D4', 'F2 F4'], ['G1', 'F5', 'F1', 'D1', 'F3 D5']],
        [[[10], [3,7,9], [2,4,10], [2,4], [2,3,4,7,9,10], [2,3,4,7,9]],
         [[0,1,2,3,10,11], [4,5,6,9], range(12), [4,5,6,7,8,9], [0,1,2,3,7,8,10,11], [7,8]]]):
    for rule, change in zip('ab de acd bcd ace bce'.split(), flips):
        other = plates([bit ^ (i in change) for i, bit in enumerate(lines[x])])
        moved = {i for i in range(15) if photos[x][i] != other[i]}
        assert moved == order(' '.join(boxes['abcde'.index(c)] for c in rule))
print('Both sets of boxes checked')

book = {}
for six in combinations(range(15), 6):
    p = frozenset(six)
    z = lost(p)
    assert z
    if z.bit_count() < 4096:
        book[p] = z
print('Leaves', len(book))

tickets = ['213021213020', '213021203120', '212031203130']
left = sides(tickets[0])[0]
choices = [p for p in book if not (book[p] >> left & 1)]
print('Read the alternating line', len(choices))
first = {u for p in choices for k in range(1, 6) for u in combinations(sorted(p), k)}

def pile(u, x):
    show = itemgetter(*u)
    return sum(1 << i for i, v in enumerate(photos) if show(v) == show(photos[x]))

print('First loads', len(first))
L = {u: pile(u, left) for u in first}
for x in [left] + [sides(t)[1] for t in tickets]:
    still = set()
    for u in first:
        need = L[u] | pile(u, x)
        if any(p.issuperset(u) and not book[p] & need for p in choices):
            still.add(u)
    first = still
    print(len(first), sorted(Counter(map(len, first)).items()))

def shadows(p, shared):
    show = itemgetter(*sorted(shared)) if shared else lambda v: ()
    return {show(v) for i, v in enumerate(photos) if book[p] >> i & 1}

def tally(pairs):
    later = {p: set() for p in book}
    for p, q in pairs:
        later[p].add(q)
    print(len(pairs), sum(len(later[p] & later[q]) for p, q in pairs))

pairs = [(p, q) for p, q in combinations(book, 2) if not book[p] & book[q]]
tally(pairs)
tally([(p, q) for p, q in pairs if shadows(p, p & q).isdisjoint(shadows(q, p & q))])
~~~

In the last count a pair only points forward in the book. Every three that work in pairs are counted just once, when the first two both point at the last.

</details>

<details>
<summary>At the other end</summary>

~~~text
          Lines in X, Y, Z, H       3,072     832     186      6
          Evenings in order    16,728,100  36,864   9,984  2,268

          Changes checked          Six apiece
          Leaves in the book       1,938
          Read the alternate line     97

          First loads              1,158
          Still in                   303      62       8      0

          Pairs and threes           656      58
          Without lookalikes         256       0
~~~

</details>

·

**PIP** I’m at your end.

**GIRL** I know.

*She takes her finger out.*
