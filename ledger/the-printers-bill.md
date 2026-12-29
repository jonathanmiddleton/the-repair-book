# The printer’s bill

[Try the game](the-ninth-line.md) · [Save twenty-three lines of type](the-tray-of-sixteen.md)

The dyer and the printer have come in together.

I want the [two bells](the-white-hook.md#the-order) fitted with both doors open. Anyone may stop anywhere. I want to leave the nine books in order whatever cards the players have chosen.

“You’ll need [thirteen colours](the-price-of-a-button.md).”

“I’ve given each child a look at their own card.”

“How good a look?”

·

Here’s what it costs.

| Dyes | His different lists | Hers | Fewest different lists to set in type |
| ---: | ---: | ---: | ---: |
| 11 | 2 | 3 | **5** |
| 11 | 3 | 3 | **3** |
| 12 | 1 | 2 | **3** |
| 12 | 2 | 2 | **2** |
| 13 | 1 | 1 | **1** |

Either child can be the one with the better view.

For **one** list, fit the bell with your eyes shut to the choice of cards. For **two**, you only need the answer to a single yes or no question. For **three**, you can tell which card. Once you know your list you can put it in your pocket. Everything’s settled. Of course you still need the card itself to play the bells.

The lists name actual pairs of hooks in order. You can give the two rooms the same list and let one child be a dozen turns ahead if you like. No waiting for one another. There’s no length limit.

I counted a list once for each room that needs it in the two middle columns. Only once in the last column, even if I have to pull half a dozen copies. A change of names on a dial does change the list if it gives you different hooks.

·

“Don’t make him remember quite so much,” said the dyer.

“That’ll be two more,” said the printer.

## Five shops

The four entries at the head of each shop give you its name, the order of the calls on the cards, his choice of list on cards 1, 2, 3, and hers. The two lines just below give you the cards. His hand first.

Start each trial from the position you want to test. Swap the tickets between trials. Each move trades two tickets at the named hooks. Red and blue stay tied. At the finish, advance Y G V O T P L K C by one, going round. White and silver if present keep their sounds at the finish. You may borrow either on the way.

On a pair of cards you may see a new meeting during the fitting only if it’s the **very meeting** you’ll get at the end on that pair. Never send the arriving bead straight back. Keep all the other terms of [the order](the-price-of-an-inch.md#whats-the-same-on-all-three-lines).

~~~text
DIAL  YGVOTPLKCRB  abc  abc
ROTPKLYCVBG OVPRLKCGYBT VTOLPCRYGBK
BPOTLYGCVKR TVPBCLKYOGR GOLKPCBVYTR
a GV YV VO TP OP LK KC PC
b TP OP PL KC LC YG GV CV
c KC LC CY GV YV OT TP VP

FIVE  YGVOTPLKCRB  abb  cde
GPOKLCYVRBT OTLPCKGRVBY TVRLPYKCOBG
GKPTLCBYVOR VTOLPKCGYBR OVTBKLYCGPR
a PL LK YC OT YG GV VT TK
b PL YC OT YG VT TK GK TL
c VO PL LK YC OT YG GT TK
d KC YC YL YP OT YG VT GT
e OP PL LK KC OT YG GV VC

THREE  YGVOTPLKCWRB  aaa  bbc
RVPYWGKTOCBL LROTYWGCPKBV PLWRGKCYTVBO
BCOTPLKVGYWR GVKLYWOCTBPR PWCYGBTOVKLR
a YG PL TL OK OL VC VK GC
b OP OT VL VP GK GL YK KC
c GO GV YO OT LC LK PC TC

TWO  YGVOTPLKCWRB  aab  aab
GTPLCWKVOYBR TVLPKYCGROBW OPWKLCGYVRBT
VBTLPKYGWCOR GVPTKCWBYOLR OTBPLWKCVYGR
a VO GO PL TL KC YC YO OL
b OT PL TL VL LK YC YG GK

ONE  YGVOTPLKCWSRB  aaa  aaa
OVTLRKYWSGPBC GWPTKLCRVSYBO STRPWCKGYVOBL
OPTKWYCGSVLBR TVPLCKGWYBOSR GTLPKCYVOSBWR
a TP PL VO GO KC YC YO OL
~~~

DIAL is [the one in the cuff](through-the-blind.md). FIVE is [the one at the printer’s](the-ninth-line.md). ONE is [the one with the silver](the-white-hook.md#thirteen).

<details>
<summary>The receipt · 729 stops in each shop</summary>

Add these lines below the type, enclosing the type itself in triple quotes as the value of `copy`. Keep the blank lines between shops.

~~~python
def shop(lines):
    head, boy, posy, *trips = lines.splitlines()
    title, names, his, hers = head.split()
    steps = {t[0]:t[1:] for t in map(str.split,trips)}
    assert set(his+hers)==set(steps)
    assert len({tuple(map(frozenset,t)) for t in steps.values()})==len(steps)
    def read(rows, choice, call, reply):
        cards = rows.split()
        assert len(cards)==len(choice)==3
        for z in names:
            answers = {r[names.index(z)] for r in cards}
            if z==call:
                assert answers=={reply}
            else:
                assert len(answers)==3
        for card, label in zip(cards, choice):
            assert sorted(card)==sorted(names)
            lookup = dict(zip(names, card))
            rail = dict(zip(names, names))
            def now():
                row = {x:lookup[rail[x]] for x in names}
                assert all(x!=y for x,y in row.items())
                return row
            walk = [now()]
            for u,v in steps[label]:
                assert u!=v and u not in "RB" and v not in "RB"
                rail[u],rail[v] = rail[v],rail[u]
                walk.append(now())
            assert "".join(rail.values())==names[1:9]+names[0]+names[9:]
            assert len(walk)==9
            yield walk
    hits = []
    stops = 0
    for a in read(boy, his, "R", "B"):
        for b in read(posy, hers, "B", "R"):
            def pages(p,q):
                pairs = {x+q[x] for x in names if p[q[x]]==x}
                assert "BR" in pairs
                return pairs-{"BR"}
            end = pages(a[-1],b[-1])
            assert len(end)==1
            hits.extend(end)
            for i,p in enumerate(a):
                for j,q in enumerate(b):
                    stops += 1
                    assert pages(p,q) <= (end if i and j else set())
    assert len(hits)==9 and stops==729
    for k in (0,1):
        assert sorted(m[k] for m in hits)==sorted(names[:9])
    print(title, stops, *hits)

for page in copy.split("\n\n"):
    shop(page)
~~~

</details>

## Why the last column can go up

At eleven, suppose **two of his cards can use one list**. Put those two together. We’ll keep the third on its own. Give Posy the full benefit of three separate lists.

I asked what the two together could do while she stayed still, either bare or finished. Even with a generous allowance for journeys they might never make, there were only **115 ways** to fill out the cards, up to naming.

I made five trays for each. His single. His two together. Her three singles. I put in each tray every place a ticket could visit with the other child bare or finished. For the two together I allowed places that work on both cards.

**In none of the 115 could any two trays share a list.** I tried each of the ten intersections. Start bare. Exchange the tickets on any two hooks if the new places are in both trays. Keep visiting new arrangements till you get the finished ribbon or you’ve run out of places to go.

That answers three questions at once.

* Can he keep the third card with the other two? No. So even if she can tell all three, he needs at least a nod.
* Can she get by with a nod as well? No.
* Can the printer save even one setting of type between the two rooms? No.

At twelve there’s [an earlier refusal](the-price-of-a-button.md) for the one list each. With one for him and two for her I tried giving him one of hers. There are two cases. It might be the one she uses on a single card or the one she uses on two. Both fail. So all three are needed.

I’ve put the finite checks below. The other entries in the last column are as small as the larger of the two middle entries. We can stop there.

## Repeating the count

The first count makes a pile of possible cards. The second [goes through the trays](the-tray-of-sixteen.md#through-the-trays). I used Python with `python-sat` 1.9.dev27 for the first one. The second uses the first file.

### The marks

Use the two squares of [marks at the window](the-price-of-a-button.md#one-edge). Here both squares are written **call first, reply second**. Call them A and B. You can drop the fixed call and fixed reply from each child’s cards and give the two remaining special colours one address, the last one. A’s last call is blue and last reply red. B’s last call is red and last reply blue. So that address may answer itself. Everything else has to change. White at twelve has an ordinary address.

Each card is a permutation on the addresses. No two cards in one hand can share a mark. The three together put three marks in each row and column.

Use f for the step forward. The three forbidden contacts for his hook x and her hook y are

~~~text
    A[x,y] with B[y,x]     A[f(x),y] with B[y,x]     A[x,y] with B[f(y),x].
~~~

The fourth combination, both stepped forward, gives the new meetings. Each one needs two moving hooks, or one ribbon alone could have done it. Each moving hook on either side occurs just once. Try every matching h from y to x, up to rotating the names. Leave out those which would force a reply to itself at either end of the job or two marks that already meet on bare string. This gives 428 pictures. Keep the rooms the right way up. We’ve promised the first one to a particular child.

At eleven I separated out all six cards and put at least one new meeting on every pair. I ordered interchangeable cards by their first replies. At twelve it’s enough to take out a single card from B and require it to carry three of the final meetings, leaving everything else in the squares.

### On the way

Make a sheet for each list being tested. Put a tick for every pair of hook and ticket you ever need on it. A temporary ticket at hook i can’t give the reply i. Enter every reply it can give on those cards in a new square U or V. You can’t let it meet one of the opposite replies on bare string or at the finish. You can’t even let U and V meet. Any two stops on the lists can come together. Each reply only occurs once on a card. A temporary ticket giving it will rule out the very same meeting at the finish.

At eleven only require a sheet for the two cards we put together. No need to try the other four journeys yet. At twelve use a sheet common to A and the part of B sharing his list. Give the rest of B another sheet.

Two cheap tests save a good deal of searching.

1. A swap uses four ticks, the corners of a rectangle. Each starting and finishing place on the ribbon needs at least one rectangle to get off or on.
2. Give each ticket its distance forward from its hook round the nine, measured from −4 to 4. White can sit at any point of the nine for the purpose of measuring. The total goes from zero to nine. Some rectangle has to allow a change in it. Require that for each placing of white.

At eleven, keep everything that passes. At twelve try to walk from bare to finished on the sheets. If you can’t, look at the fence of the part you reached. To get out you must use one of the rectangles crossing that fence. Ask for one on the next attempt. This is safe even if the next shop has different cards. Nobody can reach the same destination from the same start without leaving that set of arrangements.

<details>
<summary>Making the pile · dye.py</summary>

~~~python
from functools import cache
from itertools import combinations, permutations, product
from pysat.card import CardEnc
from pysat.formula import IDPool
from pysat.solvers import Solver

C = range(9)
def f(x):
    return (x+1)%9 if x<9 else x

@cache
def pictures():
    saved = set()
    for h in permutations(C):
        if any(h[i] in (i,f(i)) or f(h[i]) in (i,h[i-1]) for i in C):
            continue
        saved.add(min(tuple((h[(i+k)%9]-k)%9 for i in C) for k in C))
    assert len(saved)==428
    return sorted(saved)

def norm(cards):
    # A single, A pair, three B singles
    def turn(k):
        def card(r):
            def at(i):
                return (i+k)%9 if i<9 else i
            def back(i):
                return (i-k)%9 if i<9 else i
            return tuple(back(r[at(i)]) for i in range(10))
        a,b,c,*q = map(card,cards)
        return (a,*sorted([b,c]),*sorted(q))
    return min(map(turn,C))

def search(size, share=1, indices=range(428)):
    deck, free = range(size-1), range(size-2)
    ids, clauses = IDPool(), []
    put = clauses.append
    def matrix(r=deck):
        return {k:ids.id() for k in product(r,repeat=2)}
    def total(row,d):
        clauses.extend(CardEnc.equals(row,d,vpool=ids).clauses)
    def ink(d):
        K = matrix()
        for x in deck:
            total([K[x,y] for y in deck],d)
            total([K[y,x] for y in deck],d)
        return K
    A,B = ink(3),ink(3)
    for F in (A,B):
        for x in free:
            put([-F[x,x]])
            put([-F[f(x),x]])
    eye = matrix(C)
    for x,y in A:
        a,b = A[f(x),y],B[f(y),x]
        put([-A[x,y],-B[y,x]])
        put([-A[x,y],-b])
        put([-a,-B[y,x]])
        if x<9 and y<9:
            t = eye[x,y]
            put([-t,a])
            put([-t,b])
            put([-a,-b,t])
        else:
            put([-a,-b])
    def peel(F):
        one, two = ink(1), matrix()
        for p in F:
            u,v,t = one[p],two[p],F[p]
            put([-u,t])
            put([-v,t])
            put([-t,u,v])
            put([-u,-v])
        return one,two

    T,U,V = matrix(free),matrix(),matrix()
    if size==11:
        first,pair = peel(A)
        rest = peel(pair)
        single,others = peel(B)
        hands = [first,*rest,single,*peel(others)]
        # Sort interchangeable cards by their first reply.
        for i in (1,3,4):
            for x,y in product(deck,repeat=2):
                if x>=y:
                    put([-hands[i][0,x],-hands[i+1][0,y]])
        for P,Q in product(hands[:3],hands[3:]):
            hits = []
            for x,y in eye:
                r = ids.id()
                put([-r,P[f(x),y]])
                put([-r,Q[f(y),x]])
                hits.append(r)
            put(hits)
        groups = [(pair,U,T)]
    else:
        single,others = peel(B)
        last = []
        for x,y in eye:
            r = ids.id()
            put([-r,eye[x,y]])
            put([-r,single[f(y),x]])
            put([r,-eye[x,y],-single[f(y),x]])
            last.append(r)
        total(last,3)
        S = matrix(free)
        if share==2:
            single,others = others,single
        groups = [(A,U,T),(single,V,T),(others,V,S)]
    for F,X,Z in groups:
        for (i,z),t in Z.items():
            if z in (i,f(i)):
                put([t])
            else:
                put([-t,-F[z,i]])
                for j in deck:
                    put([-t,-F[z,j],X[i,j]])
    for x,y in A:
        for r in (y,f(y)):
            put([-U[x,y],-B[r,x]])
        for r in (x,f(x)):
            put([-V[y,x],-A[r,y]])
        put([-U[x,y],-V[y,x]])

    rects = []
    for Z in ([T] if size==11 else [T,S]):
        needed = {(i,z):[] for i in C for z in (i,f(i))}
        jumps = [[] for _ in C]
        events = {}
        for i,j in combinations(free,2):
            for x,y in combinations(free,2):
                r = events[i,j,x,y] = ids.id()
                for p in product((i,j),(x,y)):
                    put([-r,Z[p]])
                    if p in needed:
                        needed[p].append(r)
                for k in C:
                    def val(a):
                        return a if a<9 else k
                    def d(a,b):
                        return (val(b)-val(a)+4)%9-4
                    if d(i,x)+d(j,y)!=d(i,y)+d(j,x):
                        jumps[k].append(r)
                    if size==11:
                        break
        for row in [*needed.values(),*jumps]:
            if row:
                put(row)
        rects.append((Z,events))

    found,seen = set(),0
    with Solver(name="cd195",bootstrap_with=clauses) as s:
        for index in indices:
            h = pictures()[index]
            fix = [p if h[y]==x else -p for (x,y),p in eye.items()]
            while s.solve(assumptions=fix):
                yes = set(s.get_model())
                seen += 1
                if size==11:
                    used = [p for card in hands for p in card.values() if p in yes]
                    found.add(norm([tuple(y for (x,y),p in card.items() if p in yes)
                                    for card in hands]))
                    s.add_clause([-p for p in used])
                else:
                    bad = False
                    for Z,events in rects:
                        m = tuple(frozenset(z for z in free if Z[i,z] in yes)
                                  for i in free)
                        wall = barrier(m,events)
                        if wall is not None:
                            s.add_clause(wall)
                            bad = True
                    assert bad
    print('tally',size,share,len(indices),seen,len(found))
    return sorted(found)

def change(seq,i,j):
    a = list(seq)
    a[i],a[j] = a[j],a[i]
    return tuple(a)

def barrier(m,events):
    base = tuple(range(len(m)))
    goal = tuple(map(f,base))
    reached = {base}
    todo = [base]
    fence = set()
    for p in todo:
        for i,j in combinations(base,2):
            q = change(p,i,j)
            if q[i] not in m[i] or q[j] not in m[j]:
                x,y = sorted([p[i],p[j]])
                fence.add(events[i,j,x,y])
            elif q==goal:
                return None
            elif q not in reached:
                todo.append(q)
                reached.add(q)
    return list(fence)
~~~

`search(11)` gives 1,035 hands of six, 115 after rotating. The 115 name a distinguished pair for the boy. See [the walk](the-tray-of-sixteen.md#through-the-trays) for the ten tests on each.

For twelve I used the four parts of each of the following counts. Each part starts a fresh solver. The number of fences tried can depend on the order of the answers.

~~~python
from dye import search
for share in (1,2):
    for j in range(4):
        search(12,share,range(j,428,4))
~~~

All eight counts finished the 107 pictures with no passing sheets. I checked the count at eleven separately by building the rows of the two squares directly and taking out one permutation at a time. The very same 115 turned up. I also tried twelve with all six cards separated, in both cases.

</details>

·

“How will I know which man to pay?”

“Ask the boy.”

It took him a moment.

He shook his head.

Little pip
