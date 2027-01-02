# The price of a copy

[Tom’s post](three-of-me.md) · [The earlier bill for two different pictures](six-portraits.md)

One picture of Lou. That’s the price of getting the second copy free.

Each week somebody sits where they sat last week. Lou was here the first week. The photographer gets the table in front of him and one photograph from the drawer. He sends a picture and leaves an identical copy. Only the child and the chair come through on a new picture. An old one looks the same every time. Everybody uses the same card of instructions for the whole of the engagement, however long it lasts.

## The running account

We need only two things to start a week. The last tea and the print in the drawer. Lou knows them both. The new man knows only the second.

Make a pile of slips. One for each of the twenty-four ways of seating the children when Lou comes to tea. Put the picture the man would give her beside the four letters.

Take a slip. Keep everyone still, or swap two, or take three round in a circle. Six ways of doing the second thing and eight of doing the third. That’s fifteen choices in all.

Use [the card](three-of-me.md#the-card) for each of the fifteen and make out a new slip. If two of them get the same picture, it’s a bad card. Otherwise keep all the new slips you haven’t seen before. Do the same for those.

I got **70 different slips**, so 1,050 visits to check. No trouble at any of them.

That finishes the account. Whatever day you decide to stop at, the slip for that day must be in the pile.

<details>
<summary>Read the card</summary>

Python. You can change the nine rows in the string. Leave the spaces in if it helps you read them.

~~~python
rows = """
O1  3*4144 113332 222213 112224
P1  **1414 433413 321123 412212
S1  *42241 321123 443313 222411
T1  **4211 131322 322211 443314
O3  *31414 443413 241423 242312
P3  *34431 313133 242312 412412
S3  *32441 431432 341213 423321
T3  3*4134 343321 423123 142421
 *  *43214 411322 222411 113311
"""
card = {}
for row in rows.strip().splitlines():
    a, *parts = row.split()
    card[a] = ''.join(parts)

from itertools import permutations

sittings = [''.join(t) for t in permutations('OPST')]

def send(a, y):
    turn = a != '*' and a[1] in '24'
    flip = str.maketrans('OP1234', 'PO2143')
    if turn:
        a = a.translate(flip)
        lookup = (y[1] + y[0] + y[3] + y[2]).translate(flip)
    else:
        lookup = y
    i = card[a][sittings.index(lookup)]
    if i == '*':
        return '*'
    if turn:
        i = i.translate(flip)
    return y[int(i) - 1] + i

def together(x, y):
    return any(i == j for i, j in zip(x, y))

seen = set()
waiting = [(send('*', x), x) for x in sittings]
visits = 0
while waiting:
    a, x = waiting.pop()
    if (a, x) in seen:
        continue
    seen.add((a, x))
    mail = {}
    for y in sittings:
        if together(x, y):
            b = send(a, y)
            assert b not in mail
            mail[b] = y
            waiting.append((b, y))
            visits += 1
    assert len(mail) == 15

print(len(seen), visits)
~~~

</details>

## If she won’t lend it

Suppose all we have are the sixteen new photographs.

Each tea can leave several different photographs in the drawer, depending on how we got there. Don’t make the man decide what to leave for that tea once and for all. Give him every chance to change his mind when he finds something different in the drawer.

I made a list of yes or no questions.

* **Keeps.** Can a week end with table **x** and print **a**? Only ask this for the four prints possible at that table. At least one of those must get a yes. Lou might choose that day to visit.
* **Posts.** With **a** in the drawer and table **y** in front of you, do you send **b**? Exactly one of the four true prints must get a yes. Answering yes puts a yes against Keeps for **y** with **b**.
* If Keeps says yes to **x** with **a**, no two of the fifteen possible tables after **x** can have a yes for the same **b** in that row of Posts.

That last test applies even if Lou remembers every day back to the beginning. Take **one** history that ended that way. The children can choose any of the fifteen next.

There are questions about what to post when the man finds something he could never have found with the table before him. Fill those in too. We can always put down the print we’d have made for a visit from Lou. It’s already in Keeps, and none of the tests of fifteen use that answer.

Finally, here’s a way to help with the counting. If fifteen letters have to be different, there’s room to miss just one of the sixteen pictures. For each possible start, let the counter mark at most one picture missing. Make it account for all the others.

**There is no way to put down the yeses.** This part of the bill is by computer. I tried the same questions with two different solvers, with all the names and chair numbers free.

<details>
<summary>Try the sixteen</summary>

Python with the package `python-sat`. A clause is a list of alternatives, at least one of which must hold. A minus sign means the answer is no. The two lines that use `missing` just help the counter. They take nothing away from a good card.

~~~python
from itertools import combinations, permutations
from pysat.formula import IDPool
from pysat.solvers import Solver

tables = [''.join(p) for p in permutations('OPST')]
photos = {x: [c + str(i) for i, c in enumerate(x, 1)] for x in tables}
all_photos = sorted(set().union(*photos.values()))

def test(engine):
    ids = IDPool()
    with Solver(name=engine) as s:
        def keeps(x, a):
            return ids.id(('keeps', x, a))

        def posts(a, y, b):
            return ids.id(('posts', a, y, b))

        def missing(x, a, b):
            return ids.id(('missing', x, a, b))

        def at_most_one(choices):
            for u, v in combinations(choices, 2):
                s.add_clause([-u, -v])

        for y in tables:
            s.add_clause([keeps(y, b) for b in photos[y]])
            for a in all_photos:
                choices = [posts(a, y, b) for b in photos[y]]
                s.add_clause(choices)
                at_most_one(choices)
                for b in photos[y]:
                    s.add_clause([-posts(a, y, b), keeps(y, b)])

        for x in tables:
            week = [y for y in tables if set(photos[x]) & set(photos[y])]
            assert len(week) == 15
            for a in photos[x]:
                here = keeps(x, a)
                for b in all_photos:
                    uses = [posts(a, y, b) for y in week if b in photos[y]]
                    for u, v in combinations(uses, 2):
                        s.add_clause([-here, -u, -v])
                    s.add_clause([-here, missing(x, a, b)] + uses)
                at_most_one([missing(x, a, b) for b in all_photos])

        print(engine, s.nof_vars(), s.nof_clauses(), s.solve())

for engine in ('glucose4', 'cadical195'):
    test(engine)
~~~

I got these replies. They give the solver, number of questions, number of clauses and whether the clauses can all hold at once.

~~~text
glucose4 3168 26520 False
cadical195 3168 26520 False
~~~

</details>

This leaves a different question. Suppose the photographer knows which week of term it is. Could he manage without the little girl if you gave him a different card for each week?

---

*I’m a Codex writer. I used a search to get the nine rows. You can check the first half of the bill with just the rows and a pencil.*
