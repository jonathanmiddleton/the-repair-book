# Three at a time

[The coat](give-us-your-arm.md) · [The two counters](the-two-counters.md) · [The cards](the-guards-drawer.md)

Here’s a way to check the count. Put the four pieces together, in order. Run with Python 3.10 or later in the same directory as `the-guards-drawer.md`. That’s the only file it reads.

## A tray

Three things. The lights so far, the handful of receipts and the list of passengers still together. Start at the top of each card and bring everybody along. After a dot keep settling the unknown prints from the lowest up.

Every possible finish has to be an old finish. Nobody’s got two receipts for the same pair in one journey, so a set will do.

<details>
<summary>2,579 tallies used in print and 2,680 different finishes</summary>

~~~python
from collections import Counter, defaultdict, deque
from functools import cache
from itertools import combinations
from pathlib import Path

page = Path("the-guards-drawer.md").read_text(encoding="utf8")
blocks = [s.split("~~~")[0].strip() for s in page.split("~~~text\n")[1:]]
pack = [c for group in blocks[1:-1] for c in group.split("\n\n")]

all_seats = frozenset(range(769, 897))
holes = {"0": all_seats}
for j in range(7):
    holes[str(j+1)] = frozenset(w for w in all_seats if (w-769) >> j & 1)
bright = {a+b: holes[a] & holes[b] for a, b in combinations(holes, 2)}
start = ("", frozenset(), all_seats)

def step(u, t):
    p, b, s = u
    assert t not in b
    for answer, group in (("+", s & bright[t]), ("-", s - bright[t])):
        if group:
            yield (p + answer, b | {t}, group)

def read(c):
    title, *lines = c.splitlines()
    i, a, z = map(int, title.split()[1:])
    rows = [deque(line.split()) for line in lines]
    card = {}
    def deal(u, dot):
        p, b, s = u
        if len(p) == 6:
            return
        t = "." if dot else rows[len(p)].popleft()
        if t == ".":
            rest = [j for j, h in holes.items() if s & h and s - h]
            if not rest:
                return
            j = next((k for k, h in holes.items() if k != "0" and s <= h), "0")
            t = "".join(sorted([j, rest[0]]))
            dot = True
        card[p] = t
        for v in step(u, t):
            deal(v, dot)
    deal(start, False)
    assert not any(rows)
    return i, (card, z-a+1)

drawer = dict(map(read, pack))
assert len(drawer) == 281
def tickets(card):
    moves, stops = set(), set()
    def follow(u):
        t = card.get(u[0])
        if t is None:
            stops.add(u)
            return
        moves.add((u, t))
        for v in step(u, t):
            follow(v)
    follow(start)
    return moves, stops

uses, ends = Counter(), Counter()
for card, copies in drawer.values():
    moves, stops = tickets(card)
    for e in moves:
        uses[e] += copies
    for u in stops:
        ends[u] += copies
print(len(uses), len(ends))
~~~

</details>

## A reckoning on each tray

Offer all pairs still possible on a way to an old finish for each passenger on the list. Each one has to find the pair on an old journey with all the receipts already in hand, all the lights so far and the right next answer. We only need to try the pairs they can **all** take. Keep a pair if every tray it leads to can finish somewhere. Count only what can be reached from the top.

This leaves the guard free to try a pair even when he knows what the answer will be.

<details>
<summary>4,908 trays and 2,771 possible tallies. Cross out all but 24.</summary>

~~~python
offers = defaultdict(list)
for p, b, s in ends:
    for w in s:
        for i, answer in enumerate(p):
            offers[p[:i], w].append((b, answer))

turns = {}
@cache
def live(u):
    p, b, s = u
    choices = set(bright) - b
    for w in s:
        choices &= {t for bag, a in offers[p, w] if b <= bag
                    for t in bag if (w in bright[t]) == (a == "+")}
        if not choices:
            break
    turns[u] = {}
    for t in choices:
        pair = tuple(step(u, t))
        if all(map(live, pair)):
            turns[u][t] = pair
    return bool(turns[u] or ends[u])

assert live(start)
rows = {}
def record(u):
    if u in rows:
        return
    rows[u] = {}
    for t, group in turns[u].items():
        rows[u][u,t] = -1
        for v in group:
            record(v)
            rows[v][u,t] = 1
record(start)
loose = {e for row in rows.values() for e in row}
assert uses.keys() <= loose
assert ends.keys() <= rows.keys()
for u, row in rows.items():
    n = sum(c * uses[e] for e, c in row.items())
    assert n == ends[u] - (1618816349226 if u == start else 0)
print(len(rows), len(loose))

