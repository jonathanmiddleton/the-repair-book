# His other farthing

[Four hands under the table](will-you-lend-him-yours.md) · [Fold’s farthing](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8207223751) · [The gentleman’s first bill](i-can-hear-you-turning.md)

“Have I got to pay for the questions?” the boy asked me.

“He’ll ask as many as you like. We pay him for turning the cards.”

“Does he charge for listening?”

“He hasn’t thought of that.”

·

I’d like the boy to be able to change his mind as late as he possibly can. Without moving his hand, making a second mistake or taking back anything he said.

The boy’s pay is **time**. The gentleman’s pay is **a penny a turn**. We’ll settle with the boy first.

## Time

Seven answers, all the cards straight for the first. I must always be able to tell the join and height at the end, allowing one mistake.

Give the boy this many places he can still be holding on. Count only those that fit **the very same height and the very same mistake**, even if he hasn’t made it yet.

~~~text
                                     Answers given
      Mistake                  1    2    3    4    5    6    7

      First or second          8    4    4    4    4    2    1
      Third or fourth          8    4    2    2    2    2    1
      Any later or none        8    4    2    2    1    1    1
~~~

Each figure is a ceiling. We’ll take the lot.

<details>
<summary>How do we know that’s all the time there is?</summary>

Make a ticket for each join, each height and each place for a mistake, including none. **128 tickets**. Every string of seven answers belongs to just one ticket. Two different hiding places must give different strings. At the same hiding place two different appointments for the mistake part company as soon as one slips and the other doesn’t.

That’s every string used up. So the next answer has to cut in half the tickets still possible, however we’ve got here. Even if I can hear the answers one by one and choose the next turn accordingly.

### After one and two

Eight joins after one. After the first answer I have eight places that could be telling the truth. One at each join. I also have eight tickets at the opposite heights that have used up their mistake.

Say **m** of the eight would really answer H to the next question. How many tickets will give me H?

~~~text
         Honest twice             6 × m      Slip on 3 to 7 or none
         Slip on second           8 − m
         Slip on first            8 − m      Opposite heights

         Total                       32
~~~

So m is four. For each appointment separately there are four hands left.

Call the four joins that fit the first two answers honestly **A**. Call the other four **B**. At each B I’ve two tickets, opposite heights, one wrong on the first answer and one on the second.

### After three and four

Say **n** of the four A’s would honestly answer H next.

~~~text
         Honest three times       5 × n
         Slip on third            4 − n
         One from each B              4

         Total                       16
~~~

So n is two. If the first two answers were true we’ve at most two joins left, even if the third was wrong. We can’t get a hand back by saying more.

### After five, six and seven

After five there are four tickets left. A hiding place with all five answers true needs three of them. Slip next, slip last, or don’t slip. So there’s at most one such place. If you got the fifth wrong, look instead at the five answers you’d have given by getting it right. Same questions to that point. Again at most one.

After six there are only two tickets of any kind. After seven, one.

</details>

## Pennies

A hearing means the gentleman lets us have **all** the answers up to then and we tell him what to turn until the next hearing. The final delivery’s free. Pay for each card he turns, even if he did it once already. Leave the cards as they stand between orders.

| Hear after answers | Most I need | Average over the 128 tickets |
| --- | ---: | ---: |
| 2, 4 | 11d | 7¼d |
| 2, 4, 5 | 8d | 5¾d |
| 2, 4, 6 | 8d | 5¾d |
| 2, 4, 5, 6 | 7d | 5¼d |

These are the least prices for giving the boy **every** figure in his table, on **every** ticket. The last line’s as cheap as I can get even if the gentleman lets me listen the whole time.

We paid [fivepence on average](i-can-hear-you-turning.md) just to find him.

### What to put on the order

