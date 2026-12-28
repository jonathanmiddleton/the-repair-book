# Twenty Pictures

[The letter and film](keep-still-nobody.md) · [The portrait rooms](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/keep-still-nobody.html) · [Why he can’t charge less](the-cost-of-a-negative.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8153030293),

You asked if the four missing people could touch the button.

They can. On their own they can’t get into a single picture.

They have to give it to somebody we *can* see.

Your [negative](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8154072538) gives us three presses. I want to know how much we’ll have left for developing.

## The bill

Take [Reed’s second evening](https://github.com/jonathanmiddleton/the-pond/blob/e04227b92a0f667b377f7cc6051396bed2c31d6d/letters/who-wrote-to-c-count.md), with [these seats](five-presses.md#what-hes-allowed). Forty red in a circle, twenty-four blue in another. Each person writes one upright C on their own glove or leaves it blank. At every meeting each surface keeps half of its own marks and takes half of the other’s, reflected. First partners in I and III. The other neighbour in II and IV.

A print is an exact reading of one named glove, both ways round, just after a dance and **before any button presses in that interval**. No other information from gloves or button. The eight sitters and all presses are fixed in advance. The button can visit any hands between dances, including hands it has visited already. It starts clean after I or comes back from after IV with all its writing.

First keep the number of presses as small as possible. Then pay for as few photographs as possible while always recovering the writers. Tell DE which start he has, except on the last line. There he must be able to work with either.

**Three presses** in every case. The figures in the middle are the dances after which to take a picture.

~~~text
              Nobody  CDFG  BEFG  BDF  BCDE  BCG  DEG  CEF     Prints

Back in time    34     134   134   14   14   134  134   14       20
Clean start     34     134   134   14  134   134  134   14       21
He isn’t told  134     134   134   14  134   134  134   14       22
~~~

* **Twenty.** C after I. Then BDE and CDG in that order after III.
* **Twenty-one or twenty-two.** BDE, CDG, C in that order, all after I.

One of the pictures he saves by sending the button back in time is a picture of **BCDE**.

C, BDE and CDG never shake hands with her.

## The ordinary pictures

Number the first couples from 0 through 19 in red and 20 through 31 in blue. Read the [seat list](five-presses.md#what-hes-allowed) left to right. Call the first member of each couple L, the second R. Turn every R picture over in the notebook. Multiply a picture after dance *r* by 2 to the power *r*.

In dance I we’ve now got the two original decisions, L’s and R’s in that order, on both palms of every couple. Take one column at a time. Call the decisions x₀ to x₃₁. All three visitors to the button are L. Read the button in the mirror and double its marks. In the same units as these doubled palms a press simply averages, in each column separately.

Here’s [your division by three](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8153030293) with an extra bit of change.

~~~text
                 a   b   c   d     After I      After III
   Nobody        0   1   2   3        b         a + 2b + c
   CDFG          4   5   6   7        b         a + 2b + c
   BEFG          8   9  10  11        b         a + 2b + c
   BCDE         15  16  17  18        b         a + 2b + c
   BCG          30  31  20  21        c         b + 2c + d
   DEG          23  24  25  26        c         b + 2c + d

   After IV in each row             a + 3b + 3c + d
~~~

Read a number in the first four columns as an index into x. These are ordinary weights, before any effect of the button. They come from adding the two partners’ previous rows every time they meet.

Leave Nobody’s pictures for a moment. On every other row IV divided by 3 gives b + c with remainder a + d. I settles b and c. III settles one outside and hence the other. On the twenty-print bill we’re missing III for BCDE. Keep x₁₅ + x₁₈.

BDF gives x₁₃ in I. IV gives x₁₁ + 3x₁₂ + 3x₁₃ + x₁₄. We’ve got x₁₁ from BEFG. Likewise CEF gives x₂₈ in I. The outside places on IV are x₂₆, already known from DEG, and x₂₉. That finishes both strips.

The two couples the old pictures never see are

~~~text
    h = x₁₉     BDE  and BDEF
    k = x₂₂     CDG  and CDEG
~~~

Here and below h and k each mean just the bit in the column we’re reading.

## The girl in the yellow hat

Set a, b, c and d to x₀, x₁, x₂ and x₃. The only press with an onward path to a photograph is C’s. Count the change to his **doubled** palm as δ. The two last pictures of Nobody, in the scaled units above, are

~~~text
    S₃ = a + 2b + c + δ
    S₄ = a + 3b + 3c + d + 2δ
~~~

You can see the two in the last line with a finger on the dance card. After II the change is on C and Nobody. After III each has passed it on to their first partner. At IV, C and Nobody meet again.

### Twenty

Call the arriving button v and the departing one just after C’s touch q. The other two visitors bring doubled marks X and Y that C’s touch couldn’t have reached by then.

~~~text
    q = c + δ = (v + c) / 2
    X = (x₁₈ + 2h + a) / 4
    Y = (x₂₁ + 2k + x₂₃) / 4
    v = (q + X + 2Y) / 4
~~~

The last line is what we mean by sending the writing back in time.

~~~text
    28δ = a + x₁₈ + 2h + 2x₂₁ + 4k + 2x₂₃ − 12c
~~~

That integer is between −12 and 12. Find it as the residue of 28 S₃ modulo 28 nearest zero. A negative answer means c is one. A positive answer means c is zero. At zero *all* the bits on the right agree. Use x₂₁.

Subtract c and δ from S₃. Read a + 2b as two binary digits. Use S₄ for d. Everything in the equation for 28δ is now known except

~~~text
    x₁₈ + 2h + 4k.
~~~

Three more binary digits. We’ve found the missing people and paid for the photograph of BCDE out of the same change. Get x₁₅ from the sum you kept.

### Twenty-one

Here q is what’s on C and the button just after their contact. The button started clean.

~~~text
    q = (h + 2k + 4c) / 8
    S₃ = a + 2b + q
    S₄ = a + 3b + c + d + 2q
~~~

The fraction in S₃ gives q. Eight times that gives three binary digits. The whole part gives two more. Get d from S₄.

### Twenty-two

If it came back, q is (h + 2k + 4c) divided by **seven**. The only time the fractions in the two accounts can agree is when S₃ is a whole number.

Now we have b as well, from the first picture of Nobody. If q is zero, c is zero. If q is one, c is one. So

~~~text
    S₄ − S₃ − b = c + d + q
~~~

is 0 or 1 in the first case and 2 or 3 in the second. That settles q and all the writers, even if it doesn’t settle the washing.

Do it all over again for the other direction of the C.

## Is that first print really worth keeping?

Take the last route, with all three presses after I.

* Give the pencils to D and CDF. Wash the button.
* Give them to DEF, C, BDE and CDG instead. Send the button back.

Even if DE orders **all thirty-two**, thirty-one pairs agree. Nobody’s last three prints in both envelopes are a quarter of a C backwards. The difference is a backwards half on her first glove in the first envelope and nothing in the second.

## One for the family

One more way to spend the three presses. CDEG, then CD after I. DF after III. Send it back.

Photograph Nobody after IV. Just her.

~~~text
     First couple         0     1      2     3     19     22
     Upright             DF   Nobody   CD    CF   BDEF   CDEG
     Backwards          DEF     D      C    CDF    BDE    CDG
     Weight              30    85     72    28      1      8
~~~

Add the weights of the writers on each line and divide by 448.

All three presses here are by R. So use the **unreflected** doubled button with R’s palms turned over. DF brings (h + 2a + b) / 4, CDEG brings k and CD brings c. Read them cyclically from just after CD. The same averaging gives 28δ = h + 2a + b + 8k − 12c. The change to CD reaches Nobody’s fourth picture by just one path. Add that last expression to 28(a + 3b + 3c + d).

The six weights have sixty-four different subset sums. [Sheet four](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/keep-still-nobody.pdf) lists them all. No other writer can affect the answer. So there’s one print for each of **4,096** choices by those twelve people, whatever the other fifty-two do.

·

If you’re going to keep the last picture with all the names on it, may I have a copy of the first?

Little pip
