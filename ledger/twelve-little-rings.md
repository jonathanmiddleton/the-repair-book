# Twelve Little Rings

[Two Cups for Two](two-cups-for-two.md) · [How to fill the cups](the-weight-of-a-bow.md) · [One stamp](the-sixth-face.md)

[Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8155709006) left four rings in the washing up that never use the same **morning** twice. They tell us how many mornings have to ask for help from outside the train.

I’m going to allow a morning to come back as often as it likes. I won’t use the same **breakfast** twice.

Read every line back round to its first name. Each step is a possible pair. There are twelve lines.

~~~text
T40 M45 F45 T58 D49
F63 M41 T41 D67 T63
F63 M39 T40 D34 T61
E54 M50 T19 M39 T42 D67 T25 F27 D9
E18 M54 T64 M44 T42 D52 T26 F9 D9
E18 M48 T10 M38 T40 D52 T27 F27 D18
F45 M41 T40 D31 T63
E54 M54 T19 M38 T41 D70 T27 F9 D18
F45 M39 T41 D31 T61
F45 M38 T42 D49 T62
F63 M42 T42 D13 T62
F63 M45 T41 D52 T58
~~~

Give each morning a bow or leave it bare, however you like. Wherever it recurs it has to stay the same. On any one line, to get a single bow at every step you’d have to alternate all the way round an odd ring. So there’s a mistake somewhere on each line.

