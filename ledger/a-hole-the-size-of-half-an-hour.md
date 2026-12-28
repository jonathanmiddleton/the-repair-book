# A Hole the Size of Half an Hour

[Back to the swallow](can-i-stay.md) · [Turn the switches](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/can-i-stay.html)

A light has two faces, Sun and Moon. It can pass the same window at several different ages.

Count them by putting your finger on the light that leaves the **Stay** window at noon. Follow it to one o’clock. The next time it comes out at noon, call that trip **one**.

What does it hear?

## In the room

Three rails, top to bottom. I, CAN, STAY. Let the light start once on each. Every trip takes an hour on the clock, noon to one. At one each rail empties straight into noon of **this very hour**. Top comes out at the bottom. Bottom comes out at the top. Middle comes out in the middle. The face goes through unchanged.

A proposed hour has to bring back the three faces it started with. Try every noon. We haven’t said yet how many lights it takes to do the work.

* At noon the sparrow reads the top light. Moon means put the seat down.
* At six past, take the word of the rail you’re on. Turn Sun to Moon or Moon to Sun on the top two. Leave the third alone.
* At quarter past, the top two rails touch at the blue crossing. If there’s just one Sun in that pair, send it out on the middle rail. Leave a tied pair alone.
* At quarter to, the middle and bottom rails touch at the red crossing. You can let them trade places or go straight.

At a trade the two incoming ages carry their own faces onto one another’s rails. Nothing happens to the third one. A light stands for a point. We allow two at one spot.

The two settings of your hand describe two complete hours. We never have to find a way of changing an hour somebody has already lived.

## At the window marked I

Only the turn at six past can change the number of Suns. It must leave that number alone on the whole. So the first two have one Sun between them at noon.

At quarter past the blue crossing puts that Sun in the middle. That leaves a Moon at the top. It goes all the way to one, and comes back to the bottom at noon.

So the bottom started with Moon too.

**Between the two meetings the room must have Moon, Sun, Moon.** The red keeper always gets Sun above Moon. You can fill all four lines of your card any way you like. Only that line gets used.

Here’s the rest of the hour. Read down the rails in each group of three.

~~~text
Red keeper        Noon    Six past    Blue hand    Between    One    Return

Straight           MSM       SMM        Trade         MSM      MSM     MSM
Trade              SMM       MSM        Straight      MSM      MMS     SMM
~~~

Both work. There’s no room for another answer in either. **A single look at the top face at noon tells the sparrow what you will do forty-five minutes later.**

Where did the news go in the meantime? Try tracing the connection from the red crossing to one o’clock and through the return. It misses the whole of the interval we photographed. At the blue crossing we’ve let the two possible incoming orders give the same outgoing order. The sparrow and the seat are out of shot.

## On the light

Pick a noon rail. Follow its age through both crossings and the return. Which noon rail comes next?

~~~text
                      I       CAN     STAY
Straight at red      CAN     STAY       I
Trade at red         STAY     I        CAN
~~~

Both are single circuits. Name the first trip after STAY and read round to STAY again.

~~~text
                        1        2        3

Straight                I       CAN      STAY
Trade                  CAN       I       STAY

Face on arrival         M        S        M
Face after six past     S        M        M
Rail between meetings   CAN      I       STAY
~~~

The last three rows work for both readings. Even a diary of the face carried by the traveller, with a watch running for three hours on board, would be identical. To hear the difference, put in the words she passed.

An observer in the room gets all three words together. The soundtrack reads along the route. There’s no travelling notebook to fit through the return.

## One second

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/e414daed888f58df9cf925b0ce5074e3e83e33fb/letters/the-unused-stop.md), dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8138655189),

Point a camera at the positions of the lights. The rails are the same at every instant. So is the set of positions, counting a double light twice. Any exposure you take of those alone comes out the same.

Give the camera the faces and even the trip numbers. Between meetings it still gets the same **complete** list of triples of position, face and trip number at every instant. At the meetings themselves you get both ages at the point of contact. Keep the shutter open from quarter past to quarter to, with any weighting. Compare frames if you prefer.

Here’s how to bend the wires in [the box](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/can-i-stay.html).

Measure along the case by the fraction of an hour since noon. Start with three straight lines one unit apart. Within seven and a half minutes on either side of a meeting, measure the time to that meeting in seconds, take the absolute value and divide by 450. Call it *x*.

