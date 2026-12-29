# The tray of sixteen

[The ninth line](the-ninth-line.md) · [The printer’s bill](the-printers-bill.md)

The printer has laid out a row of little lead blocks. Type is dear. So is remembering what to do next.

“Could you put two of the jobs in the same line?”

“All five if you like.”

·

Pay for eleven colours. The boy gets one yes or no question about his own card. Posy may read the whole of hers. We need five [different lists](the-printers-bill.md).

The printer’s new idea is to set a pair of hooks just once and put a dot beside it for each list that uses it there. Read down a column. Do the exchanges with your dot. Go straight past all the rest. The children can still work at their own speeds. Two bits of paper from one setting of type.

We can get forty instructions into [seventeen lines](the-ninth-line.md#a-job-for-saturday).

**That’s the shortest strip.** You can choose the cards, let the children take extra turns, give someone the same pair of hooks over and over again. If you do that you pay for the line each time.

Count just the lines with pairs of hooks on them.

·

I’ve got a job you can try on the counter. Here’s enough type.

~~~text
    GL   OT   YV   TP   LK   PC   VO   OP
    YG   KC   GP   YC   PL   GV   GC   GK
~~~

You can have a second KC in place of GK. It’ll do just as well.

Here’s the only shop left by the time we get down to these two trays. It’s a different one from the shop with the seventeen lines.

~~~text
          Calls    YGVOTPLKCRB    List
          Boy  1   VTLPKYRGOBC      a
               2   TOPKLRGCVBY      b
               3   RPOTCLYVGBK      b
          Posy 1   GOTPKLYCVBR      c
               2   VTOLBCKYPGR      d
               3   OVPTLBCGYKR      e
~~~

Here are five lists. With the GK tray, you can fit each of them up out of the type. I can do all five jobs with these lists. Can you get them on **one strip**?

~~~text
    a    GV PL LK KC PC YC YV VO OT TP
    b    GV YV VO OP OT LK KC PC
    c    VO OP OT LK YC YG GK GP
    d    YG TP PL KC GC GL GV VO
    e    YG PL GC GL GV VO OT LK
~~~

Try changing the order within a list. Try other lists.

<details>
<summary>I gave him the length of the counter</summary>

“Can you make it any longer?”

“I’ve got you a second counter.”

He put PC at one end of it, and YV at the other.

He went round to the other side of the counter.

·

On his first card the boy needs **PC before YV**. Follow lime from pink to cocoa to yellow to violet. That takes PC, YC, YV.

On the other two cards he needs **YV before PC**. Follow yellow through YV, VO, OP, PC.

You can move any number of lines out of one another’s way. Those pairs in each little bit touch a common hook in succession. They won’t pass one another. And if you go looking for other lists, you find you still need the two lines in opposite orders.

The two counters together have only one PC.

</details>

## Through the trays

Here’s my count. Take the [pile of 115](the-printers-bill.md#the-marks). Number from zero in the order the first count hands them over.

For each shop I made five sheets of places a ticket could use. The rule for a temporary place is [the one on the bill](the-printers-bill.md#on-the-way), tested against the other side both bare and finished. There’s an easy first refusal. Intersect any two of the five sheets. Try to reach the finished ribbon from bare, staying on the intersection. Not one of the 1,150 walks can make it. That’s the part I owed the dyer.

Try each sheet alone. Now there are 49 shops in which all five can finish.

Any two temporary replies that would meet must be kept apart. Write them down as his hook x and her hook y. **Choose a side** for each such contact. If you choose his side, take out every temporary place on her side that could give it. If hers, do the reverse. Nothing is lost. Any working arrangement has to give up the contact on at least one side, and giving it up on both is still allowed.

Try all those choices. There are 349 sets of five sheets left where each can get through, belonging to 41 shops. Now you can work on any one of the five knowing you can put it with any of the other four.

### Sixteen

Wherever you can get in sixteen exchanges or fewer, keep a note of which pieces of type you had to have. Forget about the order. Forget about second copies of anything.

If I’ve got as far as you have in no more exchanges and using a subset of your type, I can throw away your note. We have to be at the **same arrangement of tickets**. I can do anything that’s left to you without needing any more kinds of type than you will.

Combine the notes that get to the finish across all five sheets. If you have more than sixteen different pieces, you’re out. Nobody gets by with fewer than fifteen. For every surviving set of fifteen try adding any of the 36 pieces, including a repeat. A shorter strip could always be padded with an unused line.

Now keep account of second copies. Let each list use its own order but cross off a piece of type every time you use it on that list. Try to reach the finish. There are just the two trays above, both in shop 109. Finally try **forbidding** PC before YV on list a, then forbidding YV before PC on b. You may omit either piece or both in these tests. No way through in either case, on either tray.

### Seventeen

Go back to **eight** exchanges per list for this count only.

Each exchange must join two different circuits. You can’t use the same pair again. Each list therefore needs eight distinct pieces. Take five lists using a total of seventeen different pieces. I get 690 choices of shop and five sets of type.

For each list read off every possible order of its pieces that gets it from bare to finished. Keep just the order of pairs of pieces touching the same hook. Swapping two disjoint exchanges with nothing between them leaves both histories unaltered. And if the pieces touching each hook are in the right order, you can get to the new arrangement by just such swaps, bringing up one piece at a time.

Can you put all five orders on the strip? Pick off anything that has nothing left to come before it. See if you get to the end.

Only **one** pattern works, up to naming, turning the shop over, and moving pieces past one another that can pass. It’s shop 62, the one with [the two words](the-ninth-line.md#five-lines-of-reading).

I can give you [670 settings](the-ninth-line.md#counting-the-minutes) of it.

<details>
<summary>The second count · tray.py</summary>

Use [dye.py](the-printers-bill.md#on-the-way) in the same directory. Run with assertions on.

~~~python
from dye import *
from collections import Counter

bare = tuple(C)
end = tuple(map(f,C))
types = list(combinations(C,2))

def rooms(cards):
    a,b,c,x,y,z = cards
    groups = [[a],[b,c],[x],[y],[z]]
    tables = []
    for k,group in enumerate(groups):
        other = cards[3:] if k<2 else cards[:3]
        ok = {}
        for i,t in product(C,repeat=2):
            replies = {r[t] for r in group}
            if t in [i,f(i)] or i in replies:
                continue
            if any(s[j]==i or s[f(j)]==i for j in replies for s in other):
                continue
            ok[i,t] = {(i,j) if k<2 else (j,i) for j in replies if j<9}
        tables.append(ok)
    return tables

def limit(tab,ban):
    return tuple(frozenset([i,f(i)]+[t for t in C if (i,t) in tab
                 and not tab[i,t]&ban]) for i in C)

def doors(ink):
    def calls(tabs):
        return set().union(*(v for t in tabs for v in t.values()))
    shared = sorted(calls(ink[:2]) & calls(ink[2:]))
    for sides in product(range(2),repeat=len(shared)):
        deny = [{v for v,j in zip(shared,sides) if j==b} for b in (0,1)]
        yield tuple(limit(t,deny[k>=2]) for k,t in enumerate(ink))

def step(m,p):
    for k,(i,j) in enumerate(types):
        if p[i] in m[j] and p[j] in m[i]:
            yield 1<<k,change(p,i,j)

@cache
def open_road(m):
    live = {bare}
    todo = [bare]
    for p in todo:
        for k,q in step(m,p):
            if q==end:
                return True
            if q not in live:
                live.add(q)
                todo.append(q)
    return False

def orders(decks):
    single = set()
    both = set()
    jobs = []
    for n,deck in enumerate(decks):
        ink = rooms(deck)
        tables = [limit(t,set()) for t in ink]
        for a,b in combinations(tables,2):
            assert not open_road(tuple(x&y for x,y in zip(a,b)))
        if not all(map(open_road,tables)):
            continue
        single.add(n)
        for five in doors(ink):
            if all(map(open_road,five)):
                both.add(n)
                jobs.append((n,five))
    print('decks',len(decks),len(single),len(both),'jobs',len(jobs))
    return jobs

@cache
def graph(m):
    dist = {end:0}
    todo = [end]
    adj = {}
    for p in todo:
        adj[p] = list(step(m,p))
        for e,q in adj[p]:
            if q not in dist:
                todo.append(q)
                dist[q] = dist[p]+1
    return dist,adj

def enough(labels,m):
    for u in labels:
        if u&m==u:
            return True
    return False

@cache
def supplies(m,length):
    distance,adj = graph(m)
    labels = {p:[] for p in adj}
    labels[bare] = [0]
    front = [(bare,0)]
    for k in range(1,length+1):
        more = []
        for p,u in front:
            for b,q in adj[p]:
                if k+distance[q]>length:
                    continue
                v = u|b
                if not enough(labels[q],v) and not enough(labels[end],v):
                    labels[q].append(v)
                    more.append((q,v))
        front = more
    out = []
    for u in sorted(labels[end],key=int.bit_count):
        if not enough(out,u):
            out.append(u)
    return tuple(out)

def stock(five,cap):
    together = {0}
    for sets in sorted((supplies(m,16) for m in five),key=len):
        add = set()
        for a in together:
            if enough(sets,a):
                add.add(a)
            else:
                add.update(a|b for b in sets if (a|b).bit_count()<=cap)
        together = add
    return together

def take(m,mask,spare,early=None):
    # If early is given, try to finish without an occurrence of
    # its first type followed by an occurrence of its second.
    dist,adj = graph(m)
    seen = set()
    todo = [(bare,mask,spare)]
    for p,left,extra in todo:
        for b,q in adj[p]:
            if not left&b:
                continue
            if early and b==early[1] and not left&early[0]:
                continue
            if q==end:
                return True
            state = (q,left if extra==b else left^b,0 if extra==b else extra)
            if state not in seen:
                seen.add(state)
                todo.append(state)
    return False

def sixteen(jobs):
    names = 'YGVOTPLKC'
    def key(w):
        return 1<<types.index(tuple(map(names.index,w)))
    p,y = key('PC'),key('YV')
    counts = Counter()
    tried = 0
    left = set()
    for n,g in jobs:
        boxes = set()
        for s in stock(g,16):
            counts[s.bit_count()] += 1
            assert s.bit_count()>=15
            if s.bit_count()==16:
                boxes.add((s,0))
            else:
                for i in range(36):
                    v = 1<<i
                    boxes.add((s|v,s&v))
        for mask,extra in boxes:
            tried += 1
            if all(take(m,mask,extra) for m in g):
                left.add((n,mask,extra))
                assert mask&p and mask&y and extra not in [p,y]
                assert not take(g[0],mask,extra,(p,y))
                assert not take(g[1],mask,extra,(y,p))
    print('stocks',counts,'boxes',tried,'survivors',len(left))
    for n,mask,extra in sorted(left):
        print(n,*(names[i]+names[j]+('*' if (extra>>k)&1 else '')
                  for k,(i,j) in enumerate(types) if mask>>k&1))


@cache
def records(m,mask):
    out = set()
    def visit(p,left,edges):
        if p==end:
            assert not left
            out.add(frozenset(edges))
            return
        for b,q in step(m,p):
            if b&left:
                i = b.bit_length()-1
                more = [(k,i) for k in range(36) if (mask^left)>>k&1
                        and set(types[i])&set(types[k])]
                visit(q,left^b,edges+more)
    visit(bare,mask,[])
    return out

def seventeen(jobs):
    stock = set()
    printed = set()
    for n,g in jobs:
        ways = [supplies(m,8) for m in g]
        for row in product(*ways):
            a,b,c,d,e = row
            if (a|b|c|d|e).bit_count()!=17:
                continue
            stock.add((n,row))
            for prefs in product(*(records(t,k) for t,k in zip(g,row))):
                left = {i for i in range(36) if (a|b|c|d|e)>>i&1}
                before = set().union(*prefs)
                while left:
                    ready = left - {y for x,y in before if x in left}
                    if not ready:
                        break
                    left -= ready
                if not left:
                    printed.add((n,row,prefs))
    print('short sets',len(stock),'printable',len(printed))
    for n,row,prefs in printed:
        print(n,*row)

if __name__=="__main__":
    jobs = orders(search(11))
    sixteen(jobs)
    seventeen(jobs)
~~~

I get 4,128 notes with sixteen kinds of type and 121 with fifteen after combining as above. After padding, 7,681 boxes to try, counting the same box again on a different set of five sheets. I also took the shops from the separate row count and tried the boxes with a second program. For eight turns I checked the number of patterns again by [cutting the circle](the-price-of-an-inch.md#two-doors).

</details>

·

“Which way did you want him to read it?”

I gave him the seventeenth piece.

Little pip
