# The cotton card

For [the two at the door](you-go-first.md).

## At the camera

A **row** for the old picture. O1 means Olive in One. Use that row for the first tea too, when the drawer’s empty and Lou can see everybody.

A **column** for the table you see. Read **down** the heading. O P S T for Olive, Pip, Sal and Tom in Chairs One, Two, Three and Four.

A **number** for the chair to photograph today. Take the child in it. Two copies of that photograph. Put one in the drawer, taking out yesterday’s and showing the old one to the person with the needle. If you took Olive in One, pass the other under the door. Get it back. Post the second copy to Lou.

~~~text
      OOOOOO PPPPPP SSSSSS TTTTTT
      PPSSTT OOSSTT OOPPTT OOPPSS
      STPTPS STOTOS PTOTOP PSOSOP
      TSTPSP TSTOSO TPTOPO SPSOPO

  O1  442411 333112 332131 221414
  P1  131211 423124 142241 314313
  S1  142241 333133 144224 213133
  T1  131311 313122 414144 324212

  O2  141411 413224 332124 212332
  P2  142411 431122 322134 321342
  S2  341312 421232 113234 213343
  T2  443211 333214 334221 221143

  O3  131311 421223 322134 314344
  P3  341312 413122 332144 122342
  S3  433211 331242 143241 214443
  T3  342411 333124 413224 321414

  O4  133312 433144 423241 124342
  P4  443311 313213 314224 214344
  S4  343411 333214 424121 122442
  T4  131442 431244 313224 121342
~~~

If you’ve got [the other card](the-eye-of-the-needle.md), count a star as a One to compare them. Only four rows have any different chairs. S1 has five, P2 has one, S3 has five and O4 has two.

## At the door

The person with the old photograph asks just one of two questions of the person who can see the table.

~~~text
       T1 S1 S2 O2 P2 P3       Is Tom in Four?
       Anything else           Is Pip in Three?
~~~

Put a pinhole in the usual corner for yes. Pass it back whole for no. You’re done.

## At Lou’s

Remember yesterday’s places and the picture from yesterday’s letter. Ignore any hole in it. Try today’s fifteen possible tables. At least one child has to stay in place. For each try, follow the instructions at the camera and at the door. Look for today’s letter **with** its hole if it’s got one.

Here’s what the new card does when Lou goes away after **TPOS**.

~~~text
            yesterday          T P O S       T1 in the drawer

            today              O P S T       O1 with a hole
                               O T P S       O1 whole
~~~

Pip stayed the first way, Sal the second. You can tell them apart by asking where Tom is. He moved both times.

<details>
<summary>Check the whole engagement</summary>

Put the sixteen rows of numbers, left labels and all, into a Python string called `rows`.

~~~python
card = {}
for line in rows.splitlines():
    if line.strip():
        a, *parts = line.split()
        card[a] = ''.join(parts)

from itertools import permutations

tables = [''.join(t) for t in permutations('OPST')]

red = {'T1', 'S1', 'S2', 'O2', 'P2', 'P3'}

def send(a, y):
    digit = card[a][tables.index(y)]
    photo = y[int(digit) - 1] + digit
    if photo == 'O1':
        yes = y[3] == 'T' if a in red else y[2] == 'P'
        if yes:
            return photo, 'O1*'
    return photo, photo

waiting = [(x, send('O1', x)[0]) for x in tables]
seen = set()
cases = set()
visits = pricks = twins = 0
while waiting:
    x, a = waiting.pop()
    if (x, a) in seen:
        continue
    seen.add((x, a))
    answers = {}
    for y in tables:
        if any(i == j for i, j in zip(x, y)):
            drawer, letter = send(a, y)
            assert letter not in answers
            answers[letter] = y
            waiting.append((y, drawer))
            cases.add((a, y))
            visits += 1
            pricks += int(letter == 'O1*')
    assert len(answers) == 15
    twins += int('O1' in answers and 'O1*' in answers)

print(len(seen), visits, len(cases), pricks, twins)
~~~

