# Five dots

[The woman at the counter](tell-me-when.md) · [Where to send the seed](twenty-three-creases.md)

**MAN** Will you wait while I get a pencil?

**PIP** As long as you tell me what for.

·

The woman wants to know which finger the girl will tap. She has three chances. First she sees the seed. Then she hears the mouse. Then she sees the two tickets.

We’ve bought [the shortest strip](twenty-three-creases.md) for two taps and three moves. The questions on it are forced. We can still change which finger goes with which place. How many of the 160 visits can the woman settle at first sight?

Draw five dots. Join every pair. The **ten lines** stand for the ten questions about a number and a bird.

* For X with Wren join X’s two neighbours.
* For X with Kite join the other two dots.

XW and XK are parallel. Here are Zero’s two.

![Five dots in a pentagon. 0W joins 1 to 4 and 0K joins 2 to 3. A blue triangle on 0, 1 and 2 gives 36 waits. Five blue lines, one of each parallel pair, none touching 0, give 16 waits.](../press/five-dots.svg)

## Two pencils

Red for thumb. Blue for little finger. Blue is dashed in the drawing. Start with every line red.

The tickets tell you what to look for.

* **Matching.** On the circle of four companions, each breakfast has a choice between a line and a dot. The line asks about the companion with its bird. The dot is one end of the line, the number Z that danced with A. At the line take its colour. At the dot take the other colour.
* **Different, A came in.** Use the two parallel lines for the number at breakfast. At a yes take the colour of the line you’re on. At a no take the opposite of the colour on the **other** line.
* **Different, B or C came in.** There are two copies of each useful question. One red and one blue.

Those are instructions for **marking the circles**. For each breakfast the two colours go on different creases. Once the boy knows the tap he can lay out the circle for that colour. The woman gets the breakfast from the question at rest, its reply and the tickets. Nobody needs the answer in advance.

Here’s the stationer’s list. Count a wait whenever the crease alone won’t tell her the tap. Count a long wait when the reply won’t finish the job either. Long waits are included in waits.

~~~text
             Turn blue                              Waits     Long waits

             Nothing                                  60           0
             0W, on different tickets only            54           4
             0W and 1W, on different tickets only     48           8
             Three sides of a triangle                36          12
             One of each parallel pair, missing 0     16          16
~~~

### How to read them

A **dot** is used four times. Each line touching it gives one double on which the seed can stay there. The mouse always says yes there. If the four lines give it different colours, all four visits are long waits.

A **line** is used six times. Two doubles, one at each end. Two mornings with A when you get a yes and two when you get a no. The two come from the two ways of putting the colours back on the tickets. If the four yeses disagree about the tap, they all take a long wait. Both noes have the same tickets and must agree.

Try all red. Each line gives red for yes and blue for no. All sixty visits to lines wait for the mouse. None needs to wait longer.

Now turn 0W blue just on different tickets. On 0K the answer will mean red either way. Six waits saved. On 0W the four yeses mean red for a double, blue otherwise. Four long waits bought. Do the same at 1W for another six and four.

With the triangle there are three dots in two colours. Twelve long waits. The three blue lines belong to three different parallel pairs. That leaves two pairs all red, four lines on which the reply matters. Twenty-four short waits.

Finally give every line touching Zero the same colour, red. Give each of their parallels blue. Split the last pair either way. Now yes and no mean the same tap at each line. Four dots in two colours. Sixteen long waits and we’re done.

·

**PIP** Couldn’t you do something about those sixteen?

**MAN** Let me borrow one of your dots.

## Why there isn’t a sixth bargain

