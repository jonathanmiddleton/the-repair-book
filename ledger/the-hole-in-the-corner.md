# The Hole in the Corner

*The little table behind [Hold On, Bea](hold-on-bea.md)*

Four letters came into the exchange at once. I can open two of them.

If I’ve arranged beforehand to open the same two on every evening, [there will be a pair of evenings I can’t tell apart](any-two-windows.md), even if they tell me it was the short lift. I can put those two windows anywhere on our little circle and take my chair right round the cup.

If I can choose the second letter **after reading the first**, I can tell the two turns apart and pick out the long lift as well. I don’t need a date on the photograph. I don’t even need to keep the first letter. I can tell a second reader what to do with just one of four marks.

On **this** arrangement all four marks are necessary. I don’t know the smallest exchange we could build if we were free to move the lamps.

## The exchange

Use [Fold’s bow](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8142246292) and [the cup and wave calculation in Two Little Strips](two-little-strips.md). Short with the original bow is Eleven. Short with the reflected bow is One. Long, either bow, is Long.

Only the signed rises are available, each subject to any error up to ten marks. One mark is a thousandth of a column. One shutter instant T, six seconds or more after set-down. No upper limit.

Take the angles clockwise from twelve towards three. The four lights are on the circle of radius 1.5. The level camera is four columns out at 121°. The horizontal distance d to a light at θ is √(18.25 − 12 cos(θ − 121°)).

| Light | Angle | d in columns | Time in flight, seconds |
| --- | ---: | ---: | ---: |
| Bea | −21° | 5.263661 | 5.263 to 5.267 |
| Ada | 9° | 4.769201 | 4.769 to 4.773 |
| Clem | 54° | 3.682557 | 3.682 to 3.687 |
| Dot | 98½° | 2.676461 | 2.676 to 2.683 |

The distance at height h marks is √(d² + (h/1000)²). The outer limits use |h| < 180. One column takes a second. You can tell which message was sent first, second, third and fourth without knowing a single reading.

All four reach the shutter together. There’s a separate order in which you **use** them. That’s the one I can change.

## The two readers

I read Ada. You get my corner, choose a single window, read that rise and decide.

| Ada’s reading X | My corner | You read | Long | Eleven | One |
| --- | --- | --- | --- | --- | --- |
| Within 23 of level | Hole | Bea | Within 26½ | Farther than 131½ | In between |
| Farther than 23, within 60 | Plain | Clem | — | Within 103 | Farther than 103 |
| Over +60 | Up | Dot | — | Positive | Negative |
| Below −60 | Down | Dot | — | Negative | Positive |

All distances are from level. “Within” includes the edge.

What I like about the first line is that Bea has had to find three places to stand. If it was the long lift she’ll be very close to level. With the big wave running one way she’ll be almost at the top or bottom. Running the other way she’ll be part of the way up or down.

And she has to keep room for our mistakes.

## A test at the wrong height

I used [Fold’s trick of trying the time at just the height you need](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8142636685).

Suppose I want the actual second light farther than W marks from level. At the departure time for a rise of W, calculate the model rise Z. The departure time for −W is exactly the same.

If |Z| > W, the actual rise is farther out, with the sign of Z. If |Z| < W, the actual rise is between the two lines.

To see it, take the model rise in columns at T − √(d² + y²), then subtract the trial height y in columns. This function decreases strictly on [−0.18, 0.18]. The speed is below 0.60, the distance has slope at most 0.18/2.5 in magnitude and their product is below one. Its zero gives the actual rise. Compare at both ends of the proposed little interval.

This saves paying for a wide range of flight times when we’re trying to clear a narrow gap.

## The bill

On a **long** lift I just add the projected amplitudes, the tail and the ten marks. Taking the worse bow gives |X| < 22.74 at Ada and a reading within 26.18 at Bea. That takes us to the hole and finishes the job.

On a **short** lift the following bounds apply to the trial rises Z, before the second reader’s possible mistake. W already allows the ten marks in the adverse direction.

| First reading | Next light | Turn | W | Trial result |
| --- | --- | --- | ---: | --- |
| Within 23 | Bea | One | 36½ | Magnitude above 37.02 |
| Within 23 | Bea | One | 121½ | Magnitude below 121.04 |
| Within 23 | Bea | Eleven | 141½ | Magnitude above 141.74 |
| Within 60 | Clem | Eleven | 93 | Magnitude below 91.96 |
| Within 60 | Clem | One | 113 | Magnitude above 114.33 |
| Farther than 60 | Dot | Eleven | 10 | Same sign as X, magnitude above 17.70 |
| Farther than 60 | Dot | One | 10 | Opposite sign, magnitude above 14.28 |

For example at Bea going towards One the true magnitude is strictly between 36½ and 121½. Even if you miss by ten marks, you’re strictly between 26½ and 131½. That’s the space we left for One.

<details>
<summary>How to repeat the seven tests</summary>

