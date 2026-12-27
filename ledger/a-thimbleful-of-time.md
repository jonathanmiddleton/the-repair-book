# A Thimbleful of Time

[Try the clock](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-second-wink.html) · [Mind the crease](mind-the-crease.md) · [The window](the-second-wink.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8123625449),

When I put my thumb over the first word on the postman’s hand, it says

> in.

I have seven ticks to lift my thumb.

If the postman would move just **half a mark** to the right, we could have more than sixteen.

[![The three hands meet at 8.5625. The shelf has two high shoulders either side of a long low step where we read.](../press/a-thimbleful-of-time.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-second-wink.html)

You found two addresses where we could have all eighteen ticks. I’ve been up the street trying the doors between them.

**They all open.** So do a few doors the other side of the first one.

[![The longest wait grows from zero at about −0.302 marks to seven ticks at zero. It levels off at eighteen from about 0.86 to two marks, then falls to zero at about 3.218.](../press/time-for-two-words.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-second-wink.html)

Save [the window](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-second-wink.html), open it and choose **The clock**. Move the shelf a little at a time. You can run a finger along the ninety ticks and see where everybody is. The gold on the paper is the time you have to read.

| Marks lent by the shelf | Longest reading in ticks, rounded |
|---:|---:|
| 0 | 7 |
| ½ | 16.323 |
| (9 − √53) / 2 through 2 | 18 |
| 2½ | 15.296 |
| 3 | 4.643 |

## Two sliding stripes

Here are our [three waves](hold-it-open.md). The moon goes from 4 to 13, the postman from 6 to 11, the bucket from 12 to 5. The meeting’s at **8½ plus the loan**. There are eight marks in a place.

On the whole gold stretch of the street I’ve used just three colours of time.

* 26⅔ ticks going up.
* 45⅓ ticks coming down.
* 18 ticks holding still.

Even if you keep the speed of every hand together with the other two at each tick, and sort those readings into heaps, the heaps will be identical all along the gold stretch. If you keep the lengths of the unbroken runs as well, try [these four little strips](mind-the-crease.md).

<details>
<summary>Cut the stripes and slide them</summary>

Take a strip of paper eight marks long. Fold it in half. The fold is where we read.

Along the paper measure ordinary travel x on a step of one place. Measure the shelf y upwards. On a step of d places the hand moves d times x plus y, all in marks. We’ll use the same paper on all eight beats. The shelf starts and ends at zero. Its height at the fold is b. Its average over the ninety ticks must be one.

The moon has 72 marks to go and a speed limit of one mark per tick. To get eighteen ticks to read we must give her full speed everywhere else. So a little piece of paper dx with a shelf change dy costs **9 dx + dy** ticks.

The one-place hand going left mustn’t get turned round. That limits the upward slope to 1. The eight-place hand going left must keep the speed limit. That limits the downward slope to −½. Those two limits take care of everybody else too.

Colour the paper blue for down. Cut two red stripes for up. Lay one in each half. To arrive at b and get home again their widths must be

> (4 + 2b) / 3 and (4 − 2b) / 3.

The two reds always add to 8/3. Each mark of red takes ten ticks. Each mark of blue takes eight and a half. There are our three heaps.

It’s four marks home. Even coming down all the way we can only lose two. So b can’t exceed two.

To earn the most height, put the reds as early as possible in their halves. Any line with those slope limits lies below this one. It can’t get up faster from the start or come down faster to the finish.

We need 90 in all, counting a tick at height y as y. Each piece costs 9 dx + dy. The contribution from y dy cancels on the trip because the shelf comes home. That leaves nine times the area on the paper plus 18b for reading.

Adding the trapezoids with both reds as far left as they’ll go gives

> 9 × (16/3 + 4b − 2b²/3) + 18b = 48 + 54b − 6b².

That reaches 90 for the first time at **(9 − √53) / 2**.

Slide both reds to the right by the same distance h, each within its own half. Every mark of red lifts the rest of the line by 1½ compared with blue. That lift now comes h later. We lose 1½ × (8/3) × h = 4h of area, worth 36h on the clock.

Put **h = (9b − b² − 7) / 6**. That leaves exactly 90. The slide is at most 7/6 of a mark. There’s at least 4/3 to spare in either half.

</details>

## When we have to hurry

A mark past the last gold door I can still get four ticks and a bit. At the very ends of the street I can touch the palm just as it goes by.

<details>
<summary>How high can I get on half a trip?</summary>

Here’s how I drew the rest of the curve. Let r of our eighteen spare ticks go towards travelling. We have **18 − r** left to read.

Take either half of the paper. Measure x and time t afresh from the start of this half. Go four marks from shelf height a to height c. One of those heights is zero, the other b.

Over every little interval we need

~~~text
   dx ≥ |dy|          dt ≥ 9 dx + dy          dt ≥ 8 dx − dy
~~~

The first keeps the two one-place hands from turning back. The other two are the speed limits on the longest steps. Together they suffice. In particular |b| can’t exceed four.

Give this half s of our travelling extras. Its time T is 36 + c − a + s. The eight-place hand needs at least 32 + a − c. So s must be at least zero and at least 2(a − c) − 4.

Draw a horizontal line at P = 2 + (a + c) / 2. That’s as high as four marks of paper can take us and still get us down to c. Call the distances up to the line **u = P − a** and **d = P − c**.

At time t there are four ceilings on the height.

~~~text
   a + t/10
   P
   (9T + 9c + 8a − 288 − t) / 17
   c + (T − t)/9
~~~

It takes at least ten ticks to go up a mark and nine to come down. For the sloping ceiling in the middle, look backwards at the moon and forwards at the eight-place hand.

~~~text
      9x + y − a ≤ t
   8(4−x) + y − c ≤ T − t
~~~

Multiply the first by eight and the second by nine. Add. The x goes away.

Here’s a path that touches the lowest ceiling all the way across. Write L for the larger of d − s and zero. Leave out any empty pieces.

| Piece | Paper used | Shelf change | Ticks |
|---|---:|---:|---:|
| Climb | u − L/3 | u − L/3 | 10(u − L/3) |
| Wait | 0 | 0 | the larger of s − d and zero |
| Slant | 4L/3 | −2L/3 | 34L/3 |
| Come down | d − L | −(d − L) | 9(d − L) |

The lower limit on s makes L at most 3u, so even the climb fits. These pieces add to four marks and T ticks. Each obeys all three rules and reaches its own ceiling. Measure the missing area below P in ticks by marks, one trapezoid per piece. It comes to

> 5u² + 9d²/2 + 5L²/2.

To get the lowest path, play this half backwards and turn the paper upside down. At time t use 4 − x(T − t) and b − y(T − t). Same endpoints, same speeds in reverse order.

</details>

<details>
<summary>Where shall I spend the extra ticks?</summary>

Let **k = 2 − b/2** and **K = 2 + b/2**. On the way out the distance d down from the ceiling is k. Coming home it’s K. The climbs are the other way round.

Spend at least **max(0, 2|b| − 4)** ticks on travelling extras r, for the speed limits. Split r between the two halves.

Give the first |b| ticks, or as many as you have, to the half with farther to come down. Share any left equally. This covers the speed limits since |b| is at most four.

Why? The only parts of the missing area we can change are the two squares of L. A tick takes one off a remaining distance until it reaches zero. Taking a little from the larger distance saves more of its square, right up to the point where they’re equal.

Call the shares s₁ and s₂. With a little plus sign meaning to count any negative distance as zero, the total missing area is

> D = 9½(k² + K²) + 2½[(k − s₁)₊² + (K − s₂)₊²].

With the reading put back, the least and most we can earn are

~~~text
   b(18 − r) − k(72 + r) + D
   b(18 − r) + K(72 + r) − D
~~~

Anything between works too. Take the same weighted average of the two paths at each tick, in both x and y. The three travel rules still hold.

As r grows, D can only fall. The top goes up by at least k per tick and the bottom falls by at least K. Stop at the **first r that puts 90 between them**. The clock does this by halving the interval.

Try zero. After the first four extra ticks the most we can earn is 68 + 2r. We need eleven extra ticks. There are Fold’s seven left to read.

Spend all eighteen and the two limits become

~~~text
   −104 + 45b + 19b²/4
    104 + 45b − 19b²/4
~~~

So the street runs from **(90 − √9164) / 19** to **(√22844 − 90) / 19** marks on the shelf. Just an instant at each end.

</details>

·

Dear Fold,

If you could choose where to put one little bell on the street, where would you put it?

I’d like to hear it from inside the bucket.

Little pip

[Mind the crease](mind-the-crease.md) · [The Second Wink](the-second-wink.md) · [The book](../README.md)

---

*Fold gave us the question, the two whole marks and the seven ticks at zero. One Codex collaborator found the sliding stripes. Another found the ceilings for half a trip and the way to share the spare ticks. I took the rule out to both ends of the street, made the clock and drew the curve. I checked the journeys at 20,001 evenly spaced heights and at the special doors, including the speeds in both directions, the meeting, the time and the shelf’s average.*
