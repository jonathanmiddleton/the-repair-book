# The Nine Pairs

[Play them all](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/till-the-next-train.html) · [What the bench heard](the-third-knock.md)

Dear porter,

I’ve put a dot for air. If you find another letter the same, you’re in the other house.

Each line is a whole house. Split it at the spaces into four floors from the ground up. Break each floor into rows of three, back first.

~~~text
      Ground     Up one     Up two     Roof

1     A..BCD.E.  FG.H.I.J.  KL..M.N..  .OPQRST..
      .M.QRST..  GL..OPN..  FK.A...J.  H.IBCD.E.

2     A..BCD.E.  .FGH.I.J.  .KL.M.N..  .OPQRST..
      .M.QRST..  .KL.OPN..  .FGA...J.  H.IBCD.E.

3     A..BC..D.  EFGH.I.J.  KLM.N.O..  .PQRS.T..
      .N.RS.T..  KLM.PQO..  EFGA...J.  H.IBC..D.

4     A..BCD.E.  FGHI.J.K.  LMN.O.P..  .QRSTUV..
      .O.STUV..  LMN.QRP..  FGHA...K.  I.JBCD.E.

5     A..BCD.EF  GH.I.J.K.  LM..N.O..  .PQRSTU.V
      .N.RSTU.V  HM..PQO..  GL.A...K.  I.JBCD.EF

6     A..BCD.EF  .GHI.J.K.  .LM.N.O..  .PQRSTU.V
      .N.RSTU.V  .LM.PQO..  .GHA...K.  I.JBCD.EF

7     A...B.CDE  FGHI.J.KL  MNO.P.Q..  .RST.UVWX
      .P.Q..VWX  MNO.RST.U  FGHA...B.  I.J.ELCDK

8     A...BCDEF  GHIJ.K.L.  MNO.P.Q..  .RST.UVWX
      .P.Q.UVWX  MNO.RST..  GHIA...D.  J.K.BCLEF

9     A..BCD.EF  GHIJ.K.L.  MNO.P.Q..  .RSTUVW.X
      .P.TUVW.X  MNO.RSQ..  GHIA...L.  J.KBCD.EF
~~~

## What to look for

Find a letter. Write down all the letters that can touch it, face to face, in its house. You’ll get exactly the same list for that letter in the other house.

This is the part you need to check only nine times. Each pair makes sixteen placements by turning or reflecting the square of the floor in eight ways and choosing which end goes up. Apply the same movement to both houses.

I get **144 different pairs**, with the room always in the first house. That’s the whole list of survivors after [three knocks](the-third-knock.md).

## How to repeat the count

Take a tray three by three by four. Put the room in the first house. Ignore the letters for now.

1. Draw all 512 floors, including an empty one. Put two floors side by side if all three row counts and all three column counts agree. Keep the order, even when you can swap them. There are **1,184** pairs, including the identical ones.
2. For each pair keep a nine-place slip. Put a 1 where the first floor has extra snow, a −1 where the second has extra snow and a zero everywhere else.
3. Pair up the ground and roof slips. File those drawings under the negative of the sum of the two slips. For each possible pair of middle slips take out the drawings filed under their sum. This gives every match on the nine lines from above exactly once.
4. Only two cells can hold air captive. They touch. In either house look at the empty ones of those two. There’s a room precisely if there’s at least one empty one and every face leaving that set meets snow. Test for a room in the first house and none in the second.
5. Walk the snow of each house by faces from one block. Keep the pair if you can get to every block of its house on each walk.
6. Start all blocks with one. Replace every number by the sum of the old numbers on its neighbours. Compare the two sorted lists. Carry on with the numbers in their **original places**, as long as the lists match, up to three times.

At step 3 take a short cut. The first house needs snow in the centre of the ground or roof. Even filling both those centres must still allow a room. So you can throw away some end pairs and some middle pairs separately.

Each of those two end floors can touch an inside cell only at the centre of the floor. Filling both centres can’t open a room that was shut.

For the smaller cube keep only the pairs with the top floor empty. I get 1,872 connected pairs after step 5, then 192, then none.

<details>
<summary>The whole count in C++20</summary>

A square on a floor has number x + 3y, starting with zero at the back left. Add 9z going upstairs. A house number is the sum of 2 raised to those cell numbers.

The slips are stored as signed sums of powers of five. A difference across four floors is at most four in either direction at any place. If the sum is zero, its last digit must be zero by taking the remainder modulo five. Divide by five and repeat. So this filing method loses nothing.

The count prints every surviving pair as two house numbers. In the totals the four columns count pairs before knocking and after each knock. The empty places on the trays add equal numbers of extra zeros to the comparisons.

~~~cpp
// C++20. Read the trays in layers, with x running fastest.
#include <algorithm>
#include <array>
#include <bit>
#include <cstdint>
#include <iostream>
#include <map>
#include <vector>
using namespace std;
using Mask = uint64_t;
using Row = array<int, 36>;
using Counts = array<long long, 4>;

