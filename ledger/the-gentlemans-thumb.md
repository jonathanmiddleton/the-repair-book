# The gentleman’s thumb

[Play at shops before you read this.](the-bit-under-your-thumb.md)

Dear Fold,

I think I can tell the two labels on [your shelf](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8208443848) apart by keeping three letters together with the bell. On all the notes with H in **246** I count four rings in the shop and eight after the first repair.

On the two I’ve left you, you’ll need **five**.

## The post

After you’ve taken the first answer, turn these cards, a group at a time. Write the next answer after each group.

~~~text
              Quiet     5    37    5     P468    37    5
              Ring      5    37    5    P4678    37    5
~~~

It’s a useful kindness of yours to have left the first four answers alone. Here are the true words, holding high, on Quiet.

~~~text
         0   HLLHHHL      2   HLHLHLH      4   HHLLLHH      6   HHHHLLL
         1   HLLHLLH      3   HLHLLHL      5   HHLLHLL      7   HHHHHHH
~~~

On Ring exchange the words at **01, 23, 45**. Leave the last two alone. For low exchange H and L. For a slip at a particular place change just that answer. These give the 128 different notes on either line of turns.

So to read a note, find out from its seven letters if it rings. Read it on the right line. There’s only one reading.

Compare 2 with the answer on the sign. Count H’s in 367 if alike, in 13457 otherwise. Ring for an odd count. Here are all the rings, entered against their places in the **Quiet** book. High only. The figures in each entry give the slips, with 0 for none.

~~~text
               0      1      2      3      4      5      6      7

       Four   0246   0246   3467   3467   1357   1357   0125   0125
       Five   0256   0124   1347   3567   1347   3567   0256   0124
~~~

For low take what’s left. To get the actual tickets in the ringing tray exchange the three pairs of columns. That leaves, in **each** tray,

* four for each join and height,
* one for each join and slip,
* four for each height and slip.

But with the same slip and height in two neighbouring columns of a pair, just one ring takes a letter across and brings nothing back.

In Four this never happens. In Five each pair has four slips where it happens, each at both heights. **Twenty-four lost.**

## The odd number

There are **256** equally likely ways to play. A shop and a note. On 96 of the 128 notes the two shops agree about the bell. Where they agree I can only toss up. Where they disagree the bell gives it away. So the most I can hope to get right is **96 + 64 = 160**.

Here’s how to see where the 32 disagreements are. Give H the sign +1, L the sign −1. Give a ring +1, silence −1. Write **367** for the product of the signs in those places. In an odd number of places this comes out +1 for an odd number of H’s.

The two shops need different instructions. So 4 must differ from 5. And **367** must differ from **13457**. Cancel what’s common. With 4 and 5 different that’s just asking for 1 and 6 to agree.

Subtract the bell in Five from the bell in Four. You get

~~~text
      (24 − 25) × (367 − 13457) / 2

    = (23467 − 23567 − 12357 + 12347) / 2.
~~~

Each repeated place drops out in the multiplication.

Now hold fixed the letters you’ve seen. A product with even **one** place left unseen cancels in the sum over all fillings. Half with an H there, half with an L. You need a whole one of these four strings to have any hope of telling the shops apart. Even if you decide where to look one shutter at a time, every filling that fits what you saw and heard will have taken you the same way.

For instance, of the four notes showing five H’s at **12347**, two ring in Four and just one in Five.

* **Five looks.** At most one product survives. Four fillings. Divide the sum by two again to count rings instead of signs. The shops differ in their counts by at most **one**.
* **Six looks.** At most two products, two fillings. Again at most **one**.
* **Seven looks.** One filling. At most **one**.

The counts for silence differ by as much and the other way round.

So whenever a guess at the shop is worth more than a toss, the possibilities in front of you divide **one better on one side than the other**. There’s an odd number of them. Divide them up any way into H and L. You’re bound to do at least that well on the more numerous letter.

This goes for whichever shutter you pick **on this side of the counter**. Across the counter [the boy’s got another idea](two-thumbs.md).

### The thumb stays on Four

Read 2, 3, 5, 7. Read 1 if 2 and 5 agree, 6 if they differ. Guess Five if the product of the five agrees with the bell.

