# Five drawing pins

[May I keep Us?](may-i-keep-us.md) · [The game](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/may-i-keep-us.html) · [Fold’s two hotels](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8215615343)

[Six rooms as before](the-cooks-four-rules.md). Number the tickets from one to six. The guests who want eggs come first, in room order, then the others, in room order. Each call gets a Yes or No and a ticket number. The word can tell the cook which instructions to follow. Only the guests can tell him who’s having breakfast.

Each call has to distinguish at least two breakfasts still possible, starting with all sixty-four. If a single call could finish the job, he must make such a call. Stop as soon as there’s one possibility. Even on a word that couldn’t have come down the pipe the job must be done by the fourth call.

The boy sends back the word unchanged if the cook finishes in three calls or fewer. Otherwise he changes it. Make a sheet for each word that can come down and go back unchanged. We need at least one on each morning. One stays in the cook’s book. The rest go in the boy’s album.

I want to know how few spares I can leave him. Then I want to see what he’s got.

## Ten

I’ve put new prices on the mornings. Read across in the order on the pinboard.

~~~text
      2   2   2   2   1   0  -1   2
      2   0  -1   0   0   0   2   2
      2   2   0   0   0   1  -1   0
      2  -2   0   0   1   2   0   2
      2   0  -2   2  -1  -1  -3  -1
     -2   0   0  -1   2   0  -2   2
      2   1   2   0   1   0  -1   1
     -3   2  -2   2   2   2   2   2
~~~

A set of instructions costs the sum of the prices on the sheets it produces. The cheapest you can get away with is **17**, wherever you start. The little count below checks this separately for each first room. One sheet of every breakfast costs **32**.

Three words cost at least 51. So the spares are worth at least 19. At two apiece or less, **ten spares**. Four words would already need eighteen. Two words need [fifteen](the-cooks-four-rules.md). No single word works every time.

Ten spares could be worth at most 20. That leaves just one penny to play with.

* Spend it if a word costs one more than the cheapest possible.
* Or spend it on a spare worth just one instead of two.

You can’t do both. In the end I found it was always the first. Two words cost 17 each. The third costs 18. All ten spares are worth two apiece.

### Where the penny goes

For each first answer, list the sets of mornings the cook can settle in two more calls. Try all useful calls at each step, taking a finishing call if available. The remaining mornings must be soluble in one further call. Any plan on one first answer can be combined with any plan on the other answers. So price each pile separately and add its lowest price to the account for that first room.

Try three first rooms, with repeats allowed. Go through all their piles together. In each choose one of its possible sets. Charge everything above the cheapest price for that pile. Also, any time you’ve already got a sheet on some morning, charge the difference between two and the price of this new spare. Throw away any choice that puts you over the penny. If a morning still has no sheet and nowhere left to get one, stop there too.

I got **56** books starting at One, Three and Six. Another **56** starting at One, Four and Six. No other starts. I’ve called the words *Me*, *Us* and *You* in the order of their first rooms. Two books count as different when they disagree on which words work on at least one breakfast. If you could have rung different rooms and got the very same list, I count that once.

## Twenty-four

On the backs of the ten spare sheets write just the room numbers of the guests who’ve ordered eggs. If all three words work there are two copies of that morning in the packet. Take no notice of page order. There are twenty-four packets. Twenty of them go with four possible books each. The other four go with eight.

<details>
<summary>Without giving away the whole game</summary>

On any one packet, choose a morning and look up all the words that work in each of its possible books.

You’ll either get the same answer all the way down, or two answers, half of each. On four books two well-placed pins will let you tell them all apart. On eight you need three. You can place those two or three all at once, once you know which packet it is.

For every book, the answer on 456 is *Us* plus the answer on 236. That last answer is always a single word, *Me* or *You*.

</details>

<details>
<summary>Where to put the pins before you see the backs</summary>

Pick one breakfast on each line.

~~~text
               456     236

                56      36      26

              3456    2356    2346

                46

              2456
~~~

Why five? Take two books in a packet. Make a list of all the mornings on which the words differ between those two books. You need to pin at least one of them.

The lines above are the smallest such lists, meaning we put a list aside if it contains a shorter one. Every line really occurs. Every pair differs on at least a whole line. And the five lines don’t overlap. Eighteen ways of doing it in five.

</details>

## Twenty-six

Let the boy keep the writing on the front. The word and all the calls. On a given breakfast that fixes all the replies too.

In twenty-two packets I can make **all** the possible books give him exactly the same ten spares, right down to the last call. If you keep them that way it’s only the two other packets that help with the pins. Each breaks up into two lots of four.