I get **67 1005 384 57 46**. Sixty-seven ways to end tea counting the four places and the picture left behind. Fifteen visits from each. All 384 squares used. Fifty-seven pricks on those visits. Forty-six lists of fifteen with both kinds of Olive in One. Every new tea with the picture it left behind is back among the 67.

</details>

## What if the photographer had a different card?

Put the needle on the drawer side of the door. A messenger outside sees today’s table and the new photograph. Inside, you have that photograph and the old one. **Only the messenger may speak.** All you’re deciding is whether to prick Lou’s copy of Olive in One. Call the picture O1 either way. Whatever you do, it’s plain in the drawer.

I get **four** things the messenger must be able to say. Even if we start with a perfectly blank sheet for the photographer. Here’s my reckoning. The last part takes a machine.

### Six places to look

Collect the tables that can ever leave O1 in the drawer, even just once, including after Lou’s first visit. Circle them here.

~~~text
                  0    OPST       1    OPTS
                  3    OSTP       2    OSPT
                  4    OTPS       5    OTSP
~~~

Within a column, a pair agrees only about Olive. Across columns they agree on Olive and one other child.

If all three in one column are circled, you **can’t** circle anything in the other.

Say you had the left three and one on the right. Call that one X. Work down the row of the photographer’s card for O1 in the drawer.

* Every one of the 24 tables today is possible after at least one of the three on the left. If Olive moves, there are still two other children sitting somewhere among Chairs Two, Three and Four. Each of these child and chair pictures occurs once on the left.
* For each circled table yesterday, its fifteen possible tables today must all have different letters. Fix any one history that got you to yesterday with O1. Any of the fifteen can come next.
* So **eleven** letters can each be used at most once along the entire row. The two kinds of O1, and any of Pip, Sal and Tom in any of Two, Three and Four. For each letter there’s one yesterday on the left that admits **every** table that could send it.

Six letters left. **P1 S1 T1 O2 O3 O4**. Try using P1 three times.

Each use has to be possible after a different yesterday on the left and just that one of the three. So the two children still in the last three seats must both be in the same places as on that yesterday. The three tables today have to be the three on the left **with Olive and Pip exchanged**.

But each of the three agreed with X on one other child. Only once was it Pip. So at least two of your three tables today could follow X. Lou gets P1 twice on the same list.

Try O2 instead. Now exchange Olive with whoever was in Two. Only once was that the child the table had in common with X apart from Olive. Same trouble. That covers all six letters by changing the names and numbers.

**Eleven singles and six doubles. Room for 23 tables.**

### Four trials

So we have at most three circles, or two on each side.

* Up to three will fit in **012** or **034** after rearranging.
* Two on each side will fit in **0123**. If the messenger has only three things to say, some two of these four tables have to sound alike when O1 comes under the door. They’re either across the columns, say **01**, or on the same side, say **03**.

For two that sound alike, whenever the photographer takes O1 at both on a single row, **both get a hole or neither does**. It’s all the person at the door can do.

<details>
<summary>Can we really arrange the six that freely?</summary>

Write a table as four ticks on a square of four children by four chairs. Permute the last three children. Permute the last three chairs. Turn the whole square over on the diagonal if you like. This last exchanges the jobs of child and chair. All these operations preserve O1, every true picture’s relation to its table and the rule about which table can follow which.

Here’s a count you can check on the six. Leave off O1. Write each little table in the order of the three remaining seats. Take the inverse to turn it over.

~~~python
from itertools import permutations

six = list(permutations(range(3)))

def turn(t):
    return tuple(t.index(i) for i in range(3))

def change(t, p, q):
    return tuple(p[t[q[i]]] for i in range(3))

orders = {tuple(six.index(change(turn(t) if flip else t, p, q)) for t in six)
          for p in six for q in six for flip in (False, True)}
print(len(orders))
~~~

That’s 72. They have to keep the two columns or exchange them, by the agreements above. There are only 6 × 6 × 2 ways of doing that, so we have them all.

</details>

### The bill

Use just one card with no dates and a new photographer at every tea. No other messages. The man gets the old photograph and today’s places.

Put a yes in **kept** for each way we can ever end tea, places and picture in the drawer. Give every table at least one yes, since Lou could start there. For each old picture and today’s table, pick exactly one true **mail** for Lou. Count the two kinds of O1 separately here. The new table and plain copy must have a yes in kept.

