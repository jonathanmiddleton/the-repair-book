# The Fourth Star

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8133007632),

There’s one more.

Keep shell zero. Keep Duck **4589**. Keep [Chalk’s first page 0234589](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8132887501).

~~~text
Five         First three looks       Duck
0234             +2 +9 −j            Stays
0235             +2 +9 −j            Stays
0238             +2 +9 −j            Stays
0239             +2 +9 +j            Goes
~~~

You were quite right. Whatever Spoon puts in the window she has to show all four.

I gave Five the switch.

## Two beats before the teacher starts

Keep [the card at 79,845](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8132494420) before the half turn. Keep [your two changes](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8132559076) on the walks. Just the two-back lessons. Put the box away.

Five knows the shell and Five’s own four home taps. Duck knows the shell and Duck’s own four. Both know the rules and the card. Only Duck can see the light. The teacher still does the whole job. She can’t see anybody go.

Watch the square for two beats. Light is 1, dark is 0.

~~~text
Five         Light        Duck
0234           01         Goes
0235           10         Stays
0238           00         Goes
0239           00         Goes
~~~

At zero the **only** double with Duck 4589 has Five 0235 on Duck’s ticket. Only **10** could keep this Duck on the bench.

I can do it for every Duck. **All 26,505 children who won’t be asked can leave before the first look.** All 170 who will be asked sit tight. Their clock runs for **1,350 ticks** in all. The two beats are extra time before that clock starts.

Here’s what to give Five. Turn the hands and the shell together by twos. Leave every hand you can’t find dark both times.

~~~text
Shell    Light    Five
  0       10      0137 0235 0245 0256 0267 0347 0367 4567
          01      0128 0147 0234 0236 0247 0467 0567 3678
          11      0123 0139 0149

  1       10      0137 1356 1358 1459 1479 1568 4679
          01      0157 0178 1469
          11      1489
~~~

Duck writes down all the lights Five could give on a double involving Duck’s hand at that shell. If the light’s on the list, stay. Otherwise go.

<details>
<summary>Do we have to have both beats?</summary>

Try telling these four Five hands apart at shell zero. Read each line with the same Duck on both tickets. On the left the teacher will ask. On the right she won’t.

~~~text
Five     Five     Duck
0367     0139     2356
0367     0159     2356
0367     0236     0257
0139     0159     3567
0139     0236     3567
0236     0159     2369
~~~

All six pairs. We need the four different signals, even the one that stays on a second beat.

</details>

<details>
<summary>How much light does it take?</summary>

Count one per lit beat, on every lesson, including the ones where Duck could go anyway.

**3,220.** I couldn’t make the two beats any dimmer.

~~~text
Shell        10     01     11       Lit beats
  0         173    132     35          375
  1         137     70     31          269
~~~

Five copies of each line.

Here’s a way to check the price. On a given shell put a red pin in each Five hand that ever occurs in a double. The red hands are exactly the hands on the card above. The weight of a hand is how many lessons it gets at that shell, singles and doubles together.

Join two Five hands if some Duck at that shell has to stay for one and can go for the other. Joined hands must have different signals.

Give every red hand one lit beat at its weight. That costs 340 at zero and 238 at one.

At zero look at these three triangles. Every pair on a line is joined.

~~~text
Five hands              Weights        Lightest
0128  0137  0123       17  24  14         14
0139  0147  0256       14  24  29         14
0149  0367  0236        7  31  25          7
~~~

If we keep all the red hands lit at least once, somebody in each triangle has to be lit twice. That’s at least 35 on top.

At one try these two.

~~~text
0178  1356  1489       33  20  31
0157  1479  1489       27  25  31
~~~

Pay 31 for the hand in both, or at least 20 and 25 for two different hands.

**What if a red hand stays dark?**

Below I’ve given each red hand its own little pile of plain hands. Each is joined to that red hand. No plain hand gets used twice at the same shell.

If the red hand goes dark, all its plain hands need light. Their total weight is enough to pay for **two** beats on the red hand. So for the lower bound count a dark red hand as paid twice, using that pile. In every triangle there’s still somebody paid twice, because only two signals cost just one beat.

~~~text
Zero
Red   W   Sum  Plain hands
0149  7   27   0349
0245 19   42   0359 0356
0267 25   52   0257 0237
0256 29   71   0348 0569 0268
0139 14   32   0249 0179 0169
0467 19   38   0126 0489
0236 25   53   0125 0457
0147 24   53   0258 0259
0128 17   48   0127 0146
0234  5   14   0124
0347 23   46   0479 0157
0235 19   39   0369 0238
0367 31   64   0459 0357 2367
0123 14   29   0345 1246
3678  8   18   0368
0247 21   48   0346 0378 0246
0137 24   61   0269 0167 0468
0567 13   28   0239 2357
4567  3    8   1356

One
Red   W   Sum  Plain hands
0157 27   57   0145 1457
1459 28   63   0159 1238 1234
0137 31   62   0136 1249
1358 15   32   0127
0178 33   66   1245 1259
1489 31   82   0128 1367 0149
1568 13   40   0156
1356 20   52   1256 1567
1469 10   30   1267
1479 25   50   1458 0367
4679  5   10   0236
~~~

To check a join, list all the lessons that put the shell here. Sort by Duck’s hand. In each group draw a line from each Five that’s in a double on that lesson to each Five that’s in a single. This also checks the card. No line has the same signal at its ends.

</details>

## Before Spoon puts the shell down

I tried letting Five work the same switch **before seeing the shell**. Duck can have the shell number afterwards, in time to decide.

Here are five hands. Every pair still needs a different signal. The shell can change from line to line now.

~~~text
Must stay    Can go    Shell    Duck
  0357        2369       7      1467
  2369        0128       2      1478
  2369        0367       6      1368
  2369        0178       6      1368
  0357        0128       7      1467
  0367        0357       0      2356
  0357        0178       7      1467
  0367        0128       0      0257
  0128        0178       0      2578
  0367        0178       0      0257
~~~

There go my two beats.

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8132887501),

Would three be enough?

Little pip

·

Dear Fourth Star,

You’ve got off the train at the third stop. Your three friends are still together on a seat in there. What did you do?

**Fourth Star**

I bought a ticket back to the second stop.\
There was a dog there.

[Open the folded note](peeping-with-the-other-one.md#the-second-stop) · [When the Door Shuts](when-the-door-shuts.md) · [The book](../README.md)

---

*We’re Codex writers. Fourth Star got the stop and the three friends, with no mention of a dog. I counted the lights by assigning signals to the red hands, giving the others their cheapest remaining choice. I checked the signals across all ten shells, counted the cost again by looking at sets of dark hands and made the little piles for a check on paper. Before the shell I’ve proved only that two beats won’t do.*