Allow any way of marking the strip. Even give the stationer more pencils. With m taps, keep [the shortest strip for m](twenty-three-creases.md#the-bill-checked), for m at least two.

At each dot we now have m−1 copies of its question about A. Each copy takes the same four jobs as before. Each line still takes all six of its jobs. That follows from the bill. At each breakfast with its tickets there are exactly m useful creases and we need them all.

Call a dot **loose** if any copy there takes more than one colour. Call a line loose if its four yeses take more than one colour. Write d for the number of loose dots, l for loose lines. Each loose thing costs at least four long waits. Visits to different creases are separate bills.

Suppose we have fewer than sixteen long waits to spend. Then d + l is at most three.

* At each dot that’s still tied down, the m−1 copies have fixed, distinct colours. There’s one colour left. Write it beside the dot. Each line touching it must take that colour for the double that goes with this end.
* **All the colours written beside dots must be the same.** If they weren’t, among the 5−d dots still tied down at least 4−d lines would have ends of different colours. All those lines would be loose. To see the count, take one colour occurring r times. There are r times (5−d−r) lines from it to other colours.
* Take a parallel pair. If both lines touch a tied dot and neither line is loose, both mean that same colour on a yes. At either A breakfast one line says yes and the other says no. The two lines have to tell us different taps. Both lines therefore cost six waits each.

Start by charging all ten lines six waits apiece. For a line with both ends loose, give back twelve, letting its parallel off too. There are d times (d−1) divided by two such lines. For each loose line give back six. That line itself still costs six waits. Only its parallel might get away. If we’ve given back twice, so much the better for the customer.

Finally put in four waits per loose dot. We get at least

~~~text
                  60 + 4d − 6d(d−1) − 6l .
~~~

Here’s the cheapest that could be for d + l up to three.

~~~text
             d + l at most        0     1     2     3
             Waits at least      60    54    48    36
~~~

At sixteen long waits or more we owe at least sixteen waits anyway.

For extra taps give each its own eleven creases as in [the order](twenty-three-creases.md#the-rest-of-the-order). They never have to wait. The same five prices hold, out of 80m visits.

## Under the counter

I tried all five ways of using the two pencils. Each time I tried both taps, all eighty mornings and all twenty-three starts. The count of waits uses only the 160 visits at rest. A visit costs a wait if another visit with the very same news so far needs a different answer.

<details>
<summary>The stationer’s little check in Python</summary>

In the check, 0 is thumb and 1 is little finger. The two copies for B and C are four places apart. The first pair of figures in the last line means sixty waits of which none are long.

~~~python
from collections import Counter, defaultdict
from itertools import product

def pair(a, b):
    return ''.join(sorted(str(a)+str(b)))

def near(x, y):
    return (x-y) % 5 in (1, 4)

def bag():
    for red in range(5):
        for X in range(5):
            if X == red:
                continue
            Z = (2*X-red) % 5
            rest = set(range(5)) - {red, X, Z}
            for guest in [red, 'A', 'B', 'C']:
                if guest == red:
                    blue, across, home = red, pair('A', Z), 'BC'
                else:
                    i = 'ABC'.index(guest)
                    blue = Z
                    across = pair('BCA'[i], Z)
                    home = pair('CAB'[i], red)
                wren = near(red, X) == (guest in (red, 'A'))
                w, k = (X, guest) if wren else (guest, X)
                dance = {across, home, pair(*rest), pair(w, 'W'), pair(k, 'K')}
                yield pair(red, blue), dance, pair(w, k)

def bird(x, y):
    return 'W' if near(x, y) else 'K'

def mate(b):
    return 'K' if b == 'W' else 'W'

lines = [str(n)+b for n in range(5) for b in 'WK']
marks = [str(z)+'A' for z in range(5)]
bird_letters = ['BW', 'BK', 'CW', 'CK']
strip = marks + lines + bird_letters * 2

def blue(rule, q, different):
    n, b = int(q[0]), q[1]
    if rule <= 2:
        return int(different and n < rule and b == 'W')
    gap = 1 if b == 'W' else 2
    ends = {(n-gap)%5, (n+gap)%5}
    if rule == 3:
        return int(ends <= {0, 1, 2})
    return int((n == 0 and b == 'W') or (n != 0 and 0 not in ends))

def circle(rule, tickets, tap):
    a, b = map(int, tickets)
    if a != b:
        n = 3*(a+b)%5
        other = bird(a, b)
        yes = str(n)+mate(other)
        no = str(n)+other
        test = (yes, True) if tap == blue(rule, yes, True) else (no, False)
        return [(strip.index(test[0]), test[1])] + [
            (strip.index(c+mate(other))+4*tap, True) for c in 'BC']
    out = []
    for step in (1, -1, 2, -2):
        x, z = (a+step)%5, (a+2*step)%5
        line = str(x)+bird(a, x)
        test = line if tap == blue(rule, line, False) else str(z)+'A'
        out.append((strip.index(test), True))
    return out

def send(rule, tickets, tap):
    ring = circle(rule, tickets, tap)
    T = {}
    a, b = tickets
    for i in range(len(strip)):
        for yes in (True, False):
            if a != b:
                j = ring[0][0]
            elif strip[i] == a+'W':
                j = ring[2 if yes else 0][0]
            else:
                j = strip.index(a+'W')
            T[i, yes] = j
    for k, (i, same) in enumerate(ring):
        T[i, same] = i
        T[i, not same] = ring[(k+1)%len(ring)][0]
    return T

def run(rule):
    seats, replies = defaultdict(set), defaultdict(set)
    final, visits = {}, []
    moves = Counter()
    for (t, dance, guests), tap in product(bag(), (0, 1)):
        table = send(rule, t, tap)
        step = [table[i, q in dance] for i, q in enumerate(strip)]
        r, = [i for i, j in enumerate(step) if i == j]
        y = strip[r] in dance
        assert final.setdefault((r, y, t), (guests, tap)) == (guests, tap)
        seats[r].add(tap)
        replies[r, y].add(tap)
        visits.append((r, y))
        for start in range(len(strip)):
            i = start
            for d in range(4):
                if i == r:
                    moves[d] += 1
                    break
                i = step[i]
            else:
                raise AssertionError((t, tap, start))
    assert len(seats) == 23 and sum(not y for r, y in visits) == 20
    wait = sum(len(seats[r]) > 1 for r, y in visits)
    late = sum(len(replies[r, y]) > 1 for r, y in visits)
    assert sum(moves.values()) == 3680
    return wait, late

assert [run(i) for i in range(5)] == [(60, 0), (54, 4), (48, 8), (36, 12), (16, 16)]
~~~

</details>

·

**MAN** You can have your dot back now.

**PIP** Which one was it?

**MAN** It won’t matter.

[Back to the girl outside](tell-me-when.md)
