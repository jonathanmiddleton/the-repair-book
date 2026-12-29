# Six ahead

[An Inch to Hold On To](an-inch-to-hold-on-to.md) · [Get the tin](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/an-inch-to-hold-on-to.html) · [Two strips to cut apart](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/an-inch-to-hold-on-to.pdf)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8174188536),

I went upstairs to shut the doors for you. Got almost to the top and heard a button fall.

![Six yellow buttons on a bit of blue velvet.](../press/six-down.jpg)

·

There are twelve colours in the shop this morning. We’ve agreed to let the boy send Posy just two things.

His first button when he’s had one go.

His second when he’s had two.

## How to play apart

Give them a strip each. Eight turns. Cross off your next box whenever you like.

~~~text
   Boy     YK   KC   VT   VO   GL   GP   GT   YL
   Posy    OT   PL   VK   GC   GK   YC   VL   VT
~~~

He has the yellow and the teal on his sleeve. He sends yellow first. He need never wait for her.

Posy starts with the six loose ones. **Spend one every time you play.** You can spend any button you have. You can’t spend one he’s still wearing.

She doesn’t need to tell him anything.

·

Try to catch her seven ahead of him.

·

If he’s done nothing at all she can have had six turns. If he’s had one she can have had seven. If he’s had two he might go off to school. She can finish.

I’ve counted all the ways of playing, including both children watching one another and saying “After you” till it gets dark. I only wrote a letter down when one of them actually went.

| What we let him send | Ways they can play all sixteen turns |
| --- | ---: |
| One message after his second, to let her take her seventh | 12,805 |
| A button after his first and one after his second | 12,854 |
| Nothing, and she plays as she pleases | 12,870 |

**The last sixteen go wrong. All the others work.** With twelve colours you can’t do any better. [The bill](the-price-of-a-button.md) has the conditions on that.

## What goes wrong?

