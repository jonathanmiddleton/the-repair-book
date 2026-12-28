# What the Clerk Asks

[Back Tonight](back-tonight.md) · [Nine Staircases](nine-staircases.md) · [Play or watch · 48 seconds](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/back-tonight.html) · [The paper theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/back-tonight.pdf)

The clerk came back from her dinner and found six people in a queue.

“For goodness’ sake,” she said. “Send me the first one and I’ll see if I need the others.”

## Go to window 01

Write down any of the seven letters **M T D F E m t**. You can use all seven. You can leave the paper blank.

These are the promises to sign on a blank with an empty cup. Little letters for middle calls. Wait on the missing letters. A promise to sign in the middle still goes on the paper if you’ve promised to sign at once. You won’t have to keep it.

The clerk asks whether the letter is on the paper. Follow the number in the appropriate column. A star means take that ticket and go. The ticket numbers are the [nine staircases](nine-staircases.md#how-many-staircases).

~~~text
   Window      Ask          No         Yes

     01         M           02          ★2
     02         T           03          12
     03         m           04          07
     04         t           05          06
     05         D           ★6          ★7
     06         F           ★5          ★9
     07         F           08          10
     08         E           09          ★1
     09         t           ★3          ★1
     10         E           11          ★8
     11         t           ★9          ★8
     12         F           13          ★5
     13         m           ★5          ★4
~~~

In [the play](back-tonight.md) the paper says **DF**. No, no, no, no, yes. Ticket 7. On **DFt** take the other way out of 04. Ticket 9.

The clerk will never ask more than **six** questions. Give her each of the 128 papers once and she’ll ask **344** questions altogether. On one whole half of the papers she just talks to Midnight.

## Try the tickets

Take [the mended book](thirteen-wrong-addresses.md#mend-the-other-twelve). Give the clerk any paper. Imagine the finder is H. We want to know all the addresses that could come back on the post. Keep only the seven answers on the paper. The rest can change each time. Here’s how to do it without trying all the ways of changing them.

1. Choose a possible pair of copies from the 72. This tells you **when** each person wrote, so run along [the train](a-bend-in-the-feather.md#the-train) and work out what each person could see and just which answers the journey needs. H is the only one with a full cup.
2. Try both the blank answers of Midnight with a full cup, first and middle, in all four combinations. This settles a possible bend, even if those questions don’t arise. When H is anybody else there can’t be a bend.
3. Lay the required answers over these two and the clerk’s seven. If they disagree anywhere, throw this journey out. If they agree, all the remaining answers can be filled in. Each choice on the train is a different question, so we won’t find any late surprises.
4. Read the address. Include **both** possibilities on a bend with a free switch. Every address must be further down the staircase than H, unless H is at the bottom. Then we have to get H back.

There’s a little economy here. We can do one finder at a time. Different rows in our list of possible posts needn’t be possible on the same promises. We’re allowing the promises to change **between** jumps.

This proves the claim with seven fixed answers. It also proves you can allow changes of paper so long as the clerk gives out the same ticket. Five steps in order. At most four jumps. A return to the bottom says we’re home.

<details>
<summary>Check the nine tickets with Python 3.10 or later</summary>

The check also makes up [the nine particular sets of promises](nine-staircases.md#how-many-staircases) from the cut-out tickets. It checks the printed replies and that no pair can be put on the same staircase. An address without a choice of switch is a one-letter string. The comma in `p, =` checks that these tickets never need a free choice.

~~~python
from itertools import combinations, permutations, product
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
doors = "MTDFEmt"
stairs = "MDETF TDEFM DMEFT DEFMT DEFTM FEDTM EFDTM EDTMF EDFTM".split()
straight = ("TTTDMDDDF TTTDMDDDE TTTDEEDEF TTTDEEDEE "
            "TTTDMMDDF TTTDMMDDE TTTDEEDEF TTTDEEDEE").replace(" ", "")
change = {2,5,8,11,14,17,38,39,41,42,44,45,47,48,50,51,53,54}
change |= {1,3,9,10,12,18,19,28,37,46,55,63,64}
optional = {n for n,pair in offers.items() if "M" not in pair} - change
assert len(optional) == 29

def door(q):
    p,j,cup,view = q
    return doors[j]

def sends(n, bent):
    x = straight[n-1]
    y = offers[n].replace(x, "")
    assert len(y) == 1
    if not bent:
        return x
    if n in optional:
        return x+y
    return y if n in change else x

# The tree on the ticket. Wait goes left.
tree = ("M", ("T", ("m", ("t", ("D", 6, 7), ("F", 5, 9)),
                          ("F", ("E", ("t", 3, 1), 1),
                                ("E", ("t", 9, 8), 8))),
                    ("F", ("m", 5, 4), 5)), 2)
def stair(s):
    t = tree
    while isinstance(t, tuple):
        t = t[1 + (t[0] in s)]
    return stairs[t-1]

def arrows(s):
    # Only Midnight's extra two answers can affect a bend.
    for a,b in product((0,1), repeat=2):
        bent = ("M" not in s and "m" in s) != (not a and bool(b))
        fixed = {q:door(q) in s for q in questions if not q[2] and not q[3]}
        fixed["M",0,True,""] = a
        fixed["M",5,True,""] = b
        for (h,n),d in visits.items():
            if agree(d, fixed):
                for p in sends(n, h == "M" and bent):
                    yield h,p

def down(w,h,p):
    return w.index(p) < w.index(h) or p == h == w[0]

sets = tuple(frozenset(d for d,b in zip(doors,z) if b)
             for z in product((0,1), repeat=7))
edges = {s:set(arrows(s)) for s in sets}
for s,g in edges.items():
    assert {h for h,p in g} == set(people)
    assert all(down(stair(s),h,p) for h,p in g)
for d in doors:
    assert any(stair(s)[0] != stair(s ^ {d})[0] for s in sets)

# The nine tickets. Wait on anything written.
red = ["mt","M","m","Tm","T","","D","DFmt","Ft"]
green = ["ME","ME","MFE","MEt","ME","ME","MEt","ME","ME"]
printed = "MDMMM TTTTT DDDEM FMDDD TFDDD TFFFF TDFEE TEEME TFEDE".split()
for i,(s,t) in enumerate(zip(red,green)):
    fixed = {q: not q[3] and door(q) in (t if q[2] else s)
             for q in questions}
    bent = ("M" not in s and "m" in s) != ("M" not in t and "m" in t)
    word = ""
    for h in people:
        n, = [n for n in offers if agree(visits[h,n], fixed)]
        p, = sends(n, h == "M" and bent)
        word += p
    assert word == printed[i] and stair(s) == stairs[i]

all_orders = ["".join(w) for w in permutations(people)]
def works(w,z):
    return all(down(w,h,p) for h,p in zip(people,z))
for a,b in combinations(printed, 2):
    assert not any(works(w,a) and works(w,b) for w in all_orders)
print("128 settings, nine tickets, 36 incompatible pairs")
~~~

</details>

## How short a queue?

Why can’t the clerk manage with five questions?

She can ask any **one of the seven** at a time. She needn’t stick to these nine staircases. Let her name any of the 120 ways of ordering the steps when she stops, as long as that order works for **every** set of promises and switch choices still possible.

Take a pile of papers. Try to fit one staircase to the whole pile. If any order will do for all of them, you can go home. Otherwise split the pile according to the answer to one question and solve the two smaller problems.

Count three ways, each as cheaply as you can.

* **Longest visit.** One plus the longer of the two visits still to make.
* **Ends of branches.** Add up the two numbers of ends. Count a ticket at two different exits twice.
* **Questions altogether.** One for every paper in the pile, plus the bills for the two smaller piles.

Try each question as the first. Keep the least possible cost for each count separately. At the full pile I get **6, 14 and 344**. And our one printed chart does all three at once.

This is a different question from the number of different tickets. There are fourteen places to get a ticket on the chart. Nine different tickets come out.

<details>
<summary>Continue the check</summary>

~~~python
choices = {s: {w for w in all_orders if all(down(w,h,p) for h,p in g)}
           for s,g in edges.items()}

@cache
def price(pool):
    if set.intersection(*(choices[s] for s in pool)):
        return 0,1,0
    costs = []
    for d in doors:
        a = tuple(s for s in pool if d not in s)
        b = tuple(s for s in pool if d in s)
        if a and b:
            x,y,z = price(a)
            u,v,w = price(b)
            costs.append((1+max(x,u), y+v, len(pool)+z+w))
    # Three separate lower bounds.
    return tuple(map(min,zip(*costs)))

def actual(t,pool):
    if isinstance(t,int):
        assert all(stairs[t-1] in choices[s] for s in pool)
        return 0,1,0
    d,l,r = t
    x,y,z = actual(l,tuple(s for s in pool if d not in s))
    u,v,w = actual(r,tuple(s for s in pool if d in s))
    return 1+max(x,u), y+v, len(pool)+z+w

assert price(sets) == actual(tree,sets) == (6,14,344)
print(price(sets))
~~~

</details>

·

“One at a time,” said the clerk.

The first person in the queue was Midnight.

The other five were all on their way home when the bell went.

It was Midnight.

“I’m afraid I’ve forgotten which one I was.”

[Play](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/back-tonight.html) · [Nine Staircases](nine-staircases.md) · [The station](in-case-you-miss-me.md)
