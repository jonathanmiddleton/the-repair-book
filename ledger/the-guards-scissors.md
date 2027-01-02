# The guard’s scissors

[Every other one](every-other-one.md) · [The odd pocket](the-odd-pocket.md) · [The drawer](the-guards-drawer.md)

Here’s my count. Seven places in the row, **A B C D E F G** from left to right. One for an empty seat. Count A as 1, B as 2 and so on up to G as 64. The two we’re looking for make **48**.

I’m using [Fold’s bill](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8301343577). We can stop as soon as we have at least one answer. A look that tells us nothing can be left out in the first trial. In the second it might turn up on a receipt.

<details>
<summary>Why it’s enough to try the least bills</summary>

When a look divides the train, we can settle each part separately. It’s the same draw, but on the card the guard can write anything he likes after light and anything he likes after dark. We have to pay both bills. If we could do better on one half we could do better on the whole.

For the second count just keep the possibilities open. Any finished pocketful for any passenger must turn up somewhere among that passenger’s printed journeys. Let everybody get away with as many copies of a familiar pocketful as they like. This still gives only 56 ways of emptying the seats.

No printed journey uses a pair twice. The result of a look is fixed by the pair and the passenger’s packet. So to keep track of a pocketful while we try the next look we need only the set of pairs we’ve tried. Everybody still together has seen the same pairs come out the same way.

