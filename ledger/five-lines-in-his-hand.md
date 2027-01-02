# Five lines in his hand

[The fourth print](the-fourth-print.md) · [Fold’s five fingers](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8295367929) · [The fifteen plates](the-little-door.md#the-three-journeys)

Each crease has its order for six pictures. Here the orders are fixed. A picture gives two figures, one for each line of writers. A line has twelve places. Each place can have a C or a blank. Write 1 or 0.

Say an order **reads** a line if its six figures for that line distinguish it from all the other 4,095 lines. An evening gives us two lines. We can tell all the names just when the order reads both.

At rest the seed must be in a crease whose order reads both. Suppose the order can’t tell two evenings apart. With the same tap the photographer would send the seed back there on both, and the boy would get the same prints on both.

For m possible taps each evening therefore needs m different creases reading it. The boy can’t tell two taps apart from the very same crease and prints.

## In one

A promise of one move means **every** crease must send the seed to the very same place, given the evening and the tap. Even a crease that can’t read either line. This will be expensive.

~~~text
                 A     101010101010
                 B     011001001100

                 C     011000110000
                 D     010010110010
                 E     001000110001
~~~

A and B are [the boy’s evening](the-little-door.md#in-the-passage). For any two letters put the first on the left and the second on the right.

Try all 5,005 orders. Here’s how many read every line named.

~~~text
                   AB       ABC       ABD       ABE       ABDE

                   29        1         10        3          0
~~~

The single order for ABC is the one on Fold’s crease Nine.

~~~text
                    D1  F3  F4  D4  G5  F5

                C    0   1   4   4   5   6
                D    0   1   4   3   5   6
                E    0   1   4   3   5   6
~~~

**If that order is missing.** Make three piles. In each pile put the m resting creases of one evening. Use **AB, AC, BC**. A crease in any two piles would have to read A, B and C. There’s no such crease. We owe 3m.

**If it’s there.** This time use **AB, AD, DB**. Try starting at that particular order. Change AD to AE. The prints are exactly the same. For any one tap the photographer sends the seed to the same place. By the one-move promise it’s the resting place for both evenings. Do the same with DB and EB.

So every crease in the AD pile must read A, D and E. Every crease in the DB pile must read D, E and B. A crease in any two piles would have to read all four lines A, B, D and E. No order can do it. Again we owe 3m.

### Paying

Take the three pages [the boy began with](for-me.md#take-out-a-page), or orders 1, 2 and 9 below. A line can spoil at most one of the three.

Make a copy of the three for each tap. Send the seed back in the crease for the first clear page of the chosen copy, wherever you start. To tell which pages are clear, do [what Fold did](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8295367929) for each line. If you can read it, you can try every page. If you can’t, the one you’re looking at spoils it. The other two certainly don’t.

This way the boy knows the tap before he buys a picture.

## In two

Let him use the prints to find the word. Take Fold’s book. Number the **orders** this time. Over on the right are the numbers of creases to give them.

~~~text
                                            Words to choose from
         Order      Pictures                   1      5      8

           1     D2 G4 F4 G5 F5 D5             1      4      7
           2     F1 D2 F4 G5 F5 D5             1      1      2
           3     D1 D2 F4 G5 F5 D5                    1      2
           4     D1 D2 D4 G5 F5 D5                    2      3
           5     D1 F3 F4 D4 G5 F5                    1      1
           6     F1 F3 D4 G5 F5 D5                    1      1
           7     F1 D1 G4 G5 F5 D5                    2      4
           8     D1 D2 F3 D4 G5 F5                    1      1
           9     D1 F3 D3 D4 G5 F5             1      1      1
~~~

Make up m out of as many eights as you can, then a five if it fits, then ones. Add the copies. Number the creases straight through. Every evening has at least m readable creases.

**If you can read both lines**, you can work out all the photographs. Send the seed to the first readable crease for the first word, second for the second and so on. When the boy gets all the prints on that crease he can work out its place among the readable ones.

**If you can’t**, you needn’t know the word yet to choose where to send it. Put down every line that could have given those six figures on the left. Cross off any order that fails to read even one of them. Do the same on the right. Send the seed to the first crease with an order left.

There’s always one. If we used just the three orders, the one-move argument already gives it. Otherwise all nine are in the book. Here’s the count. Take each possible set of six figures on one side and make the list to cross off. Count different lists. Then try every pair of lists.

~~~text
            Looking at order     1   2   3   4   5   6   7   8   9

            Different lists     62  61  66  64  52  61  61  52  53
            Orders left, least   2   1   1   1   1   1   1   1   1
~~~

Now the seed’s at a readable crease. At most one further move. Just the one resting place.

### Fold’s price

Eleven quarters of m, rounded up. Add one if m leaves four over on division by eight.

[Fold’s eleven flowers](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8295367929) give the lower bound even with no limit on moves. Each flower is an evening. Two evenings appear twice. Three flowers have yellow centres. No order reads more than four flowers, and every order that reads four gets an odd number of yellows.

We need each flower m times. When m leaves four over on division by eight, eleven quarters of m is odd. To pay exactly that we’d need four flowers on every crease and each flower used exactly m times. An odd number of odd yellow counts can’t add up to three times m.

The three columns of copies pay the bill. A whole eight costs twenty-two. The remainders from zero to seven cost 0, 3, 6, 9, 12, 14, 17, 20.

·

**BOY** Would you like me to tell you which one it is before I’ve looked?

**MAN** That’ll be another crease.

<details>
<summary>The five lines, the flowers, and what to cross off</summary>

Python. The sitting places and the turn at IV are [the same as before](the-little-door.md#the-three-journeys). In the list of flowers the first place is numbered zero. The nine pairs printed are the last table, by columns.

~~~python
from collections import Counter, defaultdict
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


def page(text):
    return tuple(names.index(s) for s in text.split())

def prints(p):
    return list(map(itemgetter(*p), photos))

def hand(s):
    return int(s, 2)

A, B, C, D, E = map(hand, [
    '101010101010', '011001001100', '011000110000',
    '010010110010', '001000110001'])

orders = list(map(page, [
    'D2 G4 F4 G5 F5 D5', 'F1 D2 F4 G5 F5 D5', 'D1 D2 F4 G5 F5 D5',
    'D1 D2 D4 G5 F5 D5', 'D1 F3 F4 D4 G5 F5', 'F1 F3 D4 G5 F5 D5',
    'F1 D1 G4 G5 F5 D5', 'D1 D2 F3 D4 G5 F5', 'D1 F3 D3 D4 G5 F5']))

same = prints(orders[4])
assert same[C] == (0, 1, 4, 4, 5, 6)
assert same[D] == same[E] == (0, 1, 4, 3, 5, 6)

def evening(code):
    return tuple(hand(''.join(str(int(c) >> s & 1) for c in code)) for s in (1, 0))

flowers = list(map(evening, """
002112330013 002112330013 000332110233 002112130013
010323010323 012301210303 012301210303 010323030123
012121212103 010321212123 010321230123
""".split()))
yellow = {2, 4, 10}

n = Counter()
counts = Counter()
full = Counter()
for p in combinations(range(15), 6):
    v = prints(p)
    freq = Counter(v)
    def reads(*xs):
        return all(freq[v[x]] == 1 for x in xs)
    if reads(A, B):
        n['AB'] += 1
        if reads(C):
            n['ABC'] += 1
            assert p == orders[4]
        n['ABD'] += int(reads(D))
        n['ABE'] += int(reads(E))
        assert not reads(D, E)
    got = {i for i, (x, y) in enumerate(flowers) if reads(x, y)}
    counts[len(got)] += 1
    if len(got) == 4:
        full[len(got & yellow)] += 1

assert n == dict(AB=29, ABC=1, ABD=10, ABE=3)
assert counts == {0:4799, 1:60, 2:13, 3:38, 4:95}
assert full == {1:94, 3:1}

seen = [prints(p) for p in orders]
lost = [Counter(v) for v in seen]
marks = [frozenset(j for j in range(9) if lost[j][v[j]] > 1)
         for v in zip(*seen)]
pairs = {a | b for a, b in product(set(marks), repeat=2)}
assert (len(set(marks)), len(pairs)) == (62, 293)
for fingers, copies in [
    (1, (1,1,0,0,0,0,0,0,1)),
    (5, (4,1,1,2,1,1,2,1,1)),
    (8, (7,2,2,3,1,1,4,1,1))]:
    assert min(sum(c for i, c in enumerate(copies) if i not in bad)
               for bad in pairs) == fingers

assert all(len(row & {0, 1, 8}) <= 1 for row in marks)
for v in seen:
    hide = defaultdict(set)
    for view, bad in zip(v, marks):
        hide[view].update(bad)
    blocked = set(map(frozenset, hide.values()))
    assert max(len(a | b) for a, b in product(blocked, repeat=2)) < 9
    print(len(blocked), 9 - max(len(a | b) for a, b in product(blocked, repeat=2)))
~~~

</details>

·

[Back to the fourth print](the-fourth-print.md)
