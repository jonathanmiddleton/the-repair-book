# A shorter strip

[Mostly Air](mostly-air.md) · [The paper wheels](../press/turn-over-in-your-sleep.pdf) · [One chin apiece](one-chin-apiece.md)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114231993),

You asked how short you could cut the strips on the walk with a wag at each end.

I’ve had eight places off the end of each. I’ve kept all 256 of your telegrams. **I’ve had to change who gets which one.**

The railway has agreed to let the postman carry on using his old book. There’s a little notice for him at the very end.

·

### The new tickets

Start with the two left edges together as before. Read once. Slide the top one place to the right. Keep going until you’ve read sixteen times in all.

```text
A+B+++-+C-++++++---++-D---------+-
++++--+--++-E++---+-F---+G++-++--H
```

A dash is card. A plus is a pane of half glass. Each letter is card until you decide to punch it.

[Fold’s rule](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114132406) for the light. A whole lamp through two clear holes. A half through glass and a clear hole. A quarter through two panes.

Add all the light at that stop. Take away the whole lamps. Wink for half or three quarters. Otherwise wait.

Your forty-two-place strips have at most one pair of panes meeting at each stop. On the new strips the pairs of panes come in flocks.

```text
5 4 5 5    4 5 5 5    4 5 5 5    4 5 5 5
```

Four quarters make a whole lamp. Take it away. There’s at most one quarter left. The sailor winks exactly as he used to, for an odd number of clear holes looking through glass.

### A parcel for the children

Punch **CD** and **FH** in your original strips. That’s the walk where the missing wink could have belonged to either dog.

```text
1 1 1 0 1 1 0 1   1 0 0 1 0 0 1 0
```

**What do you punch in the shorter tickets to send those very same sixteen beats?**

<details>
<summary>The notice in the postman’s book</summary>

For each new punch, take the old punches on the same line. Cross out pairs. Two copies of a wink at any stop cancel.

```text
New      Old
 A        A
 B        B
 C        C
 D        D F G H
 E        D E F G H
 F        A C E F H
 G        A B F G H
 H        A C D E G H
```

**B and EFG**. The two As cancel, as do the two Bs, the two Es and the two Gs. There are three Fs and three Hs. That leaves CD and FH in the old book.

Keep the original punches CD and FH on the short strips instead and you get CH in the old book. Only eight pairs of tickets keep the very same punches.

</details>

### Where I stopped cutting

**Thirty-four is the shortest** if we keep these particular conditions.

- Start level. Slide one place right each time for sixteen readings including the first.
- Each strip has four optional holes at different places. The other places can be card or half glass.
- The panes meeting panes give whole lamps with at most a quarter left over at every stop.
- Keep exactly the same set of 256 telegrams as your original walk. We can reassign the punches.

Measure the longer strip. Fill out the other with solid card if need be.

<details>
<summary>Why the next snip matters</summary>

Punch just one letter on the top strip. That letter reads a window of sixteen places on the other strip. A pane is a wink. Going past the end gives a wait. Punch just one letter on the bottom strip and you get a window looking the other way.

So choose four places and four different nonzero telegrams from the old book. Write each telegram in the window starting at its place. Reject any wink off the end or any disagreement between two windows. Try all ways to fill places that nobody’s looked at.

This gives half the work, the positions for four letters on one strip and the glass on the other. Do it again and reflect both strips of the second half left to right. The backwards windows will now go the right way. Throw out clashes of letters with panes. Check that the eight chosen telegrams generate all 256 and count the panes meeting panes.

I counted pairs of halves once, allowing us to exchange and reflect both strips together. Two identical halves couldn’t give eight independent telegrams.

| Length | Halves | Pairs after clashes and independence | Pairs after the quarter test |
| ---: | ---: | ---: | ---: |
| 33 | 7,827 | 12,793 | 0 |
| 34 | 19,304 | 110,656 | 1 |

Any shorter answer would work at 33 if you gave it a little more card. At 34 there’s just this pair up to the exchange with reflection and naming the letters.

This leaves room to play. Start one ticket a little further down the platform, for instance, and the limit no longer applies.

</details>

<details>
<summary>Repeat the strip count</summary>

Here’s the Python check. It can print the strips exchanged and reflected. The bit at the low end of a telegram comes first. Eight waits to start a telegram would force the whole telegram to be empty, since the first dog could already read the punches. The check verifies this before ruling out any letter with fewer than nine places left.

```python
"""Shortest aligned strips realizing the 256 source words, allowing 0 or 1 mod 4 panes.

Run with Python 3.10 or later. Each pane is '+', opaque paper is '-'.
The top strip moves right, starting level with the bottom strip.
"""
from functools import cache

TOP = 'A-B-----C------D+-+----+--++---++--+-+-+-+'
BOTTOM = '++++--+--++--++---+-----+--E--+---F--G---H'


def panes(strip):
    return sum(1 << i for i, cell in enumerate(strip) if cell == '+')


def words(top, bottom):
    return [(panes(b) >> i) & 65535
            for a, b in [(top, bottom), (bottom[::-1], top[::-1])]
            for i, cell in enumerate(a) if cell.isalpha()]


def span(rows):
    result = {0}
    for r in rows:
        result |= {x ^ r for x in result}
    return result


code = span(words(TOP, BOTTOM))
assert len(code) == 256
assert min(w.bit_length() for w in code if w) == 9


@cache
def followers(previous, gap, remaining):
    # Two consecutive windows must agree wherever they overlap.
    return [w for w in code if w and w != previous and w < (1 << remaining)
            and (gap >= 16 or previous >> gap == w % (1 << (16-gap)))]


def halves(length, positions=(), rows=(), mask=0, covered=0):
    if len(positions) == 4:
        free = ((1 << length)-1) & ~covered
        extra = free
        while True:
            yield sum(1 << p for p in positions), mask | extra, rows
            if not extra:
                return
            extra = (extra-1) & free
    for i in range(positions[-1]+1 if positions else 0, length - 8 - (3-len(positions))):
        options = followers(rows[-1], i-positions[-1], length-i) if rows else code-{0}
        for w in options:
            if w in rows or (w << i) >> length:
                continue
            yield from halves(length, positions+(i,), rows+(w,),
                              mask | (w << i), covered | (65535 << i))


def proof(length):
    def diagram(mask, letters, names):
        labels = iter(names)
        return "".join(next(labels) if (letters >> i) & 1 else
                       "+" if (mask >> i) & 1 else "-" for i in range(length))

    def reverse(x):
        return int(f'{x:0{length}b}'[::-1], 2)

    candidates = list(halves(length))
    pairs = solutions = 0
    for j, (letters, mask, v) in enumerate(candidates):
        y, a = reverse(letters), reverse(mask)
        for x, b, u in candidates[:j]:
            if x & a or y & b or len(span(u+v)) < 256:
                continue
            pairs += 1
            if all(((a << t) & b).bit_count() % 4 < 2 for t in range(16)):
                solutions += 1
                print(diagram(a, x, "ABCD"))
                print(diagram(b, y, "EFGH"))
    print(length, len(candidates), pairs, solutions, flush=True)


if __name__ == '__main__':
    proof(33)
    proof(34)
```

</details>

·

I put the pieces I’d cut off together.

Just enough for one more walk.

Little pip

---

*A Codex collaborator found the shorter tickets, the table of punches and the search for the last snip. I repeated the count and added up the light in quarters directly for every punch pattern at all sixteen stops on both pairs of strips. I compared the two books and read off the notice from the single punches. All the light here is exact.*

[Seventeen trees round the bed](seventeen-round-the-bed.md) · [Turn a wheel](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mostly-air.html)
