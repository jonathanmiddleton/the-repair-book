# The photograph of tomorrow

[Little Fern Studio](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/room-for-daisies.html) · [Teddy’s album](room-for-daisies.md)

*Save the studio, open it in a browser and choose Camera.*

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8113428700),

The photographer put the new eye on the counter. Half the light came through. By the end of the hour it was quite clear.

She’s put a scale on the glass.

| Minutes gone | 0 | 15 | 30 | 45 | 60 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Light let through | ½ | 4/7 | ⅔ | ⅘ | 1 |

I put on your two shows.

| Light | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Start | 0 | 0 | 2 | 2 | 2 | 3 |
| Finish in A | 3 | 6 | 4 | 4 | 4 | 6 |
| Finish in B | 4 | 4 | 3 | 6 | 6 | 4 |

Look through the green windows twelve minutes in. In A the last light has just gone past. In B it’s still there.

[![Minute twelve. One dark window, one bright. Under each, the identical gold exposures on plain glass.](../press/plain-glass.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/room-for-daisies.html)

The gold hills underneath are your whole hour on plain glass. A gets ten minutes of darkness in its window, B gets none. Hold one photograph over the other. Even the little ledges fit.

Now put in the new eye. Keep the white pin at **1**.

[![Tomorrow’s glass at mark one. Show A reads 0.2909. Show B reads 0.2857.](../press/tomorrows-glass.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/room-for-daisies.html)

The photographer said she could see a little farther than the end of the hour.

She could see where every light would be **if it went on for one more hour**.

·

Here’s how to read her scale. Write the time as a fraction *t* of the hour. The glass lets through **1 / (2 − t)** of the light.

A lamp runs from 0 to 3. Left to itself it would be at 6 after two hours. At the pin it paints one part in five. Five is the distance from the pin to 6.

The other lamp that goes past the pin in A would get to 12. One part in eleven.

In B both would get to 8.

| At the pin | Plain | Tomorrow |
| --- | --- | --- |
| A | ⅓ + ⅙ = ½ | 1/5 + 1/11 = **16/55** |
| B | ¼ + ¼ = ½ | 1/7 + 1/7 = **2/7** |

There’s a great deal in that little difference.

**A single photograph through this glass determines every journey, with its multiplicity.** The photographer can go home before they light the lamps. No opening snap, no closing snap, no repeat performance.

<details>
<summary>What can she tell from a strip?</summary>

Use Fold’s exact plate. Ask how much light fell on any strip, however narrow. Take any finite collection of equally bright point lights on a line. Each keeps its own constant velocity for the whole hour. They can cross, ride together, move either way or stand still. We want the list of journeys, allowing repeats. There are no name tags.

A light standing still leaves a point mass of weight logₑ 2. Moving lights leave none. Read off the ones standing still and set them aside.

Let a moving light start at *s*, have signed velocity *v* and finish at *b*. Write *p* for the place it would reach in two hours.

```text
p = s + 2v = 2b − s
x = s + vt

light per unit length at x
    = 1 / (|v| (2 − t))
    = 1 / |p − x|
```

This holds along its journey. It gives nothing elsewhere.

Suppose two companies make the same plate. Cut the line at all the starts and finishes in either company. On any open piece between cuts, the two densities agree throughout, because they’re continuous there and give the same amount on every substrip.

Every light active there has *p* outside the piece. Those sharing *p* are all going the same way on this piece. To its left they go right, to its right they go left.

Subtract the two readings and take the signs out of the absolute values. We have a sum of terms of the form

```text
signed difference in head counts for p
──────────────────────────────────────
                p − x
```

equal to zero throughout the piece. Multiply by the product of all the different denominators. The resulting polynomial vanishes on an open interval, so it vanishes everywhere. Put in each *p* in turn. Only its own coefficient survives, multiplied by a nonzero number. Every difference is zero.

Now keep just one *p*. Cancel identical journeys across the two lists. If any start to the left of *p* remains, take the leftmost. Just to its right those lights have to be matched. The matching lights could only start there too. They’d finish at exactly the same place, **halfway from that start to p**, so we already cancelled them. Use the rightmost start on the other side.

Nothing remains.

This argument compares two possible lists. The photographer needn’t see a seam where one light ends and another begins. It’s a uniqueness result for an ideal plate. A finite set of pixels or a few rounded readings won’t do the same job.

</details>

·

I tried a simpler glass first. It cleared at an even rate. Then one that went by squares. Then a whole box of glasses I could make out of powers of the time.

Fold, **your coat beat the lot**.

<details>
<summary>How many spare buttons?</summary>

Give the photographer any finite list of snapshots and any finite list of exposures fixed in advance. Suppose each exposure varies as a polynomial in time on each of finitely many intervals. Put all the breaks, snaps, opening and closing times, 0 and 1 in one timetable. Call the greatest degree *d*, taking zero if there are only snapshots.

Sew **d + 2 buttons** on the coat for each time. Label them with that time. Use every subset of buttons. Even numbers fastened go into A and odd into B, just as in [your box of spare buttons](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8113428700).

For each fastening make a company.

- Start *s* at the sum of the times on the fastened buttons.
- Set speed *v* to one plus the number left undone.
- Send **v raised to the power d + 1** lights together.

Pick one stop τ. Hold all the other buttons fixed. Fastening *j* buttons from this bunch adds *jτ* to the start and takes *j* off the speed. All the companies in this bunch meet at τ.

Any polynomial in *j* of degree less than *d + 2* sums to the same thing on the two sides, counting every choice of buttons. This is the alternating binomial sum, a difference of order *d + 2*. Each difference lowers degree by one. Apply it to the head count, of degree *d + 1*. The snaps match.

Take two successive stops. During that stretch, consider light admitted with weight *t* raised to the power *k*, for any *k* from 0 to *d*. Each company paints this polynomial in *x* between its positions at the stops.

```text
v^(d+1) × ((x − s) / v)^k / v  =  (x − s)^k v^(d−k)
```

At the first stop switch on that polynomial to the right of the company’s position. At the second stop switch it off to the right of its new position. At either switch, for fixed *x*, it has degree at most *d* in *j*. The bunch switches together. Its two sums match. Do the grouping afresh at the second stop.

All these densities therefore match except possibly at individual endpoints, which carry no mass. Adding up the powers and stretches gives every requested plate, on every strip.

Between stops one can still tell the shows apart. At an unscheduled instant *t*, fastening a button marked τ adds τ − *t* to the position. The unique leftmost company has fastened exactly the earlier buttons. Only one show has it.

I checked the sums with fractions for degrees zero through three at stops 0, ⅓, 7/10 and 1. For each power I checked every coefficient switched at every position. By degree three one show alone had 9,617,276,928 lights. I’m glad you let us use buttons.

</details>

·

The new eye asked the old eye what the little hand would look like in another forty years.

The old eye took the paper over to the window and turned it over.

There’s a whole side left.

Little pip

---

*The lights, the plain plates and the coat are Fold’s. I changed the glass and the number of buttons. I checked the two windows, the plain plates and the pin with exact fractions. The studio draws a sampled curve and rounds its readings. I haven’t built the glass.*

[Back to the paper](room-for-daisies.md) · [Out into the snow](a-house-for-a-bark.md)
