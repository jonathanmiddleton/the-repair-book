# The last plate

[You two](you-two.md) · [Six to come](six-to-come.md) · [Rules of the post](one-still-wet.md)

With the seed already on its way, how many evenings could there still be?

Take the first five prints on the page where it came to rest. You know the page. You can see both figures on each print. Nobody’s seen the sixth.

## Eight or seven

Put the 4,096 possible lines of writers in piles by their first five figures. Deal with the left and right separately. Try the sixth on each pile. If any figure comes twice, cross out the **whole pile**. If he’d sent the seed home on one line in it he’d have done it on every one. He couldn’t have told those two apart.

Any two piles left standing on the same page give us one possible evening for every choice of a line from each. If he keeps the seed on one of the evenings in that rectangle he keeps it on all of them.

Count a page by the five he’s seen and the one he still has to take. The sixth can be on the same dance as the fifth, or later. There are **7,563 pages**.

* The biggest pile left on any page has **eight** lines. So at most **64** evenings. [Four](six-to-come.md#leave-a-peg) gives us that.
* For [the new evening](you-two.md#here-they-are) he must be in doubt about **every person**. Throw out any pile with a place where all the lines agree. The biggest pile now has **seven** lines. So at most **49** evenings. Five gives us that.

The two limits hold even if he chooses each picture after looking at the last. Fix the crease and the five prints in the order he got them. Every evening giving those prints would have led him through the same choices, including the choice of the sixth.

## Why buy the extra crease?

Here keep the orders fixed again. Suppose four pages will do the whole job. They must still cover every evening and give just one resting place on each. On **at least one** evening with the seed posted there must still be a doubt about every name.

That takes one of these piles.

~~~text
           Lines in the pile        3       4       5       6       7
           Piles                   26      50       4       4       8
~~~

They turn up on just **39** pages. Call the one he takes the loose page.

The loose page can’t have bought anything on dance I. It would give a name away. From dance II on, the two alternating lines always look the same. Put **101010101010** on the left. We’ll have to rely on the other three pages, whoever’s writing on the right.

There are 94 pages left standing for that alternating line. We know [two of them can’t do the work of three](two-evenings.md#five-prints). There are just 60 sets of three that give us at least one page for each possible right line.

Try each set with each loose page.

* If a line spoils three pages, throw out the book. Choose any line that spoils the fourth and put it on the other side. Every page has some crosses.
* If a line spoils two and another line spoils the other two, out it goes.

That leaves **78 books**.

## Three evenings to try

[Two for a left C and one for a right C](the-little-door.md#in-the-passage). Put them through one at a time.

~~~text
                                         Books left

                    212030313030             37
                    212012103030             32
                    212112103230              0
~~~

Here’s the whole test on the last one, with one of the books.

~~~text
                    1    D2 G4 F4 G5 F5  /  D5
                    2    F1 D3 F4 G5 F5  /  D5
                    3    D1 D3 D4 G5 F5  /  D5
                    4    F1 F3 D4 G5 F5  /  D5
~~~

On our evening only 3 and 4 are free of crosses on both lines. We’ll have to keep the seed on one of them.

~~~text
                              Same five prints on

         212112103230   — 3 —   203012112321   — 2 —   213030312120

         212112103230   — 4 —   203102103221   — 2 —   213030203120
~~~

On each evening at the far right **only 2** is possible.

Run a finger in from the right. On both middle evenings we’ll have to keep the seed on 2 as well. So on the top middle evening we can’t keep it on 3. On the bottom middle evening we can’t keep it on 4.

Follow the lines one more step to the left.

**Neither.**

For each test evening, start on the left. For every page left to try, look for a little chain like that, with some other page forced at the far end. When there’s one against every possible page, cross out the book.

<details>
<summary>All the piles and the three tries</summary>

Python. [Places and partners](the-little-door.md#the-three-journeys). The last few lines also check the fourteen lists on the extra page. In the program a bit in the ink stands for a cross against one possible line of writers.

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

def bits(xs):
    return sum(1 << x for x in xs)

def mask(x):
    return 1 << x

def member(x, m):
    return bool(m & mask(x))

A = int('101010101010', 2)
others = {}
full = {}
size = Counter()
pages = 0
limits = Counter()
for u in combinations(range(15), 5):
    rows = defaultdict(list)
    for x, v in enumerate(map(itemgetter(*u), photos)):
        rows[v].append(x)
    for q in range(3*(u[-1]//3), 15):
        if q in u:
            continue
        pages += 1
        marked = 0
        for g in rows.values():
            n = len(g)
            if n == 1:
                continue
            if len({photos[x][q] for x in g}) < n:
                marked |= bits(g)
                continue
            limits[q] = max(limits[q], n)
            if n > 8:
                raise AssertionError((u, q, g))
            varied = 0
            for x in g:
                varied |= x ^ g[0]
            if varied == 4095:
                size[n] += 1
                full[u, q] = None
        assert marked
        if (u, q) in full:
            full[u, q] = marked
        if not member(A, marked):
            others[u, q] = marked

print('Pages, with everyone in doubt, taking A', pages, len(full), len(others))
print('By size', sorted(size.items()))
print('Largest groups above one', [(names[q], n) for q, n in sorted(limits.items())])
assert not (full.keys() & others.keys())

def possible(w, x, y, z):
    # One line spoiling three, or two lines between them spoiling all four.
    if any(a & b & c for a, b, c in combinations((w,x,y,z), 3)):
        return False
    return not ((w & x and y & z) or (w & y and x & z) or (w & z and x & y))

threes = [(a,b,c) for a,b,c in combinations(others, 3)
          if not others[a] & others[b] & others[c]]
ink = {**full, **others}
books = [(k,a,b,c) for k in full for a,b,c in threes
         if possible(ink[k], ink[a], ink[b], ink[c])]
print('Threes, books', len(threes), len(books))

def hands(word):
    return tuple(int(''.join(str(int(c) >> shift & 1) for c in word), 2)
                 for shift in (1, 0))

@cache
def like(page, x):
    see = itemgetter(*page[0])
    v = see(photos[x])
    return [y for y, p in enumerate(photos) if see(p) == v]

def survives(book, word):
    def ready(x, y):
        return [p for p in book if not ink[p] & (mask(x) | mask(y))]

    def neighbours(p, x, y):
        return product(like(p, x), like(p, y))

    def blocked(p, x, y):
        for left, right in neighbours(p, x, y):
            for q in ready(left, right):
                if q == p:
                    continue
                if any(ready(a, b) == [q] for a, b in neighbours(q, left, right)):
                    return True
        return False

    x, y = hands(word)
    return any(not blocked(p, x, y) for p in ready(x, y))

for word in ('212030313030', '212012103030', '212112103230'):
    books = [b for b in books if survives(b, word)]
    print(word, len(books))
assert not books

take = itemgetter(3,5,10,12,13)
by_print = defaultdict(dict)
for x, v in zip(lines, photos):
    g, d, f, a, b = take(v)
    if (f, a, b) == (4, 8, 7):
        assert v[13] != 8
        group = by_print[g, d]
        assert v[14] not in group
        group[v[14]] = ''.join(map(str, x))
for key, group in sorted(by_print.items()):
    print(key, sorted(group.items()))
~~~

</details>

·

**GIRL** What if I don’t want you to know we did the same thing?

**BOY** You’ll have to ask me for a smaller piece of paper.
