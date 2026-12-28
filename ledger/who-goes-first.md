# Who Goes First?

[After You](after-you.md) · [The post office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/after-you.html) · [Where Was CF?](where-was-cf.md)

I should like to get to the end of the telegram before deciding who signs it.

[Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8154606617) can send any nine bytes by giving the porter an occasional afternoon off. Can I get him to stay? Can I even let him and the girl at the back change places **after everybody else has had a turn**?

Give me one pencil.

## Which pencil?

All the way round [Reed’s two circles](five-presses.md#what-hes-allowed) we keep the partners. First dance with the first neighbour, second with the other, third back again, fourth with the other. At each contact each surface keeps half its writing and takes half the other’s reversed. The pearl button is a surface.

All the blue gloves start blank. Red first couples in their usual order. A 1 gives that person a whole upright C before the dance.

~~~text
    First of each couple    0011 0011 0011 0011 0011
    Second                  0010 0110 0110 0110 0110
~~~

The second person of the second couple has given me her pencil. **Nobody**. The porter is **BDEG**.

* Give DE the button after dance I. Photograph DEG’s glove when she and DE let go after dance III.
* Line up thirty-eight red people for the words. Give each one touch, in order. Leave the porter and Nobody till the end. They both touch it too. **The last one signs.**
* After dance IV send the button back in time to DE with every mark on it.

The clerk gets a picture with two numbers on it. They give the amounts of upright and backwards C, in that order, rounded to fourteen decimal places.

### Why take anybody’s pencil?

With Fold’s writing, the forty red gloves come in four sorts of ten. Two people of one sort are interchangeable as far as the button can tell. So even without leaving the last two places open there are at most

~~~text
    40! / (10!)⁴      4,705,360,871,073,570,227,520
    nine bytes        4,722,366,482,869,645,213,696
~~~

different orders of marks and messages respectively. That’s with all forty touching once and the only choice being their order. The one pencil is the least change of writers that can do it under those conditions.

## The eight pigeonholes

Before any red person touches the button, write down what each glove has on it in **eighths**. If the two rows of starting digits are little necklaces, replace each digit with twice itself plus its two neighbours. Read these two new figures straight down for the first in the couple, upside down for the second.

Why? Dance I puts one copy of each digit on each of two hands, one way round or the other, in halves. Dance II brings in a neighbouring couple, in quarters. Dance III reunites the first partners. Each brings one neighbour along and the middle couple gives two copies. No writing crosses from blue into red in those three dances.

Put Nobody and the porter aside. Here is everybody else. Take each line from the left.

~~~text
     sort   eighths
       0      1 1      D  F  FG  BEG  BE  B  BF  BCDEF  BCDE
       1      1 3      CF  CFG  BG  BEF  BC  BDF  BCDF  BCDEG  BDEF
       2      3 1      CDF  CDFG  BDG  BEFG  BCF  BD  BCDFG  BCDEFG  BDE
       3      3 3      DFG  BDFG  BFG  BCFG  BCD  BCDG  BDEFG

       4      0 1      DF
       5      1 0      DEF
       6      2 3      CD
       7      3 2      C

    waiting   1 1      Nobody
    waiting   3 3      BDEG
~~~

Call the first four sorts ordinary. One pencil has given us four unusual hands.

## The writing comes back

For any line of people, multiply the first person’s pair of eighths by one, the next pair by two, the next by four and so on. Add down the two columns. Call these **totals**. Start afresh at one whenever I ask for the totals of just part of a line.

Let Z be the totals for all forty. Put D = 2⁴¹ − 1. A turn of a pair below means exchanging its two entries.

~~~text
    Button arriving at DE      turn Z / (4D)
    Photograph of DEG          turn Z / (32D)
~~~

DE halves what arrives. Then there are forty more halvings, and each of those people adds their own pair turned round, in sixteenths. So if the button arrives with T, it leaves with T / 2⁴¹ plus the turn of Z divided by 16 × 2³⁹. Set that equal to T. It has just the one solution above.

DE gets half of T turned round. Dance II halves it again on his hand. Dance III gives half of that to DEG, turning it back. There is no other path to her that early.

Wash the button for its return and the photograph is blank. Sending nine zero bytes leaves plenty on it.

![Nobody, the porter and DEG at Half Moon.](../press/half-moon-post-office.jpg)

## How to send

Number the bytes in base 256, **first byte worth units**. If you’re sending words, use UTF-8 and fill on the right with zero bytes. Count from zero everywhere.

1. The first 26 hands must be ordinary.
2. The next 12 include the four unusual ones. The **first** of the twelve must be ordinary too. Take the totals X, Y of these twelve alone. Keep 9,000 ≤ X + Y ≤ 24,000.
3. The final two belong to the signature.

Arrange a directory for the words alone.

* First choose the four counts of ordinary sorts in the twelve. They add to eight. Use dictionary order on these four counts.
* Within each choice arrange the first 26 in dictionary order of their sorts, using what’s left.
* For each of those arrangements use the **different pairs** X, Y, in increasing X and then increasing Y. If several orders give one pair, use the first string of twelve sorts in dictionary order that gives it.

Take the entry numbered by the bytes. Leave the rest of the directory after 2⁷² entries alone. These first 38 people can now go ahead.

Here’s **AFTER YOU**, with the break after 26.

~~~text
    11222020220213301100011121   335073430632

    CF CFG CDF CDFG BDG D BEFG F BCF BD FG BCDFG BG
    DFG BDFG BEG BEF BC BE B BF BDF BCDF BCDEG BCDEFG BDEF

    BFG BCFG DEF BCDEF C BCD DF BCDG BCDE CD BDEFG BDE
~~~

The porter first and Nobody last add 3 + 2 × 1 = 5 lots of 2³⁸ to **each** column. Put them the other way round for seven lots.

## Room enough?

Here’s the part I found awkward. The four new sorts mean different queues can give the very same totals. Counting arrangements of people would give me a splendid post office in which I couldn’t read the letters.

There are 164 choices of the four counts in the twelve. The 519,037,200 orders to try there leave 267,976,732 pairs, counted separately within each choice. Multiply each count of pairs by the number of orders of the first 26 for that choice and add.

~~~text
    room for words        4,807,536,803,832,648,263,950
    needed                4,722,366,482,869,645,213,696
~~~

That’s before the signature.

<details>
<summary>The whole count, to repeat</summary>

C++20. Write the output to a file called `tails.out`. The largest possible total for twelve is 3 × 4,095. Both totals are odd because the first hand is ordinary. So a square of side 6,144, with one bit per place, holds every possible pair.

~~~cpp
#include <algorithm>
#include <bit>
#include <cstdint>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    // The last two hands stand aside. Use 0 .. 3 for the four
    // ordinary marks, 4 .. 7 for DF, DEF, CD, C.
    const int x[] = {1,1,3,3,0,1,2,3};
    const int y[] = {1,3,1,3,1,0,3,2};
    const int stride = 6144;
    vector<uint64_t> seen(stride * stride / 64);
    for (int a = 0; a <= 8; ++a)
    for (int b = 0; b <= 8-a; ++b)
    for (int c = 0; c <= 8-a-b; ++c) {
        int d = 8-a-b-c;
        if (d > 7) continue;
        int bag[] = {a,b,c,d};
        vector<int> order;
        for (int j = 0; j < 4; ++j)
            order.insert(order.end(),bag[j],j);
        order.insert(order.end(),{4,5,6,7});
        fill(seen.begin(),seen.end(),0);
        do {
            if (order[0] >= 4) break;
            int X=0, Y=0;
            for (int i=11; i>=0; --i) {
                X = 2*X + x[order[i]];
                Y = 2*Y + y[order[i]];
            }
            if (X + Y < 9000 || X + Y > 24000) continue;
            // Both marks are odd. Index their halves, rounded down.
            int q = X/2 * stride + Y/2;
            seen[q/64] |= uint64_t(1) << (q%64);
        } while (next_permutation(order.begin(),order.end()));
        int count=0;
        for (auto w : seen) count+=popcount(w);
        cout << a << b << c << d << ' ' << count << '\n';
    }
}
~~~