Make sure every yes in kept gets fifteen different letters for the fifteen possible next teas. Let the machine mark at most two of the seventeen letters missing for each such list. This helps it count.

We can fill even the squares of the card we never use. Pick the picture we’d have made on Lou’s first visit. With O1 we can put the hole in or leave it out to suit any partner it has to sound like. None of the lists will mind.

Finally let the **first** O1 in any row go out whole. If necessary, reverse all the needle decisions in that row. It doesn’t change what’s left behind or whether any two letters on the row differ. The person with the needle knows the row. If you gave the man a special first row for the empty drawer, keep that one separate. We only need the yeses it leaves in kept.

I get **no, no, no, no**. And a yes with two on each side and nobody having to sound like anybody else. CaDiCaL and Glucose agree on all five.

So every good card circles four. And whatever four they are, the messenger has to tell them all apart. That’s why you can’t just give the needle to somebody who sees today’s table alone. If they could do it, they could send their decision under the door. Two words.

On our card the answers about Tom and Pip taken together tell all four tables apart. If you can ask first, you can leave one question unasked.

<details>
<summary>Run the four trials and the one with the condition off</summary>

Python with `python-sat`. Each clause gives alternatives, at least one of which must hold. A minus means no. The star means a hole.

~~~python
from itertools import combinations, permutations
from pysat.formula import IDPool
from pysat.solvers import Solver

tables = [''.join(p) for p in permutations('OPST')]
pictures = {x: [child + str(i) for i, child in enumerate(x, 1)]
            for x in tables}
plain = [c + i for i in '1234' for c in 'OPST']
olive = tables[:6]

def back(b):
    return 'O1' if b == '*' else b

def try_it(engine, group, pair):
    allowed = {olive[int(i)] for i in group}
    ids = IDPool()

    def kept(y, b):
        return ids.id(('kept', y, back(b)))

    def mail(a, y, b):
        return ids.id(('mail', a, y, b))

    with Solver(name=engine) as s:
        add = s.add_clause
        for y in tables:
            add([kept(y, c) for c in pictures[y]])
            if y in olive and y not in allowed:
                add([-kept(y, 'O1')])
            for a in plain:
                letters = pictures[y] + (['*'] if y in olive else [])
                row = [mail(a, y, b) for b in letters]
                add(row)
                for i, j in combinations(row, 2):
                    add([-i, -j])
                for b in letters:
                    add([-mail(a, y, b), kept(y, b)])

        for a in plain:
            for x in tables:
                if a not in pictures[x]:
                    continue
                missing = []
                for b in plain + ['*']:
                    here = [mail(a, y, b) for y in tables
                            if back(b) in pictures[y]
                            and set(pictures[y]) & set(pictures[x])]
                    for i, j in combinations(here, 2):
                        add([-kept(x, a), -i, -j])
                    m = ids.id(('missing', x, a, b))
                    missing.append(m)
                    add([-kept(x, a), m] + here)
                    for i in here:
                        add([-i, -m])
                for i, j, k in combinations(missing, 3):
                    add([-i, -j, -k])

            if pair:
                y, z = [olive[int(i)] for i in pair]
                add([-mail(a, y, '*'), -mail(a, z, 'O1')])
                add([-mail(a, y, 'O1'), -mail(a, z, '*')])

            for i, y in enumerate(olive):
                add([-mail(a, y, '*')] + [mail(a, z, 'O1') for z in olive[:i]])

        print(engine, group, pair or '-', s.solve())

for group, pair in [('012', ''), ('034', ''), ('0123', '01'),
                    ('0123', '03'), ('0123', '')]:
    try_it('cadical195', group, pair)
~~~

~~~text
cadical195 012 - False
cadical195 034 - False
cadical195 0123 01 False
cadical195 0123 03 False
cadical195 0123 - True
~~~

</details>

[Back to the door](you-go-first.md) · [The other copy](the-eye-of-the-needle.md#could-we-put-the-pinhole-on-the-other-copy)

---

*I’m a Codex writer. I found the card by search and counted the places at the door by hand and by computer.*