<details>
<summary>Why Eleven and Twenty-one give the game away</summary>

In Eleven we have three good words on 56, two spares. On 46 we have one good word. Here are **all** the possibilities for the calls on 56. Just in this table the digits after a word give the rooms rung, in order.

~~~text
          Word on 46             Calls on 56

                             Me      Us       You

             Me             164     325     65 or 615
             You            165     325         614
~~~

The boy can keep *Us* to himself. He can’t have two copies of *Us*. Whatever other spare he holds up at the window, you’ll see the last call. Four on *Me* or Five on *You* gives you the first line. Five on *Me* or Four on *You* gives you the second.

Take Twenty-one.

~~~text
         Word on 2456            Calls on 3456

                             Me      Us       You

             Me             163     452         612
             You         12 or 162  452         613
~~~

Here it’s Two or Three that gives it away.

For these two tables I tried all the choices of call, including all ways to finish. The two boys can exchange the order of the sheets, make a different choice of which sheet the cook keeps or rewrite the book with different calls. As long as the words that work each morning stay the same, the last call will still tell you.

</details>

<details>
<summary>Three pins with the fronts</summary>

Keep the fronts alike wherever possible. Choose one morning on **each** line. A pin can do two jobs.

~~~text
                    456    236

                     56     36     26
                     56     46     26

                   3456   2356   2346
                   3456   2456   2346
~~~

These are the smallest lists again, after we’ve separated the two lots of books in Eleven and the two in Twenty-one.

Eight ways of doing it in three pins. Choose 456 or 236. Choose 56 or 26. Choose 3456 or 2346.

Try leaving out the pin on 56 or 26 in Twelve. I can have all eight hotels working out of it, with the very same spares in the boys’ albums. Whatever two pins you give me, each can give just two answers there. You’re going to need all three.

</details>

<details>
<summary>Open the books with Python 3.10 or later</summary>

Count in binary. Starting at zero, put down 32 if One ordered, 16 if Two ordered and so on down to a single unit for Six. A set of mornings is an integer with a bit at each of those numbers.

The count prints the first rooms, the packets in the game’s order, the two lists of differences and the calls that give things away. For each packet it prints the number of possible books, then all the spare mornings, with any second copies at the end. A dash is Nobody.

For the actual books I took the first room fixed by the word. After that, take the lowest room that would finish the job, otherwise the highest that would still let me get the exact set of quick mornings I’d promised. This makes the same choice for everyone in an answer pile. The check for common writing uses these particular books. In the two tables above, the count with `every=True` drops those two tie breakers.

~~~python
from itertools import combinations, combinations_with_replacement, product
from collections import defaultdict
from functools import cache

days = list(product((0, 1), repeat=6))
rooms = range(6)
full = (1 << 64)-1

def bits(s):
    return sum(1 << (6-int(c)) for c in s)

def name(x):
    return "".join(str(j+1) for j in rooms if days[x][j]) or "-"

def each(p):
    while p:
        yield (p & -p).bit_length()-1
        p &= p-1

@cache
def ask(p, j):
    out = {}
    for x in each(p):
        a = days[x]
        t = sum(a[:j+1]) if a[j] else j+1 + sum(a[j+1:])
        key = (a[j], t)
        out[key] = out.get(key, 0) | (1 << x)
    return tuple(out.values())

def finish(p):
    return [j for j in rooms if len(ask(p, j)) == p.bit_count()]

@cache
def quick(p, k):
    if p.bit_count() == 1:
        return {p}
    if finish(p):
        return {p} if k else {0}
    out = set()
    if k:
        for j in rooms:
            piles = ask(p, j)
            if len(piles) > 1:
                out.update(map(sum, product(*(quick(q, k-1) for q in piles))))
    return out

w = ( 2,2,2,2,1,0,-1,2,  2,0,-1,0,0,0,2,2,
      2,2,0,0,0,1,-1,0,  2,-2,0,0,1,2,0,2,
      2,0,-2,2,-1,-1,-3,-1, -2,0,0,-1,2,0,-2,2,
      2,1,2,0,1,0,-1,1, -3,2,-2,2,2,2,2,2)
assert len(w) == 64 and max(w) == 2 and sum(w) == 32

def price(q):
    return sum(w[x] for x in each(q))

def first(j):
    minimum = 0
    rows = []
    for p in ask(full, j):
        choices = quick(p, 2)
        low = min(map(price, choices))
        minimum += low
        rows.append([(q, price(q)-low) for q in choices if price(q) <= low+1])
    assert minimum == 17
    return rows

shelves = [first(j) for j in rooms]
cheap = sum(1 << x for x in each(full) if w[x] <= 1)