The four digits on each line give the counts in the twelve. The number beside them is the number of pairs. This second part uses Python’s whole numbers. For the first 26 divide 26! by the factorials of the four counts there. For the twelve, eight of the twelve positions have ordinary hands, so the fraction of arrangements starting with one is 8/12.

~~~python
from math import factorial
entries = pairs = orders = bags = 0
for line in open("tails.out"):
    digits, width = line.split()
    bag = list(map(int, digits))
    front = factorial(26)
    tail = 8 * factorial(11)
    for n, available in zip(bag, [9, 9, 9, 7]):
        front //= factorial(available - n)
        tail //= factorial(n)
    bags += 1
    orders += tail
    pairs += int(width)
    entries += front * int(width)
print(bags, orders, pairs, entries)
assert entries >= 2**72
~~~

The [little office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/after-you.html) makes the same tally another way. It makes two lots of six and combines them, giving the second six 64 times the weight. It carries the 164 sizes and only builds the map of pairs for the count it needs.

</details>

## How to read

Turn the photograph over. Multiply by 32D and round each line to the nearest whole number. This gives Z exactly. The rounding of the photograph costs less than 0.352 of a unit here.

### The name

Leave just the first three places after the point on each printed line. Add them as whole numbers.

* **Below 62** Nobody signed.
* **62 and up** the porter signed.