The two marks on [the photograph](the-odd-pocket.md#the-fifty-sixth) are 128 and 256. One follows 820 and the other 886.

</details>

## At the window

Use Python. Take [The reckoning](the-guards-drawer.md#the-reckoning) down to and including the line beginning `cards =`. Replace the rest with both pieces below. Work beside `the-guards-drawer.md`.

<details>
<summary>Try the bills and the two marks</summary>

~~~python
chairs = [812, 820, 832, 880, 884, 886, 894]
def seven(s):
    return sum(1 << i for i, seat in enumerate(chairs)
               if s & (1 << (seat - 769)))

def letters(m):
    return ''.join('ABCDEFG'[i] for i in bits(m)) or '-'

# Fold's prices on the seven chairs and the old tickets.
for t in (378, 502, 820):
    fees[t-1] -= 2
for t in (51, 61, 63, 111, 115, 117, 178, 190, 238, 242, 246, 254,
          308, 316, 364, 372, 436, 440, 488, 500, 548, 560, 612, 614,
          622, 624, 660, 672, 720, 724, 726, 734, 816, 822, 830, 832):
    fees[t-1] -= 1
assert min(fees) >= 0 and sum(fees) + 49 == 2428224523839

def read(card):
    title, *lines = card.splitlines()
    number, first, last = map(int, title.split()[1:])
    table = {'': train}
    steps = {}
    for line in lines:
        assert len(table) == len(line.split())
        after = {}
        for (path, s), pair in zip(table.items(), line.split()):
            if pair != '.':
                steps[path] = pair
                u = s & light[pair]
                after[path+'+'] = u
                after[path+'-'] = s ^ u
        table = after
    return steps, last-first+1

def ride(steps, w):
    path, bag, s = '', (), train
    while len(path) < 6 and len(known(s)) < 7:
        pair = steps.get(path)
        if pair is None:
            hole = min((i for i in teas if s & pip[i] == s), default=0)
            ask = min(set(teas) - known(s))
            pair = ''.join(map(str, sorted([hole, ask])))
        u = s & light[pair]
        assert u and s != u and pair not in bag
        if u >> w & 1:
            path += '+'
            s = u
        else:
            path += '-'
            s ^= u
        bag += (pair,)
    return bag, path, s

draw = list(map(read, cards))
bags = [set() for _ in range(128)]
special = frozenset('01 13 14 15 16 17'.split())
original = set()
for i, (steps, copies) in enumerate(draw, 1):
    for w in range(128):
        tape, path, s = ride(steps, w)
        bags[w].add(frozenset(tape))
        assert set(tape[::2]) != {'14', '17', '26'}
        if w == 886-769:
            assert (frozenset(tape) == special) == (i == 161)
    lost = play(cards[i-1].splitlines()[1:])
    original.add(seven(sum(1 << w for w in {t % 128 for t in lost})))
print('Old', len(original), 'copies of 161 and 128', draw[160][1], draw[127][1])
assert len(original) == 46 and 48 not in original

@cache
def pay(i, m):
    if not m:
        return 0
    a = m & -m
    return fees[128*i+a.bit_length()-1] + pay(i, m-a)

def bill(s):
    gone, money = 0, 0
    for i, m in losses(s):
        gone |= m
        money += pay(i, m)
    up = seven(gone)
    return money + up.bit_count(), up

@cache
def next_pairs(w, pulled):
    return frozenset(t for row in bags[w] if pulled <= row for t in row - pulled)

def try_draw(keep):
    absent = 10**18
    @cache
    def best(s, k, pulled):
        if not s:
            return 0, {0}
        if not keep and len(known(s)) + k >= 7:
            return 0, {0}

        amount, ways = absent, set()
        if known(s) and (not keep or all(pulled in bags[w] for w in bits(s))):
            amount, up = bill(s)
            if keep and k > 1 and s >> (820-769) & 1:
                up |= 128
            if keep and pulled != special and s >> (886-769) & 1:
                up |= 256
            ways.add(up)
        if k:
            options = set(light)
            if keep:
                for w in bits(s):
                    options.intersection_update(next_pairs(w, pulled))
                    if not options:
                        break
            for t in options:
                u = s & light[t]
                if not keep and (not u or s == u):
                    continue
                after = pulled | {t} if keep else pulled
                a, x = best(u, k-1, after)
                if a > amount or not x:
                    continue
                b, y = best(s ^ u, k-1, after)
                if a+b > amount or not y:
                    continue
                if a+b < amount:
                    amount, ways = a+b, set()
                flag = 0
                if keep and k > 1 and s >> (820-769) & 1:
                    if t != ('14', '01', '17', '13', '26')[6-k]:
                        flag = 128
                ways.update(l | r | flag for l in x for r in y)
        return amount, ways

    amount, rows = best(train, 6, frozenset())
    print('Bill', amount)
    assert amount == 79733500203
    if keep:
        assert {u for u in rows if u & 127 == 48} == {48}
    best.cache_clear()
    return {u & 127 for u in rows}

possible = try_draw(False)
in_bags = try_draw(True)
assert len(possible) == 63 and len(in_bags) == 56
print(len(possible), len(in_bags))
print('Bags', sorted(map(letters, in_bags - original)))
print('Last', sorted(map(letters, possible - in_bags)))
~~~

</details>

<details>
<summary>Make the cuts and compare every passenger’s receipts</summary>

The path just records light and dark. An instruction starts with the path at the cut if it’s anywhere in the piece of card to exchange. A dot needs no instruction. We finish off the missing looks at the window.

~~~python
# A second pass over the printed cards. Take fresh copies for each line.
# The two cuts on the last line use the same copy of 195.
changes = """AB    002 004 ++
ABCE  047 107 ++
ABDE  233 002 +--
CG    216 140 ++
ADG   006 068 ++
BCDG  270 276 ++
EG    216 213 ++
CEG   216 265 ++
ABCEG 054 192 ++
EF    161 128 -+--
ACF   047 099 ++
ABG   047 100 ++
ABCG  047 122 ++
DG    156 233 +++
BDG   149 100 ++
BDEG  195 100 ++-
ABEG  195 100 ++- 054 195 ++"""

def change(p, q, path):
    def tail(a, b):
        return {k:t for s, take in [(a, False), (b, True)]
                for k, t in s.items() if k.startswith(path) == take}
    return tail(p, q), tail(q, p)

def report(d, w, mode):
    bag, path, s = ride(d, w)
    if mode == 0:
        return bag, path, s
    loans = tuple(j for j,t in enumerate(bag) if t.startswith("0"))
    if mode == 1:
        return tuple(sorted(bag)), path, s, loans
    return path, s, loans

def pattern(d):
    mask = 0
    for i, seat in enumerate(chairs):
        w = seat - 769
        s = ride(d, w)[2]
        if any(m >> w & 1 for j, m in losses(s)):
            mask |= 1 << i
    return mask

all_up = set(original)
for mode, line in enumerate(changes.splitlines()):
    target, *cuts = line.split()
    level = 0 if mode < 9 else 1 if mode == 9 else 2
    use = {int(i) for i in cuts if i.isdecimal()}
    before = {i:draw[i-1][0] for i in use}
    after = before.copy()
    while cuts:
        a, b, prefix, *cuts = cuts
        a, b = int(a), int(b)
        after[a], after[b] = change(after[a], after[b], prefix)
    for w in range(128):
        def receipts(d, k):
            return sorted(report(card, w, k) for card in d.values())
        assert receipts(before, level) == receipts(after, level)
        if target == 'EF':
            diff = receipts(before, 0) != receipts(after, 0)
            assert diff == (w & 77 == 1)
    assert letters(pattern(after[a])) == target
    assert pattern(after[a]) not in all_up
    all_up.update(pattern(d) for d in after.values())
    if len(all_up) == 55:
        assert all_up == in_bags - {48}
    if len(all_up) == 56:
        assert all_up == in_bags
    if target == 'EF':
        assert [letters(pattern(after[j])) for j in (161, 128)] == ['EF', 'BE']
assert min(n for card, n in draw) > 3000000
assert all_up == possible
print('After all the cuts', len(all_up))
~~~

</details>

·

On the first nine lines the receipts come back in the very same order, journey for journey after matching up the copies. On the tenth we can match the loose receipts with the sequence of lights and darks, the times the guard borrows and the possibilities at the end. On the rest we can still match those last three things.

The prices give us a limit even with liberties about the number of copies. The cuts let us keep the exact counts.

[Put the coat back](every-other-one.md)