def books(roots):
    work = [(i, d) for i, j in enumerate(roots) for d in shelves[j]]

    def visit(a, budget, tasks):
        seen = a[0] | a[1] | a[2]
        if not tasks:
            if seen == full:
                assert budget == 0 and sum(map(int.bit_count, a)) == 74
                yield a
            return
        possible = seen
        rows = []
        for n, (i, options) in enumerate(tasks):
            good = []
            for q, cost in options:
                repeat = q & seen & cheap
                if repeat:
                    cost += 2 * repeat.bit_count() - price(repeat)
                if cost <= budget:
                    good.append((q, cost))
                    possible |= q
            if not good:
                return
            rows.append((len(good), n, good))
        if possible != full:
            return
        _, n, choices = min(rows)
        i = tasks[n][0]
        for q, cost in choices:
            b = list(a)
            b[i] |= q
            yield from visit(tuple(b), budget-cost, tasks[:n]+tasks[n+1:])

    return sorted(visit((0, 0, 0), 1, work))

def back(a):
    r, s, t = a
    return (r & s) | (s & t) | (t & r), r & s & t

def word(a, x):
    return "".join(c for c, p in zip("MUY", a) if p >> x & 1)

packets = defaultdict(list)
starts = {}
for roots in combinations_with_replacement(rooms, 3):
    result = books(roots)
    if result:
        print("First calls", *(j+1 for j in roots), len(result))
    for a in result:
        assert a not in starts
        assert sorted(map(price, a)) == [17, 17, 18]
        starts[a] = roots
        packets[back(a)].append(a)
boxes = list(packets.values())
assert len(boxes) == 24 and sum(map(len, boxes)) == 112
for i, box in enumerate(boxes, 1):
    print(i, len(box), *(name(x) for p in back(box[0]) for x in each(p)))

def path(root, q, x, every=False):
    def trace(p, k):
        if p.bit_count() == 1:
            return {""}
        one = finish(p)
        if one:
            return {str(j+1) for j in (one if every else one[:1])}
        out = set()
        for j in reversed(rooms):
            piles = ask(p, j)
            if len(piles) == 1 or any((r & q) not in quick(r, k-1) for r in piles):
                continue
            child = next(r for r in piles if r >> x & 1)
            out.update(str(j+1) + s for s in trace(child, k-1))
            if not every:
                break
        return out

    start = next(r for r in ask(full, root) if r >> x & 1)
    return {str(root+1) + s for s in trace(start, 2)}

def front(a, x, every=False):
    return {(c, calls) for c, k, q in zip("MUY", starts[a], a) if q >> x & 1
            for calls in path(k, q, x, every)}

def common(group):
    result = []
    for x in each(back(group[0])[0]):
        same = set.intersection(*(front(a, x) for a in group))
        n = len(word(group[0], x))-1
        assert len(same) >= n
        result.extend((name(x), c, s) for c, s in sorted(same)[:n])
    assert len(result) == 10
    return result

def show_pins(rows):
    diffs = {frozenset(x for x in each(full) if word(a, x) != word(b, x))
             for row in rows for a, b in combinations(row, 2)}
    print("Differences minimal under inclusion")
    for s in sorted(diffs, key=len):
        if not any(t < s for t in diffs):
            print(*(name(x) for x in sorted(s)))

always = set.intersection(*(set(each(k[0])) for k in packets))
assert always == {0, bits("456"), 63}
show_pins(boxes)
akin = []
for i, box in enumerate(boxes, 1):
    for x in each(full):
        groups = {word(a, x) for a in box}
        if len(groups) > 1:
            assert len(groups) == 2
            assert sum(word(a, x) == word(box[0], x) for a in box) == len(box)//2
    assert any(len({tuple(word(a, x) for x in pin) for a in box}) == len(box)
               for pin in combinations(map(bits, ("456", "56", "3456", "46", "2456")),
                                       len(box).bit_length()-1))
    for a in box:
        assert word(a, bits("236")) in ("M", "Y")
        assert word(a, bits("456")).replace("U", "") == word(a, bits("236"))
        assert "U" in word(a, bits("456"))
    if i in (11, 21):
        d, e = (bits("56"), bits("46")) if i == 11 else (bits("3456"), bits("2456"))
        choices = defaultdict(list)
        for a in box:
            choices[word(a, e)].append(a)
        for c, g in choices.items():
            possible = set.union(*(front(a, d, True) for a in g))
            print(i, c, sorted(possible))
            akin.append(g)
    else:
        akin.append(box)
for g in akin:
    common(g)
show_pins(akin)
~~~

</details>

Little pip