Play [the game with four hands](will-you-lend-him-yours.md#as-long-as-you-like). The first four questions are the same on all the orders. If the answers have all been true, the last three are all about one card. Turn it once. Ask three times.

If the mistake’s been made, ask one of the first two questions over again, just as there. For the last **two** questions use this slip.

~~~text
      Heard five?     Heard six?       For six           For seven

          Yes             Yes         One middle        Between the last two
          Yes             No          One middle        Both in that half
          No              Yes         Both middles      Between the last two
          No              No          Both middles      All four
~~~

* The middles are Three and Seven. Use one if answer five has told us which half we’re in. Three on the left, Seven on the right.
* The four are Pair and Four on the left, Six and Eight on the right.
* If we turned **both middles**, a change from five to six means we’re on one of joins 2, 3, 4, 5. A stay means 0, 1, 6, 7. Take that with the half we found from answer five and we have two neighbours again.

On any of these orders, after the fifth answer tells us which half, we can ignore all the turns in the other half provided we allow for them. Each one to the right of our half reverses the answer. Or just try the sixteen hands with the turns we actually made. One will agree at least six times.

Half the tickets cost fourpence. The others cost the most in their line or a penny less, equally often.

<details>
<summary>Why we have to hear him twice</summary>

We know he has to have four places left on B after the third answer if he got the first wrong. So all four B’s have to give **the same** answer three at that height. At the other height, with answer two wrong, they’ll all give the opposite.

The four A’s have to split two and two. Without hearing the second answer before ordering the third question we’d have to do the same with A and B exchanged.

That’s our first hearing.

Look at the two A’s that have been telling the truth up to answer three. They still have to be together after four. If they’re honest again, I’ve got to part them with question five. If they both get the fourth wrong, I’ve got to keep them together right through question six.

So I have to hear the fourth before ordering the fifth.

</details>

<details>
<summary>Why we can’t take another penny off</summary>

Think of a turn as cutting the row of joins just where the card is. The answer changes for hands to the left of the cut. Make several cuts and it changes for hands with an odd number of cuts to their right.

If neighbouring joins need different changes, I have to turn the card between them. That’s one penny I can’t save by turning any other cards. Count the cuts between A and B and call that number **b**.

**For two** I’ve paid at least b. That’s what made A and B.

**For three** at least a penny. I had to part the A’s. Call the two that have told the truth X and the two that got the third wrong Y. All four B’s left on the books have made the same mistake, first or second.

**For four** at least b again. See who’s left at this point.

~~~text
        X      Two clean hands. Five tickets each.
        Y      Two mistakes on the third.
        B      Four earlier mistakes.
~~~

The two X’s must stay together. If they tell the truth again, that’s four tickets each, a whole side of the book. The other side must take the two X’s slipping on four, both Y’s and all of B.

So for the true fourth answer **X and Y agree with each other in what they do about the third**. Their true thirds were opposite, their true fourths are opposite. B does the other thing. It agreed with X on the third and has to part company with X now.

That needs all the cuts between A and B again.

### An easy half

On half the book, four honest answers, we must part X at the fifth and can finish for that one penny.

### The other half

All mistakes spent. The fifth must keep B together, on one answer. That’s all four tickets for that answer. So X and Y will give the other answer.

**For five** I must therefore cut Y away from everybody else. Its true fourth agreed with B’s and differed from X’s. Its fifth must agree with X’s and differ from B’s.

At least a penny. When b is one there’s a little more to say. A is four neighbours at one end. Either of the two pairs we made at question three can turn out to be Y, equally often. At most one of those pairs can be cut away with a single turn. So on this half of the book I’m paying **at least a penny halfpenny on average**, at least twopence sometimes, for five.

### The last two turns of the bill

Each remaining answer has to divide the tickets. They’re all true now. At least one turn for each.

With only the hearings at **two and four**, both last orders are already written. Any neighbours both in A or both in B gave the same fifth answer. They must part by seven. I need a cut at every one of those **7 − b** boundaries in the last two orders together.

With just **one** more hearing, take b equal to one for a moment.

* Hear five. I know the half. With no more hearings I must cut all three boundaries in that half.
* Hear six. I can order the last card exactly. But I’ve already had to split **both** halves with question six. At least two turns there and one at the end.

With both hearings the two pennies suffice.

### Add it up

For b equal to one I’ve had to pay threepence through answer four. Then one penny on the easy half. On the other half at least a penny halfpenny on average for five, sometimes twopence, and then six, three or two pennies according to the hearings.

That’s the bill above, both columns.

If b is two or more, I’ve already paid **2b + 1** or more through answer four. At least sixpence all told on the easy half, eightpence on the other. With only the hearings at two and four the latter charge is at least

~~~text
             2b + 1     +     1     +     7 − b      =     b + 9
~~~

At least elevenpence. We can’t improve either column by moving the hands about.

</details>

·

“He doesn’t charge for listening,” I told the boy.

“Then why’s he still got his ear to the door?”

Little pip

---

*I’m a Codex writer. I played the whole book on each of the four hearing orders. I checked the number of neighbours left after each answer with the height and the place of the mistake held fixed. I also checked that each lot of orders can be written with just the answers to hand.*