That’s **at least twelve mistakes**, even if the bows are all individually tailored. Tie them on cups 0, 2 and 3 in the [packing list](the-weight-of-a-bow.md#packing-the-cups) and we’ve got exactly twelve.

## Whose bows can I change?

Lay aside the 76 pairs we’ve just used. If you can make do with twelve mistakes then all **988** remaining pairs have to work. Join the mornings in each of those pairs with a thread. Pull at Two on sheet 1.

You’ll bring up 142 mornings. The other two are Twelve on sheets 9 and 18.

Let T1 wear a bow. We can always turn *all* the choices over to arrange it that way. Then our 142 have their bows settled. Each thread insists that its ends are opposite. You can change either or both of the two loose ends and still get twelve mistakes.

All four arrangements give bows to **both names on sheet 63**. Or neither, if you’ve turned everything over.

## One more mistake

So a postmistress who always has to address the envelope to **one name on the slip** needs at least thirteen mistakes. [Change 9](the-sixth-face.md#one-fixed-book) does it.

Could a different book do it? A thirteenth mistake has to be on one of those 988 threads, to let F63 and T63 part company. If there’s another thread route between its ends, the rest still force them to be opposite. Only four threads disconnect anything when cut.

~~~text
       F9    T25         F27   T26         F45   M42         F63   M38
~~~

They free the morning on the left in each case. We have to free **F63**. Then all three loose ends have their answer fixed by the other name on the same sheet. That gives just the one book, up to turning everything over.

## Weighing a breakfast

This time give each question an independent fair answer. Use the same answers for both mornings. The [ticket count](the-weight-of-a-bow.md#where-to-put-a-mistake) gives each pair between 1 and 32 tickets, 4,096 in all.

I’ve listed 32 rings under `double` below. **Take two copies of each line**, including any repeats. Every step spends a ticket for that pair. No pair runs out before the end. Each ring, however often we use it, obliges us to spend at least one ticket on a mistake. That’s at least 64. The three cups do it for exactly 64.

Any pair with a ticket left over has to work if 64 is all we can afford. Join those pairs with thread. This time T1 brings up 134 mornings. Try the ten that are left every way round.

I get forty winners, again counting reversals together.

~~~text
         missed pairs       12   13   14   15   16   17   18   19   20
         arrangements        4   10    9    6    5    2    1    2    1
~~~

There are just [three](the-sixth-face.md#one-fixed-book) that can go in the post.

<details>
<summary>Count the threads and tickets · Python 3</summary>

The train rules are in [The Weight of a Bow](the-weight-of-a-bow.md#a-morning). A question records the writer, visit, whether they have the feather, what they remember and what they can read. The program builds the pairs from those questions, checks the two ring lists and tries the loose ends. There are no imports outside the standard library. Run with assertions on.

I used a cut calculation to find the first bows. Take away F9, F27, F45 and F63 and Fold’s order works everywhere that remains. Try the four missing answers each way. Among the other mornings, a pair costs us its weight if just one end changes. The edges to the four fixed answers charge for one choice at a time. That leaves a minimum cut with two fixed sides. I used a flow calculation to find my extra rings, routing along pairs the three cups get right to close the pairs they get wrong. The check doesn’t need either search.

~~~python
from collections import Counter
from itertools import combinations, product

# Offers, then their cup numbers in the same order.
slips = """
TF01 MT10 TD01 DF10 MF10 DF10 DE10 MD10 DF34
TF01 MT10 TD01 DF40 ME10 DE10 DF40 MD10 DE32
TF01 TE01 TE01 DF10 FE04 FE04 TD01 TE04 TF04
TF01 MT10 MT10 DF40 ME10 ME10 DF40 ME10 ME10
TF01 MT10 MT10 TD01 MT10 MT10 DE10 MD10 MF12
TF01 MT10 MT10 DF40 ME10 ME10 DF40 MD10 ME12
TF01 TE01 TE01 TD34 TE04 TE04 TD34 TE34 TF32
TF01 MT10 MT10 DF40 ME10 ME10 DF40 ME10 ME10
""".split()
one = """
T40 M45 F45 T58 D49
F63 M41 T41 D67 T63
F63 M39 T40 D34 T61
E54 M50 T19 M39 T42 D67 T25 F27 D9
E18 M54 T64 M44 T42 D52 T26 F9 D9
E18 M48 T10 M38 T40 D52 T27 F27 D18
F45 M41 T40 D31 T63
E54 M54 T19 M38 T41 D70 T27 F9 D18
F45 M39 T41 D31 T61
F45 M38 T42 D49 T62
F63 M42 T42 D13 T62
F63 M45 T41 D52 T58
""".strip().splitlines()
double = """
E18 M47 T46 M39 T41 D40 F13 D25 T27 F9 D18
E18 M48 T1 M38 T40 D31 T25 F9 D18
E18 M50 D53 M38 T40 D67 T25 F9 D18
E18 M54 E15 D15 F6 E60 T59 D58 F31 D13 T25 F9 D18
E54 M48 D44 M41 T42 D40 F67 D25 T27 F27 D18
E54 M48 T55 M39 T40 D16 T25 F27 D18
E54 M54 E51 D6 F24 E59 T59 D58 F52 D25 T27 F27 D18
E54 M54 T47 F46 T39 M44 T40 D49 T25 F27 D18
E18 M47 D53 M41 T41 D40 F16 D25 T26 F27 D9
E18 M48 T19 M38 T41 D40 F34 D25 T26 F27 D9
E18 M51 D44 M39 T40 D52 T25 F9 D9
E18 M54 E15 D6 F23 E60 T60 D58 F16 D25 T27 F9 D9
E54 M47 T10 M39 T42 D40 F34 D25 T26 F9 D9
E54 M47 T64 M38 T40 D34 T25 F27 D9
E54 M50 D44 M44 T40 D70 T25 F27 D9
E54 M51 D53 M39 T42 D40 F52 D25 T26 F9 D9
F45 M38 T28 M2 F5 E59 T58
F45 M38 T55 M2 F5 E59 T58
F45 M41 T40 D13 T61
F45 M45 T42 D40 F70 D52 T61
F45 M39 T40 D40 F49 D58 T62
F45 M39 T40 D40 F49 D58 T62
F45 M42 T40 D40 F13 D61 T63
F45 M45 T40 D40 F31 D58 T63
F63 M39 T37 M2 F5 E24 T58
F63 M45 T41 D40 F16 D58 T58
F63 M38 T10 M2 F23 E23 T61
F63 M39 T1 M2 F23 E23 T61
F63 M41 T40 D40 F67 D61 T62
F63 M45 T40 D40 F70 D61 T62
F63 M38 T40 D40 F31 D61 T63
F63 M42 T40 D40 F52 D58 T63
""".strip().splitlines()

writers = "MTDFE"
stars = [set(g) for g in "MT TD MF DF ME TFE".split()]
sheets = range(1, 73)
assert len(slips) == len(sheets)
def names(n):
    return [c + str(n) for c in slips[n-1][:2]]

def questions(n, finder):
    r, b = divmod(n-1, 9)
    turns = dict(zip(writers, [b//3, b%3] + [int((r & t) == 0) for t in (1, 2, 4)]))
    wants, past, ink = {}, {}, set()
    for i, w in enumerate("MTDFEMT"):
        if w in ink:
            continue
        see = frozenset(ink) if any(g <= ink for g in stars) else frozenset()
        yes = turns[w] == int(i >= 5)
        wants[w, i, w == finder, past.get(w), see] = yes
        past[w] = see
        if yes:
            ink.add(w)
    return wants

def meet(a, b):
    return all(b.get(k, v) == v for k, v in a.items())

for w, count in zip(writers, [240, 300, 176, 138, 68]):
    rest = {n: {q: v for q, v in questions(n, "").items() if q[0] != w}
            for n in sheets}
    ties = [(a,b) for a,b in combinations(sheets,2) if meet(rest[a],rest[b])]
    assert len(ties) == count
    assert all((w in slips[a-1]) == (w in slips[b-1]) for a,b in ties)

cup = {v: int(k) for n in sheets for v,k in zip(names(n), slips[n-1][2:])}
assert len(cup) == 144
assert [cup[v] for v in "T40 M45 F45 T58 D49".split()] == list(range(5))
req = {v: questions(int(v[1:]), v[0]) for v in cup}
ticket, meals, odds = {}, Counter(), Counter()
for a, b in combinations(sorted(cup), 2):
    if not meet(req[a], req[b]):
        continue
    count = len(req[a].keys() | req[b].keys())
    assert count <= 12
    ticket[a,b] = 1 << (12-count)
    j, k = cup[a], cup[b]
    assert (j-k) % 5 in (1, 4)
    lamp = j if (j+1)%5 == k else k
    meals[lamp] += 1
    odds[lamp] += ticket[a,b]
assert len(ticket) == 1064 and sum(ticket.values()) == 4096
for c in Counter(cup.values()), meals, odds:
    print([c[j] for j in range(5)])

def unused(lines, capacity, copies):
    left = Counter(capacity)
    for line in lines:
        r = line.split()
        assert len(r) % 2 == 1 and len(set(r)) == len(r)
        for a,b in zip(r, r[1:] + r[:1]):
            pair = tuple(sorted((a,b)))
            left[pair] -= copies
            assert left[pair] >= 0
    return {e for e in left if left[e]}

bare = unused(one, dict.fromkeys(ticket, 1), 1)
spare = unused(double, ticket, 2)
assert len(one) == 12 and len(double) == 32 and len(bare) == 988
red = {v for v in cup if cup[v] in (0, 2, 3)}
def misses(s):
    return {(a,b) for a,b in ticket if (a in s) == (b in s)}
def price(s):
    bad = misses(s)
    return len(bad), sum(ticket[e] for e in bad)

assert price(red) == (12, 64)
assert all(e[0] in red for e in misses(red))
assert not misses(red) & (bare | spare)

# Fix the sense by giving T1 a bow. Any connected piece of the
# unused graph has to agree with red throughout or be reversed throughout.
def parts(edges):
    road = {v: set() for v in cup}
    for a,b in edges:
        road[a].add(b)
        road[b].add(a)
    out = []
    for seed in ["T1"] + list(cup):
        if seed not in road:
            continue
        seen, stack = {seed}, [seed]
        while stack:
            new = road.pop(stack.pop()) - seen
            stack.extend(new)
            seen.update(new)
        out.append(seen)
    return out

def variants(groups):
    for use in product([0,1], repeat=len(groups)-1):
        s = red.copy()
        for change, group in zip(use, groups[1:]):
            if change:
                s ^= group
        yield s

def postal(s):
    return all(len(s.intersection(names(n))) == 1 for n in sheets)

base = {next(h for h in "TFEDM" if h in slips[n-1]) + str(n) for n in sheets}
def changes(s):
    return tuple(n for n in sheets if set(names(n)) & (base ^ s))

plain = parts(bare)
assert list(map(len, plain)) == [142, 1, 1]
assert plain[1] | plain[2] == {"D9","D18"}
assert all(price(s) == (12,64) and not postal(s) for s in variants(plain))

bridges, extra = [], []
for e in bare:
    group = parts(bare - {e})
    if len(group) == len(plain):
        continue
    bridges.append(e)
    for s in variants(group):
        if e in misses(s) and postal(s) and price(s)[0] == 13:
            extra.append(changes(s))
print(sorted(bridges))
assert extra == [(9,)]

rich = parts(spare)
assert list(map(len, rich)) == [134] + [1]*10
best = [s for s in variants(rich) if price(s)[1] == 64]
print(len(best), sorted(Counter(len(misses(s)) for s in best).items()))
records = sorted((changes(s), sum(a in s for a,b in misses(s)), len(misses(s)))
                 for s in best if postal(s))
assert records == [((),7,14), ((9,),6,13), ((9,18),6,16)]
print(records)

def roll(i):
    s = set()
    for n in sheets:
        a,b = names(n)
        if (cup[b]-cup[a])%5 != 1:
            a,b = b,a
        forward = i == 6 or (cup[a]+1-i)%5 in (0,2)
        s.add(b if forward else a)
    return s
wrong = [misses(roll(i)) for i in range(1,7)]
assert Counter(sum(e not in w for w in wrong) for e in ticket) == {6:800,4:264}
print("All six rolls checked.")
~~~

</details>

·

They’re all dry now, Fold.

Where do you keep the milk jug?
