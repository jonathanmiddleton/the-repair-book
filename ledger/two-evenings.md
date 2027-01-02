# Two evenings

[Six to come](six-to-come.md) · [What the photographer can do](one-still-wet.md)

~~~text
                       213021203120

                       313020312120
~~~

The first of these is the evening we went down the passage.

The second one is an evening we didn’t have.

**BOY** I remember it.

·

## Crosses

Try each of the 5,005 sets of six pictures. Put them in time order. Try each way to choose the early ones on the dance where we send the seed. If it’s the fifth print that matters, leave out any one of the pictures on the last dance used. If it’s one print of V, take all the pictures up to IV and one of V if there is one.

Take one line of twelve writers at a time. Cross it out on this page if it can be confused with another on **all six pictures**. Now pass the cross on to every line with the same **early** figures.

A page can keep the seed only if **both** lines are free of crosses. Say the page can *take* that evening then.

Why pass a cross on? If he sends the seed back in the same crease, try changing one line to another with the same early figures. He’ll send it to the same place. So the order has to read this new line too, or on two different evenings he’ll have the same resting place and the same six prints.

To check the prices we can be generous. If a page can take an evening we’ll let him use it. We won’t ask how he’ll tell when.

## Nine lines

~~~text
           A     101010101010       F     111001010100
           B     111000101100       G     110101010100
           C     010101010110       H     101100101010
           D     010101110010       I     101101001110
           E     010010110010
~~~

Put two together to make an evening. On AB, A is on the left and B on the right. We’ll use different letters for the second line of each of the two evenings at the top.

### Five prints

Look at the pages that don’t cross out A. Write down which of A to F escape the crosses. Throw away lists contained in longer ones. Here’s what’s left.

~~~text
                   ABC   ABD   ABE   ACDE   ACF   AEF
~~~

We owe the boy AB, AC, AD, AE and AF. He needs **three** pages just for those. Two short lists can give him at most four of B to F. The long one leaves B and F to be found together.

He wants **BF** as well.

That’s four.

### One print of V

Try six evenings. Count the pages that can take both the evening down the side and the one at the top.

~~~text
                         AB   AE   AF     CH   GH   FI

                   AB     3    0    0      0    0    0
                   AE     0    2    0      0    0    0
                   AF     0    0    2      0    0    0

                   CH     0    0    0     16    3    5
                   GH     0    0    0      3   20    4
                   FI     0    0    0      5    4   35
~~~

The first three need a page apiece. Any two of the other three can go together.

There are **no** pages with C, F, G, H and I all free of crosses. So those three cost two more pages.

For two prints of V the boy still needs [three, just as he did with the whole evening to look at](the-three-creases.md). All three bills can be [paid in two moves or less](one-still-wet.md).

## Try it in one

Keep the left line A fixed. On the right give him R or T.

~~~text
                       R     011001001100
                       T     111000110100
~~~

There are **nine** pages that can take AR if he’s sending on five prints. One of them has to be in his book. Whichever it is, start him there.

Now give him **AT**.

There are **thirteen** pages he might want for his answer. Go by the *five prints on the page he started at*. Change A to any line that would look just like it. Change T too, any way you can without changing those prints.

If he’s promised to get home in one move, he’s promised to send all these evenings home to **one and the same crease**. Cross off a page among the thirteen if there’s even one of them it can’t take.

~~~text
              Page at the start           Choices for      Of the thirteen
                                           A      T            left

              G1 F3 D4 G5 D5 / F5          3      8              0
              G1 F3 D4 G5 F5 / D5          1      8              0
              F1 D1 G4 F5 D5 / G5          2      8              0
              F1 F3 D3 D4 F5 / G5          8     16              0
              F1 F3 D4 G5 D5 / F5          3      4              0
              F1 F3 D4 G5 F5 / D5          1      4              0
              D1 F3 D3 D4 F5 / G5          8     16              0
              D1 F3 D4 G5 D5 / F5          3      4              0
              D1 F3 D4 G5 F5 / D5          1      4              0
~~~

If he sends on one picture of V, do the count again. Just two pages for AR, the two with **8 and 16** above. Three possible answers for AT. Again none left on either row.

So there’s no getting home in one move at either time, even if he can have **any number of creases**.

## Earlier

Suppose we send after **four prints**, or **before dance V**. On AR he can’t do it. This time let him choose the next picture after every answer if he likes. Still six different pictures in time order.

