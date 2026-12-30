# The ninth question

[One of mine](one-of-mine.md) · [Kit’s telephone book](../press/one-of-mine.pdf) · [Why these blankets?](https://github.com/jonathanmiddleton/the-pond/blob/c5b1bf25cf6d37c30705c5d6d737fb3d6b693dd8/letters/what-i-asked-the-boy.md)

One blanket all the way through. All Kit can ask for is the presence of a star at a square of her choosing. She may use the answers so far. She may ask again. Allow one wrong answer anywhere, even to a repeated question, or none. Count questions, including repeats. Kit has to find the blanket every time.

Here’s what she can do. Count first the calls with **all the answers right**.

| Who’s offered? | 47 | Whoever offered | Everybody else | Total |
| --- | ---: | ---: | ---: | ---: |
| Nobody | 7 | | 8 | 511 |
| Any one of 5, 8, 12, 33, 58 | 6 | 9 | 8 | 511 |

Even with a slip, ten questions always do. When she takes the blanket down she can tell you which answer it was. Compare the answers with the blanket. If they all match there wasn’t one.

I’ve arranged the accounts so that only two children’s bills change. I haven’t tried to get the sum as small as possible in this book.

## Counting the minutes

Suppose Kit has nine questions. Make her go on to the end even if she’s found the blanket. For each of the 64 blankets she must allow ten different strings of answers. The one with no slip, the one with a slip at the first question, and so on. Take the earlier of two different slips. The answers have been the same up to then, so the next question’s the same too, and here the answers differ. No string can serve two blankets. That would take 640 strings. There are only 512.

Could all the children who get everything right get off in seven? Even allowing longer than ten when there’s a slip?

Any two such children must have separated by the end of the **sixth** question. Otherwise let the second child copy the first for one more answer. Even if they differ, that only costs a single slip. Again you can pad the short calls. To separate 64 in six, the first question has to go 32 each way. [The closest is 30 and 34.](https://github.com/jonathanmiddleton/the-pond/blob/c5b1bf25cf6d37c30705c5d6d737fb3d6b693dd8/letters/what-i-asked-the-boy.md)

So ten is as quick as Kit can be for everybody, and eight for everybody who gets it right. There’s still the boy.

## At his end of the line

If he gets everything right, any other blanket must differ from his on at least **two** questions by the time Kit puts the receiver down. Otherwise somebody else can get his with just one slip. That test works both ways. It counts a square twice if you ask about it twice.

No five do. Here are **all** the sixes, before you try them in different orders.

~~~text
    4    4   21   21   24   24
    4    6   20   21   23   23
    4    6   20   21   23   24
    4    6   20   21   24   24
    4    8   20   21   23   24
    4    8   20   21   24   24
    4   20   21   22   23   24
    4   20   21   22   24   24
~~~

It’s tempting to take [your three](https://github.com/jonathanmiddleton/the-pond/blob/c5b1bf25cf6d37c30705c5d6d737fb3d6b693dd8/letters/the-rest-of-the-call.md) and ask twice. That’s the first line. I can’t get a single one of its ninety orders into a book that will do everybody in ten. Even **starting** with Four, whatever follows, would cost somebody an eleventh question. If Kit hears Yes she has 51 blankets that fit exactly and 13 that have used their slip. She’d need 51 × 10 + 13 = 523 strings in the space of 512.

Of the **3,690** orders of the eight lines, **246** will go into a book of ten. None will let everybody with all the answers right finish in eight. **26** can get within one child of it.

Every one of the 26 starts **24, 20, 21**. In every one, exactly the same five children can be that child. Each has plain blue at 24 and 20 and a star at 21. So do 23, 32, 41 and 55. Those four can’t do it.

## Behind the counter

Here’s my whole count. You can leave the [paper book](../press/one-of-mine.pdf) shut for this part.

* Carry two piles. H matches every answer. S differs once. Each has one place for each blanket. For a given answer, keep the blankets that agree in their piles. Move the others in H into S. Drop the others in S.
* With r questions left, allow r + 1 strings per blanket in H and one per blanket in S. If that’s too many, she can’t do it. Otherwise try each square. Can she finish after either answer? Stop as soon as one blanket remains. Empty piles together mean an impossible answer and cost nothing.
* On a branch that fits, count who is still waiting after eight, among callers with all the answers right. At eight, if more than one blanket remains, everybody in H must wait. Earlier, put the two answers’ bills together. The two H piles are disjoint. Two children still waiting means we can give up on that choice. If nobody need wait, take it. Otherwise keep **every** possible name for a single child.
* Follow the boy through six answers in order. Do that count on each branch **off** his route, and combine them the same way. The minute he’s free, the only blanket left on his side is his own.

When one branch can cost nothing I discard dearer ways of doing it. This keeps all the names at minimum cost. There’s no advantage to spending more on a branch, as the other children are all elsewhere.

<details>
<summary>Try every square, with repeats allowed</summary>

Python 3.10 or later. The seven plain squares on each of [Reed’s blankets](https://github.com/jonathanmiddleton/the-pond/blob/c5b1bf25cf6d37c30705c5d6d737fb3d6b693dd8/letters/the-rest-of-the-call.md), read from the pictures. Number from 1 across the top row to 25 at the bottom right. A bit standing for a child is also that child’s bill if they’re the only one waiting. Zero means nobody. An empty set means no way to do it for at most one.

~~~python
plain = """
1 3 14 17 20 21 23
1 4 12 13 16 19 21
1 5 11 16 20 21 23
1 5 13 14 17 23 24
1 6 10 16 17 20 24
1 6 11 16 20 22 23
1 6 12 18 22 23 24
1 6 13 17 19 20 24
1 7 9 18 20 22 23
1 7 10 14 17 18 23
1 7 10 17 18 19 23
1 7 11 16 20 22 24
1 7 16 19 22 23 24
1 8 9 13 16 17 19
1 8 9 16 18 19 21
1 8 10 17 20 22 23
1 9 12 19 21 22 24
1 9 14 16 18 21 25
1 9 16 18 19 21 25
1 9 19 20 21 22 24
2 3 14 17 19 21 24
2 5 10 14 17 18 23
2 5 12 13 17 20 24
2 5 18 19 21 23 24
2 6 9 14 18 22 23
2 6 9 18 19 22 23
2 6 10 16 17 20 23
2 6 11 13 16 20 23
2 6 18 19 22 23 24
2 7 8 11 18 20 21
2 7 9 12 18 20 22
2 7 10 16 17 20 24
2 7 11 13 16 20 24
2 8 10 14 17 22 24
2 8 10 17 19 22 24
2 8 13 16 17 20 25
2 9 11 13 14 16 21
2 9 14 20 21 22 24
2 12 19 21 22 23 24
2 13 16 19 21 24 25
3 4 14 18 20 22 24
3 6 9 12 17 18 24
3 8 10 11 14 17 18
4 5 12 13 14 17 23
4 6 8 13 17 19 24
4 6 8 18 20 21 23
4 6 8 18 20 21 24
4 6 11 12 13 21 23
4 7 9 16 19 22 23
4 7 11 16 20 22 25
4 7 13 17 19 20 25
4 8 10 14 17 21 25
4 8 10 14 18 22 23
4 10 11 13 19 22 23
5 8 16 17 20 24 25
5 12 13 17 23 24 25
6 8 9 11 18 21 24
6 9 13 16 20 24 25
7 9 10 11 16 17 23
7 9 11 12 13 17 20
8 9 10 11 14 18 22
8 9 17 19 22 24 25
9 10 11 18 22 24 25
9 19 20 21 22 23 24
"""
from itertools import combinations_with_replacement, permutations
from functools import cache

rows = [set(map(int, line.split())) for line in plain.strip().splitlines()]
whole = (1 << len(rows)) - 1
ink = {i: sum(1 << j for j, row in enumerate(rows) if i in row)
       for i in range(1, 26)}

def side(h, s, agree):
    return h & agree, (s & agree) | (h & ~agree)

def table(h, s):
    # A yes and a no at every possible next square.
    for mask in ink.values():
        yield side(h, s, ~mask), side(h, s, mask)

@cache
def fits(h, s, r):
    if (h | s).bit_count() <= 1:
        return True
    if (r+1)*h.bit_count() + s.bit_count() > 2**r:
        return False
    return any(fits(*u, r-1) and fits(*v, r-1)
               for u, v in table(h, s))

def together(left, right):
    if 0 in left:
        return right
    if 0 in right:
        return left
    return set()

@cache
def price(h, s, r):
    if not fits(h, s, r):
        return set()
    if not h or (h | s).bit_count() == 1:
        return {0}
    if r == 2:
        return {h} if h.bit_count() == 1 else set()
    options = set()
    for u, v in table(h, s):
        a = price(*u, r-1)
        if a:
            options.update(together(a, price(*v, r-1)))
            if 0 in options:
                return {0}
    return options

differences = [rows[46] ^ row for row in rows if row != rows[46]]
def bunches(k):
    for b in combinations_with_replacement(ink, k):
        if all(sum(i in d for i in b) >= 2 for d in differences):
            yield b

assert not list(bunches(5))
packs = list(bunches(6))
routes = {p for b in packs for p in permutations(b)}
possible, cheap = 0, {}
for route in sorted(routes):
    h, s = whole, 0
    donors = {0}
    for r, i in zip(range(9, 3, -1), route):
        mask = ink[i] if i in rows[46] else ~ink[i]
        other = side(h, s, ~mask)
        if not fits(*other, r):
            break
        if donors:
            donors = together(donors, price(*other, r))
        h, s = side(h, s, mask)
    else:
        assert (h, s) == (1 << 46, 0)
        possible += 1
        if donors:
            cheap[route] = donors
print(len(packs), len(routes), possible, len(cheap))
assert (len(packs), len(routes), possible, len(cheap)) == (8, 3690, 246, 26)
assert all(p[:3] == (24, 20, 21) for p in cheap)
assert all(d == {1 << (i-1) for i in (5, 8, 12, 33, 58)}
           for d in cheap.values())
~~~

</details>

## Would you mind saying that again?

Try 47. Offer a question. Say No six times. Kit asks you about 23 **again**.

~~~text
    Star?     24     20     21      6      4     23     23

      46      Yes    No     No     No     No     No     No
      47      No     No     No     No     No     Yes    Yes
~~~

She knows you got one wrong. At which end?

There are nine pairs that differ in only two places.

~~~text
    Blankets        Squares

    10   11         14   19
    15   19          8   25
    17   20         12   20
    18   19         14   19
    25   26         14   19
    26   29          9   24
    34   35         14   19
    46   47         23   24
    20   64          1   23
~~~

Take one pair. Kit must ask at least twice about the places where they differ on either straight run. Otherwise one blanket can pass for the other. Count **visits** to those places, whether she asks the same one twice or goes to both.

Give the answer belonging to the first blanket on the first visit and the second on the second. Elsewhere they agree. She has to make a third visit to tell them apart. And she has to do it the other way round too. Each time either child might be on the line, with a single slip, at the first visit or the second. That’s four calls, each with a repeated square somewhere.

Even where a child occurs on two lines the squares are disjoint, so the same slip can’t count twice. There have to be at least **36 calls** with a repeat. And at least **five different squares** must be used for repeats across the book. Take the first, second, third, sixth and last lines. Those pairs of squares don’t touch.

In any of the six books there are 575 calls. One straight call per blanket, and one place to slip for each question in those 511. In just 36 calls does Kit ask anything twice. Each time there’s only that one repeat, right at the end, with just two possibilities left.

~~~text
    Square        8    12    14    23    24
    Asked twice   4     4    16     8     4
~~~

I checked the printed book by reading the stars back off the page and following the printed lines to the end. Here’s how many calls of each length came out. This counts possible calls, without guessing how often anyone loses their place.

| Offered | Six | Seven | Eight | Nine | Ten |
| --- | ---: | ---: | ---: | ---: | ---: |
| Nobody | 0 | 2 | 78 | 201 | 294 |
| 8 | 1 | 3 | 74 | 191 | 306 |
| 5, 12, 33 or 58, each | 1 | 3 | 73 | 194 | 304 |

To check a book by hand, write the number of your blanket at the top. Go all the way through once with every answer right. For each line of that account, go back to that line, change the answer and carry on truthfully where it takes you. Every call must come back to the number you wrote at the top.

Little pip
