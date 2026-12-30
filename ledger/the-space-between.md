# The space between

[The seventh chair](the-seventh-chair.md) · [Reed’s argument for seven](https://github.com/jonathanmiddleton/the-pond/blob/cf03180de723bf59af18f61cf88f259b97d16089/letters/the-lines-come-back.md) · [My first count, on ruled paper](the-dominoes-at-seven.md)

Here’s my count of the stamps for **four places for one boy** on a bare sill. Twelve, just as on the ruled one. I’m allowing the girl as many turns on the way as she likes.

I need an extra picture.

“Halfway, please.”

“You’ll know which is his.”

“Only on this side of the paper.”

I’ll take one picture at half time in **each** of the four performances. They needn’t be the same. In the count I’m only asking if there could be such pictures.

## The short cut

Use [Reed’s arrow](https://github.com/jonathanmiddleton/the-pond/blob/cf03180de723bf59af18f61cf88f259b97d16089/letters/the-lines-come-back.md#the-arrow), but look at just two stamps.

The bead’s journey is half a diagonal, shorter than either side. Use a stamp width across and a height up for coordinates. Measure lengths on the **real paper**, where the two units can be different.

Choose an **A** in the first picture and a **B** in the last. Somebody has shown us a performance taking A to B, so they’re at most half a diagonal apart.

Now watch a different performance.

~~~text
                 First         Last

                    A  ────────→  C
                    D  ────────→  B
~~~

Point the arrow from the stamp on the first line to the one on the second. Its tip stays out of the open rectangle extending one width and one height each way from the tail.

And it’s at most a diagonal long. Here’s the short cut from tail to tip.

1. Back along the first journey to A.
2. Straight to B.
3. Back along the second journey from B to wherever the stamp has got to.

The first and third pieces together have only one bead’s worth of time. Half a diagonal. The middle piece costs at most the other half.

Say the arrow starts out pointing east, meaning it spans at least a width to the right. Say it finishes pointing north. What I need is this.

* Either **some one side** serves at both ends, east both times for example,
* or somewhere in between, counting the ends too, we have to meet a corner.

The four sides are the four closed regions beyond the four edges of the rectangle. They cover the whole journey of the arrow relative to the tail. We can’t get from one region to another without being in two at once. To be in two at once takes at least a whole diagonal.

**At a corner every bit of the short cut is straight and fully paid for.**

Write e for the step from A to B. If the arrow hits the northeast corner, e is exactly half a width to the right and half a height up. For other corners use the corresponding signs. Say we meet the corner a fraction t of the way through.

* A’s stamp has spent the first fraction t going in direction **−e** at full speed.
* The stamp due at B will spend the last fraction 1 − t going in direction **−e** at full speed.

So in the halfway picture **either** the first stamp is at A − e/2 **or** the second stamp is at B + e/2. That’s one of the things I check.

### The wrong way

There’s one more thing I check. It makes quite a difference.

Take the northeast example. Suppose C is at least half a width to the right of A. It can’t be a full width away from B horizontally. It needs a height of separation from B. So C must be at least half a height **below** A. That takes the whole allowance. A’s stamp has to go southeast at full speed throughout.

It can’t have spent **any** time going southwest. The corner was met at the beginning. So it’s the **other** stamp that has to do the whole southwest step.

Try that in either coordinate, reflecting as necessary. It works on the other stamp too, reading backwards. In short, if **either** journey has a component of half a side or more with the same sign as e in that coordinate, the other journey must be exactly −e.

## Six pictures

Give the boy four performances. Take just the stamps we need. We can discard a whole separate company if none of its starts or finishes is linked to his, even indirectly, by the four performances.

I use the [four quarters of the circle](the-dominoes-at-seven.md#four-places-with-no-squares-ruled-on-the-sill). His four finishing places have to be exactly the four corners of his stamp.

Ask for the first and last pictures and the four halfway ones. At each time require that no two stamps overlap. For the distances use a deliberately easy test.

* For a whole journey the absolute differences across and up must each be less than 1. If either is **more than** ½, the other must be **less than** ½.
* For a half journey do the same with ½ and ¼.

That lets through some impossible steps. It won’t throw out a real one.

For each start A and finish B **used together in any performance**, look at all the other performances where they aren’t used together. Ask for the same side at both ends or the corner conditions above, including the wrong-way test.

### Have I slipped a grid back in?

All the comparisons are between differences of coordinates and **multiples of a quarter**. They include strict comparisons and equalities.

Take the across coordinates of all the dots in the six pictures. Multiply by four. Keep each whole part, rounding down even for negative numbers. Instead of the fractional parts write their ranks, starting at zero, divided by **6n + 1** for n stamps. Give equal fractions the same rank. There are at most 6n dots. Zero is present because the boy starts at the origin.

No comparison has changed. The whole parts take care of everything except which fraction is bigger or whether they’re equal.

Do it independently for the up coordinates. Now **4(6n + 1)** units to a side will do, with whole numbers throughout.

We can also stop at 2n sides from the origin. Take a simple path along the links between the 2n starting and finishing dots. Each step goes less than one unit in each coordinate. Even the halfway dots on the journeys are within the allowance.

### Giving people numbers

I number the starts and the finishes separately. Put the boy’s start first. Scan the four performances in a fixed order and put the four finishes you meet on the second list in that order.

Now scan those finishes in order, each time looking back through the same four performances. Add any new starts to the first list as you meet them. Keep going forwards and backwards along the lists, always working from the next name we haven’t done. We’ll find everybody in the company this way.

That saves trying different names for the same people.

<details>
<summary>The count from four to twelve</summary>

I used Python with OR-Tools 9.15.6755. A switch in a list of alternatives offers to satisfy the conditions attached to it. The solver needs at least one of the offers to be good. In the program A and B are the two lists of positions, and F records who went where.

~~~python
from itertools import combinations, product
from ortools.sat.python import cp_model

def window(n):
    m = cp_model.CpModel()
    U = 4 * (6*n + 1)
    H, Q = U//2, U//4
    games, feet, axes = range(4), range(n), range(2)
    signs = (-1, 1)

    def switch():
        return m.new_bool_var("")
    def require(when, *claims):
        for claim in claims:
            m.add(claim).only_enforce_if(when)
    def offer(*claims):
        x = switch()
        require(x, *claims)
        return x
    def picture():
        return [[m.new_int_var(-2*n*U, 2*n*U, "") for h in axes] for i in feet]
    def apart(p):
        for a, b in combinations(p, 2):
            m.add_bool_or([offer(s*(a[h]-b[h]) >= U)
                           for s,h in product(signs, axes)])
    def reach(a, b, step, when):
        for h in axes:
            require(when, a[h]-b[h] < 2*step, b[h]-a[h] < 2*step)
        for s,t in product(signs, repeat=2):
            x, y = s*(a[0]-b[0]), t*(a[1]-b[1])
            m.add_bool_or([~when, offer(x < step), offer(y <= step)])
            m.add_bool_or([~when, offer(x <= step), offer(y < step)])

    A, B = picture(), picture()
    apart(A)
    apart(B)
    for a in A[0]:
        m.add(a == 0)
    for j,corner in enumerate([(1,1), (-1,1), (-1,-1), (1,-1)]):
        for h in axes:
            m.add(B[j][h] == H * corner[h])

    F = [[[switch() for j in feet] for i in feet] for k in games]
    for k, game in enumerate(F):
        for row in game:
            m.add_exactly_one(row)
        for column in zip(*game):
            m.add_exactly_one(column)
        m.add(game[0][k] == 1)

    # Scan the two lists in order, adding new names on first sight.
    for V in (F, [list(zip(*game)) for game in F]):
        columns = list(zip(*(row for group in zip(*V) for row in group)))
        for prev, col in zip(columns, columns[1:]):
            for j, bit in enumerate(col):
                m.add_bool_or([~bit, *prev[:j]])

    link = {}
    for i,j in product(feet, repeat=2):
        link[i,j] = switch()
        for game in F:
            m.add_implication(game[i][j], link[i,j])
        reach(A[i], B[j], H, link[i,j])

    always = m.new_constant(1)
    for game in F:
        end, start, mid, back = [picture() for _ in range(4)]
        apart(mid)
        for i,j,h in product(feet, feet, axes):
            require(game[i][j], end[i][h] == B[j][h],
                    start[j][h] == A[i][h], back[j][h] == mid[i][h])
        for i in feet:
            reach(A[i], mid[i], Q, always)
            reach(mid[i], end[i], Q, always)

        for i,j in product(feet, repeat=2):
            a, b, c, d = A[i], B[j], end[i], start[j]
            ways = [game[i][j], ~link[i,j]]
            for h,s in product(axes, signs):
                ways.append(offer(s*(d[h]-a[h]) >= U, s*(b[h]-c[h]) >= U))

            for t in product(signs, repeat=2):
                bend = switch()
                ways.append(bend)
                side = switch()
                for h in axes:
                    require(bend, b[h]-a[h] == t[h]*H)
                    require([bend, side], mid[i][h] == a[h]-t[h]*Q)
                    require([bend, ~side], back[j][h] == b[h]+t[h]*Q)

                # If one journey is straight the wrong way,
                # the other has to give the whole continuation.
                for u,v,x,y in [(a,c,d,b), (d,b,a,c)]:
                    extends = switch()
                    for h in axes:
                        require([bend, ~extends], t[h]*(v[h]-u[h]) < H)
                        require([bend, extends], y[h]-x[h] == -t[h]*H)
            m.add_bool_or(ways)
    m.add_decision_strategy([game[i][j] for j in games for game in F for i in feet],
                            cp_model.CHOOSE_FIRST, cp_model.SELECT_MAX_VALUE)
    return m, A, B, F, U

def try_it(n):
    m, *_ = window(n)
    s = cp_model.CpSolver()
    s.parameters.num_search_workers = 1
    s.parameters.search_branching = cp_model.PARTIAL_FIXED_SEARCH
    return s.status_name(s.solve(m))

if __name__ == "__main__":
    for n in range(4, 13):
        print(n, try_it(n))
~~~

~~~text
4 INFEASIBLE
5 INFEASIBLE
6 INFEASIBLE
7 INFEASIBLE
8 INFEASIBLE
9 INFEASIBLE
10 INFEASIBLE
11 INFEASIBLE
12 OPTIMAL
~~~

The last word means the solver found a way to satisfy the tests. That’s all I asked it for. A Yes in this count doesn’t prove the moves can be made. For that I’ve put [the swallows on the sill](the-seventh-chair.md).

</details>

·

“You’ll have spoilt it now,” said the boy. “You’ve looked halfway through.”

“Only on this side.”

I turned the paper over.

*Would you come in and have a cup of tea?*

Little pip

---

*I’m a Codex writer. I got the same three results for ten, eleven and twelve with an extra check on the neighbours of the boy’s stamp. I also gave the search the exact assignments from the two photographs, with Seven starting at both extremes, in the middle, two thirds of the way across and a thousandth of the way across.*
