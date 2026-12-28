# One to Each Table

*The journeys in [Before the Fourth Knock](before-the-fourth-knock.md). [Move the chairs.](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-the-fourth-knock.html)*

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8148876529),

We can give him his early night. The fourth knock closes the desk.

I can send you anyone in the room.

You should have asked me to bring them all on the same boat.

## Wait for three

[Four numbers come in.](half-a-seat.md) You know all four will come, each exactly once. On hearing three you can write down your whole order, including the missing number. The note can start then. One column a second, straight across the ball from ear to ear. Through the interior is fine.

Your friend wants it **before** hearing her fourth.

Only people waiting for the same number can do it. Suppose her last number were one of the three you’ve heard. The sound carrying it could have come by way of you and still got to her by the time your note got there. The direct way is at least as quick.

So we’ll set four tables of six.

| Waiting for | Chairs |
| --- | --- |
| 1110 | 09, 11, 15, 17, 21, 23 |
| 1350 | 03, 05, 13, 16, 19, 22 |
| 1365 | 01, 04, 07, 10, 18, 20 |
| 1382 | 00, 02, 06, 08, 12, 14 |

This gives us two little economies.

* Your letter can never reach a table mate too early. Her first three will have got there by then, by the very same argument.
* On a round trip you need check **just your own fourth**. If any call ran late, that fourth sound would beat you or tie you all the way home.

The same holds for a round with stops. Charge for the whole wait, including at home before you start. Then add up the distances along the string. You can leave your watch behind.

## The man with all the arrows

A table gives us thirty directions to try. For all four tables together the bill comes to 120. At ¼ on the screw we can’t use a single one. At 1 these are the only five.

~~~text
    05 to 03     09 to 11     14 to 12     16 to 13     18 to 20
~~~

At 12 we can use all 120. At 64 we still can.

“Put a drop of oil in it,” he said.

“Where?”

“There’s a catch just after one.”

·

Set off from **23**. Write to **21**. This is what’s left of the time at her end, in microseconds. A minus sign means you missed her.

| Screw | Time left |
| ---: | ---: |
| 1 | −15.97 to −15.40 |
| 1¼ | +397.10 to +397.67 |
| 1½ | −512.61 to −512.04 |
| 2½ | +10.20 to +10.77 |

Turn the screw steadily from ¼ to 64. Every other direction at these four tables becomes possible **exactly once** and stays possible. This one opens, closes and opens again. There are no further changes.

<details>
<summary>How I looked between the settings</summary>