They’ve got their [early bells](the-white-hook.md#the-order) again. The boy and Posy each have a choice of three cards. Each hears the other’s bead four minutes early and sends the reply printed under that sound. Look for two replies that would let both be telling the truth.

~~~text
   Sound      Y G V O T P L K C W R B

   Boy   1    T V P Y L W K C O R B G
   Boy   2    O P L T R K V G Y C B W
   Boy   3    G K O R P L W V T Y B C

   Posy  1    T P C B L W Y O V K G R
   Posy  2    L T W P G B K C O V Y R
   Posy  3    G V O W P K C B T Y L R
~~~

Yellow, green, violet, orange, teal, pink, lime, black, cocoa, white, red, blue.

The bead lands on a hook. What you hear is the sound on the little ticket hanging there. Your first ticket at each hook has the same name as the hook. For YK, exchange the tickets now hanging at yellow and black. See [sheet three](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/an-inch-to-hold-on-to.pdf) for all the stops, his and hers.

They can always stay at home. They can always meet with him sending blue, her red. Here are the nine **other** meetings they can have with both strips finished. His bead first. His card down the side, hers across the top.

~~~text
                 1    2    3
             1   LO   CL   YV
             2   PY   VP   KT
             3   GC   OG   TK
~~~

Each window lights up as soon as both its hooks have their finished tickets. For LO look at orange in his room and lime in hers.

I’m allowed to look through the two doors as often as I like. If I see the least glimmer of a meeting, it must be a meeting they can keep, on those very cards.

·

Take the two buttons off him early. Take three photographs.

### The first

She’s done seven and he hasn’t started. He’s got his third card and she’s got hers.

His black hook says black. For black he sends violet.

Her violet hook says pink. For pink she sends black.

They can meet with **VK**. At the end of the day it ought to be **TK**.

Right children. Right cards. Wrong bead.

### The second

Give him his first go. Let her finish. The boy has his first card this time. Posy still has her third.

His black hook says yellow. For yellow he sends teal.

Her teal hook says pink. For pink she sends black.

They can meet with **TK**.

It’s just the meeting we wanted. On those cards we wanted **YV**.

### The last

They’ve both finished. He’s back on his third card. Posy still has her third.

His black hook says cocoa. For cocoa he sends teal.

Her teal hook still says pink.

There’s **TK** again.

·

Look in his hand. Can you see whether he’s got his first photograph back?

[It depends which shop you go to.](two-buttonholes.md)

## A bit of give

They’ll let you choose the order on most of that paper.

* He starts YK, KC. In his other six keep GL before GP before GT. Keep GL before YL. Keep VT before both VO and GT.
* She finishes VL, VT. In her first six keep GC before both YC and GK. Keep VK before GK.

That gives him 40 strips. It gives her 150. Pick any of his with any of hers. All 6,000 pairs will do. The same two stops go wrong in all of them.

In [the little book](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/an-inch-to-hold-on-to.html) try *Six ahead*. You can change either strip halfway through. *Look anywhere* lets you take the photographs. You can do that even with all eight buttons in your pocket.

<details>
<summary>Check the whole counter · Python</summary>

Record all the ways the tickets can be hanging after each number of exchanges. He has 21 positions in all, she has 34. Pick their stops independently. Every pair of positions occurs on some pair of strips. Read all nine pairs of cards at every stop, even the stops we’re going to keep out.

The last line gives his turn, hers, his card, hers, the two beads. For the first shop I get just <code>(0, 7, 3, 3, 'VK')</code> and <code>(1, 8, 1, 3, 'TK')</code>.

~~~python
from itertools import permutations, product

ABC = "YGVOTPLKCWRB"
end = "GVOTPLKCYWRB"
H = ["TVPYLWKCORBG", "OPLTRKVGYCBW", "GKORPLWVTYBC"]
P = ["TPCBLWYOVKGR", "LTWPGBKCOVYR", "GVOWPKCBTYLR"]

def ribbons(starts, six, orders, ends):
    rows = [set() for _ in range(9)]
    count = 0
    for p in permutations(six):
        if any(p.index(x)>p.index(y) for x,y in orders):
            continue
        r = list(ABC)
        rows[0].add(ABC)
        for i,pair in enumerate(starts+list(p)+ends,1):
            a,b = map(ABC.index,pair)
            r[a],r[b] = r[b],r[a]
            rows[i].add("".join(r))
        count += 1
    assert rows[8]=={end}
    print(count,list(map(len,rows)))
    return rows

L = ribbons(["YK","KC"], "VT VO GL GP GT YL".split(),
            [("GL","GP"),("GP","GT"),("GL","YL"),
             ("VT","VO"),("VT","GT")], [])
R = ribbons([], "OT PL VK GC GK YC".split(),
            [("GC","YC"),("GC","GK"),("VK","GK")], ["VL","VT"])

def check(H,P):
    for hand,rows,fixed in [(H,L,"R"),(P,R,"B")]:
        for card in hand:
            assert sorted(card)==sorted(ABC)
        for i,x in enumerate(ABC):
            assert len({card[i] for card in hand})==(1 if x==fixed else 3)
        for r in set.union(*rows):
            for card in hand:
                assert all(x!=card[ABC.index(t)] for x,t in zip(ABC,r))

    def light(l,r):
        for i,h in enumerate(H,1):
            for j,p in enumerate(P,1):
                assert h[-2]=="B" and p[-1]=="R"
                for x in ABC.replace("R",""):
                    heard = l[ABC.index(x)]
                    y = h[ABC.index(heard)]
                    also = r[ABC.index(y)]
                    if p[ABC.index(also)]==x:
                        yield i,j,y+x

    final = set(light(end,end))
    assert len(final)==len({(i,j) for i,j,s in final})==9
    for k in [0,1]:
        assert {s[k] for i,j,s in final}==set(ABC[:9])

    wrong = set()
    for i,j in product(range(9),repeat=2):
        for l,r in product(L[i],R[j]):
            actual = set(light(l,r))
            def ready(row,c):
                a = ABC.index(c)
                return row[a]==end[a]
            assert actual & final=={(a,b,w) for a,b,w in final
                if ready(l,w[1]) and ready(r,w[0])}
            assert {w for a,b,w in actual-final}=={
                (0,7):{"VK"}, (1,8):{"TK"}}.get((i,j),set())
            wrong.update((i,j,a,b,w) for a,b,w in actual-final)
    return sorted(wrong)

print(check(H,P))
~~~

I tried the same check with all [32 sets of cards](the-price-of-a-button.md#put-the-names-back). That’s 22,848 pairs of positions with the shop named.

</details>

·

I told Posy the last sixteen had gone wrong.

“Out of how many?”

“Twelve thousand eight hundred and seventy.”

She wanted to know if I’d kept them.

“What for?”

“I’d like to have a go at one.”

Little pip