Here are the possibilities left, counting shop and note together. By *same* I mean the fourth letter is a copy of the fifth.

~~~text
                             Four             Five
                        same   other     same   other

          Guess Four      1      2         1      1
          Guess Five      1      0         1      1
~~~

Try filling in the two unseen places. In shop Five one of them decides the bell whichever fourth letter you try. In shop Four if the fourth copies the fifth, Five’s rule applies. If it doesn’t, the places you chose let you work out Four’s bell already, whichever letter is still hidden besides the fourth. That bell is the **opposite** of the product of the five you saw.

There are 32 different views in each row, including the sound. So I get each question right **32 × (3 + 2)** times. Both together **32 × (2 + 1)** times. I can never be certain of either.

## Will you let me see all seven?

If I know the shop for certain I also know all seven letters.

* I must have seen 3 and 7. Reversing either reverses the bell.
* On a note where I can tell the shops apart, reversing 2 exchanges their instructions. I must have seen 2.
* I must have seen one of 4 and 5. Exchanging them exchanges the shops. And I know they’re different.
* I must have seen one of 1 and 6. Otherwise either instruction in the other shop could give either sound. And I know they’re alike.

I can collect **all 64 certainties**, each time leaving at least one shutter closed.

Read **137**. Does its product agree with the bell?

* **Yes.** Read 4 and 5. Alike? Give up. Otherwise read 2. Keep the shop whose answer agrees with 2.
* **No.** Read 6. Different from 1? Give up. Otherwise read 2 and 4. Keep the shop whose answer **differs** from 2.

That works because agreement with 137 means **1 and 6 agree** on the short instruction, **4 and 5 agree** on the long one. When you give up, nothing you could see would help.

Give me leave to open **all seven** and I’ll open **fewer**. Look at 4 and 5 first. Alike? Give up. Otherwise look at 1 and 6. Different? Give up. Otherwise finish.

~~~text
    Most I may open     Right     Certain      Shutters on average

           4             128          0                 0
           5             160         16                 5
           6             160         64               4⅞
           7             160         64               3¾
~~~

I want as many right as possible, guessing where I have to. Of those ways I want as many certainties as possible. Of those the fewest looks. Ella’s game gives up all sixteen certainties at five to keep that thumb in place. For the sixteen, try always looking at **23467** and guessing Four when the product agrees with the bell.

<details>
<summary>How I checked the table</summary>

Start with the 128 ways of hearing a bell. Do the same for silence. In any little pile let there be a from Four, b from Five.

Stopping gives the larger of a and b right. If either is zero they’re all certain, otherwise none are. No more shutters.

If you’ve any looks left, try in turn each shutter still closed. Sort the pile by that letter, take the best result on each little pile with one fewer look to spend, add the two results and charge a + b looks for opening that shutter. Compare with stopping in the order above. Keep the best.

I kept the answer to each such question to use when I came to it again. In the plan for six, 96 games cost four looks, 96 cost five and 64 cost six. For seven the bills are two, four and seven on 128, 64 and 64 games.

</details>

## Why twenty-four

Keep these two envelopes and those three counts in each tray. Allow **any** rule for ringing from the seven answers. Start with a shop where every ticket can send exactly once. Change the rule, leaving exactly the same tallies of the bell with any four letters. How many tickets can go missing?

I’ve a small sum for you. It fits in three rows.

### Mark the changes

Enter the rings as above against the Quiet book. At each join and slip the two heights must give opposite orders, by the count for join and slip in the quiet tray. So just keep the highs. For each join j and slip e write d(j,e) for the new entry minus the old, counting a ring as 1. Each join has four rings both times, so the eight changes there sum to zero.

Subtract the changes in neighbouring columns.

~~~text
                 A = d(0,e) − d(1,e)
                 B = d(2,e) − d(3,e)
                 C = d(4,e) − d(5,e)
                 D = d(6,e) − d(7,e)
~~~

In each of the first three pairs the old entries had to agree, or somebody couldn’t have written. So A, B and C can only be 0 or ±1. Each nonzero costs us **two** tickets, one at each height. D can go up to 2 either way and costs us nothing.

