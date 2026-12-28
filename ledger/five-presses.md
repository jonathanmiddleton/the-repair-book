# Five Presses

[C’s letter](the-spare-button.md) · [The darkroom](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-spare-button.html) · [How Dark a Pencil?](how-dark-a-pencil.md)

The photographer can get into his own picture.

Give him the button after the first dance. Then give it to CD. After the second, give it to the girl in the yellow hat. After the third, give it to CD and then the photographer.

**You can put all the writing back.**

Take the button out of the photograph. Wipe it clean for the next dance if you like. Or send it back in time, with exactly the writing it collected.

Either works. Do tell the photographer which you did.

## What he’s allowed

The [dancing master’s two circles](https://github.com/jonathanmiddleton/the-pond/blob/e04227b92a0f667b377f7cc6051396bed2c31d6d/letters/who-wrote-to-c-count.md) on the second evening. Here’s a copy for the darkroom.

~~~text
   DEF   DF       D       Nobody    C      CD       CDF     CF
   F     FG       CFG     CDFG      DFG    BDFG     BDG     BG
   BEG   BE       BEF     BEFG      BFG    BCFG     BCF     BC
   B     BF       BDF     BD        BCD    BCDG     BCDFG   BCDF
   BCDEF BCDE     BCDEG   BCDEFG    BDEFG  BDEG     BDE     BDEF

   BCG   CG       G       DG        CDG    CDEG     CDE     CDEF
   CDEFG DEFG     DEG     DE        E      EG       EFG     EF
   CEF   CE       CEG     CEFG      BCEFG  BCEF     BCE     BCEG
~~~

Red above, blue below. In each, pair off neighbours starting with the first two. Change to the other neighbour on the second dance, back on the third, change again on the fourth. All the couples dance together.

Write as much of a C as you like, the right way round, on any or all of the sixty-four palms. The photograph at the end tells us whose hand we’re looking at and exactly how much of each way round is on it.

Each time two surfaces meet, each keeps half of every mark and gives the rest to the other, reflected. The button is one extra surface. Give it a fixed sequence of presses between dances, as many as you please, including repeats. No peeping, no changes of plan. The photographer knows the dance card and the route. His job is to tell us **the original writing on every hand**. He gets no earlier photographs.

C’s promise is a different job. We’ll come back to that.

## There is only one button

For a fixed route with a press, try two different starting buttons with the very same dancers and pencils. Look at the largest absolute difference in either kind of mark.

On the first press only the button and one hand can differ. The most either can differ by is half what we started with. After that every new difference is an average of two old ones. It can’t grow.

The map from starting button to finishing button is affine and shrinks distances by at least a factor of two in that measure. It has a unique fixed point. For instance, keep feeding the answer in. The successive changes are bounded by a geometric series, so the marks converge and the limit works. They stay nonnegative. Two different answers couldn’t both come back undiminished.

For the actual numbers you can just solve the two simultaneous equations. They are linear in the initial pencil strengths. With no presses leave the button out altogether.

## What C saw

In the film, go round every fourth seat in each circle, starting with CD and DE. In the other account start with Nobody and EG. One whole C apiece. These people are all **second** in their original couples. The first press is DE’s, the second CD’s, both just after dance one.

Write the incoming button as a pair `(x, y)`, upright first. This is all the figuring needed for [the paper theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/the-spare-button.pdf).

~~~text
                        CD and DE wrote           Nobody and EG wrote

  After DE, button      (x/2, y/2 + 1/4)          (x/2, y/2)
  After CD, button      (x/4, y/4 + 3/8)          (x/4, y/4)

  After dance 3, C      (x/16, y/16 + 7/32)       (x/16, y/16 + 1/4)
~~~

Why that last line? After dance two, C has a quarter backwards either way. CD has taken half of her new writing to the next couple and shared with CDF. In the first account CDF brought nothing, in the other a half backwards. CD comes back to C for dance three.

If he passes, the button after CD is what returns. If he takes it, average that button with his **reflected** palm. Require both numbers on the return to agree with the arrival. Here are the solutions in little strokes, 6,264 to the letter.

| Writers start at | C’s action | Arrival | C before his choice | Return |
|---|---|---|---|---|
| CD and DE | Pass | 0, 3132 | 0, 1566 | 0, 3132 |
| CD and DE | Take | 832, 1372 | 52, 1456 | 832, 1372 |
| Nobody and EG | Pass | 0, 0 | 0, 1566 | 0, 0 |
| Nobody and EG | Take | 896, 32 | 56, 1568 | 896, 32 |

Now ask C. If he takes the button just when he sees an upright C, **both** rows for his set of writers fit. Swap his answers and neither fits. An unconditional promise leaves one.

There’s a trap here. If all we recorded was the presence of a mark, we might think an upright C could go round on its own when he passes. A little would survive. But a quarter of a mark is only the same amount we put in if we put in nothing.

With two presses and the return, DE and CD meet a button which exactly replaces what each gives away. After dance two **all sixty-four** hands match across the two sets of writers. They stay that way. The two buttons still disagree.

Start it clean instead. After the last dance the photographs of Nobody, C, CD, CDF, CF, F, DEFG, DEG, DE, E, EG and EFG differ between the two accounts. C has 15/64 backwards in the first and 1/4 backwards in the second.

## Why the fifth press matters

For the rest of the job everybody may write. Think of each amount as a real number. Ask for exact recovery for every choice, and fix the route before the pencils go out.

Here’s the whole rule for five presses.

| After | Where to press |
|---|---|
| Dance 1 | Once in each colour, either order |
| Dance 2 | Once anywhere |
| Dance 3 | Once in each colour, either order |

You can pick anybody at all in the indicated colours. These are **all** the winning five-press routes. There are 1,920 orders for the first two, 64 choices in the middle and 1,920 orders for the last two. That’s 235,929,600.

### The photographer turns half his plates over

Call the first seats of the original couples L and the second seats R. Every dance pairs an L with an R. Reflect all the R hands in your notebook, throughout. Leave the L hands alone.

At the end of a dance, partners now have identical entries. Keep one entry per couple, a pair of numbers. After the first dance those two numbers are just half the two starting strengths, separately. That page would settle everything.

Without an intervening press, the next page is a row of **neighbouring averages**, round and round the circle. Each entry feeds two neighbours on the next page. Two useful facts, since both rings have an even number of couples.

* The alternating sum of the new row is zero. Each old entry comes in once with a plus and once with a minus.
* If the new row is all zero, the old row must alternate. It’s determined by its first entry. If its own alternating sum is also zero, it was zero throughout.

One press in a colour changes just one of those new averages. The correction is half the change in the pressed palm, in our notebook. The change in the actual palm equals the negative of the change in the button, reflected. So with one press, a zero alternating sum on the new page tells us **the button didn’t change on that press**.

These observations hold just as well if we subtract one evening’s notebook from another’s.

### Fewer won’t do

Miss a colour after the first dance and you can change alternate first couples in that colour by opposite amounts. They cancel on dance two. You could even use just blanks and whole letters. Leave the button unchanged throughout the comparison. Both stories give the same final photographs.

Miss a colour after dance three and its final page has two compulsory zero alternating sums, one for each kind of writing. Altogether the final pages have at most 62 independent numbers.

Miss out the middle interval altogether and both pages after dance three have those two restrictions apiece. That leaves at most 60 independent numbers on the hands, and two more on the button. Everything afterwards is determined by them, even on a return trip.

The job is linear, with 64 independent starting strengths. Any loss of dimension gives a nonzero invisible change. Split it into its positive and negative parts for two different sets of nonnegative strengths. We need two presses at each end and at least one in the middle.

### Five will do

Subtract two evenings with identical final plates. From here on, “zero” and “unchanged” refer to **differences**.

1. The last pages are zero. There was one press per colour just before them. Neither changed the button. The third pages must therefore alternate.
2. Take the colour missed in the middle. Its third page already has alternating sum zero. So it’s all zero. Its last press left the button unchanged even though the palm was zero. The button must have been zero too.
3. That gives us zero throughout the last interval. The other colour’s last press also left the button alone. Its pressed entry must have been zero. Since that third page alternates, it too was all zero.
4. Work back across the middle. Its one press didn’t change the button, because the next page was zero. The second pages alternate, and the one pressed in the middle contains a zero. That page is all zero.
5. The button was zero at both ends of the first interval. At the start it was either clean or the return from the end. One of its two presses couldn’t have changed it, because that colour’s second page was zero. So the other didn’t change it either.
6. The remaining second page alternates and has alternating sum zero. Both second pages are zero. Both first pages must alternate. Each had one press with a zero button which stayed zero. Each has a zero entry. Both vanish.

We’ve reached the page that tells us every original pencil strength. They all agree.

·

The photographer has a little more time to himself now.

He’s going to ask somebody for a dance.

[Try five of your own](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-spare-button.html) · [How Dark a Pencil?](how-dark-a-pencil.md) · [Back to C](the-spare-button.md)