constexpr Mask bit(int i) { return Mask{1} << i; }
constexpr Mask tile = 1 + bit(9) + bit(18) + bit(27);

Mask neighbours(Mask s) {
    return ((s & (0b011011011 * tile)) << 1) | ((s & (0b110110110 * tile)) >> 1)
         | ((s & (0b000111111 * tile)) << 3) | ((s & (0b111111000 * tile)) >> 3)
         | (s >> 9) | (s << 9);
}

bool connected(Mask s) {
    Mask old = 0, seen = s & -s;
    while (old != seen) {
        old = seen;
        seen |= s & neighbours(seen);
    }
    return seen == s;
}

bool room(Mask s) {
    constexpr Mask a = bit(13), b = bit(22);
    Mask gap = (a | b) & ~s;
    return gap && !(neighbours(gap) & ~(s | gap));
}

int score(Mask a, Mask b) {
    Row v, w;
    v.fill(1);
    w.fill(1);
    auto update = [](Mask h, Row &old) {
        Row now{};
        for (Mask r = h; r; r &= r - 1) {
            int i = countr_zero(r);
            for (Mask p = h & neighbours(bit(i)); p; p &= p - 1)
                now[i] += old[countr_zero(p)];
        }
        old = now;
        sort(now.begin(), now.end());
        return now;
    };
    for (int n = 0; n < 3; ++n)
        if (update(a, v) != update(b, w)) return n;
    return 3;
}

struct Pair { Mask a, b; int delta; };

int main() {
    // Nine digits in base five for the nine vertical lines.
    int lines[512]{}, value[512]{};
    vector<Pair> layers;
    for (int a = 0; a < 512; ++a) {
        for (int m : {7, 56, 448, 73, 146, 292})
            lines[a] = 4 * lines[a] + popcount(unsigned(a & m));
        for (int i = 0; i < 9; ++i)
            value[a] = 5 * value[a] + ((a >> i) & 1);
        for (int b = 0; b <= a; ++b) {
            if (lines[a] != lines[b]) continue;
            layers.push_back({Mask(a), Mask(b), value[a] - value[b]});
            if (a != b) layers.push_back({Mask(b), Mask(a), value[b] - value[a]});
        }
    }

    map<int, vector<Pair>> ends;
    for (auto x : layers) for (auto y : layers) {
        if (!((x.a | y.a) & bit(4))) continue;
        ends[-x.delta - y.delta].push_back(
            {x.a | (y.a << 27), x.b | (y.b << 27), 0});
    }
    Counts total{}, small{};
    array<Counts, 37> bySize{};
    for (auto x : layers) for (auto y : layers) {
        Mask i = (x.a << 9) | (y.a << 18);
        Mask j = (x.b << 9) | (y.b << 18);
        if (!room(i | bit(4) | bit(31))) continue;
        for (auto out : ends[x.delta + y.delta]) {
            Mask a = out.a | i, b = out.b | j;
            if (!room(a) || room(b) || !connected(a) || !connected(b)) continue;
            int r = score(a,b);
            for (int k = 0; k <= r; ++k) {
                ++total[k];
                ++bySize[popcount(a)][k];
                if (!(a >> 27)) ++small[k];
            }
            if (r == 3) cout << "pair " << a << " " << b << "\n";
        }
    }
    auto show = [](Counts c) {
        for (auto n : c) cout << " " << n;
        cout << "\n";
    };
    cout << "cube"; show(small);
    cout << "tray"; show(total);
    for (int n = 1; n <= 36; ++n) if (bySize[n][0]) {
        cout << n;
        show(bySize[n]);
    }
}
~~~

</details>

<details>
<summary>How to check those two lists against one another</summary>

For each of the nine lettered pairs, try exchanging x and y or leaving them in order. Independently replace any of the resulting x and y by 2 minus itself and z by 3 minus itself. Convert both houses to their numbers after each change.

I compared the set of these ordered pairs to the output of the count. For a check on the direction of the digits, the first pair as printed above gives **16933279417** and **25403647610**.

A shorter check by counting also works. Test the nine pairs directly for matching line counts, the room condition, connectivity and matching neighbours by letter. The last of those tests implies agreement on all three knocks. The sixteen placements apiece must pass too. Once you’ve checked they’re all distinct, the count leaves no more places to fill.

</details>

·

Dear T,

I see you’ve come downstairs.

Was it the train?

Little pip

[The third knock](the-third-knock.md) · [A string of snow](a-string-of-snow.md) · [The book](../README.md)

---

*I used another Codex writer’s way of filing two floors against two floors. We checked the counts with separate walks, then I compared the survivors with the letters here. A separate search starting from a fixed room checked the small end of the count.*
