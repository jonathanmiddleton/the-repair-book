# Six each

[No pins](no-pins.md) · [The two books](the-two-books.md) · [The last plate](the-last-plate.md)

When the woman calls for no pins, I want each child to know the whole evening. A second before she calls, how many evenings could they still be choosing from? Keep the six pictures fixed in advance on each page, in dance order, with a free choice of order within a dance.

Count separately. Take the smaller number.

**Thirty-six.** And to give them that much to choose from, each child needs a book with **six creases**. Even if we let the seed go round and round when we try it by hand.

## The same line twice

Take one darkroom. The seed stays on a page. Lay out all 4,096 possible lines of twelve people. Put the ones that give the same five figures in a pile. One of these piles is the child’s choice for the left. Another, possibly the same one, for the right.

The seed will stay on the page for **every** pair in that rectangle. So on either side the sixth picture must sort out everybody in the pile. If a figure comes twice, put a cross against every line in that pile, on that page.

Now look for a blank slip. We need piles without a cross and without a single place where all the lines agree. [Reed tried them too](https://github.com/jonathanmiddleton/the-pond/blob/80ad088a6ef50396c6aaaa16b30fc9ce375ec85d/notes/the-other-slip.md). Here’s the count over the 7,563 pages. Count a new page if we change any of the first five pictures or the one still to come. Ignore rearrangements of the same five.

~~~text
                  Lines      3    4    5    6    7
                  Piles     26   50    4    4    8
~~~

Put both children in. Take just the left side of the room. We’ve got to have **exactly one** line in common between his pile and hers. If two lines did the job we could put either of them with the actual right side. Both children would still get their actual pages and see their actual prints. The woman would still get two blank pieces of paper.

The same goes for the right. The children don’t see each other’s lists. An overlap of one on each side is necessary. We still have to arrange for each child to work out which overlap it was.

There are only **34** different piles once you take out the repeats. Lay them out in pairs.

* A pile of seven never meets one of six or seven in just one line. So on either side, multiply the two sizes and you get **at most 36**. Even seven times five won’t quite do.
* There are only **two pairs** that meet in one line and give us 36. Both are sixes. The two lines where they meet are the ones [the woman found](no-pins.md).

Multiply again for both sides together. The number of evenings in the boy’s room times the number in the girl’s is at most **36 × 36**.

To have thirty-six or more apiece, we need all four sixes in the multiplication. And that settles the orders. Each of the four piles of six turns up on just one page. Here are the two pages.

~~~text
                  F2 D2 F4 G5 D5   /   F5
                  D2 F3 F4 G5 F5   /   D5
~~~

One child has to have the first, the other the second. We could change the children over. We couldn’t change the pictures.

## Five creases

Give one of the children the page they need. Call it the loose page. We’ll have to let them keep the seed on it for one of the four evenings in the passage. Let’s try to fill up a book with four other pages.

There’s no help in having two copies of a page. We could put every pair of piles either copy kept on the same page. We’re only asking for exactly one resting place per evening here. If we have spare creases we can put unused pages on them.

Try **010101010101** on the left with anybody at all on the right. The alternating lines look the same from dance II on. Both loose pages have a cross against them.

There are **94** pages without a cross against that left line. No two cover every choice on the right. There are **60** triples that do, and **7,179** sets of four.

* Try the sets of four.
* Try the triples with one page from outside the 94.

In both cases put the loose page in as well. Cross out any book where we can find an evening with a cross on every page on one side or the other. A quick way to try it is to split the book in two, in all possible ways. Can we find one line with crosses on the whole of the first part and one with crosses on the whole of the second? Allow an empty part.

## Another order

Pick one of the four evenings. Write an order on a scrap of paper.

**On this evening, keep the seed on the loose page.**

Read the order. The same order has to hold all over its rectangle of evenings. That strikes every other page off the list of choices for every evening in that rectangle.

Each time you strike off a page for an evening, strike it off for every other evening with the same five prints **on the page you’ve just struck off**. Those evenings go together too.

As soon as there’s only one page left for an evening, write another order. Keep reading until either there are no more orders or you’ve taken away the last page from some evening.

If there’s still a chance, add the orders you get for free. Try the alternating line above on the left, with all the lines in turn on the right. Whenever the crosses alone leave only one choice, write the order for that evening too.

~~~text
                                      Boy       Girl

               Cover every evening    163        309
               After the first try     39         39
               After the stripes        0          0
~~~

That’s for **one** evening with no pins. I tried the first line on both sides, then the first on the left and the other on the right. The same counts both times. Changing all twenty-four hands round exchanges the other two cases with those two. It keeps all the piles together, all the crosses in place on the changed lines, and takes orders to orders.

Neither child can manage on five. [Here’s how to do it on six](the-two-books.md).

## Try it

<details>
<summary>Python · The piles, the page orders and the five creases</summary>

One bit per line in a set of crosses. The first five pictures split all the lines into piles before we look at the last one. [Places, dances and sitters](the-little-door.md#the-three-journeys).

~~~python
from collections import Counter, defaultdict
from functools import cache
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

all_lines = (1 << 4096) - 1
striped = int('010101010101', 2)
ink = {}
blank = {}
sizes = Counter()

def piles(early):
    out = defaultdict(list)
    for x, view in enumerate(map(itemgetter(*early), photos)):
        out[view].append(x)
    return out

for early in combinations(range(15), 5):
    groups = [g for g in piles(early).values() if len(g) > 1]
    for last in range(early[-1] // 3 * 3, 15):
        if last in early:
            continue
        page = (early, last)
        crosses = 0
        for g in groups:
            if len({photos[x][last] for x in g}) < len(g):
                crosses |= sum(1 << x for x in g)
                continue
            varies = 0
            for x in g:
                varies |= g[0] ^ x
            if varies == 4095:
                sizes[len(g)] += 1
                blank.setdefault(frozenset(g), set()).add(page)
        ink[page] = crosses

print(len(ink), sizes, len(blank))
twos = set()
for u, v in combinations(blank, 2):
    if len(u & v) == 1:
        assert len(u) * len(v) <= 36
        if len(u) * len(v) == 36:
            line, = u & v
            twos.add(line)
            print(format(line, '012b'), blank[u], blank[v])
assert twos == {int('011010010110', 2), int('100101101001', 2)}

def open_on(p, x):
    return not (ink[p] >> x & 1)

def covers(book):
    # Intersections of crosses, one for every subset in binary order.
    sets = [all_lines]
    for p in book:
        sets += [s & ink[p] for s in sets]
    return not any(a and b for a, b in zip(sets, reversed(sets)))

take = [p for p in ink if open_on(p, striped)]
assert not any(ink[a] & ink[b] == 0 for a, b in combinations(take, 2))
three = [abc for abc in combinations(take, 3)
         if not ink[abc[0]] & ink[abc[1]] & ink[abc[2]]]
four = [abcd for abcd in combinations(take, 4)
        if not ink[abcd[0]] & ink[abcd[1]] & ink[abcd[2]] & ink[abcd[3]]]
print(len(take), len(three), len(four))

def books(want):
    for quad in four:
        if covers(quad + (want,)):
            yield quad + (want,)
    for p in ink:
        if p == want or open_on(p, striped) or ink[p] == all_lines:
            continue
        for trio in three:
            book = trio + (p, want)
            if covers(book):
                yield book

@cache
def index(early):
    return {x: group for group in piles(early).values() for x in group}

def stuck(book, first, extra):
    def block(p, x, y):
        see = index(p[0])
        return product(see[x], see[y])

    left = {}

    def choices(x, y):
        if (x, y) not in left:
            left[x, y] = {p for p in book if open_on(p, x) and open_on(p, y)}
        return left[x, y]

    queue = [(book[-1], *first)]
    if extra:
        for y in range(4096):
            opts = choices(striped, y)
            if len(opts) == 1:
                queue.append((next(iter(opts)), striped, y))

    kept = set()
    # New obligations go on the end as we read.
    for p, x, y in queue:
        if (p, x, y) in kept:
            continue
        for a, b in block(p, x, y):
            if p not in choices(a, b):
                return True
            kept.add((p, a, b))
            for q in choices(a, b) - {p}:
                for c, d in block(q, a, b):
                    opts = choices(c, d)
                    opts.remove(q)
                    if not opts:
                        return True
                    if len(opts) == 1:
                        queue.append((next(iter(opts)), c, d))
    return False

def crease(s):
    *early, last = s.split()
    return tuple(map(names.index, early)), names.index(last)

boy = crease('F2 D2 F4 G5 D5 F5')
girl = crease('D2 F3 F4 G5 F5 D5')
for p in (boy, girl):
    assert not open_on(p, striped)
    cand = list(books(p))
    for y in sorted(twos):
        first = min(twos), y
        rest = [b for b in cand if not stuck(b, first, False)]
        end = [b for b in rest if not stuck(b, first, True)]
        print('boy' if p == boy else 'girl', y, len(cand), len(rest), len(end))
        assert not end
~~~

</details>

<details>
<summary>Continue with the two books and the four evenings</summary>

Read the two parts together. Group lines when they give exactly the same directions, crosses and blank-slip tests on every page. Count all the pairs of lines in the groups. The last part lays out the sixes for the two darkrooms.

~~~python
# Use the photos, piles, blank, ink, open_on and crease above.

one = crease('D3 G4 F4 G5 F5 D5')
two = crease('F1 D3 F4 G5 F5 D5')
three = crease('D1 D3 F4 G5 F5 D5')
shared = [one, two, three]
his = shared + [crease('D1 F3 D3 D4 F5 G5'),
                crease('D1 D2 F4 G5 D5 F5'), boy]
hers = shared + [crease('D1 D3 D4 G5 F5 D5'),
                 crease('G1 F3 D4 G5 F5 D5'), girl]

def rows(page, words):
    maxima = [1 << (i//3) for i in page[0]]
    ans = set()
    for word in words.split():
        u = tuple(int(c, 17) for c in word)
        ans.add(u)
        ans.add(tuple(m-v for m, v in zip(maxima, u)))
    return ans

ribbon = rows(one, '1446a 12468 1246a 1246b 23466 23467 23469')
tie = rows(his[4], '01466 11466 01467 11465 00469')
bow = rows(boy, '11466')
knot = rows(hers[4], '01488 02488')
loop = rows(hers[4], '01358 03558 03568')

def cut(i, u):
    if i <= 3:
        j = u[0 if i == 1 else 1]
        _, _, f, g, h = u
        if j == 2 and h == 8:
            return 'H' if g == 8 else 'M'
        kind = 'Y' if j == 2 and f in (1, 4, 7) else 'X'
        return kind + ('+' if i == 1 and u in ribbon else '')
    if i == 4:
        return 'M' if u[2] == 2 and u[4] == 8 else 'X'
    if i == 5:
        if u not in tie:
            return '-'
        return 'Z' if u[3] == u[4] else 'A'
    return 'Z' if u in bow else '-'

def send(i, x, y):
    if i >= 5:
        if x == y == 'Z':
            return 6
        return 5 if i == 5 and '-' not in (x, y) else 1
    m = sum(s in ('H', 'M') for s in (x, y))
    if m == 2:
        return 4
    if not m:
        return 5 if i != 1 or x.endswith('+') and y.endswith('+') else 1
    if 'H' in (x, y):
        return 3 if x.startswith('Y') or y.startswith('Y') else 2
    return 1

def trim(i, u):
    if i == 5:
        return 'K' if u in knot else 'L' if u in loop else '-'
    # Page 6 acts as if D3 might be 2. It never reads D3.
    j = 2 if i == 6 else u[0 if i == 1 else 1]
    _, _, f, g, h = u
    if (j, f, g, h) == (2, 4, 8, 8):
        return 'K'
    if i == 4:
        if j == 2 and f in (3, 4, 5) and g in (5, 6, 10, 11) and h == 8:
            vals = [photos[x][hers[3][1]] for x in first_five[u]]
            return 'O' if len(set(vals)) == len(vals) else 'L'
        return '-'
    if (f, h) == (4, 8) and g in (6, 10):
        return 'T' if j == 2 else 'V'
    if j == 2 and (f, h) == (4, 8):
        if g in (5, 11):
            return 't'
        if g in (4, 12):
            return 'Y'
    return 'Y' if j == 2 and h != 8 and f in (1, 4, 7) else '-'

def return_it(i, x, y):
    if x in 'TV' and y in 'TV':
        return 6
    if 'K' not in (x, y):
        return 1
    t = y if x == 'K' else x
    if i in (4, 5):
        return 4 if t == 'O' else 5 if t == 'L' else 2
    if t in 'Tt':
        return 4
    if i == 6:
        return 1
    return 3 if t == 'Y' else 2

def check(book, tag, move):
    groups = defaultdict(list)
    for x in range(4096):
        def record(i, p):
            u = itemgetter(*p[0])(photos[x])
            g = index(p[0])[x]
            mixed = p in blank.get(frozenset(g), ())
            return tag(i, u), open_on(p, x), mixed

        groups[tuple(record(i, p) for i, p in enumerate(book, 1))].append(x)
    counts = Counter()
    out = set()
    for a, left in groups.items():
        for b, right in groups.items():
            path = [0] + [move(i, x[0], y[0]) for i, (x, y) in enumerate(zip(a, b), 1)]
            (home,) = [i for i in range(1, 7) if path[i] == i]
            assert all(path[path[i]] == home for i in range(1, 7))
            assert a[home-1][1] and b[home-1][1]
            counts[home] += len(left) * len(right)
            if a[home-1][2] and b[home-1][2]:
                out.update(product(left, right))
    assert sum(counts.values()) == 2**24
    print([counts[i] for i in range(1, 7)], len(out))
    return out

first_five = piles(hers[3][0])
x = check(his, cut, send)
y = check(hers, trim, return_it)
assert x & y == set(product(twos, repeat=2))

for p, nights in [(boy, x), (girl, y)]:
    assert len(nights) == 144
    rows_here = set().union(*(index(p[0])[i] for i in twos))
    assert nights == set(product(rows_here, repeat=2))
    for z in sorted(twos):
        pile = index(p[0])[z]
        assert len(pile) == 6
        print(itemgetter(*p[0])(photos[z]), photos[z][p[1]])
        for i in sorted(pile, key=lambda i: photos[i][p[1]]):
            print(format(i, '012b'), photos[i][p[1]])
~~~

</details>