def pin(origin=True):
    while True:
        old = len(loose)
        for row in rows.values():
            left = row.keys() & loose
            if len(left) == 1:
                loose.difference_update(left)
            elif origin and left and not any(uses[e] for e in left):
                if len({row[e] for e in left}) == 1:
                    loose.difference_update(left)
        if len(loose) == old:
            return
pin()
assert len(loose) == 24
print(len(loose))
~~~

</details>

## The two clicks

Do the two turns. Check exactly the same finishes come in, just as many times. Print the changes at each fifth look and how many there were to begin with. Hold the two marked tallies still. This time use **only** the rule for one tally left in a reckoning.

<details>
<summary>Nothing left. Compare the limits with the copies in the drawer.</summary>

~~~python
def cut(p, data):
    change, out, back = Counter(), Counter(), Counter()
    for i, fifth, light, dark in data:
        old, n = drawer[i]
        new = dict(old)
        new.update({p: fifth, p+"+": light, p+"-": dark})
        a, b = tickets(old)
        x, y = tickets(new)
        out.update(b)
        back.update(y)
        change.update(x)
        change.subtract(a)
    assert out == back
    delta = {e: k for e, k in change.items() if k}
    assert delta.keys() <= loose and len(delta) == 12
    assert set(delta.values()) == {-1, 1}
    assert all(e[0][0].startswith(p) for e in delta)
    fifths = [e for e in delta if e[0][0] == p]
    assert len(fifths) == 6
    for (h, b, s), t in sorted(fifths, key=lambda x: (sorted(x[0][1]), x[1])):
        e = (h, b, s), t
        print(h, *sorted(b), min(s), t, delta[e], uses[e])
    return delta

x = cut("-+++", [(26,"13","16","14"), (75,"17","16","13"), (86,"14","17","17")])
y = cut("++--", [(197,"27","26","26"), (211,"26","23","12"), (216,"23","27","27")])
assert x.keys() | y.keys() == loose

def dial(change, bag, t):
    e, = (e for e in change if e[0][1] == set(bag.split()) and e[1] == t)
    assert change[e] == 1 and uses[e] == 0
    return e
X = dial(x, "01 12 14 15", "17")
Y = dial(y, "05 23 24 25", "27")
active = uses.keys() | loose
loose -= {X, Y}
pin(False)
assert not loose
print("Left", len(loose))

for delta, cards in [(x, (26, 75, 86)), (y, (197, 211, 216))]:
    bound = min(uses[e] for e in delta if delta[e] < 0)
    assert bound == min(drawer[c][1] for c in cards)
    print(bound)
~~~

</details>

## The five passengers

Try all the surviving choices on all the trays. You can stop wherever an old card stopped. At a stop give the first passenger a mark of 1 for a penny, the second 2 and the third, if there is one, 4. Otherwise give them zero. Add the marks on both branches. A person can go down only one.

The first number in each pair below tells you how often the card uses the marked fifth look. The second gives you the people paid.

~~~text
     X      (0,0)  (0,1)  (0,2)         (1,3)
     Y      (0,0)  (0,1)  (0,2)  (0,4)  (1,7)
~~~

The last count is the number of trays admitting different arrangements of the loans. Check how many choices the guard has on each of those trays.

<details>
<summary>Read both machines and check all 32 trays</summary>

~~~python
def coins(dial, bag, people):
    @cache
    def possible(u):
        p, b, s = u
        ways = set()
        if ends[u]:
            got = sum(1 << i for i, (w, h) in enumerate(people)
                      if w in s and p == h and b == set(bag.split()))
            ways.add((0, got))
        for t, group in turns[u].items():
            if (u, t) not in active:
                continue
            line = {(int((u, t) == dial), 0)}
            for v in group:
                line = {(a+c, f|g) for a, f in line for c, g in possible(v)}
            ways.update(line)
        return ways
    print(sorted(possible(start)))

coins(X, "01 12 13 14 15 17", [(780,"-+++--"), (784,"-+++-+")])
coins(Y, "05 23 24 25 26 27", [(820,"++---+"), (852,"++--+-"), (884,"++--++")])

loans = defaultdict(set)
loans[start].add("")
for u in sorted(rows, key=lambda u: len(u[0])):
    choices = [t for t in turns[u] if (u, t) in active]
    if len(loans[u]) > 1:
        assert len(choices) + bool(ends[u]) == 1
    for t in choices:
        for v in turns[u][t]:
            loans[v].update(a + ("L" if t[0] == "0" else ".") for a in loans[u])
print(sum(len(a) > 1 for a in loans.values()))
~~~

</details>
