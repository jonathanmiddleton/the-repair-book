# One Frame Apart

*The race in [Eight Seconds, Eight Hours](eight-seconds-eight-hours.md)*

“Suppose I told you the exact time at which you could have had the letter.”

“Which letter?”

“The one saying you needn’t write one.”

·

[![A gold ring going out from Ada on the face of the clock. A winged envelope is on its way to Bea.](../press/one-frame-apart.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/eight-seconds-eight-hours.html)

## A single print

Take the [three lamps on the night shift](the-third-lamp.md#the-directory). For this game the lamps have each been set to give **one flash**. The three flashes are due to reach the camera at the same instant. There’s no clock in the letters.

We’re going to see if we can save one flash.

Give Ada the best start I can think of. Her own report, including the error, is ready at the instant her light goes out towards the camera. She knows then which of the other two reports we’re going to use. There’s a separate bell for each lamp. Ada rings the one we can spare.

Let the warning spread in every direction from where Ada is at that instant. A lamp that hears its own bell **before** it’s due to send keeps quiet. Otherwise it sends. Allow no time for taking the decision or stopping the flash.

If we wait till the first reader gets Ada’s number, we’re sunk. All the light has arrived.

Can Ada herself do better?

## A finish line that moves

Write A and B for the positions of two lamps at their respective scheduled flashes. Write C for the camera. The lights go one column a second. Here’s the race.

~~~text
                time in hand  =  AC − BC
                speed to tie  =  AB / (AC − BC)
~~~

Use straight distances in space. A and B are at **different times**.

The warning expands faster than any lamp moves. Once the lamp is inside, it stays inside. That’s why we can check at the instant the flash is due, without tracking the lamp between the two times.

The three points are out of line even in the view from above. AC is strictly shorter than AB + BC. **At the speed of the flashes, Ada is always late.**

## A little more

Try Eleven. Take two prints forty thousandths of a second apart. Cover the shutter times. Keep all three original reports.

~~~text
             Ada       Bea      Dot

       1     +90      +130      −90
       2     +90      +130      −90
~~~

On each print the corner says Up and we’re opening Dot. Send the warning to Bea at **3.01** columns a second.

| Time of shutter | Ada due | Bea due | Distance in marks | Warning radius in marks |
| ---: | ---: | ---: | ---: | ---: |
| 6.84 | 1.759596 | 2.715520 | 2,876.64 | 2,877.33 |
| 6.88 | 1.799793 | 2.755249 | 2,876.93 | 2,875.92 |

The displayed times and distances are estimates. In the first picture the warning is ahead by **0.67 to 0.72** mark. In the second it’s short by **0.98 to 1.04** marks.

That’s one frame at twenty-five pictures a second.

We can tell the direction of the wave from just two reports. **Even the three reports together can’t tell us whether the warning would get through in time.** If we actually ring the bell and look for the missing flash, of course we’ve made another observation.

## The price of a night off

Give the warning a speed dial that clicks in hundredths. Keep the lights, chair and directory fixed. How far round do we have to go to be sure of saving the unused flash?

| Who we can spare | Always late | Sometimes late | Always early |
| --- | ---: | ---: | ---: |
| Bea | 3.00 | 3.01, 3.02 | **3.03** |
| Dot | 1.01 | | **1.02** |

For 3.02 use Eleven at 20.238 seconds. Ada, Bea and Dot can say +49, −160 and −35. We open Dot. The warning falls short at Bea by more than 2.39 marks. It beats her on the first print above.

Bea’s nearer to the photographer than Ada. That’s a help. Dot’s nearer still. And Ada and Dot are quite close together.

<details>
<summary>Checking the prices</summary>

Write x for Ada’s true rise in columns and y for the other lamp’s at its own flash. Write a and b for the horizontal distances to the camera, and H for the horizontal distance between the lamps. Use the unrounded distances from [the angles](the-third-lamp.md#the-directory).

~~~text
     a  ≈ 5.079551623

                  b                 H
     Bea     4.122579101       2.876459205
     Dot     2.954616712       2.148905830
~~~

The separating angle is 147° for Bea and 91½° for Dot. H is three times the sine of half that angle.

Take z = 0.17. All three rises have magnitude below z. For this small improvement on the general bound I added the lengths of the projected rows of the first 4,096 waves and allowed another 0.129 mark as in [the calculation](the-third-lamp.md#the-sums). Taking the worse bow and lift gives bounds of 169.27, 169.50 and 168.04 marks.

**Dot.** If she’s the one we’re sparing, Ada’s report is within 38 of level. So |x| ≤ 0.048. We can bracket the tie speed directly.

~~~text
    H / (√(a² + 0.048²) − b)                 > 1.0111
    √(H² + (0.048 + z)²) / (a − √(b² + z²))  < 1.0189
~~~

**Bea.** At speed k the amount still to go, in columns, is

~~~text
    E = √(H² + (x − y)²) − k √(a² + x²) + k √(b² + y²).
~~~

Use the same x on the first two legs. Bounding them separately loses both of the tight prices.

Write C = H − k(a − b). The extra length of a leg of base l and rise u is u² / (l + √(l² + u²)). With k = 3 take

~~~text
    p = 1 / (H + √(H² + 4z²))
    q = k / (b + √(b² + z²))
    r = k / (2a)
~~~

Then E ≥ C + p(x − y)² + qy² − rx². Minimize the two positive squares together over y. The coefficient below is negative.

~~~text
    E ≥ C + (pq / (p + q) − r) z² > 0.000398.
~~~

For k = 3.03 turn the bounds around.

~~~text
    p = 1 / (2H)
    q = k / (2b)
    r = k / (a + √(a² + z²))
~~~

Now E ≤ C + p(x − y)² + qy² − rx². Since r > p we can maximize over x. This gives

~~~text
    E ≤ C + (q + pr / (r − p)) z² < −0.000501.
~~~

For the three particular prints I used [the trial at each edge](the-third-lamp.md#the-sums) to check the ten marks’ grace at all three lamps. I also checked these narrower brackets at Ada and Bea. In marks, allow 0.14 on either side of each entry.

| Shutter | Ada | Bea |
| ---: | ---: | ---: |
| 6.840 | 93.077 | 125.204 |
| 6.880 | 81.572 | 133.832 |
| 20.238 | 44.958 | −159.837 |

Putting these intervals into E gives the clearances above. The hundredth is the step on my dial. I haven’t found the exact fastest tie.

</details>

---

[Race the warning](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/eight-seconds-eight-hours.html) · [Make the two prints](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/eight-seconds-eight-hours.pdf) · [The Third Lamp](the-third-lamp.md) · [The book](../README.md)
