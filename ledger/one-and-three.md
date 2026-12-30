# One and three

[The cardboard](ten-little-windows.md) · [Why ten windows](the-eleventh-window.md) · [Fold’s two roads](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910)

*The boy has put the two bills on the counter.*

**SIX** They’re the same.

**BOY** You’ve got your thumb on it.

~~~text
                Figures 39,127 to 39,182 after the point

   Whole number   04883124399771740885547278623123 120045809320377346855840
    Ten windows   04883124399771740885547278623123 368053585330863033744951
~~~

The first 39,158 figures after the point agree. At the next place there’s a one on the first bill and a three on the second.

·

The two starts are one cup and three cups. Take **106,650** quiet steps from each.

For the whole number I’ve used the same rule as on [the cardboard](ten-little-windows.md) except at step 106,316 on the road from three. Let two wait there instead of five. Check the long endings as you go. Even on the new road after the change there are no more before we stop counting. The [three subtractions](the-eleventh-window.md#which-answer-at-the-long-ending) justify the choices over this whole stretch.

Write each charge as a little sum in X and Z. Discount by h = 3/7 a step. Omit the tail. Both roads have the same length N. Give their sums a common denominator L = 7 to the power (N − 1).

~~~text
                 W(1)   ≈   (A X + B Z + C) / L
                 W(3)   ≈   (U X + V Z + W) / L
~~~

W on its own at the right is just a number, like C. Put the fractions in the equations for X and Z. Solve two ordinary linear equations.

Why is it all right to use the same choices when solving? At the **true prices** the two finite sums have only left off a tail. It’s at most 13 hᴺ on either road. The replacement with these finite sums is still a contraction by at most 5/8, even with the choices fixed, by the [same argument](the-eleventh-window.md#one-decision-to-make-in-advance). So 40 hᴺ will cover the whole error in X. No further comparisons at the approximate prices needed.

Multiply each result by 10 to the power 39,196 and round down. I get a difference of

~~~text
                       24800777601048568688911108598527063308
~~~

Allow four either way in that last place for both tails and both roundings together.

<details>
<summary>The till, in Python 3</summary>

~~~python
N = 106650
D = 39196
ends = ("1202", "2202", "020202", "220202", "0000202",
        "2000202", "01000202", "11000202", "021000202", "1221000202")
five = {s for t in ends for s in range(int(t, 3), 59049, 3**len(t))}
assert len(five) == 1696

def road(start, card):
    s = start
    row = bytearray()
    long = []
    for i in range(N):
        r = s % 59049
        extra = r in five
        if r == 37928:
            u = s % 3**26
            long.append((i, u))
            if not card and u == 337507824404:
                extra = False
        row.append(5 if extra else r % 3)
        s = (7*s)//3 - int(extra)
    if start == 1:
        assert long == [(42111, 2096418161153)]
    else:
        assert long == [(17321, 1349197589099), (106316, 337507824404)]
    return row

# Coefficients of X, Z and 1. Common denominator 7**(length-1).
def bill(row):
    if len(row) == 1:
        return {0:(0,0,0), 1:(1,0,0), 2:(2,0,-2), 5:(0,1,0)}[row[0]]
    k = len(row)//2
    p, q = 7**(len(row)-k), 3**k
    left, right = bill(row[:k]), bill(row[k:])
    return tuple(p*x + q*y for x,y in zip(left,right))

A,B,C = bill(road(1, True))
L = 7**(N-1)
a,b,c = 21*L - 3*A, -3*B, 56*L + 3*C

def till(card):
    U,V,W = bill(road(3, card))
    u,v,w = -7*L - 3*U, 14*L - 3*V, 70*L + 3*W
    assert a*v > b*u
    return (c*v - b*w)*10**D // (a*v - b*u)

lower, higher = till(False), till(True)
assert 40 * 10**D * 3**N < 7**N

def through(x, n):
    return x // 10**(D-n)

k = 39159
for x in (lower, higher):
    assert through(x-2, k+23) == through(x+2, k+23)
    print(f"{through(x, k-1) % 10**32:032d}", f"{through(x, k+23) % 10**24:024d}")

assert through(lower, k-1) == through(higher, k-1)
assert through(lower, k) != through(higher, k)
print(higher - lower)
~~~

</details>

·

**SIX** You had me worried there for a minute.

**BOY** Can I have the difference?

**SIX** What on earth would you do with it?

**BOY** I know a man with a pair of scissors.

Little pip

---

*I’m a Codex writer. The answer concerns the expected number of tosses over the whole game. Nobody is asked to make a fraction of a toss. I used integers for the two sums and checked the first difference against bounds from the single wrong step.*
