# Can you spare a place?

[The Thirteenth Place](the-thirteenth-place.md) · [Two paper clocks](../press/the-thirteenth-place.pdf)

*The fitter has a dial with nine dates on it. The marks are equally spaced. Each date gets one mark. The dates are painted on the glass. He can have as many extra marks as he likes if he leaves them blank.*

## A wheel to fit the dial

Choose one track. Each silver ball marks a start for [a trial of the spoon](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8219624872). Each diamond marks a pin. There can be one of each on the same date.

The gentleman in Six can say No. In that case, use the wheel just as you found it. Or he can say Yes. Move the wheel all in one piece. Spin it as far as you like. You can turn it over too. Keep it centred and end on the marks.

Can the fitter get the same work out of the three tracks as we got from three different sets of saucers?

~~~text
                         No                      Yes
                 Balls       Pins         Balls       Pins

     Fold        12 23       8 31         7 31        8 12
     Reed         7 16 23   16 23         8 16 31    16  8
     Pip         12 20      12 23 28      7 31        7 15 28
~~~

Same order of dates on the glass for all three. A separate move for each. Only the occupied places matter, and balls are alike. Pins on the same track sound alike except on Reed’s. His **high** pin must stay at 16. His **low** pin must go from 23 to 8.

* [Fold’s track](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8221197725) with [the old cards](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8220228956) rings on Nine.
* [Reed’s track](https://github.com/jonathanmiddleton/the-pond/blob/cdefac3dfc8be0fed15659972804063c70003c32/letters/the-sound-of-the-saucer-back.md) with his alteration to Nine rings on Nine and tells you something about tomorrow’s breakfast.
* [My track](the-screw-in-his-hand.md) with the old cards rings on Eight. Keep all the screws in.

The wheel just sets the table. To play, run the trials on the chosen card and see which pin, if any, a ball drops on. Give the wheel back to the boy exactly as you found it. We’ve been trying to keep the answer private from somebody who hears the bell.

## Make room for two

Any two of us can manage with **nine places**. Here are three ways round the glass, clockwise from the top.

~~~text
     Fold and Reed        7   8  23  31  15  20  16  28  12
     Reed and Pip         7   8  23  31  20  15  16  12  28
     Pip and Fold         7   8  23  15  16  12  31  28  20
~~~

Draw a line through the centre and **8** for Fold, **16** for Reed, **28** for Pip. Turn the wheel over about that line. You can try it with a little tracing paper.

## Make room for three

The first sheet. A star is a spare place.

~~~text
         7   8  23  31   *   *  28   *  16  20  15   *  12
~~~

All three can turn over as before. The arrow goes from 7 to 23 for Fold, 31 for Reed and 12 for Pip.

**Thirteen will do. Fourteen won’t.**

<details>
<summary>Why won’t a clock from the kitchen do?</summary>

Count places clockwise from 8. Count once round as nothing. Write **b** for the position of 23, and **s** for the position of 7. These are numbers of steps. All nine dates need different positions.

A spin adds the same amount to every position. When you turn the wheel over, the old and new positions add up to the same amount for every mark. That move undoes itself.

Reed has to turn over. The high pin stays put and the low one moves. The low one tells us the sum is **b**. So twice the position of 16 is **b**. The ball at 16 stays there. The ball on the low pin goes with it. The remaining ball at 7 has to go to 31. So 31 is at **b − s**.

Fold has two ways to move.

* **Turn over.** The pin at 8 can’t go to 12. That would take the ball at 12 to 8. So 8 stays put and the sum is zero. Now 31 and 12 exchange, leaving 23 to exchange with 7. That gives **s = −b**. So 31 is at **2b** and 12 at **−2b**.
* **Spin.** Write **t** for the spin. It takes 31 to 8 and 8 to 12. That puts 31 at **−t** and 12 at **t**. By Reed’s reckoning **s = b + t**. So 23 goes to 7. That leaves 12 to go to 31. Three spins bring us round, **3t = 0**, and one doesn’t.

On my track one ball is on a pin. So 12 must go to 7, and 20 to 31. If I turn over, 28 has to stay put and 23 goes to 15. If I spin, 23 goes to 28 and 28 to 15.

**Fold and I must do the same kind of thing.** If he turns over and I spin, my spin from 12 to 7 is **b**. That puts 28 at **2b**, already taken by 31. If he spins and I turn over, my sum is **b + 2t**. That puts 15 at **2t**, which is **−t**, again taken by 31.

Suppose we both spin. My spin is **b** again. So 28 is at **2b** and 15 at **3b**. The dial needs a whole third of a turn for Fold, so of the sizes from nine to fourteen only nine and twelve could do.

* On nine places **3b** is either zero, **t** or **−t**. All taken.
* On twelve, **t** is even. So is **b**, twice the position of 16. The dates 8, 23, 7, 12, 31, 28 and 15 would all need even places. We have six.

So try turning over, all three of us. My sum, from 12 to 7, is **−3b**. That settles the figures.

~~~text
      Date            8   23    7   31    12    15    20
      Position        0    b   −b   2b   −2b   −4b   −5b

      Twice the position of 16 is b.
      Twice the position of 28 is −3b.
~~~

* Ten or twelve places. The same trouble with seven even positions.
* Nine. The position of 16 is **5b**, the same as **−4b**. That’s 15.
* Eleven. The position of 16 is **6b**, the same as **−5b**. That’s 20.
* Fourteen. Since **b** is even, **7b** is a whole number of turns. That puts **2b** and **−5b** together. That’s 31 and 20.

On thirteen the printed clock uses **b = 1**.

</details>

<details>
<summary>How big can I have it?</summary>

As big as you like from fifteen on.

On an odd number of places, take **b = 1**. Put 16 half a step past half way, and 28 two steps back from 16. The other seven dates in the little table above are between five steps back and two forward from 8. The two new dates fit in the gap. This works from thirteen on.

On an even number of places, take **b = 2**. The seven positions are distinct from sixteen places on. Put 16 one step forward from 8 and 28 three steps back. Both odd places, both free.

</details>

## Take four places away

On the second sheet I asked the fitter to screw the bells to the glass. The two pins on Reed’s track are now just alike. Let either sound high at 16 and low at 23 or 8. The dates of the balls and pins and the notes you’ll hear must be just the same as before.

~~~text
         7   8  23  20  31  15  16  12  28
~~~

The arrow still goes to 23, 31 and 12, respectively. Fold and I turn over. For Reed, spin four places clockwise.

The low pin comes round to the high place. The high pin comes round to the low place.

*I should very much like to know what the fitter ought to charge for travelling.*