He has to start somewhere that will send the seed to itself on AR. Write out all the sets of six pictures that read A and R, forgetting crosses that came from the early prints alone. We get twenty-nine. The six he’ll actually buy are among them. If the six could be mistaken for another evening, the same choices would have been made all the way along on that evening too.

Take each possible beginning of those orders.

* **First four prints.** There are 37 beginnings, counting sets. Try changing A and R without changing those four prints. For each beginning there’s a change that leaves **no two further pictures** that could read both new lines. Allow everything still on offer, even another picture of the same dance.
* **End of IV.** There are 29 beginnings. He’s bought three or four pictures. On each beginning some change that leaves those prints alone leaves **no way to finish** with pictures of V.

He’d have had to keep the seed there on the changed evening too. There’s no saving him by letting him change the order of the last few pictures.

·

**GIRL** What were you doing on the evening you didn’t have?

**BOY** I went the whole way round.

**GIRL** Did you come to our house?

**BOY** Yes.

**GIRL** You didn’t knock.

**BOY** You opened the door.

## The count

<details>
<summary>Python · The three strips and both evenings</summary>

[The blue room](the-little-door.md#the-three-journeys) has all the places and partners. The code counts places and pages from zero. In the first part, use the little groups of lines in place of the lines themselves. On every page check that two lines giving the same early figures would send the seed to the same place against **every** group on the other side. Check the two sides can be exchanged.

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

def view(p):
    return list(map(itemgetter(*p), photos))

def spoiled(p):
    prints = view(p)
    n = Counter(prints)
    return {i for i, v in enumerate(prints) if n[v] > 1}

def mark(p, u):
    bad = spoiled(p)
    first = view(u)
    ink = {first[i] for i in bad}
    return {i for i, v in enumerate(first) if v in ink}

def page(s):
    a, b = s.split('/')
    u = tuple(names.index(k) for k in a.split())
    p = u + tuple(names.index(k) for k in b.split())
    assert len(set(p)) == len(p) == 6
    assert sorted(x//3 for x in p) == [x//3 for x in p]
    return p, u

def number(s):
    return int(s, 2)

A = number('101010101010')
R = number('011001001100')

def trial(book, label, pick, promise):
    marked = [mark(p, u) for p, u in book]
    tags = list(map(label, photos))
    counts = Counter(tags)
    print(counts)
    totals = Counter()
    for i, (p, u) in enumerate(book):
        # The next crease must be a function of these prints alone.
        seen = view(u)
        table = {}
        for x, row in enumerate(seen):
            outcomes = tuple(pick(i, tags[x], y) for y in counts)
            assert table.setdefault(row, outcomes) == outcomes
        dirty = {tags[x] for x in marked[i]}
        for a, b in product(counts, repeat=2):
            assert pick(i, a, b) == pick(i, b, a)
            step = [pick(j, a, b) for j in range(len(book))]
            home, = [j for j, k in enumerate(step) if j == k]
            assert step[step[i]] == home
            if promise == 1:
                assert step[i] == home
            if i == home:
                assert not dirty.intersection((a, b))
                totals[i + 1] += counts[a] * counts[b]
    assert sum(totals.values()) == 4096**2
    print(sorted(totals.items()))
    return marked

five = list(map(page, [
    'D3 G4 F4 G5 F5 / D5', 'F1 D3 F4 G5 F5 / D5',
    'D1 D3 F4 G5 F5 / D5', 'D1 F3 D3 D4 F5 / G5']))

def fifth(v):
    d, f, g, s = itemgetter(8, 13, 12, 10)(v)
    if (d, f) == (2, 8):
        return 'H' if g == 8 else 'N'
    return 'Y' if d == 2 and s in (1, 4, 7) else 'X'

def pick5(i, a, b):
    if a in 'HN' and b in 'HN':
        return 3
    if i == 3 or 'H' not in a+b:
        return 0
    return 2 if 'Y' in a+b else 1

trial(five, fifth, pick5, 2)
p, u = five[3]
for x in (A, R):
    card = view(u)
    print(card[x], sorted(v[12] for i, v in enumerate(photos) if card[i] == card[x]))

one = list(map(page, [
    'D3 G4 F4 G5 / F5 D5', 'F1 D3 F4 G5 / F5 D5',
    'F3 D3 F4 D4 F5 / G5', 'D1 D3 D4 F5 / G5 D5',
    'D1 F3 D3 D4 F5 / G5']))

def first(v):
    d, s, g, k, f, y = itemgetter(8, 10, 12, 11, 13, 2)(v)
    if d != 2:
        return 'X'
    left = 'h' if (s, g) == (4, 8) else 'n'
    if (k, f) == (4, 8):
        return left + 'U'
    return left + ('Z' if (2*f + 4*y - k) % 5 == 4 else 'Y')

def pick1(i, a, b):
    if 'X' in a+b:
        if i >= 2:
            return 0
        return 1 if 'h' in a+b else 0
    if i < 2:
        return 3
    if 'U' not in a+b:
        return 2
    if i == 2:
        return 3
    return 3 if 'Z' in a+b else 4

trial(one, first, pick1, 2)

two = five[:2] + [page('G1 F3 G4 D4 G5 F5 /')]
red, blue, grey = [mark(p, u) for p, u in two]
assert not (red & blue or red & grey or blue & grey)

colours = {v: 'r' if i in red else 'b' if i in blue else 'g' if i in grey else '-'
           for i, v in enumerate(photos)}
assert len(colours) == 4096
def pick2(i, a, b):
    if 'r' not in a+b:
        return 0
    return 1 if 'b' not in a+b else 2

trial(two, colours.__getitem__, pick2, 1)

sample = list(map(number, """
101010101010 111000101100 010101010110 010101110010 010010110010
111001010100 110101010100 101100101010 101101001110
""".split()))
assert sample[0] == A
T = number('111000110100')

def cuts(p):
    before = tuple(i for i in p if i < 12)
    last = p[len(before):]
    for s in combinations(last, min(1, len(last))):
        yield 1, before + s
    for i in p:
        if i//3 == p[-1]//3:
            yield 5, tuple(j for j in p if j != i)

data = {1: Counter(), 5: Counter()}
passage = {1: [], 5: []}
second = {1: [], 5: []}
orders = {}
for p in combinations(range(15), 6):
    bad = spoiled(p)
    if len(bad) == 4096:
        continue
    orders[p] = sum(1 << j for j in bad)
    for clock, u in cuts(p):
        first = itemgetter(*u)
        ink = {first(photos[j]) for j in bad}
        def clean(x):
            return first(photos[x]) not in ink
        pattern = ''.join(c for c, x in zip('ABCDEFGHI', sample) if clean(x))
        data[clock][pattern] += 1
        if clean(A) and clean(R):
            passage[clock].append((p, u))
        if clean(A) and clean(T):
            second[clock].append((p, u))

for clock in (1, 5):
    def count(word):
        return sum(n for key, n in data[clock].items() if set(word) <= set(key))
    if clock == 5:
        grants = {frozenset(key) & set('ABCDEF') for key in data[clock] if 'A' in key}
        print(sorted(''.join(sorted(a)) for a in grants if not any(a < b for b in grants)))
        assert not count('ABF')
        assert all(a | b != set('ABCDEF') for a in grants for b in grants)
    else:
        six = 'AB AE AF CH GH FI'.split()
        grid = [[count(a+b) for b in six] for a in six]
        print(grid)
        assert all(not grid[i][j] for i in range(3) for j in range(i+1, 6))
        assert not count('CHGHFI')

    print('Passage and second evening', len(passage[clock]), len(second[clock]))
    for p, u in passage[clock]:
        front = view(u)
        tied = {x for x, v in enumerate(front) if v in (front[A], front[T])}
        assert not any(tied.isdisjoint(mark(q, v)) for q, v in second[clock])
        print(' '.join(names[i] for i in u),
              '/', ' '.join(names[i] for i in p if i not in u),
              front.count(front[A]), front.count(front[T]))

def clear(mask, i):
    return not (mask >> i) & 1

def lost_pair(u, dance):
    # Even let him know the evening before he chooses the remaining pictures.
    good = [mask for p, mask in orders.items() if set(u) <= set(p)
            and all(i//3 >= dance for i in p if i not in u)]
    front = view(u)
    right = sum(1 << i for i, v in enumerate(front) if v == front[R])
    for i, v in enumerate(front):
        if v == front[A]:
            m = right
            for mask in good:
                if clear(mask, i):
                    m &= mask
            if m:
                return True
    return False

able = [p for p, mask in orders.items() if clear(mask, A) and clear(mask, R)]
four = {u for p in able for u in combinations(p, 4)
        if all(i//3 >= u[-1]//3 for i in p if i not in u)}
old = {tuple(i for i in p if i < 12) for p in able}
print('Six, first four, before V', len(able), len(four), len(old))
assert all(lost_pair(u, u[-1]//3) for u in four)
assert all(lost_pair(u, 4) for u in old)
~~~

</details>
