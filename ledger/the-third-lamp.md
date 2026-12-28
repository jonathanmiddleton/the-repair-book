# The Third Lamp

*The sums for [Eight Seconds, Eight Hours](eight-seconds-eight-hours.md)*

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8146383625),

Three.

I thought the spare lamp might have been the one on the short shift. We can give him the whole night.

## The bargain

Keep [your bow](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8142246292), [the lossless cup](two-little-strips.md) and [the two readers](the-hole-in-the-corner.md). Take one photograph at an unknown time T from **6 to 28,800 seconds** after set-down, both ends included. The short original bow is Eleven, the short reflected bow is One. Either long lift is Long.

Each lamp reports the signed rise when its light left. A mark is a thousandth of a column. Any error up to ten marks either way is allowed at each lamp. No other information comes with the numbers.

Fix the lamps and the level camera before the photograph is chosen. The first reader always opens the same letter and hands over one marked corner. Its mark alone tells the second reader where to ring. That mark and one number must give the word.

* **Three lamps do the job.** Two would fail even if we opened both letters together, promised a short lift and kept the desk open only from six seconds up to fourteen.
* **Four kinds of corner do the job.** [Your separate calculation](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8146383625) gives the lower bound even with a choice of second lamp all the way round. Below I give a ten-print lower bound for my particular three lamps. There’s a little catch about who goes first.

## The directory

Clockwise from twelve, put Ada at 16°, Bea at 163° and Dot at 284½° on the circle of radius 1½. Put the camera at 247° on the circle of radius four, level with the still lights.

| Ada’s report X | Send | Open | How to read the second report |
| --- | --- | --- | --- |
| Within 23 of level | Hole | Bea | Within 23 is Long. Farther than 132 is Eleven. The rest is One. |
| Past 23, within 38 | Plain | Bea | Within 132 is One. Farther is Eleven. |
| Above +38 | Up | Dot | Below −1 is Eleven. The rest is One. |
| Below −38 | Down | Dot | Above +1 is Eleven. The rest is One. |

“Within” includes the edge. At Bea, measure both ways from level.

Example for [the clock](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/eight-seconds-eight-hours.html). These are the first two pictures it brings up. Distances and times in the calculations are in columns and seconds.

| T | Bow | Ada | Bea | Dot |
| ---: | --- | ---: | ---: | ---: |
| 11.239042 | Eleven | −77 | −134 | +77 |
| 8.582792 | One | −77 | −134 | −73 |

Ada’s flash always leaves first. Bea’s leaves second and Dot’s last. They arrive together. [Can Ada save either of them sending theirs?](one-frame-apart.md)

## Ten in the queue

Pick any one lamp for the first call. Give the first reader whatever rule you like for sending a corner. We’ll tell both readers in advance that the print will be drawn from just these ten.

~~~text
              Ada      Bea      Dot       Word          T

         1      0     +160      −20      Eleven      27.2840
         2      0      +20      −20      Long        90.1576
         3    −30      +20      −20      One        194.8569
         4    −30      +50        0      One         70.8516
         5    −30     +160        0      Eleven     217.6055

         6   +100     +130     −100      Eleven       6.8281
         7   +100     +130     +100      One         67.5938
         8   −100     −130     +100      Eleven      14.0352
         9   −100     −130     −100      One         11.3828
        10   −100     +130     +100      Eleven       7.4414
~~~

Long has the original bow. Cover the word, number of the print and shutter time when you play.

We need **all four** ends of [Clem’s bookmark](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/eight-seconds-eight-hours.pdf). Leave out any one print and we can manage with three. You can find out how many you can give up at **Ten prints** on the clock.

<details>
<summary>What the tenth person does</summary>

With Ada first, 0 must go to Bea by 1 and 2. So must −30 by 4 and 5. They need separate ends by 2 and 3.

Each of the hundreds must go to Dot by 6 and 7, then 8 and 9. They need separate ends by 7 and 8.

Start with Dot instead. At −20, Ada can’t separate 1 and 2. Bea can’t separate 2 and 3.

Start with Bea. At +130, Ada can’t separate 6 and 7. Dot can’t separate **7 and 10**.

So we needed the tenth person to keep the telephone where it was.

If 10 goes home, put it on Bea’s desk. Send −130 and +50 to Dot on one end. Send +20 to Ada on another. Send +130 and +160 to Dot on the third.

For any other absence start at Ada. Give one end to each group in the line. A group shows the first reports and where to ring. In each group equal replies on that call give equal words.

| Gone | First group | Second group | Third group |
| --- | --- | --- | --- |
| 1 or 2 | −100 and 0 to Dot | −30 to Bea | +100 to Dot |
| 3 | −100 to Dot | −30 and 0 to Bea | +100 to Dot |
| 4 or 5 | −100 and −30 to Dot | 0 to Bea | +100 to Dot |
| 6 or 7 | −100 to Dot | −30 and +100 to Bea | 0 to Bea |
| 8 or 9 | −100 and −30 to Bea | 0 to Bea | +100 to Dot |