Through the first 26 hands, each column totals less than 3 × 2²⁶. Divide the sum of both full totals by 2²⁶. With Nobody last it’s less than 10 × 4,096 + 24,000 + 6. With the porter last it’s at least 14 × 4,096 + 9,000. Divide again by 32D / 2²⁶ to get the sum of the marks.

One is below .062 and the other above .063, with more than enough room for the rounding at fourteen places. Cutting off the two fractions of a thousandth can lower their sum by less than two whole thousandths. Hence the rule.

### The words, without reading the name

The difference of the two columns is already right. In their sum, the two signatures differ by 2⁴⁰. Put L = 9,000 × 2²⁶. Here the remainder is always taken from zero up.

~~~text
    S = L + remainder of (Z₁ + Z₂ − 10 × 2³⁸ − L) on division by 2⁴⁰
    A = (S + Z₁ − Z₂) / 2
    B = (S + Z₂ − Z₁) / 2
~~~

The sum for the first 38 is at least L and less than L + 15,006 × 2²⁶. That interval is shorter than 2⁴⁰. This gives **exactly the first 38 totals**, A and B. Either signature gives you the very same slip.

In the first 26 people each column is made up of ones and threes. Change them to zeros and ones. If the resulting binary column is p, the old total through 26 was

~~~text
    2²⁶ − 1 + 2p.
~~~

The twelve add an **odd** multiple of 2²⁶ in each column. So the low 26 bits of (A + 1) / 2 give one p, and likewise for B. Pair up the bits from the units end to recover the 26 sorts. Subtract their old totals from A, B and divide the leftovers by 2²⁶ for X, Y.

Look it up in the directory. For **AFTER YOU** either photograph gives

~~~text
    A, B                        741318121143   503816052741
    ordinary counts in twelve   2 0 1 5
    X, Y                        11045   7505

    earlier groups              1,572,486,007,691,417,111,150
    place of first 26           1,260,941,831,119
    pairs in this group         955,536
    place of this pair          764,771
~~~

Multiply the place of the first 26 by the number of pairs. Add the earlier groups and the place of this pair. The result, 1,573,690,883,004,958,000,705, gives nine successive remainders on division by 256.

~~~text
    65  70  84  69  82  32  89  79  85
     A   F   T   E   R       Y   O   U
~~~

Check that the counts and the pair are in the directory, that the number fits the nine boxes and that you get exactly the slip or the rounded photograph back. The clerk checks all three.

## At the counter

I went back through Fold’s two examples with the old writing and the old queues. Both prints came out, including *WAIT* on the porter’s afternoon off.

With the new writing I checked all 164 sizes against the other way of counting. I tried 1,094 messages including each of the 72 single bits, both ends of the range, group edges, words and scattered choices. I sent every one both ways. I also went through all four dances with exact fractions for each of those 2,188 telegrams and checked every red glove on the way in and both figures on DEG’s photograph. The count and the reading argument above cover the rest.

What did the person in thirty-eighth place see?

[The clerk goes down the line.](where-was-cf.md)
