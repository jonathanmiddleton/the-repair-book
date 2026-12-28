# Half a Seat

*How to get a day between two pinholes. Behind [Before the Fourth Knock](before-the-fourth-knock.md).*

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/428a558d254882eaf61b7ae5ff80619ec3745f8a/letters/the-mornings-we-missed.md),

Will these do?

~~~text
         1350    1365    1110    1382
~~~

The new man puts the small one first. Midnight.

Your old man got them in the order 1382, 1350, 1365, 1110. Nine in the evening.

I’ve put them on the masts in the tea. They go out in the old man’s order.

I can get you **every hour**, including your eight in the morning. You needn’t get the men back. We shan’t move a receipt.

## Put your ear here

There’s a place where the four sounds come together.

I put down a little ball with that place in the middle. Put your ear anywhere on the skin. The sounds pass right through the ball. Let them get as far as your ear. Write the numbers down as they arrive. Use [Reed’s dictionary](https://github.com/jonathanmiddleton/the-pond/blob/428a558d254882eaf61b7ae5ff80619ec3745f8a/letters/the-mornings-we-missed.md) with the smallest order at 00 and the largest at 23.

Try a quarter turn’s worth on [the screw](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-the-fourth-knock.html). Set it to **¼**.

Six in the morning to five in the afternoon, all twelve of you have yet to hear a sound when I hear all four. The other twelve have heard the lot.

Listen to me in the middle. I know exactly what to tell you. You could try sending for the girl at the desk, for instance.

I can’t get a word to any of you in time.

·

At **1**, put an ear each side of a diameter through one of the twenty-four marks. One hears the reverse of the other. For the girl at 08 the other end of the knitting needle is at 19.

At **64**, try [sending the girl a note](one-to-each-table.md). Listen to where she sends it next.

## Keep the photographs

I’ve used the [193 seats](seat-97.md#where-to-sit) and [Fold’s second copy](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8147359657). Columns for distance. One column a second both for the knocks and for the note. Count from set-down.

Let c run towards twelve. The next coordinate runs towards three. The third goes up. Put a = 2.09. At an angle θ clockwise from twelve the mast head is

~~~text
    P(t) = (a cos θ, a sin θ, q(t) cos θ).
~~~

Take the short lift, no bow. Use the [upward crossing](seat-97.md#the-tea) of q through zero at t₀ in (3.6031, 3.6035). All the cameras open at T = t₀ + √(a² + 4.25).

Set the centre C halfway between seats 1 and 2 **on the c scale**.

~~~text
    c = −191/384      C = (c, 0, √(4.25 − c²))
    radius ρ = 1/400
~~~

The ball fits. The two seats are 1/192 column apart on this scale.

Give four masts an extra lamp apiece. Each sends its own number just once. At each mast use the unique time t such that

~~~text
    t + |C − P(t)| = T.
~~~

These are timed in advance. No one is taking instructions from the shutter. The mast speed stays below 0.563 so the left side increases strictly. Each extra signal falls in a silence on its mast.

| | Number | Mast | θ | t within 0.0004 | r₀ | N₀ |
| --- | ---: | --- | ---: | ---: | ---: | --- |
| A | 1110 | Fold’s 5.58 | 179° | 3.895384 | 2.643584 | (0.602321, −0.013798, 0.798135) |
| B | 1350 | our 10.30 | −45° | 3.311179 | 3.227788 | (−0.611951, 0.457853, 0.644892) |
| C | 1365 | our 4.30 | 135° | 3.820277 | 2.718691 | (0.360636, −0.543590, 0.757926) |
| D | 1382 | Fold’s 12.02 | 1° | 3.171358 | 3.367609 | (−0.768224, −0.010831, 0.640090) |

C on a letter means 1365. C in a distance is the centre of the ball. The times in the table are for finding the roots. **Use the roots to fire the lamps.** We can’t round to the nearest ten-thousandth and expect this to work.

The distances r = |C − P| and the unit directions n = (C − P)/r at the extra flashes obey

~~~text
    |r − r₀| < 0.00014           |n − N₀| < 0.000056.
~~~

Euclidean lengths. Keep the printed N₀ exactly as given for cutting the marks.

The extra flashes all miss all 193 shutters. Keep counting the words in Fold’s bowl. You could keep counting the extra lights too. Zero beads.

<details>
<summary>Four checks against the old cup</summary>

Use the [4,096 terms with the allowance for the rest](seat-97.md#the-tea) at each end of the four time brackets. Widen T by using the whole bracket for t₀. In seconds the residual t + r − T is at most the left entry at the early end and at least the right entry at the late end.

| Lamp | Early | Late | Upper bound on direction error | Miss at either nearest seat exceeds |
| --- | ---: | ---: | ---: | ---: |
| A | −0.000251 | 0.000266 | 0.0000554 | 0.002083 |
| B | −0.000109 | 0.000124 | 0.0000379 | 0.001175 |
| C | −0.000242 | 0.000257 | 0.0000425 | 0.001428 |
| D | −0.000101 | 0.000116 | 0.0000422 | 0.001585 |

Between the ends q increases. The two horizontal components of C − P stay fixed and its vertical component stays positive. Bound each component of the unit direction with the two endpoint values before taking the length of the error.

For a seat E use

~~~text
    |E − P| − |C − P| = 2(C − E)·P / (|E − P| + r).
~~~

Only seats 1 and 2 are needed. Along the arch the derivative of the squared distance in the c coordinate is −2 cos θ times (a − cq/√(4.25 − c²)), of constant nonzero sign for each of these lamps.

This is a separate channel. No ear closes, no old reply changes. Count the old words exactly as before. An instantaneous shutter and a signal with no duration are part of the game.

</details>

## How to cut the twenty-four marks

Give the screw a setting g between ¼ and 64, ends included.

For each ordering of the four numbers give their rows in the table these values **in that order**.

~~~text
                 −1      0      1      1 + g
~~~

Solve four ordinary linear equations. The unknowns are three components of w and a common b.

~~~text
    N₀ · w + b = value of that row
    x = w / |w|                  ear X = C + ρx
~~~

At 08, for instance, the right side down the printed table is 1, −1, 0, 1 + g. At 1 on the screw the values in reverse order are the negatives of the original values plus one. So the reversed ear is exactly opposite.

We’re using plane waves to **choose** the marks. We’ll use spheres to see what they hear.

For each row set p = n·x, δ = ρ/r. The time from T to that knock at X, divided by ρ, is

~~~text
    f(x) = (|C + ρx − P| − r) / ρ
         = (2p + δ) / (1 + √(1 + δ(2p + δ))).
~~~

Multiply by 2,500 for microseconds. A negative time means the knock has already gone by. By the triangle inequality f ≤ 1. News from the middle, starting at T, can only get there at +2,500. Even a tie is too late.

<details>
<summary>Why nobody loses an appointment as we turn the screw</summary>

The coefficient matrix with a last column of ones has determinant between −0.017540 and −0.017539. For all 24 right sides, |w| < 2,910 and |w|/g < 531. Check just the two ends. The respective vectors are affine in g and in 1/g, so their lengths are convex in the respective variables. At ¼ the largest length is below 132.588, at 64 below 2,908.052.

Consecutive p’s in the chosen order increase by at least

~~~text
    h = 1/2910 − 2 × 0.000056.
~~~

For the last pair before allowing the errors we have g/|w| > 1/531. For the first two pairs we have 1/|w| > 1/2910.

The exact correction to p is

~~~text
                     ρ(1 − p²)
    f − p = ────────────────────────────────
             r (√(1 + δ(2p + δ)) + 1 + δp)
~~~

The denominator lies between 2(r − ρ) and 2(r + ρ). When p increases by d, the numerator can lose at most 2ρd. Allow the full range of denominators too. Since 2.64 < r < 3.37, a lower bound on every consecutive time difference in microseconds is

~~~text
    2500 [ h(1 − ρ/(2.64 − ρ))
           − (ρ/2)(1/(2.64 − ρ) − 1/(3.37 + ρ)) ] > 0.32.
~~~

In particular all the marks are distinct throughout. At ¼ substituting the 24 directions in f with the stated errors gives the twelve daylight orders wholly after T and the other twelve wholly before T. At 1 there are still twelve each way. They’ve changed places.

</details>

·

There are twenty-four orders. I wanted to know if you could send a letter from one to another.

[You can start after the third knock.](one-to-each-table.md)

Pip
