# The Cost of a Negative

[The letter](keep-still-nobody.md) · [How to read the pictures](twenty-pictures.md) · [Try taking one away](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/keep-still-nobody.html)

Suppose DE can see the whole evening before he has to pay.

Give him **all** the prints. Let him put back any he likes until what he keeps would tell a stranger who wrote.

Even at that rate there’s an evening when he has to pay the full bill.

## Terms

[Twenty Pictures](twenty-pictures.md#the-bill) specifies the dance, the button and the three bills. A writer has a single whole C. A print gives both directions exactly. We minimise presses first. With three presses, the minimum worst-case numbers of prints are **20** for a returned button, **21** for a clean start and **22** if it can be either and DE isn’t told.

This is for the [thirty packets of sitters](https://github.com/jonathanmiddleton/the-pond/blob/e04227b92a0f667b377f7cc6051396bed2c31d6d/letters/who-wrote-to-c-count.md). Start with BDF and take seven more tickets from the sixty-four. Any two in a packet must differ in at least three letters, counting additions and removals together. Nobody has no letters. Choose one packet and the whole itinerary in advance. He can order any subset of its thirty-two pictures. Even choosing the next print in response to the previous ones can’t lower those worst cases. No fee for remembering the seating or the presses. No other reports from the dance floor.

[Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8154072538) found three presses that work with the full set of prints for the eight people we end up using, even if DE isn’t told. We’ll need all three presses.

## Why that packet

Make it easy for the photographer. In each first couple have both write or neither. One bit per couple, 32 independent bits. After I the two directions agree everywhere, including on a returning button. The two directions obey the same equations, with the same unique solution. See [the button’s return](five-presses.md#there-is-only-one-button).

Without any presses, trace the pictures back through the dance. Call a first couple hidden if none of the thirty-two pictures sees its bit.

For any hidden bit to matter at all it must reach a pressed hand by the ordinary dance. And there must be a pressed hand from which the ordinary dance can carry a change to a later picture. Call the former a donor and the latter the outlet. They can’t be the same appointment. Concatenating those ordinary paths would put the hidden bit in a picture already.

This argument also works with a return. If a change to the initial bits gives zero change to every ordinary pressed hand, the old button history still solves the new equations. Uniqueness settles it.

One press can draw on at most three consecutive first couples of one colour. Inside a full triple the weights are 1, 2, 1 in order. Check all thirty packets against all pairs of triples. Except for one packet, either two triples can’t cover the hidden couples, or the two are disjoint and at least one whole triple is hidden. In the latter case the corresponding donor must read all three. Exchange a lone writer bit at one end for one at the other. The ordinary pressed hands and the pictures all agree. One triple on its own is covered by this check too, since we can always add a second triple.

The one remaining packet is Fold’s. Red 19 and blue 22 are hidden, using continuous numbering from zero. Two donors are necessary, one per colour, and we still need an outlet. We have 12 choices of appointment for each donor, 96 for the outlet.

## What if he knows what the button did?

Let the outlet be U and in cyclic order call the two donors X and Y. Use the same letters for four times their ordinary doubled marks, viewed as linear forms in the 32 bits. Call the change in the outlet’s doubled mark δ. The only change that can get into a picture by ordinary dancing is this δ, with a known multiplier. A donor’s earlier press can’t get to U by dancing either, since U reaches a picture. Nor can the two donors reach one another, being in different colours.

Give DE a free number. Charge him for ordinary prints as before. If this information reconstructs every corresponding real print, a lower bound with the gift still holds without it.

* **Returned.** Give him P = X + 2Y − 3U. In the equation for one circuit, if X and Y bring ordinary doubled marks, 28δ = P. A donor reached by the outlet earlier in the dance may actually bring X/4 + aδ or Y/4 + bδ. Here a and b are known from the route and lie between zero and one, including zero for a donor who goes first. Thus (28 − 4a − 8b)δ = P. The multiplier is positive.
* **Clean.** Both donors must precede U. Otherwise some hidden writing has no road to a photograph. Then 224δ = Q = 7(X + 2Y − 4U). Give him Q.
* **He isn’t told.** The same order is necessary to handle a clean start. Now 224δ is Q for clean or R = 8P for a return. Give him **just the value**, with no label.

Equal weights on the hidden bits let them change places unseen. Discard those routes. This leaves 22,272 of the 29,440 chronological routes for a return and 3,712 of 5,376 for the other two bills. Many give the same comparison.

## How to count what he keeps

Pick an evening. Forget the button for an instant. The ordinary photographs fall into six independent groups, each on four or seven bits, and two hidden bits with no pictures at all. For each possible subset of a group’s pictures, make a list of all the **other** assignments in the group that give the same prints as our evening.

Write q for the free number’s linear form in our evening, p for its form under the other start. If DE knows how the button starts, use p = q. For each group keep two sets of differences from our chosen assignment, one evaluated with q and one with p. Exclude the unchanged assignment even when the difference is zero. We’re looking for different writers, so there’s no offence in failing to tell two modes apart on the very same guest list.

When combining two groups, the new set is the union of their two sets and every pairwise sum. We changed just the first, just the second or both. Do this independently for q and p. Reject a choice if

* zero occurs on the q side, or
* q(original) − p(original) occurs on the p side.

Either gives another guest list with exactly the same free number and prints. Later groups could stay unchanged. If a cheaper choice has subsets on both sides, throw the dearer one away. Taking unions and adding sets preserve inclusion. This leaves the least price for isolating this evening. If no choice works we record 33, above any possible bill.

It’s enough to exhibit **one** difficult evening per route. We try small patterns, mostly alternating bits, and stop at the first witness. A strategy ordering prints one after another would still have to distinguish this evening from every other one using the prints it ordered on this very evening.

## When the gift is too generous

In 476 cases on the clean bill and 200 on the unlabelled bill the first search doesn’t establish the price. In every one U is after III and affects just one print after IV. That picture is compulsory. It’s the only possible sight of the hidden bits.

The scaled print is its ordinary row plus 4δ. Multiply by 56. This gives 56 times the ordinary row plus Q or R. Give him **that** number for a charge of one picture, removing the corresponding ordinary row. The other pictures are ordinary. The search then proves the remaining cases.

<details>
<summary>Do the count · Python 3.10 or later, standard library, assertions on</summary>

~~~python
from collections import Counter
from functools import cache
from itertools import combinations, product

red = """DEF DF D Nobody C CD CDF CF F FG CFG CDFG DFG BDFG BDG BG
 BEG BE BEF BEFG BFG BCFG BCF BC B BF BDF BD BCD BCDG BCDFG BCDF
 BCDEF BCDE BCDEG BCDEFG BDEFG BDEG BDE BDEF""".split()
blue = """BCG CG G DG CDG CDEG CDE CDEF CDEFG DEFG DEG DE
 E EG EFG EF CEF CE CEG CEFG BCEFG BCEF BCE BCEG""".split()
names = red + blue
sit = "Nobody CDFG BEFG BDF BCDE BCG DEG CEF".split()

def near(i, r):
    start, n = (0, 40) if i < 40 else (40, 24)
    return start + (i-start + (1 if (i+r)%2 else -1)) % n

# Before the first press each couple has a pair of independent bits.
# In the lower bound we set the two equal.
def paths(i, r, t):
    hands = [i]
    for l in range(r, t, -1):
        hands += [near(j, l) for j in hands]
    return hands

def plain(i, r):
    return Counter(u//2 for u in paths(i, r, 1))

def packet(xs):
    def letters(i):
        return set() if names[i] == 'Nobody' else set(names[i])
    if len(xs) == 8:
        yield xs
        return
    for i in range(xs[-1]+1 if len(xs)>1 else 0, 64):
        if all(len(letters(i)^letters(k)) >= 3 for k in xs):
            yield from packet(xs+[i])

# Other possible lots of sitters
cones = set(frozenset(plain(i,3)) for i in range(0,64,2))
lots = list(packet([names.index('BDF')]))
assert len(lots) == 30
for seats in lots:
    hidden = set(range(32))
    for i in seats:
        for r in range(1,5):
            hidden -= plain(i,r).keys()
    if len(hidden)==2:
        assert hidden=={19,22} and {names[i] for i in seats}==set(sit)
    else:
        assert len(hidden)>2
        for l,r in combinations(cones,2):
            if hidden <= l|r:
                # One press has to see three consecutive hidden
                # couples. Their two outside weights are equal.
                assert not l&r and (l<=hidden or r<=hidden)

poses = [(names.index(s),n) for s in sit for n in range(1,5)]
pictures = [plain(i,n) for i,n in poses]
blocks = [range(4), range(4,8), range(8,15), range(15,19),
          [20,21,30,31], range(23,30)]
appointments = [[j for j,a in enumerate(pictures) if set(a)<=set(g)] for g in blocks]
assert sorted(sum(appointments,[]))==list(range(32))

@cache
def bundles(g, skip):
    # For every subset of a block's photographs, group its
    # assignments by exactly what is visible in that subset.
    xs = blocks[g]
    opts = [j for j in appointments[g] if j!=skip]
    rows = [tuple(sum(pictures[j][k] for i,k in enumerate(xs) if v>>i&1)
                  for j in opts) for v in range(1<<len(xs))]
    for_each = []
    for m in range(len(opts)+1):
        for subset in combinations(range(len(opts)),m):
            d = {}
            for j,row in enumerate(rows):
                d.setdefault(tuple(row[u] for u in subset),[]).append(j)
            group = [None]*len(rows)
            for a in d.values():
                for j in a:
                    group[j] = a
            for_each.append((m, group))
    return for_each

def reduce_bill(d):
    keep = []
    for (x,y),n in sorted(d.items(),key=lambda p:p[1]):
        if not any(m<=n and u<=x and v<=y for u,v,m in keep):
            keep.append((x,y,n))
    return keep

@cache
def options(g,skip,base,q,p):
    def changes(a):
        s = [sum(w for i,w in enumerate(a) if j>>i&1) for j in range(1<<len(a))]
        return [v-s[base] for v in s]
    x,y = changes(q),changes(p)
    d = {}
    for n,group in bundles(g,skip):
        others = [i for i in group[base] if i!=base]
        u = frozenset(x[i] for i in others)
        if 0 not in u:
            d.setdefault((u,frozenset(y[i] for i in others)),n)
    return reduce_bill(d)

def add(x,y):
    return x|y|frozenset(i+j for i in x for j in y)

def hard(q,p,h,skip=-1,last=None):
    base = [(42 if len(g)==7 else 5)^(((1<<len(g))-1) if h>>(j+2)&1 else 0)
            for j,g in enumerate(blocks)]
    if last is not None:
        i = next(j for j,z in enumerate(appointments) if skip in z)
        if last >= 1<<len(blocks[i]):
            return 0
        base[i] = last
    written = [k for j,g in enumerate(blocks) for i,k in enumerate(g) if base[j]>>i&1]
    written += [k for i,k in enumerate([19,22]) if h>>i&1]
    target = sum(q[i]-p[i] for i in written)
    def changes(a):
        u,v = (a[k]*(-1 if k in written else 1) for k in [19,22])
        return frozenset((u,v,u+v))
    states = [(changes(q),changes(p),int(skip>=0))]
    for j,g in enumerate(blocks):
        bills = options(j,skip if skip in appointments[j] else -1,base[j],
                        tuple(q[i] for i in g),tuple(p[i] for i in g))
        d = {}
        for u,v,m in states:
            for a,b,n in bills:
                A,B = add(u,a),add(v,b)
                if 0 not in A and target not in B:
                    d[A,B] = min(d.get((A,B),33),m+n)
        states = reduce_bill(d)
    return min((n for u,v,n in states),default=33)

# Make a catalogue of the three possible kinds of press.
sources = {19:[],22:[]}
outlets = []
for r in [1,2,3]:
    for i in range(64):
        v = tuple(plain(i,r)[k]*(4>>(r-1)) for k in range(32))
        seen = [j for j,(s,n) in enumerate(poses) if n>r and i in paths(s,n,r)]
        for k in sources:
            if v[k]:
                assert not seen
                sources[k].append((r,v))
        if seen:
            outlets.append((r,v,tuple(seen)))
assert [len(sources[k]) for k in sources]+[len(outlets)] == [12,12,96]

@cache
def price(q,p,goal,skip=-1):
    choices = [(h,None) for h in range(128)]
    if skip>=0:
        choices += list(product([2,3,5,9,15],[3,12,69,85,99,108]))
    return any(hard(u,v,h,skip,last)>=goal for h,last in choices
               for u,v in ([(q,p)] if q==p else [(q,p),(p,q)]))

stats = Counter()
for (t,U,seen),red_hand,blue_hand in product(outlets,sources[19],sources[22]):
    for (r,X),(s,Y) in [(red_hand,blue_hand),(blue_hand,red_hand)]:
        # Starting at the outlet, read the three contacts cyclically.
        ways = int(t<=r<=s)+int(r<=s<=t)+int(s<=t<=r)
        if not ways:
            continue
        stats['back'] += ways
        P = tuple(x+2*y-3*u for x,y,u in zip(X,Y,U))
        if P[19]==P[22]:
            continue
        assert price(P,P,20)
        if not r<=s<=t:
            continue
        Q = tuple(7*(x+2*y-4*u) for x,y,u in zip(X,Y,U))
        R = tuple(8*c for c in P)
        for other,goal in [(Q,21),(R,22)]:
            stats[goal,'tried'] += 1
            if price(Q,other,goal):
                continue
            assert t==3 and len(seen)==1
            stats[goal,'late'] += 1
            j, = seen
            def actual(row):
                return tuple(w+56*pictures[j][i] for i,w in enumerate(row))
            assert price(actual(Q),actual(other),goal,j)
print(stats)
~~~

The counts I get are 29,440 under *back*, 3,712 each under *tried*, then 476 and 200 under *late*. In the last check an unlabelled print still counts only once.

</details>

## A receipt

For the **three particular routes** on the bill, try giving pencils to just

~~~text
    DEF   C     F      DFG    BEF    BCF    BDF    BCDFG
    BCDEG BDE   BCG    CDG    CDEFG  E      CEF    BCEFG
~~~

Return the button on the unlabelled one. In each of the three listed albums take away any one print. There’s another set of writers that fits all the ones left.

You can do all sixty-three deletions in [the drawer](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/keep-still-nobody.html). It counts distinct guest lists, including the original. The drawer works from the actual paid prints in both directions, one small group at a time. I tried each deletion and put the other writers back on the dance floor to check the remaining pictures. That’s a way of seeing the cost on these albums. The search above covers the possibility of a different route or different prints.
