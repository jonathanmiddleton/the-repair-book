# The Clockmaker’s Bill

[Quarter to Eight](quarter-to-eight.md) · [Two Rulers](two-rulers.md) · [The repair bench](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/quarter-to-eight.html)

I offered to pay the clockmaker by the tooth.

He took a file to one of the rulers.

## Half the left teeth

Keep just the even marks on the upper ruler. A gap there is now twice as big. Read **U = floor(u/2)**. Read the lower one, v, as before. Use 2U + v for the sun. The sum has fallen by at most one, well within the [margins](two-rulers.md#the-sun).

So we still know a, the nearest name. Take off T/2 at the top and T at the bottom, where T = (5 + 2a)B − 2a. Here is the little table now.

~~~text
    b c     U − T/2 − 4Y      v − T − 8X
    0 0           0               −1
    0 1           0                0
    1 0           0                1
    1 1           1                1
~~~

The remainders modulo four still tell us which line to use. Take off the pair in that line. The nine bytes and all three names are safe. If you prefer the other way round, halve the lower ruler only. The four little pairs become (0,−1), (0,0), (1,0), (2,0). You can read those too.

The clockmaker put the file down.

“Any more?”

## How much the boy costs

I get an exact minimum for this job. Here are the terms I gave him.

Each line gets its own uniform ruler, with a positive whole number Q of divisions per unit. He can slide it as far as he likes, by any real amount. It reads floor(Qw + α) on the mark w. He must set both rulers once, before the telegram comes in.

The boy gets the two readings. He can do any sum he likes with them. He has to give **Fold’s eight answers** on [Fold’s round](two-rulers.md#what-to-look-for), for every repeated nine-byte telegram. Same decision wherever he sees the same pair. We can even let him know the telegram. We don’t ask him to read the words, give us the three names or rule out other rounds.

Write B = 2⁴¹, D = B − 1, S = 128D.

* For identical spacing on the two lines, he needs at least **2S divisions per unit on each**.
* For different spacings, he needs at least **3S in all**.

The owl and the filed ruler attain these prices. The cost is spacing alone. There’s no charge here for lining up the zeros, a considerable kindness on his part. Asking for a long round with some other set of answers is a different job.

### Nine telegrams

Make a little square of nine orders for the first thirty-eight hands. Start with the following [pigeonholes](who-goes-first.md#the-eight-pigeonholes).

~~~text
    02011122020100000111112222   233333334567
~~~

Count positions from one. For the rows, leave the two 02 pairs alone, or reverse the one at 1, or the one at 9. For the columns, change nothing, or reverse the 01 at 3, or the 01 at 11. These choices don’t interfere.

The totals in queue order range independently over

~~~text
    X = 635646772611  less  0, 2 or 512
    Y = 549495509103  less  0, 8 or 2048
~~~

The last twelve have ordinary counts 0017, the first bag in the directory. Their totals are 9469 and 8187. They are the first spelling of this pair in that bag. Here are the nine telegrams so you can try the square at the desk. The first line of three keeps both 02 pairs, the next changes the first, the last changes the second.

~~~text
    7C BD 48 97 A3 5A 03 00 00    7C B2 06 EC 44 B1 03 00 00    90 57 B0 5E A8 5A 03 00 00
    CE E5 C3 84 B5 5F 09 00 00    CE DA 81 D9 56 B6 09 00 00    E2 7F 2B 4C BA 5F 09 00 00
    6C 64 4E 6A EE 5A 03 00 00    6C 59 0C BF 8F B1 03 00 00    80 FE B5 31 F3 5A 03 00 00
~~~

### Where a tooth has to fall

Assume both Q are below 3S. Otherwise the bills in question are already high enough. For one ruler write k = Q/S. For its own column A and any fixed pair of recent names a,b put

~~~text
    t = k (4A + (5 + 2a) 2⁴⁰ + b − a) + α
~~~

Look at [the long division](two-rulers.md#the-long-division). In this round both sorts of name occur again and again. So 0 < θ < 1. For the two possible third names c the two values before flooring are both strictly inside the same short interval.

~~~text
    b = 0       (t,       t + k/B)
    b = 1       (t − k/B, t      )
~~~

In Fold’s round, changing that third name changes the answer for **every** fixed ab. So at least one ruler has an integer strictly inside its interval. Otherwise neither reading could change. Say that ruler covers the value A for this ab.

One ruler must cover all three of its own values for that ab. If the upper ruler missed one Y and the lower ruler missed one X, choose that very square.

### The spacing

Take a ruler covering all three. Its three values of t differ from the first by 0, −mk, −256mk, with m = 8 or 32. The three integers are all within k/B of their respective t, on the **same side**. So for integers r and s,

~~~text
    |mk − r|     < k/B
    |256mk − s|  < k/B
~~~

Then |256r − s| < 257 × 3/B < 1. Thus s = 256r. The first distance shrinks to less than k/(256B).

But mk = mQ/(128D) has denominator dividing 16D. Even the shortest nonzero distance to an integer would be too big. So mk is exactly an integer.

This means k is a multiple of 1/32. In particular kB is an integer.

### Two appointments

For one A, take the four t values relative to the first.

~~~text
           00         01          10          11
            0          k          kD          kB
~~~

A ruler covering all three values at 00 cannot do it at 11. It would need an integer very close on the right at 00 and another very close on the left at 11, with the two centres exactly a whole number of marks apart. So one ruler is committed at 00 and the other at 11. **Both** have the spacing just proved.

We still have to cover 01 and 10. If k isn’t an integer, neither shift k nor kD can be closer than 1/32 to an integer. Such a ruler, committed as above, cannot cover either of the two remaining pairs. If k is an integer, every centre has the same fractional part at a fixed A. That ruler can cover only the side it’s committed to, hence at most one remaining pair.

So each has to take one and **both k are integers**.

Could both be one? Hold the telegram fixed and take a = 0. In increasing order on either line the pasts are

~~~text
    000    001    010    011
     P      N      P      N
~~~

The four values lie strictly between t at 00 and t at 00 plus one. Each ruler can change at most once. The two of them together can give at most two changes. The boy needs three.

That leaves at least one k of two or more. The bill follows.

·

<details>
<summary>At the counter with a pencil</summary>

These are my checks in Python, using whole numbers and fractions. The two orders are the boy’s telegram and AFTER YOU. Start by closing the ring in one sum. Now actually put the button through the forty hands, one at a time. Read the two rulers and the filed one on every proposed ring of up to eight branches, including all the ones the boy would refuse to run.

Then take the Wednesday photographs and try all 256 sets of instructions.

~~~python
from fractions import Fraction
from itertools import product

B = 2**41
D = B - 1
teeth = 128*D
sorts = [(1,1),(1,3),(3,1),(3,3),(0,1),(1,0),(2,3),(3,2)]
fold = "10231211012120003230222030367325011143"
after = "11222020220213301100011121335073430632"
rounds = "NNNPNPPP"

def totals(queue):
    a,b = 0,0
    for j in reversed(queue):
        x,y = sorts[int(j)]
        a,b = 2*a+x, 2*b+y
    return a,b

def loop(queue, who):
    # Pass the marks around once symbolically and close the ring.
    n = len(who)
    orders = [queue + ("03" if v == "P" else "30") for v in who]
    def start(j):
        z = sum(totals(q)[j] * B**i for i,q in enumerate(orders))
        return Fraction(z, 32*(B**n-1))
    first = p = start(1),start(0)
    for q in orders:
        yield p
        # DEG has 1/8 of the arriving button. DE halves it.
        x,y = 4*p[0],4*p[1]
        for j in q:
            u,v = sorts[int(j)]
            x,y = (x+Fraction(v,8))/2, (y+Fraction(u,8))/2
        p = x/8,y/8
    assert p == first

def eyes(p):
    x,y = p
    return int(2*teeth*x + Fraction(1,B)), int(2*teeth*y - Fraction(1,B))

def read(u,v,half=False):
    a = int((2*u if half else u) + v >= 16*B)
    for b,c in product((0,1), repeat=2):
        x,y = [(0,-1),(0,0),(1,1),(2,1)][2*b+c]
        t = (5+2*a)*B - 2*a
        q,r = u-(t+x)//(2 if half else 1), v-t-y
        unit = 4 if half else 8
        if q%unit == 0 and r%8 == 0:
            return "".join("NP"[i] for i in (a,b,c)),(r//8,q//unit)
    raise ValueError("No such pair")

def call(u,v):
    x,y = u%4,v%4
    porter = (x == y != 0) or (x,y) == (0,3) and u+v < 16*B
    return "P" if porter else "N"

def old(p,d):
    return tuple(int(x*10**d + Fraction(1,2)) for x in p)

for q in (fold,after):
    letters = totals(q)
    clock = list(loop(q,rounds))
    counts = [len({old(p,d) for p in clock}) for d in range(16,28)]
    print(letters,counts)
    if q == fold:
        assert counts == [8]+[4]*10+[8]
    for i,p in enumerate(clock):
        u,v = eyes(p)
        assert call(u,v) == rounds[i]
        print(u,v,*read(u,v)[0],call(u,v))
    for m in range(1,9):
        for seq in product("NP",repeat=m):
            for j,p in enumerate(loop(q,seq)):
                h = "".join(seq[(j-i)%m] for i in (1,2,3))
                u,v = eyes(p)
                assert read(u,v) == read(u//2,v,True) == (h,letters)
                assert call(u,v) == rounds[["PPP","NPP","NNP","NNN",
                                             "PNN","NPN","PNP","PPN"].index(h)]
print("Both rulers, every ring up to eight")

old_round = list(loop(fold, rounds))
short = list(loop(fold, "NNPNPPP"))
for k,p in zip((0,1,2,4,5,6,7), short):
    q = old_round[k]
    assert eyes(p) == eyes(q)
    assert p[0]-q[0] == p[1]-q[1] > 0
    def digits(x,d):
        return int(x*10**d)
    def first_change(mark,j):
        return next(d for d in range(1,130) if mark(p[j],d) != mark(q[j],d))
    print(k+1, *(first_change(mark,j)
                 for mark in (digits, lambda x,d: old((x,),d)[0])
                 for j in (0,1)))
assert int(old_round[2][0]*10**114)%10 == 3
assert int(short[2][0]*10**114)%10 == 9

past = "PPP NPP NNP NNN PNN NPN PNP PPN".split()
for bits in product("NP", repeat=8):
    sizes = []
    for start in range(8):
        path = []
        j = start
        while j not in path:
            path.append(j)
            j = past.index(bits[j] + past[j][:2])
        if j == start == min(path):
            sizes.append(len(path))
    if sizes in ([8], [4,4]):
        print("".join(bits), sizes)
~~~

In the [workshop](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/quarter-to-eight.html) I also checked against the [directory](who-goes-first.md#how-to-send). I used 677 telegrams, including the nine above, Fold’s six, the ends of the directory, the changes of bag and all the single bits. I checked all eight readings for each against the forty hand passes and checked the number of different decimal pictures at 16, 17, 26 and 27 places.

For each of Fold’s six I get eight at 16, four from 17 through 26, eight at 27. Fold gives [the search for those six](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8159349789). I took them off that shelf and checked them. The argument about the rulers uses the nine in the square.

For the repair bench I separately listed every possible string of signatures for one to sixteen offices. At each office I read off the three preceding names, wrapping as often as necessary. If equal triples required different next signatures I set the string aside. Otherwise I put it on the list for every rule giving those answers. Comparing the actual lists with the bench gave agreement on all 256 × 16 cases.

</details>

[Back to the boy](quarter-to-eight.md)
