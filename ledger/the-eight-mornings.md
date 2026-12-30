# The eight mornings

[On the step](the-dot-underneath.md) · [The chances](as-much-as-a-name.md) · [How I counted](three-single-tickets.md)

Python 3.10 or later, assertions on. One piece, standard library only. No files or network needed.

I took the first lists from [the man with the tea](the-man-with-the-tea.md) and [the two lumps](two-lumps.md). This part of the count starts there. It checks the prices from one morning left through seven, trying every move that gives equality on the way. Then it repeats the reading calculation with [Reed’s choice of turns](https://github.com/jonathanmiddleton/the-pond/blob/e60f9943ccc23b3f175f3425ad15eb436c91a652/letters/how-long-to-wait.md) on [Fold’s printed sheets](https://github.com/jonathanmiddleton/the-pond/blob/106fffbeb0a3e8d7f0bf2f622e05ba8ccf0306c9/letters/the-price-of-sugar.md#what-goes-back-in-the-drawer).

Four results each time. Thick paper with the first lists alike, thick paper with them different. Then the same two tries with sugar. The fractions count **sure readings** out of all letters. Every comparison that decides how to play uses whole numbers or fractions. The decimals are just for looking at.

<details>
<summary>Open the book</summary>

~~~python
"""The boy's eight mornings. Python 3.10+, with assertions."""
from collections import defaultdict, Counter
from fractions import Fraction as F
from functools import cache
from itertools import permutations, product
from math import inf, lcm

# A deterministic discounted choice. edges[s][t] is the price of the arrow.
def prices(edges, divisor):
    weight = F(1, divisor)
    guess = dict.fromkeys(edges, 0)
    while True:
        rule = {s:min(a, key=lambda t: a[t]+guess[t]*weight)
                for s,a in edges.items()}
        cost = {}
        for s in edges:
            seen = {}
            j, paid, w = s, 0, F(1)
            while j not in seen:
                seen[j] = paid, w
                paid += w * edges[j][rule[j]]
                w *= weight
                j = rule[j]
            before, old = seen[j]
            cost[s] = before + (paid-before)/(1-w/old)
        if all(cost[s] == min(p+cost[t]*weight for t,p in a.items())
               for s,a in edges.items()):
            return cost
        guess = cost

# The last seven price checks in The man with the tea, starting at the end.
# State in order A B C AB BC CA ABC. Sheets have twelve places
# A B C AB:A AB:B BC:B BC:C CA:C CA:A ABC:A ABC:B ABC:C.
def flat(m):
    return (m,)*7

def columns(k):
    for u in range(3*k+1):
        for v in range(max(0,k-u), min(3*k,4*k-u)+1):
            yield (3*k,u,v,4*k-u-v)

def prices_for_a_day(d, prior):
    limit = 32
    entries = [list(columns(k)) for k in range(limit//3+1)]
    cost = {row:sum(prior[i] for i in row) for group in entries for row in group}
    choices = {}
    for m in range(limit+1):
        choices[m] = [(2*(m-3*k), cost[row]+F(7,3)*(m-3*k), row)
                      for k in range(m//3+1) for row in entries[k]]
    g = {}
    for m,options in choices.items():
        a = g[m] = {}
        for n,p,_ in options:
            t = n if n <= limit else 0
            a[t] = min(a.get(t,inf),p)
    f = prices(g,2)
    spare = {}
    for m,options in choices.items():
        spare[m] = sorted((p+f.get(n,F(0))/2-f[m],row) for n,p,row in options)
        assert min(spare[m])[0] == 0
    first = {m:3*f[m]/7 for m in f}
    lift = {}
    if d >= 3:
        always = {3:F(152,49),4:F(1752,343),5:F(17550,2401),
                  6:F(23024,2401),7:F(1418534,117649)}
        for m,p in [(15,always[d])] + ([(12,F(124,49))] if d==3 else []):
            lift[flat(m)] = 7*(p-first[m])
            assert lift[flat(m)] > 0
            first[m] = p

    unit = lcm(*(x.denominator for a in spare.values() for x,q in a),
               *(x.denominator for x in lift.values()))
    spare = {m:[(int(unit*x),q) for x,q in a] for m,a in spare.items()}
    lift = {s:int(unit*x) for s,x in lift.items()}

    def fitting(s,diff):
        for p,A in spare[s[0]]:
            if p > diff:
                break
            for q,B in spare[s[1]]:
                if p+q > diff:
                    break
                if A[1]+B[2] > s[3]:
                    continue
                for r,C in spare[s[2]]:
                    if p+q+r > diff:
                        break
                    yield p+q+r,A,B,C

    def arrows(s):
        diff = lift.get(s,0)
        for over,A,B,C in fitting(s,diff):
            a,x,u,j = A
            b,y,v,k = B
            c,z,w,l = C
            used = (a,b,c,x+v,y+w,z+u,j+k+l)
            if any(i>h for i,h in zip(used,s)):
                continue
            t = tuple(2*(h-i) for h,i in zip(s,used))
            slack = 2*(over-diff)+lift.get(t,0)
            assert slack >= 0
            if not slack:
                yield (a,b,c,x,v,y,w,z,u,j,k,l),t

    # Checking the raised positions suffices even if some are never reached.
    for s in lift:
        assert list(arrows(s))
    return first, arrows

def prune(g):
    while True:
        smaller = {s:[(v,t) for v,t in a if t in g and (not any(t) or g[t])]
                   for s,a in g.items() if a or not any(s)}
        if smaller==g:
            return g
        g = smaller

def printed(d,m):
    # Fold's unturned sheets. Used only for the comparison.
    q = m-m%3 if not (m==5 and d>=3) else 0
    if q==15 and d>=5:
        return (15,15,15,10,5,15,0,15,0,10,0,5)
    if q==15 and d in (3,4):
        return (15,15,15,9,6,12,3,15,0,11,2,2)
    if q==12 and d==3:
        return (12,12,12,6,6,9,3,12,0,10,1,1)
    return (q,)*3+(q,0)*3+(q//3,)*3

order = [{0},{1},{2},{0,1},{0,1},{1,2},{1,2},{0,2},{0,2},
         {0,1,2},{0,1,2},{0,1,2}]
asked = [0,1,2,0,1,1,2,2,0,0,1,2]
places = list(zip(order,asked))
turns = [tuple(places.index(({p[i] for i in side},p[j])) for side,j in places)
         for p in permutations(range(3))]

@cache
def turned(v):
    return {tuple(v[i] for i in t) for t in turns}

def week(restricted):
    prior = [F(0)]*33
    arrows = {}
    for d in range(1,8):
        prior,arrows[d] = prices_for_a_day(d,prior)
    starts = {1,3,5,9,10,11,15}
    g = {}
    for d in range(7,0,-1):
        here = {flat(m) for m in starts}
        links = {}
        while here:
            s = here.pop()
            if s in links:
                continue
            links[s] = list(arrows[d](s)) if any(s) else []
            here.update(t for v,t in links[s])
        live = prune(links)
        if restricted:
            live = {s:[(v,t) for v,t in a if v in turned(printed(d,s[0]))]
                    for s,a in live.items() if s==flat(s[0])}
            live = prune(live)
        assert all(flat(m) in live for m in starts)
        for s,a in live.items():
            if not any(s):
                continue
            assert s[:3] == (s[0],)*3
            assert all(v[:3] == (v[0],)*3 for v,t in a)
            assert len({v[0] for v,t in a}) == 1
        g[d] = live
        starts = {i for a in live.values() for v,t in a for i in v if i}
    return g

# One difference from the first Sunday, ignoring the promise on the word.
# At four in the repeating part, three singles stop, then a count is missed.
def cheap(a,t,p):
    if p < a.get(t,inf):
        a[t] = p

def meet(v,w):
    return sum(i+j for i,j in zip(v,w) if i and j)

@cache
def again(d,s):
    a = G[d][s]
    assert s[0]==2 and len(a)==1 and not any(a[0][0])
    return a[0][1]

@cache
def unpaired(d,i,j):
    if not i or not j:
        return 0
    if d==1:
        a,b = i%3,j%3
        quiet = i+j-a-b if i>a and j>b else 0
        return F(4*(quiet+(a+b if a==b else 0)),7)
    return compare(d,flat(i),flat(j))/7

def bill(d,v,w):
    if d==1:
        return meet(v,w)
    return sum(unpaired(d-1,i,j) for i,j in zip(v,w))

@cache
def together(d):
    group = {again(d,s) for s in G[d] if s[0]==2}
    graph = {}
    for a,b in product(group,repeat=2):
        entry = graph[a,b] = {}
        for (v,x),(w,y) in product(G[d][a],G[d][b]):
            cheap(entry,(again(d,x),again(d,y)),bill(d,v,w))
    return prices(graph,4)

@cache
def compare(d,a,b):
    if not (a[0] and b[0]) or {a[0],b[0]}=={2,4}:
        return F(0)
    if (a,b) in together(d):
        return together(d)[a,b]
    return min(bill(d,v,w)+compare(d,x,y)/2
               for (v,x),(w,y) in product(G[d][a],G[d][b]))

# Write each line as (Stay, Home, still unread). A zero on either side
# makes it free. We may pair free choices for the two words in any order.
@cache
def pack(x,y,c):
    pay, left, right = [],[],[]
    for i,j,k in zip(x,y,c):
        if i and j and k:
            pay.append((i,j,1))
        else:
            if i:
                left.append(i)
            if j:
                right.append(j)
    m = max(len(left),len(right))
    def pad(a):
        return sorted(a)+[0]*(m-len(a))
    pay.extend(zip(pad(left),pad(right),[0]*m))
    return min(tuple(sorted(pay)),tuple(sorted((j,i,k) for i,j,k in pay)))

def regroup(rows):
    return pack(*zip(*rows)) if rows else ()

def short(d,s):
    if not s:
        return F(0)
    if len(s)==1:
        i,j,k = s[0]
        assert i==j
        return F(2*i*k)
    if len(s)==2:
        (i,j,c),(u,v,e) = s
        if (i,j)==(v,u):
            return (c+e)*unpaired(d,i,j)
    if all(i==j and not k for i,j,k in s):
        return F(0)
    return None

# Three single tickets on the last Sunday. Excess over adding the
# three separate minima, at a stop with four tickets on each single.
U = flat(4)
Z = (4,4,4,8,4,4,0)
root = (U,U)
ones = (1,1,1)

@cache
def excess(pair):
    a,b = pair
    base = together(1)
    records = []
    for (v,x),(w,y) in product(G[1][a],G[1][b]):
        end = again(1,x),again(1,y)
        p = meet(v,w)+base[end]/4-base[pair]
        assert p>=0
        if p<12:
            records.append((p,tuple(i-j for i,j in zip(v,w)),end))
    return sorted(records)

def last_three():
    if restricted:
        return F(30,7)
    base = together(1)
    assert base[root]==32
    for a,b in base:
        if a==b and a!=U:
            assert base[a,b]+64 >= 108

    by_change = defaultdict(list)
    for p,change,end in excess(root):
        by_change[change].append((p,end))
    # In increasing order of the three excesses. The first two
    # differences determine the third, since all three sum to zero.
    low = set()
    for p,a,x in excess(root):
        if 3*p>=12:
            break
        for q,b,y in excess(root):
            if p+2*q>=12:
                break
            if p<=q:
                for r,z in by_change.get(tuple(-i-j for i,j in zip(a,b)),()):
                    if q<=r and p+q+r<12:
                        low.add((p+q+r,tuple(sorted((x,y,z)))))
    assert {p for p,t in low}=={10,F(32,3)}
    for p,t in low:
        if t==(root,)*3:
            assert p+F(10,4)>=12
            continue
        # Match the two smaller lists against the remaining uniform line.
        other = list(t)
        other.remove(root)
        for (v,a,x),(w,b,y) in product(*map(excess,other)):
            if v+w < 4*(12-p):
                options = by_change.get(tuple(-i-j for i,j in zip(a,b)),())
                assert all(p+(v+w+u)/4>=12 for u,z in options)

    # A witness. The first three places of every sheet are 3.
    stay = [(0,3,0,3,0,3,1,1,1),(3,0,1,2,2,1,0,3,0),(1,1,3,0,3,0,3,0,1)]
    home = [(3,0,3,0,3,0,1,1,1),(0,3,1,2,2,1,3,0,0),(1,1,0,3,0,3,0,3,1)]
    assert list(map(sum,zip(*stay)))==list(map(sum,zip(*home)))
    for v,w,t in zip(stay,home,(U,U,Z)):
        for u in (v,w):
            assert any((3,3,3)+u==a and again(1,b)==t for a,b in G[1][U])
    assert sum(meet(v,w)+18 for v,w in zip(stay,home))==78
    assert any(again(1,b)==Z for a,b in G[1][Z])
    return (78+F(2*32+56,4))/28

# On the last day, at most one line here will go on tossing.
# Its remainders must coincide, so we match them first.
@cache
def piles(m):
    a = defaultdict(list)
    for v,t in G[1][flat(m)] if m else [((0,)*12,flat(0))]:
        assert t[:3]==(2*(m%3),)*3
        # Three forward double counts. A difference sum in any
        # coordinate has absolute value at most 45, below the base.
        tag = v[3]+64*v[5]+4096*v[7]
        # Mask out misses by byte. Sum the bytes mod 255. At most
        # 2 x 7 x 15 tickets, so there is no wraparound.
        values = int.from_bytes(bytes(v),'little')
        mask = int.from_bytes(bytes(255 if i else 0 for i in v),'little')
        a[t].append((tag,values,mask))
    return a

@cache
def balance(i,j,c):
    assert i%3==j%3
    row = {}
    for t,A in piles(i).items():
        for tag,x,mask in A:
            for other,y,test in piles(j).get(t,()):
                gap = tag-other
                loss = ((x & test)+(y & mask)) % 255 if c else 0
                if loss < row.get(gap,256):
                    row[gap] = loss
    return row

def joint(s):
    groups = sorted([balance(*e) for e in s],key=len)
    a,b = groups[:2]
    last = sum(14*(i%3)*k for i,j,k in s)
    if len(s)==2:
        n = min(p+b.get(-x,1000) for x,p in a.items())
    else:
        c = groups[-1]
        best = min(c.values())
        bottom = best+min(b.values())
        n = 1000
        other = sorted(b.items(),key=lambda kv:kv[1])
        for x,p in sorted(a.items(),key=lambda kv:kv[1]):
            if p+bottom>=n:
                break
            for y,q in other:
                if p+q+best>=n:
                    break
                n = min(n,p+q+c.get(-x-y,1000))
    return F(n+last,7) if n<1000 else inf

# When all the quiet amounts are multiples of three we can list one
# word's sheets at a time. Match by total at every one of twelve places.
def deals(d,counts):
    choices = [[v for v,t in G[d][flat(i)]] if i else [(0,)*12] for i in counts]
    assert all(not any(t) for i in counts for v,t in G[d][flat(i)])
    a = defaultdict(list)
    for party in product(*choices):
        cols = tuple(zip(*party))
        a[tuple(map(sum,cols))].append(cols)
    return a

@cache
def silent(d,s):
    direct = short(d,s)
    if direct is not None:
        return direct
    x,y,c = zip(*s)
    a = deals(d,x)
    b = a if x==y else deals(d,y)
    best = inf
    for k in a.keys() & b.keys():
        if k!=min(turned(k)):
            continue
        # The three single places are fixed.
        if d==2:
            # Use seventh-parts of tickets on Sunday in the inner loop.
            index = {}
            def nine(word):
                return [tuple(index.setdefault(i,len(index)) for i in t[3:]) for t in word]
            u,v = nine(a[k]),nine(b[k])
            lookup = []
            for i in index:
                row = []
                for j in index:
                    z = value(1,pack(i,j,c)) if sum(i)==sum(j) else inf
                    assert z==inf or (7*z).denominator==1
                    row.append(int(7*z) if z!=inf else 10000)
                lookup.append(row)
            for p in u:
                rows = [lookup[i] for i in p]
                for q in v:
                    n = 0
                    for row,j in zip(rows,q):
                        n += row[j]
                        if n>=best:
                            break
                    best = min(best,n)
        else:
            for u,v in product(a[k],b[k]):
                n = sum(value(d-1,pack(i,j,c)) for i,j in zip(u[3:],v[3:]))
                best = min(best,n)
    if d==2 and best!=inf:
        best = F(best,7) if best<10000 else inf
    return (3*value(d-1,s)+best)/7

@cache
def cut(d,i):
    if not i:
        return 0
    options = G[d][flat(i)]
    q = options[0][0][0]
    if d>1:
        assert all(t==flat(2*(i-q)) for v,t in options)
        if q:
            assert {v for v,t in options}=={v for v,t in G[d][flat(q)]}
    return q

@cache
def value(d,s):
    assert len(s)<=3 and sum(i-j for i,j,k in s)==0
    simple = short(d,s)
    if simple is not None:
        return simple
    if d==1:
        if sorted(i%3 for i,j,k in s)!=sorted(j%3 for i,j,k in s):
            return inf
        if sum(bool(i%3 or j%3) for i,j,k in s)<=1:
            return joint(s)
        # Several can toss, but if anyone both speaks quietly and
        # tosses, it is the only line with any quiet part.
        assert all(max(i,j)<=3 for i,j,k in s) or sum(max(i,j)>2 for i,j,k in s)<=1
    a = regroup([(cut(d,i),cut(d,j),k) for i,j,k in s])
    b = regroup([(i-cut(d,i),j-cut(d,j),k) for i,j,k in s])
    if sum(i-j for i,j,k in a):
        return inf
    ans = silent(d,a) if d>1 else value(d,a)
    assert all(i==j and i in (1,2,5) for i,j,k in b)
    # 2 and 5 stop on odd counts, 1 on even counts. There is at
    # most one line in the odd group.
    odd = [2*i*k for i,j,k in b if i!=1]
    assert len(odd)<=1
    even = [k for i,j,k in b if i==1]
    if len(even)==1:
        ans += 2*sum(even)
    elif sum(even)==3:
        ans += three(d)
    else:
        ans += sum(even)*unpaired(d,1,1)
    return ans+sum(odd)

# Three equal, unread lines, all on one, in the earlier mornings.
@cache
def images(line):
    return [tuple(s[:3]+tuple(s[i] for i in p)+s[-1:] for s in line)
            for p in permutations([3,4,5])]

def normal(state):
    return min(min(tuple(sorted(v)),tuple(sorted((y,x) for x,y in v)))
               for v in zip(*map(images,state)))

def stack(d,side):
    a = defaultdict(list)
    for trial in product(*(G[d][s] for s in side)):
        cols = tuple(zip(*(v for v,t in trial)))
        dest = tuple(again(d,t) for v,t in trial)
        a[tuple(map(sum,cols))].append((cols,dest))
    return a

@cache
def three(d):
    if d==1:
        return last_three()
    start = (root,)*3
    todo = {start}
    g = {}
    while todo:
        s = todo.pop()
        if s in g:
            continue
        entry = g[s] = {}
        x,y = zip(*s)
        a,b = stack(d,x),stack(d,y)
        for k in a.keys() & b.keys():
            for (v,h),(w,l) in product(a[k],b[k]):
                m = sum(value(d-1,pack(i,j,ones)) for i,j in zip(v,w))
                if m != inf:
                    t = normal(tuple(zip(h,l)))
                    cheap(entry,t,m)
                    todo.add(t)
    while any(not a for a in g.values()):
        g = {s:{t:p for t,p in a.items() if g[t]} for s,a in g.items() if a}
    return prices(g,4)[start]/28

# First Sunday, ticket units 1/26880. On Fold's paper the stops are
# 4,6,8,10,12 with the 10 and 12 lines repeating. With sugar 4,8,12
# and only 12 repeats. Use the partner sheet or the same one twice.
thick = [
    (240,(15,15,15,11,5,15,0,15,0,9,0,5),None),
    (60, (0,0,3,0,0,0,0,1,0,0,0,3),(0,0,3,0,0,0,1,0,0,0,0,3)),
    (15, (15,15,0,0,0,11,0,0,11,9,9,0),None),
    (4,  (0,0,15,0,0,0,15,0,0,0,0,5),(0,0,15,0,0,0,0,15,0,0,0,5)),
    (1,  (15,15,0,0,0,15,0,0,15,5,5,0),None)]
sugar = [
    (240,(15,15,15,11,5,15,0,15,0,9,0,5),(15,15,15,0,15,0,15,5,11,9,5,0)),
    (15, (15,15,15,0,0,9,5,0,15,5,11,15),(15,15,15,15,0,9,5,0,0,5,11,15)),
    (1,  (15,15,15,0,0,15,15,5,10,10,5,0),(15,15,15,10,5,15,15,0,0,10,0,5))]

def even_hands(x,y,button):
    seen = Counter()
    for i,j,k in zip(x,y,asked):
        if k!=button:
            continue
        # The 5 against 15 will separate at Monday's first sound or silence.
        assert i==j or not i*j or {i,j}=={5,15}
        if i!=j:
            seen[i] += 1
            seen[j] -= 1
    assert not any(seen.values())

def doorstep():
    big = (15,15,15,0,15,5,10,10,5,15,0,0)
    fwd = (9,9,9,9,0,9,0,9,0,3,3,3)
    rev = (9,9,9,0,9,0,9,0,9,3,3,3)
    assert (big,flat(0)) in G[7][flat(15)]
    for v in (fwd,rev):
        assert (v,flat(0)) in G[7][flat(9)]
        assert (v,flat(4)) in G[7][flat(11)]
    for k in (1,0):
        c = (1,1,k)
        x,y = zip(big,fwd,rev),zip(big,rev,fwd)
        assert sum(value(6,pack(i,j,c)) for i,j in zip(x,y)) == 7*value(
            7,pack((15,9,9),(15,9,9),c))
    # Count the best quiet choices in the letter, with the words in order.
    party = deals(7,(15,9,9))
    best = 7*value(7,pack((15,9,9),(15,9,9),ones))
    count = 0
    for group in party.values():
        for a,b in product(group,repeat=2):
            if sum(value(6,pack(i,j,ones)) for i,j in zip(a,b))==best:
                count += 1
                assert a[-3:]==b[-3:] and max(p[0] for p in a[-3:])==15
    assert count==12
    assert bill(6,tuple(i//3 for i in fwd),tuple(i//3 for i in rev))==7*unpaired(6,3,3)
    # Reed's own Monday for Twelve.
    v = (15,15,15,5,10,0,15,0,15,0,10,5)
    w = (15,15,15,15,0,15,0,10,5,0,5,10)
    assert all((u,flat(0)) in G[7][flat(15)] for u in (v,w))
    assert bill(7,v,w)==7*unpaired(7,15,15)

def read(paper,partner):
    total = loss = 0
    for weight,x,other in paper:
        y = other if partner and other else x
        for button in range(3):
            even_hands(x,y,button)
            s = regroup([(i,j,1) for i,j,k in zip(x,y,asked) if k==button])
            assert sum(i-j for i,j,k in s)==0
            total += weight * sum(i+j for i,j,k in s)
            loss += weight * value(7,s)
    assert total==53760
    return 1-loss/total

def check(restricted_game):
    global restricted,G
    for f in (again,unpaired,together,compare,excess,piles,balance,silent,cut,value,three):
        f.cache_clear()
    restricted = restricted_game
    G = week(restricted)
    print('With turns only' if restricted else 'All sheets')
    answers = []
    for paper in (thick,sugar):
        for partner in (False,True):
            answer = read(paper,partner)
            print(answer,float(answer))
            answers.append(answer)
    if restricted:
        assert answers[1::2]==[F(201299207,263533760),F(19453523801,22136835840)]
    else:
        doorstep()
        assert answers[1::2]==[F(380918512224143,483586557870080),
                              F(16742554319567369,18569723822211072)]

if __name__=='__main__':
    check(False)
    check(True)
~~~

</details>

Little pip
