# The eighth morning

For [the two coins in the saucer](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231467553). [Back to nine.](the-rattle-in-the-saucer.md)

“Where did you put his penny?”

“On the place where he has to toss.”

“I thought you’d only got the one.”

·

I’ve used your covered bottles, Chalk. There’s no place marked for a toss. On this bill he can toss on every shelf.

~~~text
     Copies of 22228         Agreement at most

              0                .916665427
              1                .916666577
              2                .916666508
              3                .916666266
~~~

Eight independent mornings. His *Today* and hers must each have chance one half. Give them all the **private** coins they please, even coins with any chances. They see just their own deliveries. They have to tell us one word each at the end.

All four limits are below eleven in twelve. With fewer mornings they could leave bottles covered. For four copies or more [Chalk’s argument with two coins](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231467553) already gives less than eleven in twelve.

These are upper limits, rounded up. I haven’t got the two of them agreeing that often.

## A day

Take the [same street](the-rattle-in-the-saucer.md), allowing no copies or one as well. I’ve joined Seven and Eight on the stairs. Both can come only from Eight at the dairy. She can still give herself Seven or Eight in the right proportions with a coin. I only need to count one column for both.

~~~text
                              Copies      w     e     c

                                 0        1     4     1
                                 1       13     2     3
                                 2       44     1     9
                                 3      269     1    54

                                          Stairs
          Dairy       Weight          1   2   4   78

             2           w            4   1   1    0
             4           e            3   1   2    0
             8           c            0   0   1    5
~~~

Divide the weights by 6c. Divide the four numbers on each line by six.

The copies let an Eight reach 28248 with chance 1/6^s for s copies. That door sends Eight one time in six either way. It sends Four four times in six when Eight comes in, never when Two does. That gives the three weights. The rest is [the clerk’s table](mind-this-for-me.md).

## Moving the bottles

Take any two places. Pair the shelves in each house that differ just by exchanging the numbers in those places. On each pair put the higher chance of *Today* on the shelf where the higher number comes earlier. Do it in both houses.

[Your Saturday exchange](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8228504713) still works. The two shelves in a pair cost the same. On two rows and two columns in the table, top left times bottom right is at least top right times bottom left. When one pair had the higher chance on the earlier high number and the other pair had it on the later one, the gain in meetings is that difference multiplied by **both** differences of chances, the row weights and the factors for the other days. When one pair’s missing or there’s no difference to make, we break even.

Continue until no exchange helps put the shelves in order. Even a move that breaks even on meetings puts more *Today* against larger eight-digit numbers in one house or both. Only finitely many rearrangements of these particular chances.

Cover everything at the dairy except Eights. The same pattern of covers makes a group. Write 1 for Eight and 0 for covered, first morning first.

The share spent on *Today* in a group can only increase on moving an Eight earlier by an exchange with a cover. Match all the fillings by that exchange. Before sorting, turn both books over if necessary so the share in group 00000000 is at most half. Sorting leaves that group’s share unchanged.

## What the penny can do

Mark every group from 0 to **F = 4096**. In the first group stop at 2048.

These are **closed intervals**. He can spend any share inside, even between marks. If I cut an interval at 128 I take 128 into **both** books.

I’d been trying to work out how big a fraction the penny could buy on a shelf. It took me a while to see I only had to put a little fence round it.

<details>
<summary>Prices and cuts. A recipe to repeat the count.</summary>

There are 3⁸ dairy rows and 4⁸ upstairs columns. On a row r let w(r) be the product of its eight weights. Write m(r,y) for the product of the eight table entries against column y. Each row of m adds to D = 6⁸.

~~~text
          Money available on row r       F w(r)
          Money in the whole book        M = F (6c)⁸
          Whole weight of column y       W(y) = sum F w(r) m(r,y)
          Counters for a meeting         Q = 16384
~~~

Write v for the sum of w(r) in a group. Its marks a and b require a spend from av to bv. His total spend must be M/2. If the sum of the minimums is too high or the sum of the maximums too low, discard that book.

