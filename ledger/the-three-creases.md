# The three creases

[The boy’s post](for-me.md) · [The dance and the figures](the-little-door.md) · [The order book](the-order-book.md)

**PIP** You could do it in two.

**BOY** You’ve bent it again.

**PIP** I was only showing you.

**BOY** I know. Look how many places there are for it now.

·

Keep the same time for sending and the same time for getting it. No news in the wait. Two creases would give the boy two ways to start the photographer off. He could let him see every picture before he chooses the next, even on the same dance.

I still make it three.

## Why he can’t put a name on the seed

Suppose he finds the seed in 1 and sends it back in 1.

Try another evening on which, given a 1, he’d see exactly the same pictures. He’ll make the same choices and send back a 1 too. So a 1 has to be right on that evening as well.

**Any set of pictures he really gets has to tell him the whole evening by itself.** If there were two possible evenings he couldn’t name the writers on both. Hoping the other evening will give him a 2 won’t help. He’s just made a 1 work on it.

That’s why the [five boxes](the-little-door.md#can-we-have-one-penny-back) still cost six, however long a letter you let him send back. And why, on [Reed’s red evening](https://github.com/jonathanmiddleton/the-pond/blob/5194f61fd8ec211b6b1b771b653eca58af882ad4/letters/the-fifth-dance-count.md#the-bill-for-the-whole-ball), he still has to spend ten in red. Use that red evening throughout. We can give him the red answers whenever he’d ask for them. They’re the same on every try.

## Let’s give the two creases every chance

Play both starts on every blue evening. We only ask that **at least one** of them gets six pictures that tell the whole evening. We won’t even check whether he can work out where to put the seed.

Count six different pictures on each try. Stop him there if he wants to go on. If he doesn’t need six, make up the difference with pictures he ignores. Before leaving a dance, take any extras needed to keep six in reach. There are only three new pictures per dance still to come. If he takes a picture twice he can just look at it again.

If both starts pass up dance I, he’s finished. A line written alternately looks just the same from dance II on, whichever end you start writing at. Each place has one on the doubled scale at II.

Suppose only one start passes up I. Test the other on evenings with an alternating line. The one that passed can’t help on those.

### The first two pictures

For each start that takes a picture on I, choose G, F or D. Keep just evenings giving **0 0** on each of those first pictures. One exception. When the two choices are F and D, use **0 0** on F and **1 1** on D.

So the second picture on each try is settled. There are eleven possibilities apiece, the other pictures up to and including IV. There are only three left at V.

When both start with the same picture, take the two second choices in either order, including two the same. That’s 66 pairs. When they start differently there are 121.

### The third

Make a pile of evenings where **both second pictures** also give the same news from one evening to the next. There’s just one third choice for each start on that pile. We’ll let him choose the pair of thirds afresh on every pile.

After that give him everything. For each evening in the pile and either start we’ll allow him **any three more** that fit in time, even if he’d have to know all the names already to pick them.

Here’s how he can still get stuck. First start G1 F1. Second start D1 D2.

~~~text
              Evening           G1   F1         D1   D2

              020310303213      00   11         00   01
              003210303013      00   11         00   01
~~~

There’s no six beginning G1 F1 that will read either evening. With D1 D2 there’s a way to finish on each.

On the first evening the third picture has to be **F4**. On the second it has to be **G4**.

Either way, somebody has to have decided between them after seeing 00 and 01.

## Seventeen evenings

Try these, together with their reflections. You can exchange the two lines. On either line you can exchange *all* the writers and non-writers. This last takes each number to its distance from the full amount. The very same sets of pictures still work.

~~~text
         123021012210    020310303213    321212103330
         323030103210    132121021310    123003031210
         123100003210    212131202130    312031212130
         321212121010    321212121210    212131212130
         003210303013    323213021210    323002111210
         312213003330    312130003330
~~~

One digit per first couple in order from zero. Two for a writer on the left and one for a writer on the right.

For each evening keep every set of six that reads it among **all** the evenings. Allow the pictures within each dance in any order. For every possible first two, mark all the thirds that occur. If a start passes I, give it no marks on the alternating evenings.

First cross off every pair of starts for which one evening alone leaves neither start a mark. Then try the piles. Look for a pair of thirds that gives every evening in a pile at least one of its marks. Cross off those starts if even one pile has no such pair.

~~~text
             At I           Crossed off      Crossed off      Left
                              singly           in piles

             G G                66                 ·            ·
             G F               121                 ·            ·
             G D               115                 6            ·
             G ·                11                 ·            ·
             F F                64                 2            ·
             F D               108                13            ·
             F ·                 8                 3            ·
             D D                63                 3            ·
             D ·                 9                 2            ·

                               565                29            ·
~~~

<details>
<summary>Check the post and the seventeen</summary>

Continue the little Python count in [the order book](the-order-book.md). Each picture has a number starting at zero, G then F then D on each dance. A line’s number is what it says in binary. The alternating ones are 1365 and 2730.

When we test a pile we try even the wrong thirds, all fifteen either way. An impossible choice has no marks. The start that missed dance I gets an empty pair of first pictures and no marked thirds.

~~~python
from itertools import permutations, combinations_with_replacement
from collections import defaultdict

pages = [order(s) for s in ('D3 G4 F4 G5 F5 D5', 'F1 D3 F4 G5 F5 D5', 'D1 F3 D3 D4 G5 F5')]
def losses(x):
    return frozenset(i for i, p in enumerate(pages) if book[p] >> x & 1)

groups = Counter(losses(x) for x in range(4096))
assert max(map(len, groups)) == 1
print('Unclear lines', [groups[frozenset([i])] for i in range(3)])
bills = Counter()
for a, b in product(groups, repeat=2):
    bad = a | b
    first = min(set(range(3)) - bad)
    back = [(i + 1) % 3 if i in bad else first for i in range(3)]
    assert [i for i in range(3) if back[i] == i] == [first]
    bills[first] += groups[a] * groups[b]
print('At rest', [bills[i] for i in range(3)])

tickets = """
123021012210   020310303213   321212103330
323030103210   132121021310   123003031210
123100003210   212131202130   312031212130
321212121010   321212121210   212131212130
003210303013   323213021210   323002111210
312213003330   312130003330
""".split()

def starts(p):
    for a, b, c in permutations(p, 3):
        if a < 3 and b // 3 <= c // 3 <= min(p - {a, b, c}) // 3:
            yield (a, b), c

paths = {p: list(starts(p)) for p in book}
plays = {}
for t in tickets:
    s, u = sides(t)
    moves = defaultdict(set)
    for p in book:
        if not (book[p] >> s | book[p] >> u) & 1:
            for pair, third in paths[p]:
                moves[pair].add(third)
    for x, y in product((s, 4095-s), (u, 4095-u)):
        plays[x, y] = plays[y, x] = moves

def read(plate, x, y):
    return photos[x][plate], photos[y][plate]

def test(a, b):
    piles = defaultdict(list)
    want = (1, 1) if a[0] == 1 and b and b[0] == 2 else (0, 0)
    for (x, y), moves in plays.items():
        if read(a[0], x, y) != (0, 0):
            continue
        if b and read(b[0], x, y) != want:
            continue
        if not b and not {x, y} & {1365, 2730}:
            continue
        key = tuple(read(q, x, y) for q in (a+b)[1::2])
        if not moves[a] and not moves[b]:
            return 1
        piles[key].append((moves[a], moves[b]))
    for pile in piles.values():
        if not any(all(i in A or j in B for A, B in pile)
                   for i, j in product(range(15), repeat=2)):
            return 2
    return 0

for f, g in combinations_with_replacement(range(4), 2):
    if f == 3:
        continue
    left = [(f, i) for i in range(12) if i != f]
    right = [(g, j) for j in range(12) if j != g] if g < 3 else [()]
    pairs = combinations_with_replacement(left, 2) if f == g else product(left, right)
    counts = Counter(test(a, b) for a, b in pairs)
    print('GFD-'[f] + 'GFD-'[g], counts[1], counts[2], counts[0])
    assert not counts[0]
~~~

</details>

·

**PIP** There. I’ve pressed it out with my nail.

**BOY** I can still see it.

*He holds it sideways. There’s a small bright line where the crease was.*

**PIP** I can too.

**BOY** That counts.
