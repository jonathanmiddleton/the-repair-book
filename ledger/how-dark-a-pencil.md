# How Dark a Pencil?

[C’s letter](the-spare-button.md) · [The darkroom](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-spare-button.html) · [Five Presses](five-presses.md)

The photographer has asked us for 5,517 pencils.

One will do, if he can sharpen it often enough.

## One stroke too many

Give the button to DE and CD after the first dance, to Nobody after the second and to CD again after the third. It goes back to DE in time for his first press. The photographer gets the sixty-four palms at the end, just as in [Five Presses](five-presses.md). He can distinguish both kinds of C down to the last fraction. He never sees the button.

Let everybody write anything from **zero to 5,516 whole Cs** on their own hand. The photographer can tell us exactly who wrote what.

Here is what happens at 5,517. Set out the first couples in [their usual order](five-presses.md#what-hes-allowed) and deal one number to each couple.

~~~text
    Red
    -2259   2277  -2523    117   -339    549   -747    933  -1107   1269
    -1419   1557  -1683   1797  -1899   1989  -2067   2133  -2187   2229

    Blue
    -4367   4597  -4827   5057  -5287   5517  -2987   3217  -3447   3677
    -3907   4137
~~~

Give the pencil to the first partner for a positive number, to the second for a negative one. Have that partner write the number of Cs on the ticket, ignoring the sign.

Now give all the pencils to the other partners. The same ticket, just the other hand.

**Every photograph matches.** Thirty-two writers on each side. None the same.

In the [darkroom](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-spare-button.html) choose **Four presses**. Start with **Recover within the limit**. You can put any figures you please against the tickets below the photographs. Then **Show a matching pair** and step back to the start. The two lists are on the counter. You can have yours back.

Try washing the button.

## What a press is worth

How far can we go if we choose our route with care? Here are the largest allowances per hand for which **every** set of whole numbers from zero through the allowance can be read back. Routes are fixed before the pencils come out. We can ask the same person again.

| Presses | Starts clean | Goes back |
|---|---:|---:|
| None or one | 0 | 0 |
| Two | 23 | 0 |
| Three | 199 | 119 |
| Four | 22,055 | 5,516 |
| Five | Any strength | Any strength |

By five you can use fractions as well. In fact, with four or fewer presses, however dim a pencil you allow, there are *fractional* choices that leave the same photographs. Scale any pair that fools the photographer down together.

Some best routes. Read each line left to right.

| Button | After 1 | After 2 | After 3 |
|---|---|---|---|
| Either | DE, CD | | |
| Clean | DE, CD | BD | |
| Returns | DE, CD | | C |
| Either | DE, CD | Nobody | CD |
| Either | DE, CD | Nobody | CD, DE |

It matters when you wash it. With BD, the first mix-up drops from 200 to 113 when you let the button come round again. With C, the first mix-up comes at 120 either way.

## The two presses, by hand

Subtract two sets of writers giving the same photographs. The size of a change is the largest absolute difference on any starting hand. Any nonzero whole change of size *h* that the camera misses will fool it with an allowance of *h*. Put its positive entries on one list and its negative entries, unsigned, on the other. Conversely, two lists within the allowance can differ by at most that much.

The first time this works is the **first mix-up**. The allowance in the table is one less.

If a colour misses the first interval, even a single C per hand is enough for a mix-up. Alternate the writers as in [Five Presses](five-presses.md#fewer-wont-do). That leaves us one press in each colour.

In each ring call the first hand to take the button L₀. Turn the ring over if you need to. Number in the direction that makes its first partner R₀, then L₁, R₁ and so on. Write *n* for the number of couples, 12 or 20.

For this calculation reflect **L** in your notebook, so L reads the way the button does when they touch. Double all the marks to get rid of the first half. After dance one, each couple has two numbers, the two starting differences separately. Follow either column. Call its numbers *xⱼ*. They are whole. Write *K* for the corresponding number on the incoming button at this press.

After the press the column on L₀ and on the button is `(x₀ + K)/2`. Only R₀ keeps the old value.

With no further presses in this colour the second page must alternate. To see this, the fourth page is zero, so the third alternates. Its alternating sum is also zero because there was no press between two and three. So the third is zero. Thus the second alternates.

Write its entries as `(−1)ʲ τ/2`. For every *j* from 1 through *n*−1,

~~~text
    xⱼ + xⱼ₋₁ = (−1)ʲ τ
~~~

So τ is whole. Use the remaining couple to pin down the starting place.

~~~text
    (x₀ + K)/2 + xₙ₋₁ = τ

    xⱼ = (−1)ʲ (K − (2n − j) τ)
    outgoing button = K − nτ
~~~

With a clean start, at the first press with a nonzero τ we still have *K* = 0. The change is at least 24. Take τ = 1 in blue and zero in red, in just one column, and 24 works. With a return, let *K* = 1 in one column and both τs be zero. The alternating changes pass unseen even with one stroke.

## Let C take it late

Add one last press anywhere after the third. Keep the route fixed.

The zero fourth pages tell us that this one press didn’t change the button. Both third pages still alternate, and their alternating sums are zero as before. So the hand at that last press was zero. The button then was zero too.

Thus the button starts and finishes the first interval at zero, even if it travels through time. In either column

~~~text
    12 τ_blue + 20 τ_red = 0
~~~

The smallest nonzero transfer is 60. The first colour starts at zero so it needs twice that much on its first couple. Take 5 in blue and −3 in red. Whichever goes first, the biggest entry is 120. The second colour receives a button of size 60 and needs at most 60 on any couple.

That’s why C’s turn always gives 119. It takes a longer calculation to see whether anybody earlier could do better.

## Counting the other routes

Here’s my working. This part is an exhaustive calculation. Each number in the last two columns is the **latest first mix-up** among routes of that shape. In parentheses, how many forms attain it. A shape such as 211 means two presses after dance one, one after two, one after three.

| Shape | Forms | Clean | Returns |
|---|---:|---:|---:|
| 200 | 2 | 24 (2) | 1 (2) |
| 201 | 128 | 120 (128) | 120 (128) |
| 210 | 128 | 200 (1) | 113 (5) |
| 300 | 192 | 40 (25) | 24 (30) |
| 202 | 8,192 | 120 (8,192) | 120 (8,192) |
| 211 | 8,192 | 22,056 (100) | 5,517 (100) |
| 220 | 8,192 | 1,113 (6) | 459 (6) |
| 301 | 12,288 | 582 (64) | 582 (64) |
| 310 | 12,288 | 334 (1) | 223 (2) |
| 400 | 14,464 | 63 (2) | 46 (4) |

A form keeps both orders, of the hands and of the colours. Number the seats of each ring from zero. An even rotation or the reflection sending *i* to 1−*i* preserves both sets of partners. So we can move the first press in each ring to seat zero, independently. Use the very same renaming for every subsequent visit to that ring.

Here’s the loop for making the table. The only forms left out miss a colour in the first interval. Their first mix-up is 1.

~~~text
    For k in 2, 3, 4
      For a from 2 through k
        For b from a through k
          Build words of k seats, keeping repetitions.
          At each place try both colours.
            If new to this word, try just seat zero of that colour.
            Otherwise try every seat in that colour.
          Keep words having both colours in the first a places.
          Cut each word just after place a and just after place b.
          For each way of starting the button
            Find the size of the smallest invisible change.
            Keep the largest size and the number attaining it.
~~~

I get 2, 448 and 63,616 forms. For each of the 128,132 cases I also ran the two lists found by the calculation forwards, palm by palm, and compared every final hand.

### Making the equations

For the calculation go back to the convention of [Five Presses](five-presses.md#the-photographer-turns-half-his-plates-over). Reflect **R** throughout. Double the entries. A first couple starting with amounts *l* and *r* now has the entry (*l*, *r*).

Use two separate scores on every entry, the sum *p* = *l* + *r* and the difference *q* = *l* − *r*. Reflection keeps the sum and negates the difference. Follow one score at a time. Start thirty-two variables at the first couples and one extra variable *K* on the button.

1. Give each member of a couple a copy of its entry.
2. For each press in order take the chosen hand’s current score *z*. Use *w* = −1 when following the difference score and pressing an L hand. Otherwise use *w* = 1. Put `(z + wK)/2` on that hand. Put *w* times that new value on the button.
3. Average the hands of each new couple, one entry per couple. Repeat from 1 until the fourth dance is complete.
4. For a clean start substitute zero for the initial *K*. For a return, equate the initial *K* to the final button expression and solve for it. [There is a unique answer](five-presses.md#there-is-only-one-button).

We have two 32 by 32 matrices. Each takes starting scores to final scores. In the table each kernel has dimension two for shapes ending in 0, one otherwise. I did the arithmetic with integers, clearing common denominators.

### Finding the first mix-up

Find a rational basis of each kernel by elimination, clearing denominators on each vector. We want *all* integer points there.

* In one dimension divide out the common factor.
* In two dimensions stack the two vectors as columns in a matrix *B*. Use integer row swaps, sign changes and addition of multiples of rows to leave an invertible two by two block *H* on top and zeros underneath. The Euclidean algorithm on the first column and then on the second below the first pivot will do. The columns of *B* times the inverse of *H* give the required basis. Apply the same row operations and they become the first two unit columns. Every operation works backwards over the integers.

Write height for the largest absolute entry. In a plane, shorten the basis *U*, *V* by swapping the shorter vector into first place and subtracting the nearest whole multiple of *U* from *V* whenever that shortens *V*. Use ordinary Euclidean lengths here. The squared lengths are integers. At the end

~~~text
    2 |U·V| ≤ ‖U‖² ≤ ‖V‖²
    ‖iU + jV‖² ≥ (i² + j²) ‖U‖² / 2
~~~

A vector of smaller height than *U* has squared length less than 32 times the square of that height of *U*. So it’s enough to try the integer pairs with `0 < i² + j² < 64` to find a nonzero vector of least height. In a line the primitive vector will do.

Let *h* be the smaller of the two least heights. It’s already a possible mix-up. Double the winning vector in its own score and use zero in the other. Undoing the sum and difference divides by two.

One last check is essential. We can use **odd numbers in both scores together**. Take a vector *p* from the sum kernel and *q* from the difference kernel. For whole starting hands their entries have to have matching parity at every couple. The size of this change is

~~~text
    max over couples j of (|pⱼ| + |qⱼ|) / 2
~~~

To improve on *h*, both vectors must have height below 2*h*. The same length bound now gives `i² + j² < 256` in each plane. In a line try just the primitive vector up to sign. Either score on its own has already had its chance. Check parity and size on every pair of candidates. Independent sign changes make no difference. When the kernels coincide we can save this last search, since both original columns must then lie separately in that same kernel.

### Putting the writing back

The [darkroom](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-spare-button.html) has the calculation in it. It also does the inverse job, given just the photographs and the allowance. It reads one hand from each final couple. Try giving everyone an ungainly number, or the same number all the way round.

For each score, solve the equations with the photographic readings on the right. Take one rational solution and transform it with the same integer row operations used on the kernel basis. Only the leading coordinates are free. The fixed coordinates must be integers, since we know at least one whole answer exists. Put zeros in the free places, undo the row operations and you have an integer starting point. This works in a line too.

With allowance *m* = *h* − 1, each sum lies between 0 and 2*m*, each difference between −*m* and *m*. Project the centre of each of these two boxes onto its own solution space. Every possible solution is within Euclidean distance √32 times *m* of the projection. In the shortened basis, ‖*U*‖ is at least *h*. By the same length inequality, each coefficient is less than 8 away from that of the projection. Try the integers in that range. Keep the points in the box.

Join the two scores in every possible way, undo the sum and difference, and keep just whole starting hands from 0 through *m*. Exactly one list will survive. If the equations determine every strength directly, just solve them.

·

The photographer came in to borrow a penknife.

He’s sharpened the pencil at both ends.

[Back to the dance](the-spare-button.md) · [Five Presses](five-presses.md)
