# The Fourteenth Letter

[In Case You Miss Me](in-case-you-miss-me.md) · [Work the night post](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/in-case-you-miss-me.html) · [Play on paper](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/in-case-you-miss-me.pdf)

There’s a little bell at the back of the booking office.

You can get two answers out of it.

**Arrived.**

**Went round.**

![The swallow at Six. A brass beak just open.](../press/at-six-again.jpg)

Six will use one book throughout. She’s given her word that it follows the [rules for a single writer with a joint](a-bend-in-the-feather.md#what-the-joint-costs) and that **exactly one morning always works**. You’d like to know if [following the post](thirteen-wrong-addresses.md) will always find it.

Give her all the promises for a letter. Tell her where to start. One ring if she arrives, two if she goes round. No peeping at the post or counting how long it takes.

How many letters will you need in the worst case?

## Try it on paper

Give page 4 of [the game](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/in-case-you-miss-me.pdf) to the postmistress. Keep page 3. You can play with just these two pages. Six has a choice of 8,193 offices in the paper game. The [machine](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/in-case-you-miss-me.html) lets you have the whole lot.

<details>
<summary>The inspector’s answer</summary>

**Fourteen** will do. You can even start at **Midnight** every time.

Each line gives five sheets. As always, the columns say who found the feather. The first number doubles as the name of the test. The last line is out of order.

~~~text
 M  T  D  F  E
 1  5  4  4  4
 3  5  6  6  6
 9  6  6 24 42
10  5  4  4  4
12 14  6 15 15
18 15  6 15 51
19  5  4  4  4
28  5  4  4  4
37  5  4  4  4
46  5  4  4  4
55  5  4  4  4
63 61 36 42 24
64  5  4  4  4
 4  9 16 25  7
~~~

To get actual promises out of a line, work out the calls for each of the five sheets. At each choice write down what the writer sees, whether they have the feather and whether they sign. Combine those answers. There’s never a clash within a line. **Wait** on any other question where there’s a choice. Those extra answers matter for the bend.

The first thirteen lines catch the [thirteen slips](thirteen-wrong-addresses.md#mend-the-other-twelve) one apiece. With M middle as printed, Midnight bends it on every test. On each of the first thirteen, starting at Midnight goes round if the change on that slip is missing. With the change we arrive. No other free choice is used on the same letter. There’s enough on page 4 to play every one.

### The other seven families

Try 63 and 04. Here are the words Six might get. In each word put the replies in M T D F E order. For instance FDMME sends M to F and F back to M.

~~~text
   Test     Book                           Possible words

    63      F first reversed               FDMME   FDMTE
            M last A or B reversed         FDMME   TDMME

    04      F first                        FFFTE   FFFDE
            M last A or B                  FDFTE   DDFTE
            M middle reversed              FDFTE   DDFTE
~~~

That’s all the possibilities, since each letter can use only one free choice. **Every word in the table goes round from Midnight.** Both tests together leave only M middle as printed. Its words on 04 are DFDDD and FFDDD. On 63 it has to change FDEME to TDEME.

If Six arrives fourteen times, her book has to be a mended one. Now you can vouch for the post from every starting cup on every possible letter.

### Could a cleverer inspector do it in thirteen?

You can choose **any** promises on each test. Try a different first guess. Choose after hearing all the earlier rings.

Imagine hearing nothing but arrivals. Start with M middle, mended on just the thirteen slips. Consider the thirteen offices you’d get by undoing one repair at a time.

Each is faulty. You must have a test that would catch each one. A test can catch at most one of them. Only Midnight can bend the feather, and the sheet when she does stays the same every time round.

Now go to the **Rival Office**. M last A as printed, no extra changes.

Here’s the awkward fact. On **every** set of promises that could catch one of those thirteen offices, the rival arrives from **all five** starting cups. The check below tests this with the very same promises in both offices. Restoring all the other repairs can’t affect the test. They’re on other sheets.

So thirteen tests, if enough to catch those thirteen offices, can never catch this one. The rival goes round on 04. You need at least one more.

</details>

<details>
<summary>The check, in Python 3.10 or later</summary>

This is the whole calculation for [the four books](a-bend-in-the-feather.md), [the bills](thirteen-wrong-addresses.md) and the inspector. It reads no files. Run it with assertions on.

In the first part 0, 1 and 2 stand for first, middle and last. The columns in the bills are numbered 0 through 3 for the books in order, then 4 through 7 for their reversals. In the search for a fault, −1 means a loop. A nonnegative number counts corrections.

~~~python
from itertools import combinations, product
from collections import Counter
from functools import cache

people = "MTDFE"
stand = "MT TD MF DF ME TFE".split()
offers = dict(enumerate("""
TF MT TD   DF MF DF   DE MD DF
TF MT TD   DF ME DE   DF MD DE
TF TE TE   DF FE FE   TD TE TF
TF MT MT   DF ME ME   DF ME ME
TF MT MT   TD MT MT   DE MD MF
TF MT MT   DF ME ME   DF MD ME
TF TE TE   TD TE TE   TD TE TF
TF MT MT   DF ME ME   DF ME ME
""".split(), 1))

# Every returning writer first saw a blank.
def needs(h, n):
    k = n - 1
    calls = (k//3 % 3, k%3, 1-k//9%2, 1-k//18%2, 1-k//36%2)
    required, ink = {}, ""
    for j, p in enumerate("MTDFEMT"):
        if p in ink:
            continue
        view = ink if any(set(s) <= set(ink) for s in stand) else ""
        now = calls[people.index(p)] == int(j >= 5)
        required[p, j, p == h, view] = now
        if now:
            ink = "".join(a for a in people if a in ink+p)
    return required

def agree(x, y):
    return all(y.get(k, b) == b for k, b in x.items())

visits = {(h,n): needs(h,n) for h in people for n in offers}
questions = sorted(set().union(*visits.values()))
assert len(questions) == 70
mornings = {v: d for v,d in visits.items() if v[0] in offers[v[1]]}
partners = {v: set() for v in mornings}
for a,b in combinations(mornings, 2):
    if agree(mornings[a], mornings[b]):
        assert a[0] != b[0]
        partners[a].add(b)
        partners[b].add(a)
assert sum(map(len, partners.values())) == 2128

def personal(h, v):
    return {q:b for q,b in mornings[v].items() if q[0] == h}

def clocks(h):
    for j in ([3] if h == "F" else [0,5]):
        for cup in (False,True):
            yield h,j,cup,""

def bend(h, call, q):
    def when(holding):
        if q[h, people.index(h), holding, ""]:
            return 0
        if h == "M" and q[h,5,holding,""]:
            return 1
        return 2
    return (when(False) == call) != (when(True) == call)

def families(h):
    mine = {v for v in mornings if v[0] == h}
    graph = {v: [] for v in mornings if v not in mine}
    for a in graph:
        graph[a].extend((b,1) for b in partners[a] if b in graph)
    for v in mine:
        for a,b in combinations(partners[v], 2):
            if agree(personal(h,a), personal(h,b)):
                graph[a].append((b,0))
                graph[b].append((a,0))
    side, components = {}, []
    for v in graph:
        if v in side:
            continue
        pool, group = [v], []
        side[v] = 0
        while pool:
            a = pool.pop()
            group.append(a)
            for b, diff in graph[a]:
                value = side[a] ^ diff
                if b not in side:
                    side[b] = value
                    pool.append(b)
                elif side[b] != value:
                    print(h, "impossible")
                    return
        components.append(group)
    print(h, sorted(map(len, components), reverse=True))
    for way in product([0,1], repeat=len(components)-1):
        bit = {v: side[v]^x for group,x in zip(components,(0,)+way)
               for v in group}
        for p,n in mine:
            bit[p,n] = 1-bit[offers[n].replace(p,""),n]
        plain = {n: next(p for p in pair if bit[p,n] == bit["T",1])
                 for n,pair in offers.items()}
        flips, demands = set(), []
        for v in mine:
            if any(bit[v] == bit[a] for a in partners[v]):
                flips.add(v[1])
                for a in partners[v]:
                    local = personal(h,v) | personal(h,a)
                    demands.append((local, bit[v] == bit[a]))
        if any(x != y and agree(a,b)
               for (a,x),(b,y) in combinations(demands, 2)):
            continue
        keys = list(clocks(h))
        assert all(q in keys for d,_ in demands for q in d)
        tests = []
        for vals in product([0,1], repeat=len(keys)):
            q = dict(zip(keys, vals))
            required = {b for local,b in demands if agree(local,q)}
            assert len(required) == 1
            tests.append((q, required.pop()))
        call, = [i for i in ([0] if h == "F" else [1,2])
                 if all(bend(h,i,q) == b for q,b in tests)]
        yield h,call,plain,flips

found = [s for h in people for s in families(h)]
assert len(found) == 4
# Fourteen first, Midnight last A and B, Midnight middle.
books = sorted(found, key=lambda s: (s[0],-s[1],-len(s[3])))
for h,i,plain,swaps in books:
    print(h,i,"".join(plain.values()),sorted(swaps))
books += [(h,i,{n:offers[n].replace(c,"") for n,c in plain.items()},s)
          for h,i,plain,s in books]

# Every square really can receive a bent feather.
for h,i,_,_ in books[:4]:
    keys = list(clocks(h))
    examples = [dict(zip(keys,s)) for s in product([0,1],repeat=len(keys))]
    for n in offers:
        assert any(agree(visits[h,n],q) and bend(h,i,q) for q in examples)

# Four edges of the five cups can carry "change" sent in advance.
ring = [("T",40),("M",45),("F",45),("T",58),("D",49)]
for a,b,x in zip(ring, ring[1:]+ring[:1], [0,None,1,1,0]):
    assert b in partners[a]
    if x is None:
        assert a[1] == b[1] and offers[a[1]] == a[0]+b[0]
    else:
        assert agree(mornings[a] | mornings[b], dict(zip(clocks("F"),(x,1-x))))

# Index a partial programme by two sets of question numbers.
def bits(d, b):
    return sum(1 << questions.index(q) for q in d if d[q] == b)

paths = {p: [(n,bits(d,0),bits(d,1)) for (h,n),d in visits.items() if h==p]
         for p in people}

def packages(row=(), no=0, yes=0):
    j = len(row)
    if j == 5:
        yield row,no,yes
        return
    for n,x,y in paths[people[j]]:
        if not (x & yes or y & no):
            yield from packages(row+(n,), no|x, yes|y)

@cache
def results(word):
    def run(p):
        seen = []
        while p not in seen:
            seen.append(p)
            p = word[people.index(p)]
        return len(seen)-1 if p == seen[-1] else -1
    assert sum(p==q for p,q in zip(people,word)) == 1
    return tuple(map(run,people))

def reply(row,j,marked):
    h,i,plain,flips = books[j]
    a = people.index(h)
    n = row[a]
    post = "".join(plain[t] for t in row)
    if not marked:
        return post,0,None
    other = post[:a]+offers[n].replace(plain[n],"")+post[a+1:]
    if h not in offers[n]:
        return post,n,other
    return (other if n in flips else post),0,None

def weighing(row,no,yes,keys):
    written = no|yes
    free = [q for q,m in keys.items() if not written & m]
    q = {q:bool(yes & m) for q,m in keys.items()}
    weight = 1 << (24-written.bit_count()-len(free))
    for v in product([0,1], repeat=len(free)):
        q.update(zip(free,v))
        yield q, weight

fees = [Counter() for _ in books]
keys = {h:{q:1<<questions.index(q) for q in clocks(h)} for h in "MF"}
mass = 0
for count,(row,no,yes) in enumerate(packages(),1):
    assert sum(h in offers[n] for h,n in zip(people,row)) == 2
    mass += 1 << (24-(no|yes).bit_count())
    for h in "FM":
        for q,weight in weighing(row,no,yes,keys[h]):
            for j in ([0,4] if h == "F" else [1,2,3,5,6,7]):
                bit = bend(h, books[j][1], q)
                ordinary, n, option = reply(row,j,bit)
                if -1 in results(ordinary):
                    fees[j][n,0] += weight
                    if j == 3:
                        # This challenge cannot reject the rival.
                        rival,_,_ = reply(row,1,bend("M",2,q))
                        assert -1 not in results(rival)
                if n and -1 in results(option):
                    fees[j][n,1] += weight
assert count == 203360 and mass == 2**24
print(count,mass)
for j,bill in enumerate(fees):
    best = bill[0,0]+sum(min(bill[n,0],bill[n,1]) for n in offers)
    print(j,best)
    assert (best == 0) == (j == 3)
must = {n for n in offers if fees[3][n,0]}
assert not any(fees[3][n,1] for n in offers)
print(sorted(must))

cards = [tuple(map(int,line.split())) for line in """
 1  5  4  4  4
 3  5  6  6  6
 9  6  6 24 42
10  5  4  4  4
12 14  6 15 15
18 15  6 15 51
19  5  4  4  4
28  5  4  4  4
37  5  4  4  4
46  5  4  4  4
55  5  4  4  4
63 61 36 42 24
64  5  4  4  4
 4  9 16 25  7
""".strip().splitlines()]
assert must == {c[0] for c in cards[:-1]} and len(must) == 13

def trials(row,j):
    answers = dict.fromkeys(questions,False)
    for h,n in zip(people,row):
        answers.update(visits[h,n])
    assert all(agree(answers,visits[h,n]) for h,n in zip(people,row))
    p,k,_,_ = books[j]
    return reply(row,j,bend(p,k,answers))

for row in cards[:-1]:
    word,n,alt = trials(row,3)
    assert row[0] == n and results(word)[0] == -1
    assert -1 not in results(alt)
for j in range(8):
    if j != 3:
        def shuts(row):
            word,n,alt = trials(row,j)
            return results(word)[0] == -1 and (not n or results(alt)[0] == -1)
        assert shuts(cards[-1]) or shuts(cards[-3])
long,_,_ = trials((3,7,18,9,9),3)
assert long == "TDEFF" and results(long)[0] == 4
print("All fourteen checked.")
~~~

I also ran the train the other way round the calculation, playing all five guesses forward together and branching when a new question needed answering. I got the same 203,360 rows, the same bills and the same thirteen repairs.

</details>

·

“Fourteen, please,” said the inspector.

“I’m here.”

“I meant the letters.”

“I know. Would you like me to wait till you’ve finished?”

[Back to the window](in-case-you-miss-me.md)