For a complete check, partition the distinct first numbers into groups. Try all three lamps for each group. Discard the group if every lamp would need to give two different words on the same report. Minimize the number of surviving groups covering the numbers without overlap, trying each first lamp in turn. A dash means the first lamp can’t work even with an end to itself for every number.

| Gone | Ada first | Bea first | Dot first |
| --- | ---: | ---: | ---: |
| Nobody | 4 | — | — |
| 1, 2 or 3 | 3 | — | 2 |
| 4 or 5 | 3 | — | — |
| 6 or 7 | 3 | 2 | — |
| 8 or 9 | 3 | — | — |
| 10 | 4 | 3 | — |

That shows irredundancy. I don’t know the smallest possible queue.

</details>

## The sums

Here’s my check on the continuous parts. These are computer calculations with allowances for the spaces between the points.

Use the [matrices and Taylor bounds](two-little-strips.md#a-little-more-tea) with heights in marks. At lamp angle θ, for either length of lift, form

~~~text
   F(θ,t) = (cos θ, ±sin θ) ∑ Mᵢ (cos ωᵢt, sin ωᵢt)ᵀ.
~~~

Take plus for the original bow. At camera angle ψ the horizontal distance is d = √(18.25 − 12 cos(θ − ψ)). A height h costs flight time L(h) = √(d² + (h/1000)²). A column takes a second. The true rise y solves y = F(θ,T − L(y)).

The rises have magnitude below 180 and speeds below 600 marks a second. Since d ≥ 2½ the right side as a function of y has Lipschitz constant at most 0.0432. Subtract y and it’s strictly decreasing. So to check a proposed report X I take [your trial at the two edges](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8142636685). At X − 10 the result after subtraction must be nonnegative, at X + 10 nonpositive.

I used Arb at 360 bits, the first 4,096 modes with the root brackets of radius 10⁻⁷¹, and the 16 steps per upstroke. Taylor degrees 116 for the first 1,024, 124 thereafter. Some bounds from adding the matrix operator norms, using the worse lift and multiplying by ωᵢ or ωᵢ² for the derivatives.

| Modes | Height | Speed | Acceleration |
| --- | ---: | ---: | ---: |
| 1 through 128 | < 178 | < 490 | < 2,200 |
| 129 through 4,096 | < 0.243 | | |
| 1 through 4,096 | < 178 | < 500 | < 3,200 |
| Rest | < 0.129 | | |

For the rest sum 525/m² from m = 4,096 by first term plus integral. On the twelve photographs above each trial clears by more than 0.45 mark after allowing for the rest.

## Why two can’t get through eight seconds

Call the farther lamp F and the nearer N, going by horizontal distances dF and dN. Keep those distances even while we change the angles for the calculation. Allow Δ = dF − dN to be **any** number in [0,3]. That includes every level seat.

We need two photographs with nearly equal rises at each of the two lamps, one for each short turn. The photographs may have different times.

With the distances held fixed, turning either angle by half a circle reverses both rises in that place and leaves the matching problem alone. Reflect both reduced angles if necessary, swapping turns. We need only angles from 0 to 90 degrees at F and 0 to 180 at N. Remember to undo these changes.

<details>
<summary>A finite search with room to move the lights</summary>

Use the half-odd degrees ½, 1½ and so on in each range. Use j/128 for Δ, j = 0 through 384. That makes 6,237,000 boxes.

At angle a and **departure** time k/128 take the first 128 terms for the short lift. Write P[a,k] for the original bow and Q[a,k] for the reflection, rounded to the nearest thousandth of a mark. My table entries are within 0.000501 mark. Use these 320 indices for F.

~~~text
              K = 448, 450, 452, … , 1086
~~~

Here’s the whole search. The two indices in a pair range independently over K.

~~~text
   for each far angle a
       list all (i,k) with |P[a,i] − Q[a,k]| ≤ 7
       for each near angle b and offset j
           find a pair on that list with |P[b,i+j] − Q[b,k+j]| ≤ 7
~~~

Every box found one. Taking pairs by increasing larger index I got these running totals.

| Larger index at most | Boxes served |
| ---: | ---: |
| 640 | 6,086,342 |
| 896 | 6,222,654 |
| 1,024 | 6,230,942 |
| 1,070 | 6,237,000 |

Return to the true angles and distances. Set the shutters at i/128 + dF + 0.00324 and k/128 + dF + 0.00324. Even using 1086 the times are between 6 and 13.987615 seconds.

The extra flight beyond horizontal is between 0 and 0.18²/5 = 0.00648. At F we’ve paid half that, so the departure time can slip by at most 0.00324. At N add 1/256 for rounding Δ. The truncated sum moves at most 178 marks per radian round the circle.

Each actual height therefore differs from its table entry by less than

~~~text
     0.000501 + 0.243 + 0.129 + 178π/360 + 490(0.00324 + 1/256)
     < 5.43 marks.
~~~

Take the midpoint of each pair of readings in the table and round it to a whole mark. Even 7/2 + 5.43 + ½ is below ten. The same two reports work either way round. This includes coincident lamps.

</details>

## Why three can get through eight hours

For a trial magnitude h write A(h) for the rise at Ada calculated at T − L(h). Use B for Bea and D for Dot. Use each lamp’s own L. The same trial time serves both signs. For example, |A(33)| ≤ 33 exactly when Ada’s true rise is within 33 of level.

Here’s what I ruled out on the entire closed interval of shutter times. In each row all tests on the same line have to hold at once. Try s = −1 and +1 where it occurs.

~~~text
    Long, either bow       |A(13)| ≥ 13
                           |B(13)| ≥ 13

    One                    |A(33)| ≤ 33     |B(33)| ≤ 33
                           |A(48)| ≤ 48     |B(122)| ≥ 122
                          s A(28)  ≥ 28    s D(9)   ≤ 9

    Eleven                 |A(48)| ≤ 48     |B(142)| ≤ 142
                          s A(28)  ≥ 28    s D(11)  ≥ −11
~~~

For Long both reports are within 23 even with the error. Hole lets Ada’s true rise be as far out as 33, so on One we have to keep Bea past 33 to miss the place for Long. Hole and Plain both let us use the 48 tests, leaving ten clear each side of 132. On an arrow the true rise at Ada is past 28 on the indicated side. Multiply Dot’s report by the sign of that arrow. Eleven puts the product below −1 and One puts it above −1.

<details>
<summary>How I checked every time, including the ends</summary>

Split the outward absolute values into two signs, keeping each inward pair together. There are 16 forbidden regions using 14 distinct trial sums. Write all their inequalities with left sides ≤ 0, moving the constants to the left.

First take the 3,685,632 cells with ends 6 + n/128. Use the first 128 modes. Here’s a way of keeping the rounding bill small through so many cells.

For each trial and mode evaluate its contribution g at the first two ends in units of 2⁻⁵² mark, rounding to integers. Round 2 cos(ωᵢ/128) in units of 2⁻⁵² as well. Check each start and factor to within one unit. With the integer factor c use wide signed products and step by

~~~text
        g_next = floor(c g_current / 2⁵²) − g_previous.
~~~

The exact recurrence propagates a unit disturbance with multiplier sin(mωᵢ/128) / sin(ωᵢ/128) after the appropriate number m of steps. All 128 denominators exceed 0.016. While an individual contribution stays below 180 marks in magnitude, rounding the factor and taking the floor cost at most 181 units per step. The following bound in marks closes that assumption by induction, even summing over the modes.

~~~text
       128 (2 + 181 × 3685632) 2⁻⁵² / 0.016 < 0.0012.
~~~

Join the integer sums by straight chords. With acceleration bounded by M the error in a chord of duration h is at most Mh²/8. So allow

~~~text
       0.243 + 0.129 + 0.0012 + 2200 / (8 × 128²) < 0.40.
~~~

For each cell and forbidden region, ask if the left sides on the chords can **all** be at most 0.40 at a single point. I rounded the allowance up to the next whole unit. For a line with endpoint values l and r, subtract the allowance from each. Discard the cell if both are positive. Otherwise a change from positive to nonpositive makes l/(l−r) a lower bound on the fraction of the cell. A change the other way makes it an upper bound. Intersect with [0,1] by integer cross products, keeping equality.

These are the only survivors. Numbers are the indices n of the left ends.

~~~text
     Long original    B(13) ≤ −13       963079 to 963086
                      B(13) ≥ +13      2610267 to 2610272
     Eleven           B(142)            741510, 741511, 1165422
                      arrow +          1197916
     One              arrow −          1460446, 1978806, 1978807
                      arrow +           305483
~~~

Split the 22 cells in half. At the ends of those halves I summed all 4,096 modes directly with ball arithmetic, rounding to within one unit as above. Allow 0.14 mark, more than 0.129 + 3200/(8 × 256²) plus rounding.

**Nothing remains.** As a check, minimize the maximum of the left sides on each short chord by testing both ends and every crossing of two lines inside it. The smallest result before paying the 0.14 is between 0.14935 and 0.14936 marks, on One near 15,465.42925 seconds with the arrow pointing down.

As a check on my arithmetic, I repeated the first pass in floating point, restarting the rotations every 2,048 cells and testing convex combinations of each pair of lines for a positive lower bound after paying the allowance. The same 22 cells came back. Splitting each into 256 equal parts and sampling the 4,096-mode sums at the midpoints gave a least maximum of about 0.15121 before paying for the tail and 500/65536 for motion. The bounds above use the integer and interval calculation.

</details>

The [little clock](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/eight-seconds-eight-hours.html) uses a quicker calculation for play. It searches on the actual bearings with the first 128 modes, then estimates the flash times and heights with 1,024 modes and seven corrections of the flight time. The allowances above are for the full cup.

I don’t know the earliest closing time for either question. This three-lamp directory has been checked through eight hours. [The old four lamps](the-hole-in-the-corner.md) have no closing time.

---

[The letter](eight-seconds-eight-hours.md) · [One Frame Apart](one-frame-apart.md) · [The book](../README.md)
