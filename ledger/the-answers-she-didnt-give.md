# The answers she didn’t give

[Her chair](a-chair-for-yes.md) · [The whole price list](where-the-seed-goes.md) · [The laundry](https://github.com/jonathanmiddleton/the-pond/blob/58b2b1ac4cc3222746b2bda30d652c6cf323577d/notes/two-laundry-tickets.md)

*By evening the girls have written eighty yeses on the back of the card. In very small writing.*

**MOUSE** I’d like you to keep the others too.

## Eleven questions and no choice

Suppose the boy at the counter gets the seed back into its own crease. On another morning let him find it there and get the same answers and the same tickets. He’ll send it to the same place.

Those mornings **must have the same two guests**. Otherwise the woman would be asked to give two different answers on exactly the same evidence.

So take the question on any one crease. Sort the eighty mornings by the two numbers in black and the answer to that question. Put a star on each morning in a pile where the guests are always the same. The boy can only use that crease on a starred morning.

Give him five points per star on doubles and two on the others.

~~~text
             One question          Stars on doubles     Different     Points

             Two numbers                  2                 ·            10
             Number with A                4                 ·            20
             Number with B or C           ·                 ·             ·
             Number with a bird           2                 4            18
             Letter with a bird           ·                10            20
             Any other                    ·                 ·             ·
~~~

For example, ask about A and Zero. On doubles other than 00 there’s one morning apiece when Zero dances with A. A yes tells you everything. On different tickets even a yes leaves B and C both possible. You can’t see which ticket was red.

There are twenty mornings with doubles and sixty others. He needs **220** points in all.

That makes eleven creases. He has to get twenty points at every crease. There are just eleven questions that can do that. He can’t use a question twice because he needs every point.

**And he’ll only ever get a yes.**

## Let him listen between questions

Keep a fixed plan for each crease. Make a separate pile for each way the mouse could answer and each possible pair of tickets. Mark stars just as before. We can give each crease the benefit of listening before *every* choice.

### Two questions

Count two points per double star. Count one for a star on a morning with B or C at breakfast. No points for A at breakfast.

At most **20** points for a crease. We need **80**. To get by on four creases every one would have to take the full twenty.

Here’s everything that can do it. I’ve allowed the most A’s possible for the other two figures.

~~~text
               Doubles      B or C     A at most

                   0          20           10
                   2          16            4
                   4          12            4
                   8           4            2
~~~

We’ve got to cover the twenty doubles exactly. There are only three ways to make them up from four lines, allowing repeats.

~~~text
                     Doubles          A at most, altogether

                     8 8 4 0                    18
                     8 8 2 2                    12
                     8 4 4 4                    14
~~~

We need **twenty** mornings with A too.

### Three questions

Count two points per double star and one on every other star. Out of the hundred points needed, at most **48** on one crease. Two creases won’t do.

<details>
<summary>Checking the scores</summary>

Start with all eighty mornings. For each question split the mornings into a yes pile and a no pile. With no questions left sort by ticket numbers and count the stars.

With a question left try each possible question on each pile independently. Add the best scores on the two piles. Do the same with two questions left. For the table of twenties keep track of all three kinds of stars, adding every way to score on one pile to every way to score on the other.

Here are the best total scores by first question, a fresh scale for each column.

~~~text
             Ask first              Two questions    Three questions

             Two numbers                  16                40
             Number with A                20                46
             Number with B or C           12                34
             Number with a bird           20                46
             A with a bird                20                40
             B or C with a bird           20                42
             B with C                     18                48
             Always no                    10                30
~~~

</details>

## At the press

Here the boy gets only the two numbers. Whatever else the seed may do, it must come to rest in the **same crease on all mornings with those tickets**. The woman’s plan at that crease has to work for the whole lot.

Five doubles and ten other pairs. Call those the fifteen jobs. A single question can’t do even one whole job. There are always at least three possible guests for the other chair. Nor can two questions written together do a double. We’d need two different ways to cut four mornings in half. Only the number on the ticket with a bird can halve them, and it’s the same cut for both birds.

Here’s my count of jobs the woman can do. Give her a plan for one crease. Mark which of the fifteen jobs it can do. Keep all the different lists of marks, crossing one off if another includes all of it and more. I’ve printed how many lists are left, then how many jobs we can cover by putting lists together.

~~~text
             Slips    Lists        Most jobs, with this many creases
                                    1    2    3    4    5    6    7

               2         2          5   10
              11        12          5   10   11   12   13   14   15

               3        17          5   10   12   14   15
              12        70          6   10   13   15
              21       145          6   10   14   15
             111       140          6   12   15
~~~

Try that last one again with three creases. Keep separate lists according to whether BC comes first.

~~~text
            Creases starting with BC       0     1     2     3
            Most jobs                      14    14    15    13
~~~

**Twice.** I thought you’d like that, Reed.

## No news from the seed

We need at least five questions. Try [Reed’s run of noes](https://github.com/jonathanmiddleton/the-pond/blob/c304ecea0a58a4a96b47b47bae4fcac6756d17d3/notes/the-first-slip.md#a-morning-of-noes). Drop any question you already know the answer to. That way there’s always a morning left on which the mouse can say no. For each double at least three of the four mornings have to have gone. For each other pair at least four of the six. That’s 55.

Without BC each question takes at most twelve. With BC the other three can’t take forty different-ticket mornings. On those mornings one question takes at most ten.

For five and six there’s a last little count.

* Try each pair of first questions together, then three singly. **None** can finish every job.
* Try four questions together, then two singly. **None** again.

If a larger first slip worked we could split it like this. That gives the last lower bounds in [the list](where-the-seed-goes.md).

<details>
<summary>A way to do all the counts with the same 150 pairs</summary>

Write down each pair of mornings with the same tickets and different breakfast guests. Six pairs on each double. Twelve on each other job. **150 pairs** to tell apart.

On a slip of questions, scratch out any pair where the mouse would give different replies. Sort the surviving pairs by the replies they have in common. We can choose the next slip separately on every pile.

At the end the pairs left mark exactly the mornings that don’t get stars. Every job with even one such pair is a job that plan can’t do.

* To count jobs at one crease, keep lists of **missed** jobs. Combine the piles of replies by taking unions. The plan misses a job if it misses it in even one pile. Keep only the smallest lists under inclusion.
* To combine creases take intersections instead. The boy can pick a crease for each job. Only a job missed by every one of them is still missing.
* To count stars, the mornings in different reply piles are disjoint. So we can add up losses. Count doubles, mornings with A and mornings with B or C separately. Discard a triple of losses when another does at least as well in every place.
* With one crease the aim is simply to scratch out every pair. One last question can do it just when the pairs left all have a question that tells them apart in common.

There are 45 possible pairs of people. I included all of them, even ones that never dance. You can put a question you ignore in an empty space. Python 3.10 or later.

~~~python
from itertools import combinations, product
from functools import cache, lru_cache

def pair(a, b):
    return ''.join(sorted(str(a) + str(b)))

def bag():
    for r, d in product(range(5), range(1, 5)):
        n, b = (r+d) % 5, (r+2*d) % 5
        rest = pair(*(set(range(5)) - {r, n, b}))
        for i, guest in enumerate('ABC'):
            garden = {pair(r, 'CAB'[i]), pair(b, 'BCA'[i]), rest}
            w, k = (n, guest) if (d in (1,4)) == (i == 0) else (guest, n)
            yield pair(r,b), pair(n,guest), garden | {pair(w,'W'), pair(k,'K')}
        w, k = (n, r) if d in (1,4) else (r, n)
        yield pair(r,r), pair(r,n), {pair(b,'A'), 'BC', rest, pair(w,'W'), pair(k,'K')}

T, G, dance = zip(*bag())
Q = [''.join(p) for p in combinations('01234ABCKW', 2)]
tickets = sorted(set(T))
edges = [(i,j) for i,j in combinations(range(80), 2) if T[i] == T[j] and G[i] != G[j]]
assert len(edges) == 150 and len(tickets) == 15
all_edges = (1 << len(edges)) - 1
def split(q, answer):
    return sum(1 << e for e,(i,j) in enumerate(edges)
               if (q in dance[i]) == (q in dance[j]) == answer)
sides = {q: (split(q, True), split(q, False)) for q in Q}

def bits(v):
    while v:
        yield (v & -v).bit_length() - 1
        v &= v - 1

# Choose a slip and keep pairs giving the same answer right through it.
def cuts(v, width):
    for slip in combinations(Q, width):
        groups = [v]
        for q in slip:
            groups = [u & s for u in groups for s in sides[q] if u & s]
        yield slip, groups

# An unresolved pair spoils its ticket for the woman at the press.
def minimal(sets):
    out = set()
    for v in sorted(sets, key=int.bit_count):
        if not any(v & u == u for u in out):
            out.add(v)
    return out

def misses(v, strip, start=None):
    if not strip:
        return {sum(1 << j for j in {tickets.index(T[edges[e][0]]) for e in bits(v)})}
    out = set()
    for slip, groups in cuts(v, int(strip[0])):
        if start is not None and (slip == ('BC',)) != start:
            continue
        here = {0}
        for u in groups:
            here = {x | y for x in here for y in later(u, strip[1:])}
        out.update(here)
    return minimal(out)

later = cache(misses)
def rack(choices):
    left, result = {(1 << 15) - 1}, []
    for ways in choices:
        left = minimal({x & y for x in left for y in ways})
        result.append(15 - min(v.bit_count() for v in left))
    return result

for strip, n in [('2',2), ('11',7), ('3',5), ('12',4), ('21',4), ('111',3)]:
    choices = later(all_edges, strip)
    print(strip, len(choices), rack([choices]*n))

b, c = [misses(all_edges, '111', start) for start in (True, False)]
print('Starting with BC', [rack([b]*k + [c]*(3-k))[-1] for k in range(4)])

# An unresolved pair also spoils its two mornings for the boy.
blocks = [sum(1 << i for i,(ticket, guest) in enumerate(zip(T,G))
              if kind == (0 if ticket[0] == ticket[1] else 1 if 'A' in guest else 2))
          for kind in range(3)]

@cache
def spoiled(v, k):
    if k == 0:
        bad = sum(1 << i for i in {x for e in bits(v) for x in edges[e]})
        return {tuple((bad & block).bit_count() for block in blocks)}
    out = set()
    for left, right in sides.values():
        for a, b in product(spoiled(v & left, k-1), spoiled(v & right, k-1)):
            out.add(tuple(x+y for x,y in zip(a,b)))
    return {z for z in out if not any(y != z and all(i <= j for i,j in zip(y,z)) for y in out)}

for k, weights in enumerate([(5,2,2), (2,0,1), (2,1,1)], 1):
    totals = [m.bit_count() for m in blocks]
    rows = [tuple(n-x for n,x in zip(totals, v)) for v in spoiled(all_edges,k)]
    def score(z):
        return sum(w*x for w,x in zip(weights,z))
    best = max(map(score,rows))
    print(k, best, sorted(z for z in rows if score(z) == best))

# Can every pair left be told apart with the questions still to come?
cover = [sum(1 << j for j,q in enumerate(Q) if not (sides[q][0] | sides[q][1]) >> i & 1)
         for i in range(len(edges))]
def last(v):
    cand = (1 << len(Q)) - 1
    for e in bits(v):
        cand &= cover[e]
        if not cand:
            return False
    return True

@lru_cache(40000)
def listen(v, k):
    if k == 1:
        return last(v)
    return any(listen(v & a, k-1) and listen(v & b, k-1)
               for a,b in sides.values() if v & a != v and v & b != v) if v else True

for first, more in [(2,3), (4,2)]:
    print(first, more, sum(all(listen(u,more) for u in sorted(g, key=int.bit_count, reverse=True))
                           for _,g in cuts(all_edges,first)))
~~~

</details>

·

**2232** You didn’t give any other answers.

**MOUSE** You didn’t give me any other questions.

**2322** We did.

**MOUSE** When?

*The girls look down at their hands.*