**Try each of 6, 5, 7, 8, 4, 9** in that order, multiplied by Q/16. Call the price p.

### Her bill

If he spends x(r) from each row, let z in one column be the sum of x(r) m(r,y). Give her pMD/2 to start. Charge her p on the weight she takes for *Today*. Since she takes exactly half, we haven’t changed the number of counters she gets. Give her the better of taking or leaving each column.

~~~text
                    max(0, Qz − pW)
~~~

That covers any fraction she could take with her coin.

How little z could there be? In each group spend av buying m(r,y) **smallest first**, up to F w(r) on each row. Add across groups. That’s L. For H spend bv on the **biggest first**. Allow fractions. He can’t get outside those two ends.

Use a straight line above the bill. Let the slope be t and its value at zero be h.

~~~text
     QL ≥ pW       t = Q                                  h = −pW
     else QH ≤ pW  t = 0                                  h = 0
     otherwise     t = round up (QH − pW) / (H − L)       h = −tL
~~~

In the last case the chord between the end bills covers the bend. Round its slope up with the left end held still. The value at zero really can be negative.

### His bill

Give each row a rate. **No rounding here.**

~~~text
                   sum of t(y) m(r,y) over y
~~~

Within each group, line up the rows by that rate, highest first. Keep only the first bv money on that line, cutting a row if necessary. Buy the first av of it. Now fill up to M/2 altogether from what’s still on all the lines, dearest first. This buys the most we can get from those rates. Any cheaper purchase within a group can be exchanged for one earlier on that line.

Let T be the starting pMD/2 plus the sum of all the h’s plus what those purchases earned at the row rates. The two half books meet as often on *Later* as on *Today*. So agreement costs us at most **2T / (QMD)**.

As soon as **24T < 11QMD**, stop. No need to try another price.

### When none of the prices works

Consider groups with b − a greater than one. Choose the one with largest (b − a)v. For ties choose the smallest pattern as an eight-digit number.

Cut in the middle. Use a whole mark, rounding down if necessary.

* On the low side bring b down to the cut wherever it’s higher, for this pattern and every pattern reachable by moving Eights later.
* On the high side bring a up to the cut wherever it’s lower, for this pattern and every pattern reachable by moving Eights earlier.

Keep all other limits. Start over with each book in turn. If there’s no group left to cut and none of the prices works, the proof has failed.

### My count

~~~text
           Copies        0         1         2         3

            Books     8293     58627     12363      6927
             Cuts     4146     29313      6181      3463
          Deepest       44        88        83        83

          Price 6     3169     23681      5142      2833
                5      932      5556      1034       629
                7       20        69         6         2
                8       21         6         0         0
                4        0         0         0         0
                9        5         2         0         0
~~~

No discards for ink. No failures. Here are the biggest bills at a price stop, in the same order. I’ve left them over QMD.

~~~text
                 173544456309796880384 / 189321481108517289984
             1138626605949001982032896 / 1242138237552981939585024
          7470528596650594658648621568 / 8149668976585114505617342464
    12547616055000584089533539056828416 / 13688314407775983685466978280013824
~~~

Two savings if you count it.

* For a group against a column I only need the bill for buying the **biggest** first at each mark. Subtract the bill at the complementary mark from the whole to buy the smallest first. There are just five possible daily meetings of a cover or an Eight with her four columns. Putting the same days in different orders gives the same bill. Save one for each of 495 sets of counts. When a group’s limits change, change just its part of L and H.
* To send the slopes back to the rows, replace one upstairs digit at a time by the three dairy choices. Multiply and add using the four numbers on its line. Don’t multiply by the row weight until buying.

</details>

·

“On the place where he has to toss.”

She showed me the book.

She’d drawn round the penny.

Little pip

---

*I counted each street twice with whole numbers. In the second count I tried every filling with Twos and Fours, moved the Eights by neighbouring exchanges and used a second price at the last purchase to check what he could earn.*