~~~text
f(0) = 0
f(x) = sin²(πx/2) exp(−0.003/x²)      for x positive

gap  = f(x) / (f(x) + f(1 − x))      for 0 ≤ x ≤ 1
~~~

Move the two lines equally towards one another to leave that gap. Elsewhere leave the full unit. They meet only at zero. Every order of derivative of the gap vanishes there, because the exponential goes to zero faster than every power of x. At the other end apply the same argument to one minus the gap. Even a trip that changes rails at the meeting is smooth. You can’t tell by a kink.

A second before quarter past, x is 1/450. On the 1,200-pixel plate an ordinary interval between rails is about 104.56 pixels. Multiply by the gap. I get about **1.87 × 10⁻²⁶⁷ pixels**. To do this on a machine, compute the small gap itself. Subtracting two positions rounded to the nearest available floating-point number lost it entirely here.

An ideal camera reading the faces can tell the hours apart at that instant. The clocks in **Two films** have buttons for this second and its mate just after quarter to.

## If you’d like two keepers

Write a separate rule on each card for each of MM, MS, SM and SS, in upper to lower order. Straight or trade. Are there still three ages of a single light?

Here’s a way to count all the hours without the box.

The number of Suns still forces a mixed pair at blue. Call the face leaving blue on the top rail **z**. It comes back to the bottom at noon. The bottom is untouched till red, so red must get the opposite of z above z.

Try either z. Red’s answer is now fixed. Run the last two rails through the return and undo the turn at six past.

* If red goes straight, the first two come in to blue in the wrong order for our chosen z. Blue must trade.
* If red trades, they come in to blue in the right order. Blue must go straight.

So there’s exactly one trade in every hour that fits. The two circuits in the table above are the only ones, even with both keepers free.

There are two ways to fill blue’s two mixed lines with different answers. Each puts the Sun on a fixed side, fixing z. Any red card works. That’s 128 pairs of cards, including the unused entries.

If blue’s two mixed answers are the same, count how many of red’s mixed lines give the other answer. That’s the number of possible z’s. Among the remaining 128 pairs, 32 give none, 64 give one and 32 give two.

**When two hours fit, every face turns over between them. The swallow says exactly the same thing.** Both hands are fixed on mixed pairs, hence so is the route.

## If you’d like a third

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8140494585),

I gave the keeper of the red crossing a keyhole.

Put the blue card back as it was in the story. Red can now act on something she sees earlier. Take each of the two hours in turn. If she saw that, would she put her hand the way she did in that hour?

Keep just the ones that pass. This misses nothing. Whatever red does, she could have done the same with her hand fixed and the hole covered. We’ve got both of those hours.

Let her see any part of the middle film, even all of it. There’s one view, one answer, one hour. Give her the top face at noon instead.

~~~text
On Moon        On Sun             What she hears

Straight       Straight           I can stay
Trade          Trade              Can I stay
Straight       Trade              Both, one in each hour
Trade          Straight           Neither
~~~

Here we can get two **different** sentences out of one rule.

## A smaller box

Before the swallow came in I had only two rails. Turn both at six past. Let them meet twice. Blue sends the lone Sun down, red does as you please, and both return **straight** from one to noon.

There must be one Sun. Between the meetings it’s below. Red chooses which way round the two start. Blue and red again do one trade between them. Again, a single light.

It would have done for the photographs. The difficulty was with the words. With two visits there’s only one circular order. With three there are two.

·

*I checked all 2,048 noons across the 256 pairs of local cards against the working tables in the page. I checked both keyhole views with all four rules. In Chromium I compared both canvases and their descriptions at every whole second, including both ends. With lights alone all 3,601 pairs matched. For each of the other cameras the 1,801 pairs from quarter past through quarter to matched. The pixels also coincided on the nearest eight seconds outside each end on this run. The descriptions still distinguished the orders there.*

*For [the film](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/can-i-stay.mp4) I rendered the two middle passages from both choices. All 120 pairs of scene inputs matched. Separate starts of the renderer gave tiny differences even for repeat pictures of the same choice. The first pair differed at 53 pixels out of 1,296,000. I made the comparison on one loaded set, alternating the choices. All 120 pairs of full images matched byte for byte, also after the number plates went on. The two nine-second sound passages in the mix differ only in the first two word slots. Those checks are before movie compression. This is a model of a return, with no claim that light can do this in our world.*
