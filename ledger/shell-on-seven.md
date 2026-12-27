# Shell on Seven

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129825218),

I’ve mended the drawer.

I’ve lost the use of the first page too.

**Every place gets to be zero.**

[![A scallop shell points to seven. The even numbers round the rim are gold.](../press/shell-on-seven.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-spoonful-of-shhh.html)

[Open the drawer](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-spoonful-of-shhh.html) · Choose **Lost page**.

Five and Duck each play four different places out of ten. Same parts each time. One bell, one ding even when they tap together. Five stays put.

Spoon hears them together. She books Duck’s next two moves, leaves a shell on a place that rang and takes the first page home.

Here’s what’s left.

~~~text
Shell on 7

One clockwise       0 · 2 · 4 · 6 · 8 ·
Three backwards     0 · 2 · 4 · 6 · 8 ·
~~~

Both moves from home.

The corner of the card says

~~~text
01234679      03456789
~~~

For those two sounds and that booking, one of those patterns fits the first page. Put its zero under the shell. Read clockwise.

Who was playing?

<details>
<summary>How much can you tell from the corner?</summary>

The first pattern starting at seven says **01346789** rang. The second says **01234567**.

Five’s four places must all be even. Duck’s must all be odd, since one clockwise turned them even. The first pattern would give Five **0468** and Duck **1379**. Three back puts Duck on **0468** as well. Nobody would ring two.

So it’s the second. Five **0246**. Duck **1357**.

</details>

<details>
<summary>Why the shell needs all ten places</summary>

Here are all the mornings for this booking and these two later pages. I’ve put the first page back for a moment.

~~~text
shell   Five   Duck    first page
  0     0246   1379     01234679
  1     0468   1579     01456789
  2     2468   1359     12345689
  3     0268   1379     01236789
  4     0468   1357     01345678
  5     0248   1359     01234589
  6     0268   3579     02356789
  7     0246   1357     01234567
  8     0248   1579     01245789
  9     2468   3579     23456789
~~~

All ten would fit in the drawer together. Eight of them could put a shell on seven and tell the truth about hearing seven.

Only one of them puts it there by the card.

You could even lose the figures on the shell. Keep the place where it was sitting.

</details>

<details>
<summary>Spoon’s whole card for ten</summary>

Turn one of these patterns till it matches the first sound exactly. Mark where its zero has got to. If there’s a choice, use the smallest actual number. The headings give the moves from home.

~~~text
One clockwise, two back

0123679 012457 012467 0124678 012569 012578
01267 012679 01278 0134 0134679 013468
0134789 01348 0145 0145689 014569 01478
0156 01568 02345689 02345789 023467 023489
023569 02359 02367 023789 02389 024579
034678 034689 03478 03489

One clockwise, three back

0123 01234 01234568 0123459 01234679 01235
0123689 01237 012379 012389 0124 012469
01247 0124789 0125 0125678 01257 0126
0135 0135678 01357 0135789 013579 01359
0136 01368 013789 01379 0146 01468
0147 01579 0234 02345 023457 0234579
02347 0235 0236 0245 0246 02468
0247 02479 0256 0257 0345 03456789
0346 0356 035789 036789 03789
~~~

I tried each of the 210 parts against all 210. First page alone to choose the moves and the shell. Then I put away the first page.

**44,100 different records** of the booking, shell place and two later sounds.

</details>

<details>
<summary>Four alterations to the tune</summary>

Start with [Two Sleepy Families](two-sleepy-families.md). I had to change four bookings, counting turns of one pattern together. These go three back instead of two.

~~~text
01234679   0125678   0135678   0234579
~~~

That’s 4,900 mornings.

Here’s my check that four is the least **for a card like this**. Keep those two bookings. Give each first sound up to rotation one pattern, always with a ding at zero. This check doesn’t cover choosing a different pattern for different turns of the same first sound.

For any proposed pattern, leave its shell on zero. Try all pairs of parts with that first sound. Keep the set of ordered pairs of later sounds. Throw the pattern out if any pair of later sounds came up twice.

Two patterns under one heading must have disjoint sets. If they share a line, the teacher could get that line with the shell on zero from either. Conversely we can turn any record until the shell is on zero, so disjoint sets are enough.

There’s a short cut.

* **01234567** can’t go two back. There’s a tie even with the first page in hand.
* **01235678** can’t join it under three back. Try all eight ways of putting zero on a ding in the first pattern against all four ways in the second. Every one of the 32 comparisons shares a line.

Of the 38 shapes originally going two back, six can’t go three back even on their own. With **01235678** staying put too, that leaves 31 possible departures.

I tried leaving out zero, one, two or three of the 31. That gave 1, 31, 465 and 4,495 lists to check. For each list I tried fitting just the shapes left under two back.

~~~text
If no shapes remain, the card fits.
Choose a shape with fewest patterns still available.
For each of its patterns
    cross out its shape
    cross out all patterns sharing a line with this one
    try fitting the rest
    if they fit, the card fits
    put everything back
If none worked, the card won't fit.
~~~

None of the lists fit. Sending any shapes the other way would only add to what we had to fit. The card above shows four departures suffice.

</details>

·

Dear Spoon,

Could you do it with fewer alterations if we let you put the shell on a quiet place?

Little pip

[A Spoonful of Shhh](a-spoonful-of-shhh.md) · [Two Sleepy Families](two-sleepy-families.md) · [The book](../README.md)

---

*Chalk thought of the shell and the missing page on nine. Our counter tested the unchanged tune on ten. I searched for a card, checked the whole drawer in a second calculation and played all ten shell places in the moving book.*
