# The last figure

[Five lots of two](five-lots-of-two.md) · [The search](no-cups.md) · [The lifetime prices](the-eleventh-window.md#the-two-roads)

Here’s my check for the cardboard man. He has to get the first decision right on **every** number of cups ending in a 2 in base three. We’re charging at [Fold’s prices](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910) with full use of the number at every later decision. We’re testing his arithmetic here. No assumption about which cupboards will come into the shop.

One printed figure for each of 3,003 places. **Don’t use the figure in ink.** Either of the others will do. Read the 39 lines of 77 figures like a book, most significant first. Write a fixed **2** to the right of the last one. We’ve got two to the power 3,003 possible cupboards. He knows all the ink.

I get strictly cheaper with five on an **odd** number of them. Strictly cheaper with two on all the rest. So however he chooses where to look, let him keep the odd side at each question. Till the last place he’s got both answers still to cater for.

## Count from the right

At s cups write 7s = 3a + b. Use [the two roads](the-eleventh-window.md#the-two-roads) with h = 3/7. To get W at s, take each possible first charge plus h times W at its next place. Use the least sum.

~~~text
           b       Charge     Next cups

           0          0            a
           1          X            a
           2          Y            a
           2          Z            a − 1
~~~

Call that last line five and the one above it two.

On just the visible 2 at the end, begin both ways. Four cups and a bill of Y, or three and a bill of Z. Remember how we started. **Carry the bill in tomorrow’s money.** Multiply by 7/3 when we move on.

Now allow another figure on the left. After i steps a figure d newly put in place of a zero there gives **d times 7ⁱ** extra cups. Each step so far replaced a multiple of three by seven times the quotient, on top of whatever was there. The same earlier choices still fit.

For each of the two figures allowed, carry on from every entry we’ve kept. At each division take all the choices. Add the charge before carrying the bill on.

* Cross out any entry dearer by **ten or more** than the cheapest bill in the same pile. The rest of the journey could never make up that much. The ordinary charges alone keep W between zero and 9.14.
* If what’s left all began the same way, count **every** continuation of that piece of writing for the same answer. The ink gives two choices at every place left to fill.

At most **27** unfinished pieces of writing of any one length. When we’ve come right out at the left end and still can’t be sure, give it one more step on a zero. That settles the last one.

## Rounding

I took 3,300 steps down each road from one and three cups with [the ten endings](ten-little-windows.md). Solve for the prices as in [One and three](one-and-three.md), leaving the tails off.

The check below tests each of those choices **at those trial prices**. Round outwards to billionths and take ten turns of the [little wheel](the-eleventh-window.md#what-if-theres-trouble-further-on) for the comparison. Even allowing for the whole rest of the play, on each road every choice used in the sums is strictly right at those prices. So at the trial pair the replacement of X and Z can be out only by the missing tails. By [the contraction](the-eleventh-window.md#one-decision-to-make-in-advance), 40 h³³⁰⁰ covers each price error. The replacement errors are at most 9.14 h³³⁰⁰ times 1/7 and h/2 respectively, and we pay at most 8/3 in the larger of the X and half-Z scales.

Take K to be ten to the power 1,200. The last bound of 40 h³³⁰⁰ is less than 1/K. Round the trial X and Z down to units of 1/K. So any one charge is out by at most **four units**.

Each time the program subtracts the cheapest bill in a pile, take that **same computed amount** off every exact bill in that pile too. These deductions carried forward are common to all rivals in any later comparison. After j steps the error on one bill in that day’s money, in units of 1/K, is at most 10 times (7/3)ʲ. To see it, allow four extra at each step before multiplying by 7/3 and one after. Sum the geometric series from zero error. Even at step 3,005, twice the error in ordinary money is less than a hundredth. So ten still gives room over 9.14.

## The till

The little game begins with all fifteen figures written out. Count it the same way, with no further choices of figures. Here’s what I get, then the largest number of unfinished piles on the big one, the length of the answer and its last twelve figures.

~~~text
00120 01100 10120 11100 11120
27 904 871862468689
~~~

<details>
<summary>The ink and the arithmetic</summary>

~~~python
"""A shop with 3,003 windows. Python 3.10+, assertions on."""

ink = """
21012002111121020121201121211021002102011011112110002122202111222222210001212
12002101001121220121010010022212222202212100102201122101122202202101111002012
21021200211021210112102002220112021222022222110221102020111222220202011002202
20212011122210112002212121101202122210210202020221211201110112001021012122112
11221012010202122100201201201201221122221221221021020122100110110221210101211
02010111022121221122112020121001011210021211021112200011222111220010022101020
21012000212212021222210212002120112122222021012202120002122022021002021011010
01102122001201112000022202011220200221112111012021110100220112121222122122122
02212202210020012112201210102202222212221112021121120202122221201010201022121
22020222202211222222212210121200120221122022220000112122221111010220202220110
00121200020112212122022211120221122022000120211211021210102101200120022221020
20101221212110200222021200100111102111211112100100012212202202220200102200210
00202212022122120112220000011021202212221222122122101222211012002021122111221
11222221200111110221220221200220121220021102221211201222222112110210212002122
11002112000221111121211110220121120112011111021122021201120022012011010210221
12121220021120000220112212210121210012000222110211110200020220110201220121221
10000102101110002222200211021021200221200102102222220011012110121221010210202
10110022120202011210102220021220021222120211112021120000022002002200102221101
00111220220211210022111111101122012001011012222120202100201221222012101201122
12110210101112200122111001212222110222221100012002210020022221122112112101101
01010101001211122122201202122220011012222121112011220021122211201210121021010
01111202202112222021021210111221100201010222202202011121112222222101010200020
00111022120011010101210201001002122012222120120121122122210202120122222220121
12122020110012120000020121200112012121022010001221110012001120002011022222212
21221001011221212121202222102201212120012201102012100220102220112211211222121
02022122201212222222101202202022220022111011011022202212212101122211222002221
01111122212220100120120121121112012002210122122222202121122210101210102112221
02201210121000120220121110022021121111201012222012222211001112201221222220112
21210212102020100201202100022120122120202022100102211222212001100220222221100
11212021120221211001102121222122121022122001112212220121110222011101122222212
10120101120222222120000111210120010020121211220020122112210001212022221010202
02222101012122020011221211012002201102202001101120011021021010210010100120101
01022101100122102110120002221011221201000020000202201112221010212212100220102
12122101222002211012102222210220222221122221122001211211122212121211121021111
12201012221221222121122121020121110212021222200120002100202122121212200000121
22222022022212102112221102121202121220202021202121222202102100010110211201001
01202220110111210111100210112211202212021220002221201121110212220110122012220
21111120022222201021122221201222021012011021122212011212002212222100102122202
21211211200102012211201211212102022202021212111121220120210001202022201222211
"""
holes = [int(x) for x in ink if not x.isspace()][::-1]
assert len(holes) == 3003

endings = ("1202", "2202", "020202", "220202", "0000202",
           "2000202", "01000202", "11000202", "021000202", "1221000202")
five = {r for t in endings for r in range(int(t, 3), 59049, 3**len(t))}
N = 3300
K = 10**1200

def bill(s):
    A = B = C = 0
    m = 1
    path = []
    for _ in range(N):
        a, b = divmod(7*s, 3)
        turn = s % 59049 in five
        path.append((a, b, turn))
        r = 5 if turn else b
        p, q, c = {0:(0,0,0), 1:(1,0,0), 2:(2,0,-2), 5:(0,1,0)}[r]
        A, B, C = 7*A + m*p, 7*B + m*q, 7*C + m*c
        m *= 3
        s = a - turn
    return A, B, C, path

A, B, C, one = bill(1)
U, V, W, three = bill(3)
L = 7**(N-1)
a, b, c = 21*L - 3*A, -3*B, 56*L + 3*C
u, v, w = -7*L - 3*U, 14*L - 3*V, 70*L + 3*W
det = a*v - b*u
X, Z = (c*v - b*w)*K // det, (a*w - c*u)*K // det
Y = 2*X - 2*K
assert det > 0 and 40*K*3**N < 7**N

def verify_prices():
    # Check the plays at the exact rational trial prices before flooring.
    scale = 10**9
    x, z = X//(K//scale), Z//(K//scale)
    assert (x, z) == (3605983433, 7398874713)
    low, high = [0], [914*scale//100]
    for _ in range(10):
        n = len(low)
        p, q = [], []
        for s in range(3*n):
            j, b = divmod(7*s, 3)
            l = (0,x,2*x-2*scale)[b] + 3*low[j%n]//7
            r = (0,x+1,2*(x+1)-2*scale)[b] + (3*high[j%n]+6)//7
            if b == 2:
                l = min(l, z + 3*low[(j-1)%n]//7)
                r = min(r, z+1 + (3*high[(j-1)%n]+6)//7)
            p.append(l)
            q.append(r)
        low, high = p, q
    for j, b, turn in one + three:
        if b != 2:
            assert not turn
        else:
            j %= len(low)
            if turn:
                assert 7*(z+1)+3*high[j-1] < 7*(2*x-2*scale)+3*low[j]
            else:
                assert 7*(2*(x+1)-2*scale)+3*high[j] < 7*z+3*low[j-1]

verify_prices()

def advance(paths, extra):
    # Number of cups tomorrow, first decision, price in tomorrow's units.
    rows = []
    for s, first, cost in paths:
        j, b = divmod(7*(s + extra), 3)
        rows.append((j, first, 7*(cost + (0,X,Y)[b])//3))
        if b == 2:
            rows.append((j-1, first, 7*(cost + Z)//3))
    bottom = min(x[2] for x in rows)
    return [(s,first,c-bottom) for s,first,c in rows if c-bottom < 10*K]

def label(paths):
    first = paths[0][1]
    return first if all(t[1] == first for t in paths) else None

def count():
    # A fixed 2 at the right, outside the 3003 windows.
    live = [[(4,2,7*Y//3), (3,5,7*Z//3)]]
    yes = 0
    peak = 1
    step = 7
    for i, blocked in enumerate(holes, 1):
        after = []
        for old in live:
            for t in range(3):
                if t == blocked:
                    continue
                paths = advance(old, step*t)
                if i == 3003 and label(paths) is None:
                    paths = advance(paths, 0)
                answer = label(paths)
                if answer is None:
                    after.append(paths)
                if answer == 5:
                    yes += 2**(3003-i)
        step *= 7
        live = after
        peak = max(peak,len(live))
    assert not live
    print(peak, len(str(yes)), yes % 10**12)
    assert yes % 2 == 1
    return yes

def little():
    from itertools import product
    hits = []
    for letters in product('01','01','01','02','02'):
        five_places = ''.join(letters)
        s = int(five_places + '1221000202', 3)
        a = 7*s//3
        paths = [(a,2,7*Y//3), (a-1,5,7*Z//3)]
        for _ in range(35):
            if label(paths):
                break
            paths = advance(paths, 0)
        assert label(paths)
        if label(paths) == 2:
            hits.append(five_places)
    print(*hits)

if __name__ == "__main__":
    little()
    count()
~~~

</details>