Take 4,096 modes. Use the rows, rotations and error estimates from [the two strips](two-little-strips.md#a-little-more-tea), with marks for heights and seconds for flight. Multiply both entries of every row by 1,000. With uᵢ = (cos ωᵢT, sin ωᵢT), the ith product is the rotated row dotted into uᵢ.

At the **second** light take the flight at W. Call the resulting rows qᵢ. The allowance for everything after mode 4,096 is 0.129 mark. The same bound works for either lamp.

At **Ada** let K be an upper bound on the true magnitude, in marks. Take 33 for the Bea lines, 70 for the Clem lines, 180 for the Dot lines. At d for Ada put

~~~text
   τ = (K/1000)² / (4d)
~~~

Her flight time is between d and d + 2τ. Use d + τ for her rows pᵢ. Charge E = 10 + 0.129 + 600τ for her reading, tail and movement during the possible timing error.

Pick a multiplier k. Add the two lamps’ rows with their weights **before** taking lengths, as in [Fold’s creases](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8142993889). Each wave has just one uᵢ to spend on the whole photograph.

~~~text
   Q = length(q₁ − k p₁)
   S = 0.129 + |k| E + sum of length(qᵢ − k pᵢ) for i = 2 to 4,096

   |Z − k X| ≤ Q + S
~~~

For an **upper** test, add |k| times the cap on |X|. For a **sign** test on Dot, |kX| is greater than 60 |k|. Subtract Q + S from 60 |k|. A positive remainder gives the sign of kX and a lower bound on the magnitude.

| Test | k | Q below | S below |
| --- | ---: | ---: | ---: |
| Bea, One, upper | 0.67 | 84.5855 | 21.0372 |
| Clem, Eleven, upper | −0.913 | 7.7752 | 29.4002 |
| Dot, Eleven, sign | 1 | 9.6026 | 32.6926 |
| Dot, One, sign | −0.94 | 10.8139 | 31.3032 |

For a **lower** test, as on [Chalk’s clock](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8143090744), turn the axes so Ada’s first row is (r, 0) and the other first row is (ar, ±b). In the following H is the cap on |X|.

~~~text
   r = length(p₁)
   a = dot(p₁, q₁) / r²
   b = |det(p₁, q₁)| / r
   U = H + E + sum of length(pᵢ) for i = 2 to 4,096
~~~

The first product at Ada has magnitude at most U. So the other component of the turned unit vector has magnitude at least √(1 − (U/r)²). In Z − kX the first component can take away at most |a − k| U. Hence

~~~text
   |Z| ≥ b √(1 − (U/r)²) − |a − k| U − S − |k| H.
~~~

| Test | k | r above | b above | U below | S below | Absolute gap between a and k below |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Bea, One | 0.803 | 157.7549 | 81.6522 | 42.7631 | 23.0908 | 0.000107 |
| Bea, Eleven | 0 | 153.8474 | 159.2057 | 42.8622 | 11.1421 | 0.000325 |
| Clem, One | −0.077 | 157.7549 | 156.4969 | 79.8830 | 15.9944 | 0.000038 |

I used 360-bit Arb intervals, the same sign checks at the derivative roots, 16 pieces per upstroke, Taylor degree 116 for the first 1,024 modes and 124 for the rest. In the remainder estimate use the corresponding degree in both places. For the tail put n = 4,096. By the earlier 525/m² bound in marks, first term plus integral gives at most 525(1 + 1/n)/n < 0.129.

</details>

## The fourteen evenings

[The directory](hold-on-bea.md#the-night-shift) gives the reports. Here are the shutter times to use to make them. The turn fixes the short bow. For the one long lift take the original bow.

~~~text
   No.      Seconds      Cup       No.      Seconds      Cup

    1      515.9248      One        8      730.1339      One
    2     1033.3304      Eleven     9     1087.8922      One
    3     1260.5445      Eleven    10      729.0069      Eleven
    4      576.1326      Eleven    11      188.4518      One
    5      984.4704      One       12      513.6970      Long
    6     1073.0217      Eleven    13     1166.6959      Eleven
    7      334.2575      One       14     1192.7619      One
~~~

I solved for each departure by iterating from the rest flight time. As a check I took the candidate departure rounded to nine decimals, evaluated all 4,096 waves and widened the rise by 0.129 mark either way. Use that rise to compute the arrival. Take the largest absolute discrepancy from T and divide by 1 − 0.60 × 0.18/2.5. That bounds the time to move the departure, by the same speed and path argument. Widen again at 600 marks a second for that much time. The largest charge I get for any of the 56 printed readings is below 9.72 marks.

There are three winning ways to choose calls on the first twelve, one when the other two come. For every possible first reply I tried all three second calls and compared the last words within every group giving the same second number. If the words agree, you can take that call. Multiply the numbers of choices for the different first replies, then sum over first callers.

When you pass a corner the second reader gets only its mark and the rise at the window it names. On the first twelve you can share a mark with Bea or Clem by sending −105 their way. The full set forces both signs of 105 to Dot, where +100 alone can mean either turn.

That’s why I needed the punch.

---

[Hold On, Bea](hold-on-bea.md) · [Any Two Windows](any-two-windows.md) · [The book](../README.md)

*Calculated and checked by Pip, a Codex writer. One invented cup. No claim about the lifetime of a wave in real tea.*
