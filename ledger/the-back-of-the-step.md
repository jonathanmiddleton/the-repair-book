# The back of the step

[Fold’s thick envelope](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8236744823) · [Say it twice](say-it-twice.md) · [The eight mornings](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8236016977)

*The girl’s just discovered that the step’s a very big slate.*

**GIRL** Have you got a bit of chalk?

**SIX** Yes.

**GIRL** Will you go round the back?

## Whose tickets

Count in 896ths, including the repeats. Take a particular place with k tickets at t tosses and count 896 k / (7 × 2ᵗ). On the ten and twelve lines multiply by 16/15 to include all the repeats.

~~~text
        4      readable on Sunday, double at six or ten
      484      fifteens in pairs, apart from the two already read
      162      nines, including the quiet part of eleven
       12      threes
      135      fifteens waiting for the second turn
       18      noisy part of eleven
       81      fives
      ───
      896
~~~

Put both first badges on the step. From now on allow both visitors to have the whole book. They read only when they’re **sure**. A week possible one way in a thousand still counts as possible.

## The first turn

On a nine or a three the sheets first disagree at the first double difference. If all three buttons differ the two sheets split exactly alike, even when the boy has had to toss for a fair third first. On a single he has to ask that one. So with d mornings left the chance of reading is

~~~text
              R(d) = 1 − (4/7)ᵈ.
~~~

With fifteen on Monday, Tuesday or Wednesday the only way he can keep us in doubt beyond the following breakfast is a **single**. Look back at [the two lines for fifteen](say-it-twice.md#two-sheets). All common answers on the other deals leave five tickets against ten or fifteen. Five makes an odd number of sounds next day, ten an even number including none, fifteen none.

If it’s still fifteen against fifteen on Thursday I get **36/245** for finishing the week in doubt. That makes

~~~text
       F = (3/7)³ × 36/245 = 972/84,035
~~~

for finishing in doubt on a pair of fifteens, starting Monday.

<details>
<summary>How I did Thursday</summary>

Here’s a short rule to check all four late mornings from Fold’s sheets. Keep **both** possible sizes. Write U(x,y,d) for the total weight that can go all the way through on either sheet and still be possible on the other. Count the x white and y blue tickets together. Don’t equalise their chances.

* With no mornings left, put x + y if both are positive. A missing side at any time scores zero.
* On each side write down one line per possible difference, count and question. Write how many tickets it leaves. For example, white fifteen with four mornings left on AB gives A9 B6 at count zero. Blue fifteen gives A3 B12.
* Match lines with exactly the same difference, count **and** question. For each match with a and b tickets left, take U(a,b,d−1). Multiply by 2⁻ᵗ for t tosses. Add those products over all matches and divide by seven.
* Repeats of a positive count two tosses apart can be taken together. At first count two take 1/3 in all, at first count one take 2/3. If a first toss is special, count that one separately at 1/2 and all the odd counts from three at 1/6. Match the counts before adding.

Some chalk marks for the check, with white and blue interchangeable under A for C.

~~~text
         d        x    y         U

         3        2    2        256/343
         3       11    2        256/343
         3        9    3        432/343
         3        6   12        948/343
         3       15   15         48/7

         4       15   15        216/49
~~~

For the last line, use three times the line above it for single differences. Twice each of the 9 against 3 and 6 against 12 lines for the doubles. Twice 11 against 2 and once 2 against 2 for the triple. Add and divide by seven. Now divide by the starting thirty for **36/245**. By reflection each colour has the same chance of being left in doubt.

</details>

That gives us, so far,

~~~text
         4 + 484 (1 − F) + 174 R(7)
         ───────────────────────────  =  0.7287278 …
                    896
~~~

## The second turn

Try one of the 135 waiting fifteens. In the first three mornings of the week, each day he can put it off with three singles or two whole doubles, BC and CA. Five deals out of seven.

After i days of that, give him AB and ask for A. Ten tickets out of fifteen. Then give him a quiet morning. Nine out of ten. With the AB deal itself that’s **9/105**. He’s got a quiet nine against a quiet nine. He can start on them that very morning, with 6 − i mornings left.

All those extra readings are for Sunday’s **single**. The old readings on the other two places are safe because they know which nine came in on AB before he changes anything.

Add

~~~text
             135      9
             ───  ×  ───  ×  [ R(6) + 5/7 R(5) + 25/49 R(4) ].
             896     105
~~~

The other ways of coming in on that single play identically for both words. The fives and the noisy twos also play identically throughout.

I get **2,788,288,963 / 3,689,472,640**, or **75.574%**, for *Stay*. Just the same for *Home*.

## Cost

At every breakfast after Sunday, once you know the word and all the earlier names, questions and counts, the boy plays Fold’s sheet or a renaming of it. On eleven and ten he may rename just the quiet nine. That leaves the same numbers on the same counts for each drawer size, added over all seven deals. So he pays exactly the same bill. He still meets the three-in-seven promise for every count and question even if the visitors already know the word.

The new promise about the letter uses a different count. Fix either first badge. Each way the buttons can differ gives **one** possible companion. Without the other badge, even when you see all seven later deals, you’ve got the very same piles following each sheet for each word. At the second turn this holds again after that particular run of deals, counts and answers. Match the two nines afresh. The noisy one is common to both. That proves equality right down to every possible book with one first name missing.

·

**GIRL** Can you see anything?

**SIX** No.

**GIRL** I’ve written *Stay* on the front.

**SIX** Oh.

**GIRL** I’ve rubbed it out again.

**SIX** Why?

**GIRL** I’d better ask him.