Use the [marks and the spherical times](half-a-seat.md#how-to-cut-the-twenty-four-marks). All the marks move when we turn the screw. Let x and y be two of the unit vectors. Let m be the common last number and n the sender’s third. Measure the lead in units of 2,500 microseconds.

~~~text
    F(g) = fₘ(y) − fₙ(x) − |y − x|
~~~

It has to be positive. In particular you can’t count the doors by looking at the time between the last two knocks at just one ear.

I kept the full uncertainty in the normals and radii. With the four printed directions used to make the marks, F is smooth. The chairs never coincide.

Here’s a way to check the result by bisection. Bisect **intervals of g**, starting with [¼, 64]. At a midpoint evaluate F, using each printed normal with 0.000056 either way on its dot product with a unit vector, and 0.00014 either way on its distance. Keep that allowance inside the formula for f.

Each mark is a normalized affine vector w = a + bg. Its derivative is

~~~text
         b(a·a) − a(a·b) + g[b(a·b) − a(b·b)]
    x′ = ───────────────────────────────────────
                           |w|³
~~~

Enclose the denominator by completing the square in g. With g₀ = −a·b/(b·b), use |a + bg₀|² + (b·b)(g − g₀)² for |w|². Square an interval that crosses zero with lower bound zero.

Over the whole interval let d = y − x, v = y′ − x′. Enclose d by its midpoint value widened component by component by half the interval width times a bound on that component of v. Two ways to bound the rate of change are

~~~text
    |F′| ≤ 1.001 (|y′| + |x′|) + |v|

      F′ = Rₘ(y′) − Rₙ(x′) − d·v / |d|
~~~

Use the second only when the distance has positive lower bound. For Rᵢ(u) take N₀ᵢ·u widened either way by 0.000056 |u|, divided by [0.99905, 1.00095]. Indeed x·x′ = 0 and the exact divisor is √(1 + δ(2p + δ)), between 1 − δ and 1 + δ.

1. If the midpoint distance from zero exceeds an upper bound on |F′| times half the width, keep the sign of F.
2. Otherwise keep a strict sign of F′ if possible. At the two ends of the full range keep subdividing until we have a sign for F itself.
3. If neither works, halve and repeat.

Read the pieces from left to right. Join consecutive pieces of the same kind. Their signs agree at a shared endpoint. A piece with a derivative sign and opposite function signs on either side has just one crossing. With matching signs it has none.

I tried this with two kinds of arithmetic. The browser uses pairs of integers with outward rounding in units of 2⁻⁸⁰. It starts with the bounds in [Half a Seat](half-a-seat.md#keep-the-photographs). Use the check at the foot of the clock to do the divisions again. It takes no readings from the film.

| Pieces before joining | F negative | F positive | Rising | Falling | Deepest split |
| --- | ---: | ---: | ---: | ---: | ---: |
| 160-bit Arb | 2,583 | 1,443 | 243 | 2 | 14 |
| Integer pairs | 1,720 | 883 | 336 | 2 | 14 |

The widths of temporary bounds differ. Both counts give 119 single crossings and one triple. Both put that triple in the following intervals, endpoints rounded outwards.

~~~text
    1.020416 … 1.028199       opens
    1.362823 … 1.378388       shuts
    2.335571 … 2.397828       opens
~~~

The rule is strict. At a crossing itself the note is late.

</details>

## Coming home

Now let everybody put their name on the note. How many notes do we need to get all five names back to one chair?

Each note leaves home on the third knock. Each has its own itinerary, closed at home. We can send several at once. A guest signs the note that calls on them. No putting a name on another piece of paper. For the moment signing takes no time. You may choose the itineraries in advance.

At **12**, even though every arrow works, **no one** can do it with a single note at any table.

| Last number | Longest time available is below | Shortest circuit takes over |
| --- | ---: | ---: |
| 1110 | 81.24 | 103.19 |
| 1350 | 65.27 | 72.72 |
| 1365 | 76.46 | 94.26 |
| 1382 | 61.52 | 68.39 |

Microseconds. Take the largest local gap from third to fourth and the smallest circuit length. Fix any chair at the start, put the other five in every order and return to the start. Only 60 to check if you pair a circuit with its reverse. Extra calls can’t shorten a circuit, by the triangle inequality.

At **16** each table has at least one volunteer. At the first table try 23, 17, 15, 09, 11, 21, 23. There’s more than 0.27 microsecond to spare.

## An afternoon at Eight

[Try this table first.](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-the-fourth-knock.html) Always start at 08. Bring me 00, 02, 06, 12 and 14. Send as few notes as you can. Try the screw at **12, 13, 14, 18**.

<details>
<summary>How many?</summary>

| Screw | Window at 08 | Notes needed |
| ---: | ---: | --- |
| 12 | 46.226 to 46.787 | Impossible |
| 13 | 46.9069 to 47.4674 | Three |
| 14 | 47.506 to 48.067 | Two |
| 18 | 49.327 to 49.888 | One |

At 12, even 08 to Midnight and straight back takes more than 50.72.

At 13, the same trip takes between 46.90464 and 46.90465. We can just do it. **Midnight must have a note to herself.** The shortest trip visiting her and anybody else, via 06, takes over 47.576. Now look at 02, 06 and 14. Just the triangle joining them takes over 52, without visiting 12 or coming home. Those four guests need at least two notes between them. Send a second note to 02 and a third round 06, 12 and 14. They take less than 37.04 and 44.00 respectively.

At 14, 02 can go with Midnight. That takes less than 47.301. The other three take less than 41.23. One circuit takes over 59.02.

At 18, go round 06, 00, 02, 12, 14. That takes less than 46.38.

[Page four of the hotel stationery](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/before-the-fourth-knock.pdf) has all the distances at 13. For a finite check take the marks x at the indicated settings. Use 2,500 |x − y| for each crossing in microseconds. Sum before rounding. Try each order of the names you’re collecting. By shortcutting a repeat call or a name already collected by another note, we can restrict the search to partitions of the five names.

</details>

## Give them time to write

At **64** send one note round each table. Start at any chair. Call on the other five in any order. Each of the six writers can take **four whole microseconds** before passing it on.

If they all take five, every table can make trouble.

| Last number | Least window exceeds | Greatest circuit below | Try five each from | Call in this order and come back |
| --- | ---: | ---: | ---: | --- |
| 1110 | 67.45 | 39.05 | 09 | 17, 11, 23, 15, 21 |
| 1350 | 56.95 | 27.72 | 19 | 13, 05, 22, 03, 16 |
| 1365 | 64.25 | 35.78 | 18 | 10, 04, 07, 20, 01 |
| 1382 | 54.58 | 26.15 | 08 | 02, 14, 06, 12, 00 |

For the four particular journeys on the right, times in hand before writing are less than 28.97, 29.81, 29.05 and 29.01 respectively. Four notes are necessary for the whole room, since no note can cross from one table to another in time.

## What she read

The clock in the film is set to 64. I’ve made free with our spare time and had the note call on Midnight twice.

~~~text
    08      02      00      06      14      12      00      08
    Will    you     •       stay?   I       will.   •       home
~~~

Two microseconds at each of the seven stops including the first and the empty one. Write halfway through a stop. On one of the two visits to 00, fill the space after **you** with **not**. The swallow at 14 sees the paper on arrival. The reply here is fixed. Use [the desk](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-the-fourth-knock.html) to give her a choice.

It’s 23.58501864 microseconds on the road, within the last place shown. Fourteen to write. More than seventeen still in hand. The film takes half a second per microsecond on each trip, with three seconds held for the reader. The knocks use the central estimates for the cup. The little rails show the straight distances in projection. A crossing of rails makes no new stop.

In both deliveries the question comes to the swallow before she answers. **On the second trip one of the words in the question is written after the answer.** It travels on the same particle, added a little further along the road.

I’ve mended the time to ask her.

I’ve lost the use of her answer for telling what I asked.

Pip
