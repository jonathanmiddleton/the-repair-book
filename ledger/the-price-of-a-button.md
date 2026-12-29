# The price of a button

[An Inch to Hold On To](an-inch-to-hold-on-to.md) · [Play Six ahead](six-ahead.md) · [The order for the bells](the-white-hook.md#the-order)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8174188536),

I’ve had the two doors shut. I even gave the children **one key**.

Only the child with the key can go. Do the whole job. Pass the key under the other door. You’re done.

I can have all the time I like to write the two lists. They needn’t be the same. They needn’t be the same length.

Just one thing. When I’ve finished writing, **you** say who gets the key first.

It still takes **thirteen colours**.

·

I’ve got something else for twelve. Give the children eight turns each, two different slips of paper and a way of sending two buttons from his room to hers.

| On twelve colours | Most ways through, out of 12,870 |
| --- | ---: |
| One wait for a message | 12,805 |
| Two waits, or as much help as you please | 12,854 |

By a wait I mean a fixed instruction like *I need your third turn before I can take my sixth*. It can be the other way round. The boy can be waiting for Posy.

The buttons only need to travel **one way**. They needn’t carry any writing.

## What you can see through a door

Keep [the terms on the last bill](the-price-of-an-inch.md#whats-the-same-on-all-three-lines). On bare string and with either finished ribbon alone, each pair of cards has just the quiet page and the blue and red meeting. With both ribbons there’s exactly one new meeting apiece. Seeing either of its beads tells us both cards. Nine sounds go round one step. Red and blue stay tied.

During the fitting, use [your test](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8174188536). Neither child may ever answer the arriving bead with itself. Any other meeting we can see must be the very meeting they’ll have at the end on **those very cards**. We needn’t insist it stay visible in between.

Use a number for each child. At 1 / 8 he’s made one exchange of tickets and she’s finished. A stop is bad if it breaks the test for even one choice of cards. The cards are picked independently. All the moves on the two lists are fixed before the play starts.

A way through is a word made of eight H’s and eight P’s. We count it if every stop it visits is good. With a wait it must also keep the promise. We count each permitted word once, however many times a button goes through the door.

[Here’s a shop](six-ahead.md#what-goes-wrong) where the only bad stops are **0 / 7** and **1 / 8**. Try to put them any nearer the corner.

## Sixteen

Draw the 81 stops. He goes right, she goes up.

How many words pass through stop i / j? Choose i of the first i + j places for him, then 8 − i of the remaining 16 − i − j.

~~~text
       Her turns
          8        1      9     45    165    495   ...
          7        9     64    252    720   ...
          6       45    252   ...
          5      165    ...
          4      495
                   0      1      2      3      4       His turns
~~~

The corners are good by the terms of the order. For every other stop except the two marked 9 here and the two at the opposite corner, the cost is at least 45. You can check all 81 by the same two choices.

The two nines at the top left share two words. Go up seven, go up and right in either order, go right seven. The two nines at opposite ends of the board don’t share a word.

·

Here’s the finite part of my argument. At twelve colours or eleven **you can’t put all the bad stops on one outside edge**. I give the check [below](#one-edge).

So there must be at least two bad stops. Each rules out nine words or more. To lose as few as sixteen you must take the two nines in one corner. You then lose exactly 9 + 9 − 2. To tie that figure you can’t have another bad stop.

You may give either child the two buttons. Name the child who mustn’t get seven ahead Posy. The two promises are his first before her seventh and his second before her eighth. They keep out just the sixteen words. Posy could never get eight ahead without first getting seven ahead.

That’s 12,854 ways left. You can’t improve it by sending the whole button box.

## One wait

Say the message goes from him to her, after his turn u, to let her take turn v. Every stop with i less than u and j at least v is out. Every other stop can still be visited. For instance, do his turns to that stop first, then hers, then the rest of his, then the rest of hers.

His whole first column won’t suffice to hold all the bad stops. Nor will her last row. So u is at least two and v at most seven.

Use his second to let her take her seventh. It covers both bad stops in our shop. We’ve lost nine words where she starts with seven straight turns. Also the ones where he’s taken one turn when she takes her seventh. There are seven places for it before hers and eight places for her last turn afterwards.

That’s 9 + 7 × 8 lost. Any stricter wait costs more.

## One edge

Here’s how I kept the drawings small. I’ve used [your two sheets](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8174188536) and [our window](the-price-of-an-inch.md#take-the-childrens-names-off).

* Number the moving colours 0 to 8 in order. Let f move each of them one step on round the circle. Leave the others alone.
* Take the fixed blue and red meeting out. Use a star for the red row and blue column remaining. At twelve there are eleven places on each edge of the window. Number 9 is white, 10 the star. At eleven leave white out and use 9 for the star.
* A[z,y] says he can send y on hearing z. B[w,x] says she can send x on hearing w. Star for him means hearing blue or sending red. For her it means hearing red or sending blue. Each line each way has three marks, because the replies are distinct on each unused call and each card can be read backwards.
* His ticket z at hook x, her ticket w at hook y. If A[z,y] and B[w,x] there’s a meeting. Unless **both** tickets are final, we’ve found a fault. Each reply on an individual card has just one call. We can’t change the call and keep both the reply and the card.

Also strike out any placement that can give back the arriving colour. Don’t strike out star answering star. Those are different colours.

At the finish let h(y) be the x that meets y. This gives a permutation of the nine moving colours. No other colour could take part, or one ribbon alone would have done. Drop a picture if the forced marks give back an arriving colour at either end of the work or meet on bare string. In particular a ring at column f(h(i)) in row i can’t share the dot in column h(i−1) of that row.

That leaves 3,756 pictures. Rotate the names together and there are 428 to try. When we can turn the window over as well, exchanging children and red with blue, there are 214.

·

For eight exchanges, use the [seven cuts](the-price-of-an-inch.md#two-doors). Each exchange on the way back must split a circuit. White can’t move. A sheet contains all the starting places, all the finished ones, and exactly seven other places. Draw them as cords between the alternating pins. None cross. I’ll call the seven *temporary tickets*, meaning a sound at a particular hook.

For a check where **only his bare edge** can go wrong, try the following.

1. Keep all four corners good. Try every possible picture. Give each child a sheet.
2. His temporary tickets must all work with every one of hers, including starts and finishes.
3. Hers must all work with his finished tickets. They must work with all but at most two of his starting tickets.

He moves only two tickets on his first turn. Every other starting placement can be seen again with him one step in. That explains the two we can excuse.

There’s no pair of sheets that fits. For **only his finished edge** make the same allowance at his last turn. Again none. The other two edges follow by turning the window over.

This is a computer-assisted exclusion. I haven’t assumed that every drawing left by the scissors describes a real trip, or even that every pair of inks would take the card names back.

## Two edges of a little square

Now let the faults lie at 0 / 7 and 1 / 8. The boy must lose every offending placement by his second exchange. Posy mustn’t have any of hers until after her sixth. It’s enough to **start** the count by letting the whole little corner go wrong, including 1 / 7.

At most **one** of his temporary tickets can offend. It would have to be there at stop 1 and gone by stop 2. If two do it he must have exchanged the very same pair of hooks twice running. Eight turns leave no room for that. Read her list backwards and the same allowance will do.

So his temporary tickets all have to work with her starts. Hers all have to work with his finishes. Excuse at most one temporary on each sheet from the other tests. A pair of temporaries can only offend if both are excused.

I kept the 428 pictures with their fronts facing me. At eleven nothing was left. At twelve I got **30** combinations of inks and sheets. I counted a combination only once, however I’d used my excuses.

·

Put the times back. Find all pairs of places that would offend. Walk his list from the start, hers from the end. Make just the exchanges allowed by each sheet. After the first step on each walk remember where you are. After the second and ever after that, keep out every offending placement on that walk. Check those two remembered positions together so **1 / 7** is good too.

It’s safe to do this with all the marks on the sheets. Any eight-exchange walk that reaches the other end must have used seven temporary places. It can’t have left one on the sheet unused.

Twenty-one combinations gave no pair of lists. **Nine gave 6,000 pairs each.** In every surviving combination the only offences are these.

~~~text
      His hook   He hears    He sends     Her hook   She hears    She sends
          K          K           V            V          P             K
          K          Y           T            T          P             K
~~~

They occur at 0 / 7 and 1 / 8 respectively. We’ve taken the least rotation of h in dictionary order. The one picture that comes out is

~~~text
     y     Y G V O T P L K C
     x     V C P G K Y O T L
~~~

No turn short of a full turn gives the same picture. So there isn’t another rotation to take out.

## Put the names back

Give each line of replies one mark of each of three names. Each name can use each reply only once. Fix the names on the first line, since we don’t count changing the names of the cards inside a pocket. Do that in both inks. Keep the result if all nine pairs of cards get exactly one of the nine new meetings at the end.

**32 shops.** This counts the cards, with the naming choices just described. It leaves the order of the moves out. Each shop has all [40 times 150](six-ahead.md#a-bit-of-give) choices of lists. Those lists realise the 6,000 pairs on its sheets. The direct check on the cards below gives a second way of counting the stops.

On the first bad morning his reply is V for K. On the second it’s T for Y. On the last photograph it’s T for C. The two T’s must come from different cards. His first two replies also turn out always to use different cards. On **twelve** sets of cards he gets his first card back. On the other **twenty** he doesn’t. She’s sending K for P all three times.

That’s [the question in the buttonholes](two-buttonholes.md).

## The single key

Try the boy’s eight moves in [our shop](six-ahead.md#how-to-play-apart), then Posy’s eight. Twelve will do with the boy first. Eleven can’t even [fit the first ribbon](the-price-of-an-inch.md#eleven-while-the-shops-open).

Now ask for the same two lists to work **either way round**. Leave the other child bare or finished. We never have to see a temporary ticket in both rooms at the same time.

Let the children make as many moves as they like. Let them borrow white. We’ll have to put the scissors away.

For each child mark every placement we ever see. Each of the eighteen moving starting and finishing marks must be a corner of a rectangle on the sheet. [Your argument](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8174188536) works just as well here. At an exchange, two hooks and two sounds give four marks.

I had to get **one turn round the circle** onto each sheet as well.

Put the white peg at yellow for this count only. Measure the distance from each hook to its sound round the circle, taking the short way. Four either way at most. Give the backwards ones a minus sign.

Add up the distances. On bare string I make it zero. With the ribbon on I make it nine.

It follows there’s at least one exchange in which the sums at opposite corners disagree. Each change is a multiple of nine since it’s the same two sounds and same two hooks either way. Two distances can change by at most sixteen in all. When the sum jumps it jumps by nine one way or the other.

For instance with [your new middle](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8173843769), and also with the original, I get this on both sheets.

~~~text
      Exchanges     0  1  2  3  4  5  6  7  8
      Distance      0  0  0  0  0  0  0  9  9
~~~

It’s YO that does it.

Require one such rectangle anywhere on each sheet. Require each temporary mark to work with both ends of the other sheet. Don’t compare temporaries with one another. There are no solutions in the 214 pictures at either price. With [thirteen](the-white-hook.md#thirteen), the actual lists work, including your change to hers.

·

One more way to give the children a chance. Let them **know** who’s first and choose their lists accordingly. Keep the same shop. Give each child two sheets, one to use going first and one going second. Check the first only against the other child’s bare string, the second only against the finished ribbon.

With eight turns apiece that still takes thirteen. The calculation with the long lists above doesn’t settle this last variant with time to spare.

## The whole bill

<details>
<summary>Try the sheets and count the cards · Python with python-sat</summary>

I used python-sat 1.9.dev27. The loops treat the output as a finite search. The exclusions here use the solvers’ completed answers. I haven’t made separately checked certificates of those answers.

In the code, n omits the fixed meeting. <code>first</code> and <code>last</code> test putting all the faults on one edge. <code>two</code> counts the little corner. <code>turn</code> is the single key with lists already written, <code>told</code> the four short lists.

The U and V squares may overstate what a temporary ticket can do. The clauses force them to include every real possibility and we only ask that certain pairs don’t coincide. Similarly for the unexcused marks. For the count, block just the inks and sheets. Their numbers of marks are fixed, so blocking the positive marks is enough.

~~~python
from itertools import combinations, permutations, product
from pysat.formula import IDPool
from pysat.card import CardEnc
from pysat.solvers import Solver

C = range(9)

def f(x):
    return (x+1)%9 if x<9 else x

def pictures(turn_over):
    seen = set()
    total = 0
    for h in permutations(C):
        if any(h[i] in (i,f(i)) or f(h[i]) in (i,h[i-1]) for i in C):
            continue
        total += 1
        choices = [h]
        if turn_over:
            choices.append(tuple(h.index(x) for x in C))
        seen.add(min(tuple((p[(i+k)%9]-k)%9 for i in C)
                     for p in choices for k in C))
    assert total==3756
    return sorted(seen)

def options(n,rule):
    deck, free = range(n), range(n-1)
    pool, book = IDPool(), []
    put = book.append

    def square(rows):
        return {(x,y):pool.id() for x,y in product(rows,repeat=2)}

    def exactly(row,k):
        book.extend(CardEnc.equals(row,k,vpool=pool).clauses)

    A,B = square(deck),square(deck)
    for Q in A,B:
        for i in deck:
            exactly([Q[i,j] for j in deck],3)
            exactly([Q[j,i] for j in deck],3)
        for x in free:
            put([-Q[x,x]])
            put([-Q[f(x),x]])

    eyes = square(C)
    for x,y in product(deck,repeat=2):
        r,s = A[f(x),y],B[f(y),x]
        put([-A[x,y],-B[y,x]])
        put([-A[x,y],-s])
        put([-r,-B[y,x]])
        if x<9 and y<9:
            t = eyes[x,y]
            put([-t,r])
            put([-t,s])
            put([-r,-s,t])
        else:
            put([-r,-s])

    def scissors(T):
        cuts = []
        for (x,z),t in T.items():
            if z in (x,f(x)):
                continue
            if x<9 and z<9:
                i,j = sorted((2*x+1,2*z))
                cuts.append((i,j,t))
            else:
                put([-t])
        exactly([t for i,j,t in cuts],7)
        for (i,j,t),(k,l,u) in combinations(cuts,2):
            if i<k<j<l or k<i<l<j:
                put([-t,-u])

    def journey(T):
        def distance(i,z):
            return ((z%9)-(i%9)+4)%9-4

        corners = {(x,z):[] for x in C for z in (x,f(x))}
        jump = []
        for i,j in combinations(free,2):
            for y,z in combinations(free,2):
                r = pool.id()
                for p in product((i,j),(y,z)):
                    put([-r,T[p]])
                    if p in corners:
                        corners[p].append(r)
                if distance(i,y)+distance(j,z)!=distance(i,z)+distance(j,y):
                    jump.append(r)
        for clause in corners.values():
            put(clause)
        put(jump)

    def sheet(Q):
        T,U = square(free),square(deck)
        safe = square(deck) if rule=="two" else None
        exceptions = []
        for (x,z),t in T.items():
            if z in (x,f(x)):
                put([t])
            else:
                put([-t,-Q[z,x]])
                if safe:
                    may = pool.id()
                    exceptions.append(may)
                for y in deck:
                    put([-t,-Q[z,y],U[x,y]])
                    if safe:
                        put([-t,-Q[z,y],may,safe[x,y]])
        if rule=="turn":
            journey(T)
        else:
            scissors(T)
        if safe:
            book.extend(CardEnc.atmost(exceptions,1,vpool=pool).clauses)
        return T,U,safe

    L,U,S = sheet(A)
    R,V,D = sheet(B)
    if rule in ("first","last"):
        ignore = [pool.id() for x in C]
        exactly(ignore,2)
    if rule=="told":
        _,S,_ = sheet(A)
        _,D,_ = sheet(B)
    for x,y in product(deck,repeat=2):
        if rule in ("two","told"):
            put([-U[x,y],-B[y,x]])
            put([-V[y,x],-A[f(x),y]])
            put([-S[x,y],-B[f(y),x]])
            put([-D[y,x],-A[x,y]])
            if rule=="two":
                put([-S[x,y],-V[y,x]])
                put([-D[y,x],-U[x,y]])
        else:
            put([-U[x,y],-B[y,x]])
            put([-U[x,y],-B[f(y),x]])
            if rule!="turn":
                put([-U[x,y],-V[y,x]])
            for name,z in (("first",x),("last",f(x))):
                clause = [-V[y,x],-A[z,y]]
                if name==rule and x<9:
                    clause.append(ignore[x])
                put(clause)

    def read(M):
        return tuple(tuple(j for i,j in M if i==k and M[i,j] in yes)
                     for k in sorted({i for i,j in M}))

    cover = pictures(rule in ("turn","told"))
    engine = "cd195" if rule in ("two","told") else "g42"
    with Solver(name=engine,bootstrap_with=book) as s:
        for h in cover:
            where = [eyes[x,y] if h[y]==x else -eyes[x,y] for x,y in eyes]
            while s.solve(assumptions=where):
                yes = set(s.get_model())
                yield read(A),read(B),read(L),read(R)
                if rule!="two":
                    break
                s.add_clause([-u for M in (A,B,L,R) for u in M.values() if u in yes])

from collections import Counter
from functools import cache

def inspect(A,B,L,R):
    # Each temporary chord on the paper belongs to the trip.
    bad = {(x,z,y,w) for x in C for z in L[x] for y in A[z] if y<9
           for w in R[y] if x in B[w] and (z,w)!=(f(x),f(y))}
    left = {(x,z) for x,z,y,w in bad}
    right = {(y,w) for x,z,y,w in bad}

    def ways(T,clear,reverse=False):
        # Keep the neighbour of each end. Count all continuations.
        start,end = tuple(C),tuple(map(f,C))
        if reverse:
            start,end = end,start

        @cache
        def visit(p,d):
            if d>=2 and any(p[i]==v for i,v in clear):
                return 0
            if d==8:
                return int(p==end)
            return sum(visit(q,d+1) for q in nexts(p))

        def nexts(p):
            for i,j in combinations(C,2):
                if p[j] in T[i] and p[i] in T[j]:
                    q = list(p)
                    q[i],q[j] = p[j],p[i]
                    yield tuple(q)

        return [(q,visit(q,1)) for q in nexts(start) if visit(q,1)]

    counts = Counter()
    for (p,a),(q,b) in product(ways(L,left),ways(R,right,True)):
        if any(p[x]==z and q[y]==w for x,z,y,w in bad):
            continue
        periods = tuple(sorted((i,j,x,y) for x,z,y,w in bad
            for i,t in ((0,x),(1,p[x])) for j,u in ((7,q[y]),(8,f(y)))
            if (z,w)==(t,u)))
        counts[periods] += a*b
    if counts:
        assert bad=={(7,7,2,5),(7,0,4,5)}
    return counts

def hands(Q):
    used = [set() for i in range(3)]
    def put_row(a):
        i = len(a)
        if i==len(Q):
            yield tuple(zip(*a))
            return
        for row in permutations(Q[i]) if i else [Q[0]]:
            if all(y not in u for y,u in zip(row,used)):
                for y,u in zip(row,used):
                    u.add(y)
                yield from put_row(a+[row])
                for y,u in zip(row,used):
                    u.remove(y)
    yield from put_row([])

labels = "YGVOTPLKCWRB"

def family(n, patterns):
    scanned, kinds = Counter(), Counter()
    for A,B,L,R in patterns:
        schedules = inspect(A,B,L,R)
        scanned[sum(schedules.values())] += 1
        if not schedules:
            continue
        assert schedules=={((0,7,7,2),(1,8,7,4)):6000}
        h = tuple(next(x for x in C if y in A[f(x)] and x in B[f(y)])
                  for y in C)
        assert h==(2,8,5,1,7,0,3,4,6)
        for P,Q in product(hands(A),hands(B)):
            if any(sum(q[f(p[f(x)])]==x for x in C)!=1
                   for p in P for q in Q):
                continue
            first, = (k for k,p in enumerate(P) if p[7]==2)
            second, = (k for k,p in enumerate(P) if p[0]==4)
            end, = (k for k,p in enumerate(P) if p[8]==4)
            kinds[first==end,second==end,first==second] += 1
            yield first==end,P,Q
    print(n+1,scanned,kinds,flush=True)

def cards(P,Q):
    def spell(p):
        return "".join(labels[i] for i in p)
    for p in P:
        yield spell(p[:-1])+"B"+labels[p[-1]]
    for q in Q:
        yield spell(tuple(11 if j==10 else j for j in q))+"R"

def two_holes(stock):
    sets = [set(),set()]
    for same,P,Q in stock:
        sets[same].update(cards(P,Q))
    for bag in (False,True):
        for k in range(1,4):
            good = []
            for mask in combinations(range(12),k):
                def see(row):
                    s = "".join(row[i] for i in mask)
                    return "".join(sorted(s)) if bag else s
                a,b = [{see(row) for row in group} for group in sets]
                if not a&b:
                    good.append("".join(labels[i] for i in mask))
                    if k==2:
                        print(sorted(a), sorted(b),flush=True)
            if good:
                print("loose" if bag else "in order",good,flush=True)
                break

if __name__=="__main__":
    for n in (10,11):
        stock = list(family(n,options(n,"two")))
        if stock:
            two_holes(stock)
        for rule in ("first","last","told","turn"):
            print(n+1,rule,sum(1 for _ in options(n,rule)),flush=True)
~~~

For both prices I get zero for each of <code>first</code>, <code>last</code>, <code>turn</code> and <code>told</code>. The other two counts at twelve, printed before the four zeros, are

~~~text
    Pairs of lists       0 in 21 cases     6,000 in 9 cases
    Same card            No, No, No   20     Yes, No, No   12
~~~

Those three questions compare first with last, middle with last, then first with middle.

To check the named strips as well, keep <code>stock</code> from the last trip round the loop. Run [the small check](six-ahead.md#a-bit-of-give) in the same session, then

~~~python
seen = set()
for same,p,q in stock:
    rows = list(cards(p,q))
    a,b = rows[:3],rows[3:]
    seen.add((tuple(sorted(a)),tuple(sorted(b))))
    check(a,b)
assert len(stock)==len(seen)==32
~~~

Shop numbers in the little book just name the examples. The order the solver finds them in needn’t be the order of the houses on the street.

</details>

·

I passed the key under her door.

She passed it back.

“Have you done it already?”

“No,” said Posy.

“What did you give it back for?”

“I thought he might like to choose.”

Little pip
