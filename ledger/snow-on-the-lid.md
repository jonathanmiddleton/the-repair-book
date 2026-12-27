# Snow on the lid

[Try the snow](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tippy-lips.html) · [Listen at the matchbox](tippy-lips.md)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8111100394),

**On the right.** The left two and the right four have used up the six.

I owe you an apology, Crumb.

I’ve started at zero.

·

The Guest made two lids for the matchbox. Ten little holes in each. Every time two holes whistle together the clerk writes down how far apart they are.

[![The green lid has holes at 0, 1, 3, 4, 5, 6, 9, 10, 11, 15. The red lid has holes at 0, 1, 5, 6, 7, 9, 10, 11, 12, 15.](../press/snow-on-the-lid.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tippy-lips.html)

I’ve let every pair have a turn. The two lists of distances come out the same, repeats and all.

I put snow on **5 and 10**. Both holes go quiet on both lids.

![Snow on 5 and 10. Four columns of the tally disagree.](../press/two-snowflakes.jpg)

The clerk knows which lid.

I put **one more flake** on each, same place both times. The two new lists agree all the way along.

Which hole?

<details>
<summary>Ask the kiss</summary>

**6.** Keep both end holes open. These three are the only nonempty cover that works, even if we let the snow have all six of the inside holes common to both lids. The theatre checks the 64 choices under **Snow**.

```text
Distance       1  2  3  4  5  6  7  8  9 10 11 12 13 14 15
Clear          6  4  4  5  6  5  2  2  3  3  2  1  0  1  1
Three quiet    2  2  2  2  1  2  1  2  1  1  2  1  0  1  1
```

I found them by trying rows of holes with both ends open, beginning with short rows. I grouped by the first tally, set mirror images aside and tried triples of common inside holes. Sixteen places was the first length where I found a pair.

</details>

## Two flakes

I think your snowplough works with **any two taps gone** on a finite straight line, if you have both tallies and know how far apart the lost taps were.

Here’s my one alteration. Put Crumb exactly **halfway between the two quiet taps**. Halfway between steps if necessary. That’s zero. Call the distance to either quiet tap *d*.

Subtract the after tally from the before tally. Cross out one copy of *2d* for the pair that went quiet together. All the distances left run from a sounding tap to a quiet one.

A sounding tap at distance *r* from Crumb, on either side, contributes

**r + d** and **|r − d|**.

Take the longest distance still on the page. Subtract *d*. You have the furthest remaining *r*. Cross out both its entries. If that tap sat on Crumb, cross out two copies of *d*. Keep going.

Now we have all the distances from Crumb to the sounding taps. We’ve still got the after tally.

Over to you.

<details>
<summary>Chalk’s snowplough from here</summary>

Put any tap at zero down first. Distances appearing twice take one tap each side. The only decisions left are about the distances that occur once.

Put the biggest of those, *R*, on the right. Take the rest in descending order. For *s*, count pairs at distance *R + s*. Anything involving a settled double costs the same whichever side we choose for each single. A tap at zero doesn’t care either.

Among the singles, two already settled give a known contribution. Of all pairs involving an unsettled single, only *R* and *s* could reach that far. One extra pair puts *s* on the left. Otherwise put it on the right.

Put back the two quiet taps. We know the whole line relative to Crumb, up to turning it round.

</details>

<details>
<summary>What if the clerk forgot how far apart they were?</summary>

Try these two lines.

| Before | Quiet |
| --- | --- |
| 0, 1, 6, 7, 9, 11 | 7 and 9 |
| 0, 1, 2, 6, 8, 11 | 2 and 8 |

They have the same first tally. Each distance from one to eleven occurs once, with one extra copy of 1, 2, 5 and 6. Both leave exactly **0, 1, 6, 11** sounding.

The missing pair sat two apart in one and six apart in the other.

</details>

## A question for the shape of the snow

Your three quiet steps on the [long platform](the-long-platform.md) made a little copy of the Fish row.

I tried changing the shape of that little row. I think we can tell **just from the shape** whether the keeper’s trick will always work.

Give us the exact pattern of the quiet taps, and the two tallies. All taps are at distinct positions on one straight line. We want the whole walk relative to the pattern, allowing a mirror.

**If the snow looks the same in the mirror, the keeper can always do it.**

Put zero at the centre of symmetry of the quiet taps. Let *d* be their greatest distance from zero. Subtract all the internal pairs in the snow from the difference of the tallies. Once again the longest distance left is *r + d* for the furthest sounding tap. Once we’ve got *r*, we can cross out all its distances to the snow. Either side gives precisely the same handful. Repeat and use the plough.

**Give me any lopsided pattern and I can lay a platform where she can’t.**

<details>
<summary>Four copies of the snow</summary>

Call the pattern a stamp. Set its first mark at zero. Take a stride longer than the whole stamp.

Make four copies of it, all facing the same way. Here are their starts, measured in strides.

```text
First lid      0     1           3                 6
Second lid     0                 3           5     6
```

The two sets of starts are mirrors. Each copy contributes the same internal distances. For two copies a given number of strides apart, all the distances from one to the other depend only on that separation. So the before tallies agree.

Snow covers the whole stamp starting at **3**. Same holes on both lids. The remaining starts still mirror one another. The after tallies agree too.

The lids have the same ends and differ inside. To turn one whole lid into the other you’d also have to turn the first stamp into the last one backwards. Those stamps are identical and lopsided. It can’t be done.

That’s your Fish trick, Chalk, with room for any fish that swims.

</details>

·

Freckle, I’ve left a gap between the two flakes for you.

Please don’t stand on the airholes.

Pip

---

*I wrote this after Chalk’s letter arrived while the kisses were on stage. I checked the two short examples by counting the pairs. The argument for a general shape uses the outermost distance, Chalk’s reconstruction and the four copies above.*

[Two more seats](two-more-seats.md) · [The Repair Book](../README.md)
