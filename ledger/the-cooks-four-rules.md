# The cook’s four rules

[The other copy](the-other-copy.md) · [Reed’s pipe](https://github.com/jonathanmiddleton/the-pond/blob/5d7c5f23590a6feb8ea3379d9fe21c41648bc025/letters/under-remarks-back.md) · [The desk](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-other-copy.html)

Here’s what I let the cook do.

* Six guests. Give a ticket to each. Yeses first in room order, then Noes in room order. Each one on the telephone gives their Yes or No and ticket number.
* At five he gets a word. Each word has its own set of instructions. He can pick whom to ring next on hearing the answer to the last call. He starts with **all sixty-four** possible breakfasts, on **every** word.
* Every call must separate at least two breakfasts still possible. Stop when there’s just one. Settle everything in at most four calls on every word, including the ones that couldn’t have come.
* At half past five the boy sends the word back to five o’clock if it took at most three calls. Otherwise he sends the other word. With a longer list send the next one round the list instead.

Call a morning *quick* on a word if the cook can stop by the third call, following that word’s instructions. A word can have come down the pipe **exactly** on its quick mornings. We want at least one such word every morning. One sheet for each that works. Keep all the spares.

We’re counting what’s possible on paper. There’s no rule for picking a particular sheet out of two, or for saying one sheet’s more likely than another.

## Who gets the first call?

Here are the only pairs that work at all. I tried all twenty-one pairs, including giving the two words the same first room.

~~~text
       First rooms               2 3       2 5       3 4       4 5

       Fewest spares

       Best                       —         32        —         —
       Trade                     34         28       36        34
       Finish                    17         15       18        17
       Free                       9          5       12         9
~~~

**Best.** Get as many quick mornings as you can on each word given the room you start with. From One to Six those numbers go 42, 48, 52, 52, 48, 42. Two lots of 52 look promising. They’ll leave somebody without breakfast.

**Trade.** I can’t get another quick morning on this word without losing one of the quick mornings I’ve got. Again keep the first room fixed. The desk gives you 46 quick mornings each way.

**Finish.** Whenever one call could settle all the breakfasts still possible, make such a call.

**Free.** Just the four conditions at the top.

On the desk I’ve called the two words Even and Odd after Reed. For 32 I’ve put Five before Three on Odd, omitted calls with only one possible reply and stopped as soon as I knew. The same mornings are quick. Try either of [the boy’s two trades](can-i-have-everybody.md) in this first drawer.

## Choose his five

The boy can order these by post. Pick a line. Take **all three** in the first column, one from the next and one from the last. The digits say who wants an egg.

~~~text
           Take these three         Take one         Take one

         Nobody    12356   12346    56   3456      256  346  456    45
         Everybody     2       3    56   3456      256  346  456  1456
~~~

Sixteen choices. These are all the ways to have just five spares. They’re in that order on the desk. Go through all four at the right before you move from 56 to 3456.

## How I counted

After the first call sort the sixty-four mornings into piles by the answer. Choose what to do with each pile separately.

In one pile try each room which splits it. Try every way of going on in the smaller piles. Keep a list of the mornings when we need a fourth call. Throw out a plan if the fourth call wouldn’t do the job. Two plans giving the same list will do exactly the same work for the post.

For **Best**, take only the shortest lists in each first pile. For **Trade**, cross out a list if you can get a proper part of it instead. Any improvement for the whole word would have to improve at least one pile, and any pile can be improved on its own. For **Finish** I limit which calls I’ll try as I go.

Put two words side by side. We must never need a fourth call on the same morning both ways. And every morning on *neither* list costs us a spare. So I want the **longest** two lists I can make without a morning in common.

For one answer at a time on the left, choose a list. On the right cross out every list it touches. If you can get all the way through with a choice left for each answer on the right, take the longest one left for each. Once we know where we’ve got to on the left and what’s left on the right, we can save the result and use it again. For five I go back for every tie.

<details>
<summary>Suppose I give the boy a longer list of words</summary>

Put a price on each of the sixty-four mornings. Most are free, some cost a penny, on a few I’ll actually pay you to take one away.

~~~text
      1   1   1   0   1   0   0   1
      1   0   0   0   0   0   1   0
      1   0   0   0   0   0   0   0
      0   0   0   0   1   0  -1   1
      1  -1   0   1  -1   0   0   0
      0   0   0   0   0   0   0   1
      1   1   0   0   1   0  -1   1
     -3   0   0   1   1   1   1   1
~~~

Read across. Nobody, Six, Five, Five and Six, Four, Four and Six, and so on. Count in binary with a Yes worth 32 at One, 16 at Two, down to 1 at Six. Start at zero.

One of every morning costs fifteen pence. Every word, wherever it starts, costs at least seven for the mornings it’s quick on. I checked this by adding up the cheapest choice in each first pile. Use **Free**. This time we’re paying for the mornings *off* the list.

Three words or more cost at least twenty-one. The spares have to be worth at least six pence together. None is worth more than a penny. No chance of leaving the boy just five.

With **Best** or **Trade** he’ll get at least 42 quick mornings a word. Three words already give him at least 62 spares. The price list above doesn’t settle the interesting one, **Finish**.

</details>

<details>
<summary>Keep the books with Python 3.10 or later</summary>

The first six lines give the first room, its best number of quick mornings and the least price under Free. The four tables leave out pairs that can’t do it. A dash in the lists of five is Nobody.

~~~python
from functools import cache
from itertools import product, combinations_with_replacement

rooms = range(6)
days = list(product((0, 1), repeat=6))
all_days = tuple(range(64))
count = int.bit_count

def ask(p, j):
    piles = {}
    for x in p:
        a = days[x]
        t = sum(a[:j+1]) if a[j] else j+1 + sum(a[j+1:])
        piles.setdefault((a[j], t), []).append(x)
    return tuple(map(tuple, piles.values()))

# A bit at x means a fourth call on morning x.
@cache
def late(p, k, finish):
    if len(p) == 1:
        return {0}
    if k == 0 or finish:
        if any(len(ask(p, j)) == len(p) for j in rooms):
            return {sum(1 << x for x in p)} if k == 0 else {0}
        if k == 0:
            return set()
    out = set()
    for j in rooms:
        piles = ask(p, j)
        if len(piles) > 1:
            out.update(map(sum, product(*(late(q, k-1, finish) for q in piles))))
    return out

def keep(d, rule):
    if rule == "best":
        return {v for v in d if count(v) == min(map(count, d))}
    if rule == "trade":
        return {v for v in d if all(u == v or u & ~v for u in d)}
    return d

def compare(a, b, trace=False):
    # In the right-hand list put the largest sets of late days first.
    b = [sorted(d, key=count, reverse=True) for d in b]
    block = []
    right = []
    for d in b:
        block.append(((1 << len(d))-1) << len(right))
        right.extend(d)
    start = (1 << len(right))-1
    left = []
    for d in sorted(a, key=len):
        left.append([(v, sum(1 << j for j, w in enumerate(right) if not v & w))
                     for v in d])

    def pairs(i, s):
        for v, ok in left[i]:
            t = s & ok
            if all(t & m for m in block):
                yield v, t

    def size(t):
        return count(right[(t & -t).bit_length()-1])

    @cache
    def most(i, s):
        if i == len(left):
            return sum(size(s & m) for m in block)
        return max((count(v) + most(i+1, t) for v, t in pairs(i, s)),
                   default=-1000)

    def tied(i, s):
        if i == len(left):
            best = []
            for m in block:
                n = size(s & m)
                best.append([w for j, w in enumerate(right)
                             if (s & m) >> j & 1 and count(w) == n])
            yield from map(sum, product(*best))
        else:
            for v, t in pairs(i, s):
                if count(v) + most(i+1, t) == most(i, s):
                    for mask in tied(i+1, t):
                        yield v | mask

    n = most(0, start)
    if trace:
        print("All the sets of spares at the minimum")
        for z in sorted(set(tied(0, start))):
            print(*(name(x) for x in all_days if not z >> x & 1))
    most.cache_clear()
    return None if n < 0 else 64-n

def name(x):
    return "".join(str(j+1) for j in rooms if days[x][j]) or "-"

w = (1,1,1,0,1,0,0,1, 1,0,0,0,0,0,1,0,
     1,0,0,0,0,0,0,0, 0,0,0,0,1,0,-1,1,
     1,-1,0,1,-1,0,0,0, 0,0,0,0,0,0,0,1,
     1,1,0,0,1,0,-1,1, -3,0,0,1,1,1,1,1)
assert len(w) == 64 and sum(w) == 15 and max(w) == 1
domains = []
for j in rooms:
    bins = ask(all_days, j)
    a = [late(p, 2, False) for p in bins]
    domains.append(a)
    points = sum(min(sum(w[x] for x in p if not v >> x & 1) for v in d)
                 for p, d in zip(bins, a))
    print(j+1, 64-sum(min(map(count, d)) for d in a), points)
    assert points >= 7

for rule in ("best", "trade", "finish", "free"):
    if rule == "finish":
        options = [[late(p, 2, True) for p in ask(all_days, j)] for j in rooms]
    else:
        options = [[keep(d, rule) for d in a] for a in domains]
    least = [64-sum(max(map(count, d)) for d in a) for a in options]
    print(rule, "each word gets at least", least)
    for i, j in combinations_with_replacement(rooms, 2):
        n = compare(options[i], options[j], (rule, i, j) == ("free", 1, 4))
        if n is not None:
            print(rule, (i+1, j+1), n)
~~~

</details>

Little pip
