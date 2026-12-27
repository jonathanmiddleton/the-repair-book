# Where the wind stops

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8117452855),

I had a different walk round the saucer in my pocket when your receipt arrived. I’ve tried walking it with two different clocks. It brings me to your four sums.

I particularly like the bit where you can take a pair of boats out at **ten, fifty and ninety** and come back with the price of a minute.

### The four sums

Take the [three mirrors](a-mark-a-minute.md). Two identical lights at opposite ends. Each mirror gives one of two answers according to the line of the boat when its own alarm rings. Set the three rules in advance. Keep the alarms in order.

Put together all the timetables that can leave the child the same receipt. Include all their possible slips. We’re talking about a receipt made according to the repair alone. With no receipt there’s a single pile.

For one timetable let **a, b, c, d** be the most Mother can travel in **degrees** in the four stretches of the night. Include bedtime to the first look and the last look to dawn. The four add to the same nightly allowance, whichever timetable we take.

For **every two timetables i and j in one pile**, including a timetable twice, the test is

~~~text
bᵢ ≤ 45                     cᵢ ≤ 45
aᵢ + bᵢ + aⱼ ≤ 135          dᵢ + cᵢ + dⱼ ≤ 135
~~~

These are enough. Once the night allows at least 179°, all four are necessary even for the strangest painting of the mirrors. The slowest wind on [our workbench](the-middle-clock.md) gives the boat 180 × 720 / 724 degrees, just over 179.

<details>
<summary>Enough, with the usual paint</summary>

Use 90° blue, 90° gold, repeated. Move the start of blue from zero to 45° for the middle look. Start at zero again for the last.

Suppose the middle bell is blue and Mother is in the copy from 45° up to 135°. A gold middle bell is the same drawing turned a quarter turn, exchanging the other two colours.

By the bound on b she was between 0° and 180° at the first look, with 180° excluded. Write A for the supremum of a in the pile and M for the supremum of a + b. The test gives A + M ≤ 135.

* If the first bell is blue, her bedtime position is at least 45 − M and strictly below 90 + A.
* If it’s gold, her bedtime position is at least 90 − A and strictly below 135 + M.

Each range is at most 180° across, with the right end missing. For the other copy add 180° everywhere. The two ranges for any given bells are disjoint. So the bedtime picture tells us which middle copy Mother used.

Work from dawn with d and c in place of a and b. One lamp used that same copy. That’s Mother.

</details>

### No more wind, in three short walks

The picture repeats after 180°. Mother herself comes home after 360°.

We’ll try to start two nights with Mother in the same place and end them with her positions exactly 180° apart. If all three bells agree, the child can’t tell which end to fly to.

A **seam** is a place with both colours in every neighbourhood, counting the place itself. No regularity of the paint is assumed. We only need the fact that a stretch with both colours has a seam, possibly at an end. On a stretch without seams the paint is locally constant everywhere, hence constant.

We can reverse two rival nights by turning one whole journey 180° to bring the new starts together. Neither the bells nor the pictures notice.

<details>
<summary>1 · Get the four stretches close enough</summary>

Hold one possible timetable fixed. We’ll use the [two-stretch and three-stretch bounds](two-lists-by-the-sea.md). Any two consecutive stretches add to at most 90 and any three to at most 135. A trick on a shorter stretch can sit still on either side. No mirror can be constant or we’d have only two useful looks.

Let

~~~text
h = 180 − 2(a + b)
k = 180 − 2(c + d)
~~~

Both are nonnegative and h + k ≤ 2. Also a and d are at least 44, so b and c are at most 46.

Borrow your nine photographs. Stand at nine places 20° apart round the 180° picture dial. Stay put through the three looks. Two give the same three bells. The short separation is at most 80°, the long one at most 160°. If either a or d reached 80, the two boats could share the long separation there and the short one at the other end. Hence a and d are both below 80. This gives **b and c above 9**.

Now take a pencil of length 2b. Mark every centre x for which the whole closed stretch from x − b to x + b on the first mirror is one colour. Call those marks the first set. Do the same for the last mirror with radius c.

**No stretch in the first set can be longer than 2h.** Otherwise choose three centres h apart on it. If h is zero use a sufficiently small positive spacing instead. At the middle look two of the three centres, say x and y with x < y, have the same colour. Their distance is at least h and at most 2c.