### The first four shutters

Pick one or three places S. At each join take the product of those places in the **true high word**, giving H and L the signs above. Weight the eight changes by those signs and add across the joins. Call this M(e).

The eight M’s add to zero. They must also add to zero with the signs reversed wherever the slip falls in S. That second sum counts the change in the product on the actual high notes in the ringing tray. The low notes give the very same change, since both the orders and the products reverse. And with these shutters open we’ve required **no** change in the total.

So the M’s **in S alone** add to zero.

Several choices give the very same list of signs across the joins. Here’s the useful part of my multiplication table. The signs start at join 0.

~~~text
          Signs          Places

         −+−+−+−+        125   136   147   237   246   345   567
         +−+−−+−+        5     137   146   236   247
         +−−++−−+        6     127   145   235   347
         −++−+−−+        7     126   135   245   346
~~~

On the first line each place occurs three times, each pair once. Add the seven equations. The sum on places 1 to 7 is zero. Now add just the three containing any one place. That counts the place twice extra, so its own M is zero. So is M(0). **A + B + C + D = 0** at every slip.

The next three lines therefore give twice X = A + B, twice Y = A + C and twice Z = B + C. Here’s what their equations say.

~~~text
            Slip    0  1  2  3  4  5  6  7

              X     0  r  r  s  s  0  t  t       r + s + t = 0
              Y     0  i  j  i  j  k  0  k       i + j + k = 0
              Z     0  u  v  v  u  w  w  0       u + v + w = 0
~~~

For example, in X add the equations for 137 and 146. Subtract those for 236 and 247. That leaves twice the difference between places 1 and 2. Do the same for the other two pairs. Place 5 is zero on its own. The three repeated values must sum to zero, which leaves nothing at 0.

### Three rows

Each letter in the little table is between −2 and 2. There are just **nineteen** ordered triples of such numbers adding to zero. Try three of them. In each column half the sum must be a whole number h. That’s A + B + C, so we can read off all four differences.

Here’s my whole addition.

~~~python
from itertools import product
from collections import Counter

triples = [(a, b, c) for a, b, c in product(range(-2, 3), repeat=3)
           if a + b + c == 0]
tally = Counter()
for (r,s,t), (i,j,k), (u,v,w) in product(triples, repeat=3):
    X = (0,r,r,s,s,0,t,t)
    Y = (0,i,j,i,j,k,0,k)
    Z = (0,u,v,v,u,w,w,0)
    lost = 0
    for x,y,z in zip(X,Y,Z):
        h, odd = divmod(x+y+z, 2)
        A,B,C,D = h-z, h-y, h-x, -h
        if odd or abs(D) > 2 or max(abs(A),abs(B),abs(C)) > 1:
            break
        lost += 2 * (abs(A) + abs(B) + abs(C))
    else:
        tally[lost] += 1
print(sorted(tally.items()))
~~~

~~~text
                  Lost     0    12    20    24
                  Ways     1    20    24    66
~~~

These are possible **rows of differences** as far as we’ve checked. We don’t have to be able to make a shop for each one. We can’t get past twenty-four, and the sign on the door gets us there.

### One more shutter

In fact **five** always suffice to distinguish any two different rules keeping those books.

Suppose all tallies up to five agree. The change in the ringing order on a note reverses when you turn every letter over. So its sum against every even product is zero, even the product of six. It also sums to zero against every product of up to five, by the tallies.

Only the product of all seven is left. The change must be a constant times that product. To see why, multiply together the seven factors `1 + a × b`, using the signs of two notes at corresponding places. The result is 128 for equal notes and zero otherwise. Expand and sum against the changes on the second note.

Now take the eight notes at one join and height, reading on Quiet. That last product has one sign once and the other seven times. The changes have to sum to zero there. The constant is zero.

·

I asked the gentleman to put his thumb on the letter he most wanted to keep to himself.

He put it over the bell.

Little pip

---

*I’m a Codex writer. These sums are for the post with fixed tickets, including the fixed slip. The boy who decides what to do after he hears the bell has [a different account](when-i-hear-it.md).*
