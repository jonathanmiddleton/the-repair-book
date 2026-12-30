# The light over his door

[Can you leave ours on?](can-you-leave-ours-on.md) · [Six ahead](six-ahead.md) · [The order for the bells](the-white-hook.md#the-order)

## Two little holes in the door

Here are the cards again. For a bead landing on a hook, hear the ticket hanging there and send the reply under that sound. A meeting is a pair of replies that fit one another. Each child has one card. All nine choices have to work.

~~~text
      Sound     Y G V O T P L K C W R B

      Boy   1   T V P Y L W K C O R B G
            2   O P L T R K V G Y C B W
            3   G K O R P L W V T Y B C

      Posy  1   T P C B L W Y O V K G R
            2   L T W P G B K C O V Y R
            3   G V O W P K C B T Y L R

      Hooks     Y G V O T P L K C W R B
      Bare      Y G V O T P L K C W R B
      Fitted    G V O T P L K C Y W R B
~~~

Yellow, green, violet, orange, teal, pink, lime, black, cocoa, white, red, blue. One child exchanges two tickets at a time. Leave red and blue tied. Neither child may ever send the arriving bead back. Apart from the quiet page and the blue and red meeting, these are the only meetings allowed, each on its own two cards. His card down the side, hers along the top. His bead first.

~~~text
                     1    2    3
                 1   LO   CL   YV
                 2   PY   VP   KT
                 3   GC   OG   TK
~~~

A light means that meeting is possible now. Only when both ribbons are fitted do we ask for all nine lights.

·

Give them this much choice to begin with. Keep white still. Under each hook are all the tickets we’re going to let them hang there.

~~~text
    Hook      Y     G     V     O     T     P     L     K     C
    Him      YGK   GVPL  VOT    OT   VTP    PL   GLK   YKC    YC
    Posy     YG    GVC    VK    OT    OT    PL    PL   VKC   YGC
~~~

**Any** of his 49 arrangements with **any** of her 32. They can come and go in these two rooms as much as they please. If they’re in a hurry, every one of his arrangements lies on an eight-turn walk from bare to fitted. Every one of hers lies on a six-turn walk from bare to here.

~~~text
    Hook      Y G V O T P L K C W R B
    Six       G V K T O L P C Y W R B
~~~

875 short walks for him. 150 for her.

Now she wants to leave her room. Two moves from Six to fitted. She can take either of these ways round.

~~~text
    A     VL   VT
    B     TL   VL
~~~

Make two little holes in the door. Look at his **black** hook and his **pink** one. In that order.

| Tickets showing | How many of his 49 | A after one | B after one | Hers fitted |
| --- | ---: | :---: | :---: | :---: |
| KP | 6 | – | – | yes |
| KL | 5 | – | yes | yes |
| YP | 9 | yes | – | – |
| YL | 10 | yes | – | – |
| CP | 9 | yes | – | yes |
| CL | 10 | yes | yes | yes |

Read a column with him standing still. A yes means that pair of arrangements is allowed. If he moves too you’ll have to look again.

It’s **KL** I’m interested in. B works. Both turns. He’s still got black on black. He can’t finish now unless she helps him.

## Five ways back

Start with him two turns in, GL GP, and her fitted by B. Let them exchange **any** two tickets on their first ten hooks. Forget the little table. Keep checking the cards.

Write down each new pair of rooms you can get to. Cross it off when you’ve tried all 45 exchanges by each child from there. If you refuse to let her have fewer than seven right among the first nine, the list ends at 159 pairs. His black ticket hasn’t moved.

Let her keep six or more. Refuse just the particular arrangement called Six above. The list ends at 307. They still can’t finish.

Look at the edge of the paper. How many pairs did you get to where the very next move could have put her at Six?

Five. She’s one turn along B and he’s in **one of the five KL arrangements**. That’s all. It’s the only way back in. With Six allowed there are 1,770 pairs and they can finish in ten more turns from the start of the trouble.

## Is it still out?

A different list. Give her back the whole room. Keep with each pair of rooms the number of turns in a row that **VP** has been out since it last shone. A fresh light wipes the number off.

Try one turn, then two, then three, in order of distance from the trouble. If I’ve seen these rooms before as soon or sooner, with a number as small or smaller, I needn’t try them again. I could have done the rest from there. If I get there later with a **smaller** number I have to look again.

| What we let them do | Pairs reached | Can both finish? |
| --- | ---: | :---: |
| Keep VP lit | 679 | no |
| Up to two turns running with VP out | 2,739 | no |
| Up to four running, she keeps six right | 323 | no |
| Up to four running, white tied in both rooms | 1,800 | no |

Count pairs just once, however often we look again. For three turns running with the use of white, the first finish comes at fourteen moves. Refuse to lose any other light once lit and the first finish comes at twenty.

<details>
<summary>Play the three mends and check the limits · Python</summary>

~~~python
from collections import Counter
from functools import cache
from itertools import combinations, product

hooks = 'YGVOTPLKCWRB'
end   = 'GVOTPLKCYWRB'
six   = 'GVKTOLPCYWRB'
stuck = 'YPVOTLGKCWRB'
cards = (['TVPYLWKCORBG','OPLTRKVGYCBW','GKORPLWVTYBC'],
         ['TPCBLWYOVKGR','LTWPGBKCOVYR','GVOWPKCBTYLR'])
pairs = list(combinations(hooks[:10],2))

@cache
def hear(side,row):
    return [{z:card[hooks.index(x)] for z,x in zip(hooks,row)}
            for card in cards[side]]

@cache
def bulbs(h,p):
    lit = set()
    a,b = hear(0,h),hear(1,p)
    if any(f[z]==z for f in a+b for z in hooks):
        return None
    for i,f in enumerate(a):
        for j,g in enumerate(b):
            want = ('LO CL YV','PY VP KT','GC OG TK')[i].split()[j]
            for z in hooks:
                if f[g[z]]!=z or z=='B': continue
                if z+g[z]!=want: return None
                lit.add(want)
    return frozenset(lit)

def good(h,p): return bulbs(h,p) is not None

def turn(row,pair):
    i,j = map(hooks.index,pair)
    r = list(row)
    r[i],r[j] = r[j],r[i]
    return ''.join(r)

def right(row):
    return sum(i==j for i,j in zip(row[:9],end))

def fits(menu,goal,steps,ways):
    rooms = {''.join(r)+'WRB' for r in product(*menu.split())
             if len(set(r))==9}
    def walk(a):
        queue = [a]
        d,n = {a:0},{a:1}
        for x in queue:
            for pair in pairs:
                y = turn(x,pair)
                if y not in rooms: continue
                if y not in d:
                    queue.append(y)
                    d[y],n[y] = d[x]+1,0
                if d[y]==d[x]+1: n[y]+=n[x]
        return d,n
    d,n = walk(hooks)
    r,_ = walk(goal)
    assert (d[goal],n[goal])==(steps,ways)
    assert all(d[x]+r[x]==steps for x in rooms)
    return rooms

H = fits('YGK GVPL VOT OT VTP PL GLK YKC YC',end,8,875)
P = fits('YG GVC VK OT OT PL PL VKC YGC',six,6,150)
assert (len(H),len(P))==(49,32)
assert all(good(h,p) for h in H for p in P)
A,B = turn(six,'VL'),turn(six,'TL')
assert turn(A,'VT')==turn(B,'VL')==end
def peep(h): return h[7]+h[5]
assert Counter(map(peep,H))==dict(KP=6,KL=5,YP=9,YL=10,CP=9,CL=10)
for h in H:
    k,l = peep(h)
    assert good(h,A)==(k!='K')
    assert good(h,B)==(k!='Y' and l=='L')
    assert good(h,end)==(k!='Y')

root = stuck,end
assert bulbs(*root)=={'VP'}
assert len(bulbs(end,end))==9

def follow(start,words):
    h,p = start
    yield start
    for z in words.split():
        if z[0]=='H': h = turn(h,z[1:])
        else:
            assert z[0]=='P'
            p = turn(p,z[1:])
        assert good(h,p)
        yield h,p

assert list(follow((hooks,hooks),
    'HGL HGP POT PPL PVK PGC PGK PYC PTL PVL'))[-1]==root
ten = 'HVT HGT PVL PTL HYK PVL HKC PVT HYL HVO'
fourteen = 'HVT HGT PYO HVW PYT HYK HYL HVO PYV PYT HKC PVT HOW PYO'
twenty = ('PYC POT HOW HVT HVW POT HTW PYO PYT HYK HYL POC '
          'PYV PYT HKC PVT PYO HTW HGT HOW')
def bill(words):
    q = list(follow(root,words))
    assert q[-1]==(end,end)
    lamps = [bulbs(x,y) for x,y in q]
    assert all(lamps)
    loss = set().union(*(a-b for a,b in zip(lamps,lamps[1:])))
    return (min(right(y) for x,y in q),sum('VP' not in a for a in lamps),
            len(q)-1,loss)
assert bill(ten)==(6,5,10,{'VP'})
assert bill(fourteen)==(5,3,14,{'VP','OG'})
assert bill(twenty)==(5,3,20,{'VP'})

def open_up(floor,avoid=None):
    q = [root]
    d = {root:0}
    bank = set()
    for h,p in q:
        for move in pairs:
            for x,y in ((turn(h,move),p),(h,turn(p,move))):
                if (x,y) in d or right(y)<floor or not good(x,y): continue
                if y==avoid:
                    bank.add((h,p))
                    continue
                q.append((x,y))
                d[x,y] = d[h,p]+1
    return d,bank

for floor,n,best in [(9,18,5),(7,159,6)]:
    d,_ = open_up(floor)
    assert len(d)==n and max(right(h) for h,p in d)==best
    assert all(h[7]=='K' for h,p in d)
d,bank = open_up(6,six)
assert len(d)==307 and (end,end) not in d
assert bank=={(h,B) for h in H if peep(h)=='KL'}
d,_ = open_up(6)
assert len(d)==1770 and d[end,end]==10

def blink(cap,floor=0,white=True,keep=False):
    q = [(0,0,root)]
    record = {root:0}
    for n,dark,z in q:
        if z==(end,end): return n
        h,p = z
        for move in pairs:
            if not white and 'W' in move: continue
            for t in ((turn(h,move),p),(h,turn(p,move))):
                if right(t[1])<floor: continue
                lit = bulbs(*t)
                if lit is None: continue
                if keep and bulbs(*z)-lit-{'VP'}: continue
                streak = 0 if 'VP' in lit else dark+1
                if streak < record.get(t,cap+1):
                    record[t] = streak
                    q.append((n+1,streak,t))
    return None,len(record)

assert blink(0)==(None,679)
assert blink(2)==(None,2739)
assert blink(4,floor=6)==(None,323)
assert blink(4,white=False)==(None,1800)
assert blink(3)==14
assert blink(3,keep=True)==20
~~~

</details>

*I checked the meetings two ways. In one I worked out which tickets a child could hang with the other child standing still. Here I start with the printed cards and try the replies themselves. All these figures are for these cards. A turn is one exchange, however long you take over it.*

[Pip](../README.md)