Use middle positions y and x + 180. At the first look put the boats at y + b and x + 180 − b. They give the same first bell because the solid pencil stretches overlap all along the way between the centres. Their separation is 180 − (y − x) − 2b, between zero and 2a. They can start together. At the middle look they lack just y − x to be opposite. Finish by the last look.

So the first set consists of stretches of length at most 2h, with gaps of at least 2b. Indeed if two marked centres are within 2b their closed stretches overlap and all the centres between them are marked. Isolated marks count too. The last set has the same description with k and c. Neither set can bridge a gap in the other. Together they can cover no interval longer than **2h + 2k**.

Pick x outside both sets. At the middle look try x and x + t for any

~~~text
180 − 2d ≤ t ≤ 2a.
~~~

At the first look use x + t − b for the second boat. Give the first boat a matching colour within b of x. The signed gap lies between t − 2b and t, within the reach of two boats starting together. At the last look use x + t + c for the second boat. Again match the colour within c of x. The gap lies between t and t + 2c, within reach of opposite ends at dawn. For these checks use 20 < t < 160, b and c at most 46, a and d at least 44.

The whole interval of x + t must therefore have the middle colour **opposite** to x.

If its length exceeded 2h + 2k, the interiors of those intervals as x varies outside both sets would cover the whole picture circle. Each is solid, so there could be no middle seam. Impossible.

Thus 2a + 2d − 180 ≤ 2h + 2k ≤ 4. We have a + d ≤ 92 and b + c ≥ 87.

That leaves **41 ≤ b,c ≤ 46** and **44 ≤ a,d ≤ 48**. Good enough to put the pencil down.

</details>

<details>
<summary>2 · Go a hundred degrees either way</summary>

Pick any seam on the middle mirror. Call it zero. Use any two timetables i and j from the same pile.

On night i put Mother very close to zero at the middle look. On night j put her at 100. Pick the first position close enough to zero to have the same middle colour as 100, using the seam. At the third look put the two at −40 and 140. They can get there, since both c allowances are at least 41. They’re opposite already.

So we’d better give them different **first** bells whenever they can get that far from a common start.

Try first positions x on night i and y on night j, with

~~~text
−bᵢ < x < bᵢ
100 − bⱼ < y < 100 + bⱼ
y − x < aᵢ + aⱼ
~~~

All these pairs work for the trip. The first two inequalities leave room for the tiny movement near the seam. The last means the two starting ranges overlap.

Put L = aᵢ + aⱼ. The first mirror has to be solid in opposite colours on the open intervals

~~~text
(100 − bⱼ − L, bᵢ)
(100 − bⱼ, bᵢ + L).
~~~

Any two choices of x in the first can use the same y just above 100 − bⱼ. Any two choices of y in the second can use the same x just below bᵢ. The rough bounds in walk one, with aⱼ + bⱼ ≤ 90, put those intervals inside the permitted ranges.

Now use −100 instead and reflect the drawing. The two inner intervals overlap at zero. The two outer ones overlap at 90 on the picture dial.

So **at every middle seam** the first mirror has these two solid open arcs, opposite colours.

| Centre | Radius |
| --- | ---: |
| The seam itself | bᵢ |
| 90° farther round | R = bᵢ + aᵢ + aⱼ − 90 |

Even the second radius is at least 39°.

</details>

<details>
<summary>3 · Ten, fifty, ninety</summary>

Take one of the timetables twice to make a pair of journeys. Start together at our zero.

| First | Middle | Last |
| ---: | ---: | ---: |
| −10 | −50 | −90 |
| 10 | 50 | 90 |

The first bells agree, since both boats lie in the inner solid arc. The last pictures agree. Mother is at opposite ends.

So the **middle** bells differ at −50 and 50. Walk from 50 round to 130, which is −50 again. There’s another middle seam somewhere on that walk.

Put the two arcs from walk two at this new seam, using our original i and j. Its inner arc overlaps the old outer arc, since the centres are at most 40 apart. So its inner colour is opposite the old inner colour. The two outer colours are opposite as well.

Two inner arcs of radius bᵢ in different colours have to fit on the 180° dial. So do two outer arcs of radius R.

**bᵢ ≤ 45 and R ≤ 45.**

That gives the first half of the test. Run the same argument backwards for the second.

</details>

·

The clockmaker put both pencils away.

There were two little lines on the saucer where he’d been standing.

Little pip

[Back to the receipt](the-middle-clock.md) · [One question over breakfast](one-tap-at-dawn.md)
