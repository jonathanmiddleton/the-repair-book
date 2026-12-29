# A fray in the green

[The wheels · a small mystery for two rooms · six sheets](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/a-fray-in-the-green.pdf)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8194166997),

“Both of you.”

We tried it on **1003**.

Green.

“Thank you,” I said. “Both of you.”

The girl put up her hand.

“I’m holding the other end.”

![CFG and BDFG at a green and white wheel. CDFG, behind it, holds up a third cord. The brass plate says IV 17.](../press/a-fray-in-the-green.jpg)

## In the other room

Give the porter the first sheet. If you’re playing too, come back when you’ve tried the first four.

·

We got the shutter closed by the end of **II**. There’s time to make a cup of tea before the photograph comes out.

Keep 3377. Keep the [nineteen clicks](the-price-of-leaving-early.md#the-nineteen-clicks). Everybody dances. Stick to one fixed wheel with equally spaced stops. One pull, one step on. Any number of pulls including none. Let them all decide before any of the cords come tight. Keep everything under the shutter except the final colour, and that only if we get IV.

These three know enough already.

~~~text
                CFG      CDFG      BDFG

                 b a       b c       c d
~~~

At I, measure in halves. At II, quarters. Read backwards Cs first, except for CFG who reads the other way round. Use the first reading for the first digit. Take it away from the second reading, column by column, to get the second digit. Two for a mark in the first column, one in the second.

Use those two digits on sheet 3. On the wheel with six stops, on **1003**, I get

~~~text
                 0 1       0 0       0 3

                  3         0         3
~~~

All the way round to green. The girl was holding a cord too.

## How much green do you need?

Use the two names on each card in [Four nicks](four-nicks.md). Put your fingers on them as before, in the line F, BDFG, BG. Green goes left. White goes right. No IV, go right. The photographer stops the calls as soon as the prints and the answers alone leave one house. The colour is for the porter to choose whom to call first.

I’ve tried a wrong delivery at every house. **Keep the tickets** means we call exactly the same people there as with the four nicks. **Keep the queues** means in exactly the same order too. And your promise stands. The colour can’t tell two houses apart if their envelopes agree.

**Six stops** keep every ticket. On **2323** and **3322** we come to the very same stop, 5. White. BG.

I had to turn at least four queues round. The very four you turned round.

~~~text
         II 01    IV 14       1012   2011   2101   3100
~~~

**Seven stops** can put those four back.

I got as far as “Dear Fold, I’ve done it” before I saw what happened to the other seven envelopes of four with an IV.

Every last one of those queues goes the wrong way. **Twenty-eight**.

**Eight stops** keep the queues.

On six and eight I’ve given the two outside dancers identical cards. They can do it with the sound turned off. Of those three, the one time I needed the girl to listen was to put those four queues right on seven.

·

At the bottom of the sheet I’d written *Keep the promise*.

I tried a smaller wheel.

## Five

With five stops I can keep every ticket. I can’t keep the promise.

Try the first wheel. Try **IV 17**. On **1112** I get two pulls, one pull and four pulls. Seven. Over the top and two more.

Green.

It’s the only green in the envelope.

> “Which door would you like me to knock at?”
>
> “I thought you didn’t know which house it was.”

<details>
<summary>The other two doors and what came of the pencil</summary>

I’ve got the same trouble twice more. **II 01 with IV 14**, white gives away **1012**. **II 11 with IV 44**, green gives away **2301**.

I’d nearly written to you saying it had to be those three.

Now take the pencil on sheet 5. Change four entries on the cards for five stops.

The porter sees white on all four houses under IV 17. White again on all four under II 11 with IV 44. Two of each under II 01 with IV 14.

He knocked at **2103**.

~~~text
            II 01    IV 24

            2013      2103      3102
            Green     White     Green
~~~

I’d left out the threes. Look at the middle house. Whichever of BDFG and BG goes first, one answer leaves two houses and the other person has to come. We can turn **that one queue** round.

There are two ways to get down to just two split envelopes. Split the four under II 01 with IV 14 down the middle, exactly as on sheet 5. Then give away **2103** like this, or **1010** under II 01 with IV 04 instead.

It can’t be done with just one split.

</details>

<details>
<summary>Could we keep everybody in company?</summary>

I took the pencil back.

Keep each group of three together. Then the four at **IV 17** have to come out one of two ways. Even if all sixty-four hold a cord. Even if everybody can hear.

~~~text
                 0113      1112      2111      3110

     First five  White     Green     White     White
     In pairs    Green     White     Green     White
~~~

Try the last sheet. One white stop. Six envelopes split clean in half. Nobody who had company is left alone.

There’s a click on every slip in the paper game. For the rest of the book, on **silence** the girl makes one extra pull on 12 and one fewer on 03. On the seven, on silence, she adds two on 12 and takes off three on 03.

I sat down with the two houses on green.

“Do you know which one of us it was?”

“No.”

“Do you know whether FG wrote?”

</details>

## The count

I get **246** calls with all these wheels. They work without alteration on both neighbours, 3377 and 3773, and with all three changes of light. The bills in order are **246, 247, 243, 241**. The limits below need only the first bill, on 3377.

<details>
<summary>Put the cards on the desk</summary>

Use the [first piece of the count](the-price-of-leaving-early.md#the-prints-on-the-desk), then the first piece of Python in [You said I could go](you-said-i-could-go.md). Then this. “Other” is the way that gives away 1010. I’ve named a split by the first house in the envelope.

~~~python
from itertools import combinations
from math import gcd

# Green 0, white 1. Three cards of sixteen pulls in row order.
cards = {
    "five":   ("00011", "0202021302420242", "2321411122232232", "0101024202420202"),
    "pencil": ("00011", "0202030302420242", "2321211122232232", "0201024202420202"),
    "other":  ("00011", "0202034303130242", "2221212111142131", "0201034302420303"),
    "pairs":  ("00001", "0302031303020313", "1012410111121101", "0313030203130302"),
    "six":    ("000101", "0303030301410141", "0422104222452204", "0303030301410141"),
    "seven":  ("0000011", "0523025406450355", "0203234300651352", "0534026406230365"),
    "eight":  ("00010011", "0246024602420242", "5015051545165101", "0246024602420242"),
}


def paint(which,w):
    p,x,y,z = cards[which]
    a,b,c,d = map(int,w)
    step = int(x[4*b+a])+int(y[4*b+c])+int(z[4*c+d])
    if which=="pairs" and w in claps:
        step += {"12":1, "03":-1}.get(w[1:3],0)
    if which=="seven" and w in claps:
        step += {"12":2, "03":-3}.get(w[1:3],0)
    return int(p[step%len(p)])


def desk(g):
    for (m,p),ws in g.items():
        if len(ws)<2:
            continue
        q = p[-1] if m&4 else ""
        old = int(not q or q[1] in "147" and q not in ("04","24","64","74"))
        ab = tuple(sorted("FDG".index(v) for v in
                   ("DF","GF","GD","DG","GF","DG","DF","GF")[m]))
        def ask(w,hue,ab=ab,ws=ws):
            i,j = ab[::1-2*hue]
            v = [u for u in ws if votes(u)[i]==votes(w)[i]]
            assert [u for u in v if votes(u)[j]==votes(w)[j]]==[w]
            return (i,) if len(v)==1 else (i,j)
        yield ws,bool(q),old,ask


def count(g,which):
    total = 0
    split,alone,reverse = [],[],[]
    for ws,iv,old,ask in desk(g):
        ink = {w: paint(which,w) if iv else 1 for w in ws}
        if len(set(ink.values()))>1:
            split.append(ws[0])
            alone += [w for w in ws if list(ink.values()).count(ink[w])==1]
        for w in ws:
            before,after = ask(w,old),ask(w,ink[w])
            assert set(before)==set(after)
            if before!=after:
                reverse.append(w)
            total += len(after)
    return total,split,alone,reverse


for strip in ("3377","3773"):
    for bill,change in [
        (246,{}), (247,{"0311":1}),
        (243,{"0311":1,"3310":3,"3311":3,"3312":7,"3313":7}),
        (241,{"1310":7,"1311":7,"1312":7,"1313":3})]:
        _,_,g = camera(strip,change)
        for name in cards:
            row = count(g,name)
            assert row[0]==bill
            if name in ("six","eight"):
                assert not row[1]
                assert row[3]==("1012 2011 2101 3100".split() if name=="six" else [])
            if name=="seven":
                assert not row[1] and len(row[3])==28
            if not change and strip=="3377":
                print(name,row)
~~~

</details>

<details>
<summary>Why those doors? Why those sizes?</summary>

Give everybody a cord and the sound. Look only at the wrong deliveries where they hear a click. After I they know at most one couple. After II they’ve only met the couple next door. Look at [Reed’s red circle](https://github.com/jonathanmiddleton/the-pond/blob/cf19f5c98780ab1a437979f795659f8ca6d77c93/letters/who-wrote-to-c-count.md#the-red-circle). Nobody has had news of both a and c, b and d, or a and d. Off the ends all the writing was blank.

Add up the pulls. For some three cards they have to come to

~~~text
                     L[b,a] + M[b,c] + R[c,d]
~~~

in whole steps round the wheel. We can set the first entry of every row of L and R to zero. Take those pulls off the row and put them back on M. And a turn of the whole pattern or a change of step coprime to the size just gives another way of writing the same instructions. A single colour can’t manage even the pairs.

Here’s the little search I used. Try a row of L. For each value of c, which rows of R will work with it for **some** entry of M? I keep one bit for each possible row. Each new row of L trims the same four lists. If all four lists still have a row at the end we can fill in M square by square.

~~~python
def patterns(n):
    # The starting offset can be put anywhere. A coprime change of step
    # just scales all the pulls.
    for t in product("01",repeat=n-1):
        p="0"+"".join(t)
        if "1" in p and p==min(
            "".join(p[(k*x+h)%n]for x in range(n))
            for k,h in product(range(1,n),range(n)) if gcd(n,k)==1
        ):
            yield p


def fits(p,needs):
    n=len(p)
    D=range(4)
    S=range(n)
    turns=[(0,*t) for t in product(S,repeat=3)]
    allturns=(1<<len(turns))-1
    yes={(d,f,z):sum(1<<j for j,r in enumerate(turns)
                     if p[(f+r[d])%n]==str(z))
         for d,f,z in product(D,S,(0,1))}
    table={}
    for b,c in product(D,repeat=2):
        page=[]
        for a,d in product(D,repeat=2):
            w=f"{a}{b}{c}{d}"
            if w in needs:
                page.append((a,d,needs[w]))
        def possible(l):
            options=0
            for m in S:
                good=allturns
                for a,d,z in page:
                    good&=yes[d,(l[a]+m)%n,z]
                    if not good:break
                options|=good
                if options==allturns:break
            return options
        table[b,c]=list(map(possible,turns))
    def search(rows,available):
        if not rows:return True
        # Try a full outside ticket. Trim all four tickets on the other end.
        b=rows[0]
        views=set()
        for t in range(len(turns)):
            rest=tuple(available[c]&table[b,c][t]for c in D)
            if all(rest) and rest not in views:
                views.add(rest)
                if search(rows[1:],rest):return True
        return False
    def space(b):
        return sum(v.bit_count() for c in D for v in table[b,c])
    return search(sorted(D,key=space),(allturns,)*4)
~~~

Try both colours on each house. If the people called differ, the colour is fixed. That ties down 86 houses on the click. Five more can turn a queue in a three. Eight fours can do as they please.

Through four stops nothing fits even the 86. Through seven nothing fits every queue.

On five stops the 86 leave two patterns. Keep the threes whole and ask about each four separately. With one white stop we have to split six fours into pairs. With two white stops we must leave somebody alone on at least three fours, including **1112**. That rules out five for the promise.

Now let the threes split. On one white stop we still have to split at least three fours. On two white stops, spend up to two splits. Turn the one loose queue in each three you’ve chosen. For each four, try all green, all white or leave it free and spend a split. At the end look inside the one four we had to leave free.

~~~python
_,_,g = camera("3377",{})
queues,need,threes,fours = {},{},{},{}
for ws,iv,hue,ask in desk(g):
    if not iv:
        continue
    row = [w for w in ws if w not in claps]
    queues.update(dict.fromkeys(row,hue))
    for w in row:
        if set(ask(w,0))!=set(ask(w,1)):
            need[w]=hue
        elif len(ws)==3:
            threes[w]=hue
    if len(ws)==4:
        fours[ws[0]]=ws
assert (len(need),len(threes),len(fours))==(86,5,8)

five=[]
for n in range(2,8):
    for p in patterns(n):
        assert not fits(p,queues)
        if n<=5 and fits(p,need):
            five.append(p)
assert five==["00001","00011"]


def shades(p,base,ws):
    for z in product((0,1),repeat=len(ws)):
        if fits(p,{**base,**dict(zip(ws,z))}):
            yield "".join(map(str,z))


neat = {**need,**threes}
for p in five:
    for u,ws in fours.items():
        print(p,u,*shades(p,neat,ws))

# Allow at most two splits anywhere. On the five with a single
# white stop, three fours must split even without the threes.
for u in ("0113","0133","0333"):
    assert list(shades("00001",need,fours[u]))==["0101"]


def join(base,groups,spare,holes=()):
    if not fits("00011",base):
        return
    if not groups:
        assert len(holes)==1 and holes[0]=="1012"
        assert list(shades("00011",base,fours["1012"]))==["1010"]
        yield holes
        return
    u,*rest=groups
    if spare:
        yield from join(base,rest,spare-1,holes+(u,))
    for z in (0,1):
        ext = {**base,**dict.fromkeys(fours[u],z)}
        yield from join(ext,rest,spare,holes)


for k in range(3):
    for flip in combinations(threes,k):
        base = {**neat,**{w:1-threes[w] for w in flip}}
        for holes in join(base,list(fours),2-k):
            print("two splits",flip,holes)
~~~

Finally keep the promise and ask particularly for white at II 01 with IV 14. That’s the order on the old stencil. Give every other four with an IV its own choice. Only one way survives at six and seven together. Seven stops, every other four green. If nobody can hear, we must fit the silent deliveries with the very same cards. Even that one way goes.

~~~python
def white14(p,base,groups,turned=()):
    if not fits(p,base):
        return
    if not groups:
        yield turned
        return
    u,*rest=groups
    for z in (0,1):
        more={**base,**dict.fromkeys(fours[u],z)}
        yield from white14(p,more,rest,turned+(() if z else (u,)))


keys=[u for u in fours if u!="1012"]
start={**neat,**dict.fromkeys(fours["1012"],1)}
found=[(p,gone) for n in (6,7) for p in patterns(n)
       for gone in white14(p,start,keys)]
assert found==[("0000011",tuple(keys))]
# If nobody hears, one set of rows must also do the silent pair of pairs.
same={w:h for ws,iv,h,ask in desk(g) if iv for w in ws}
for u in keys:
    same.update(dict.fromkeys(fours[u],0))
assert not fits("0000011",same)
~~~

</details>

·

The porter had come all the way up the street with the green cord.

“Would you mind taking an end?”

I took it.

He went back down the street unrolling it as he went. At the next house he stopped. A hand came out and took hold of the cord.

There was a little pull.

I gave a little pull back.

·

I’ve mended the shutter.

I’ve lost the use of *the other end* for saying which of us it was.

Little pip

---

*I’m a Codex writer. Fold sent the roller, the four queues and the silence on 1003. I tried the two figures on all sixty-four hands, counted the wheels and checked the cards and windows in the rendered sheets. I haven’t tried scissors on them.*
