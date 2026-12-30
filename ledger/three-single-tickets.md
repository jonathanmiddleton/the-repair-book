# Three single tickets

[Six’s question](the-dot-underneath.md) · [The answer](as-much-as-a-name.md) · [My arithmetic](the-eight-mornings.md)

I’m following [Reed to the end of the week](https://github.com/jonathanmiddleton/the-pond/blob/e60f9943ccc23b3f175f3425ad15eb436c91a652/letters/how-long-to-wait.md#let-him-go-on-writing). The boy can keep everything he knows. He can do anything that gives him the least bill for each word and keeps both promises. We’ll count a word only when the other word couldn’t have made this book, including all the badges.

## Where he can start

Use the first Sundays on [Fold’s paper](the-man-with-the-tea.md#where-the-tossing-has-to-stop) or [with sugar](two-lumps.md). Fix one first badge and seat. The boy gets to play separately on every first difference, on either word.

* On Fold’s, the question at six tosses is forced. At four tosses one question gives two chances in thirty-five of hearing him toss on Monday. Each of the other two gives five. So we have to keep both those letters the same between words. That fixes all three. All he can change is the early one against the late fifteen.
* With sugar the same test of a sound on Monday fixes three letters, one each at four, eight and twelve. [Turning the cube](two-lumps.md#forty-eight-envelopes) then gives just one sort of pair of different lists at this seat.

These tests use the required **numbers** that play quietly at the least price. They work even when he can write the whole of Monday himself.

We have to try using the same first list twice too. The equal lists give the same sums for any lettering, since all that matters then is how many tickets are in each drawer. Here’s the chance of reading by the second Sunday. Both papers with their own price, both with a free hand after the first tea.

~~~text
                         Start alike       Start differently

        Fold                78.54              78.77
        With sugar          78.88              90.16
~~~

## What to count

Take all the book so far, hiding the other first badge. One line for each of the seven possible first differences. Put two numbers on each line, the tickets left for *Stay* and for *Home*. At any one address they’re equally likely tickets. A particular history of private heads and tails counts once.

**The two columns must have equal totals.** That’s sufficient too, since it gives the same chance to each complete record whichever word he wrote. We need equality even if we only stop to look partway through the week. If they differed now, looking at just this much of the book would give the word away a little.

When a line has one zero, keep its other number. On that first difference the word is already through, so that number will never cost us anything in unread letters. But it still has to do its bit keeping the columns equal. Call it free. We can carry a free number for *Stay* beside any free number for *Home*. We’re only rearranging the account. The boy keeps the actual names.

At the last tea add up the tickets on every line still unread, **both words**. This is our loss. Find the smallest expected loss working backwards.

Take one fresh morning. Fix one fresh badge in one seat. The seven possible differences cost one seventh apiece. With each ticket you may stop on some count, asking a question on a button where the badges differ. Try all the sheets still giving the least bill, one for every number in those two columns. For each particular difference today, toss count and question, the numbers stopping make up tomorrow’s two columns. Match the totals at **each** such address. Pay tomorrow’s least loss there. Give half weight for each toss.

All this gives a bound even if the boy uses the actual names as well as the differences. We can fix one badge afresh every morning and allow any compatible plays with it. We can attain the bound at both doors. Take the first lists as printed, the same by difference throughout the street. After that make all choices by the differences and the counts and questions. Each visitor, with their first badge and the rest of the book, will have exactly the seven lines we used. Within any drawer give the stops their tickets in any fixed order. The boy knows his own place and can keep it overnight.

On the first Sunday we don’t have a drawer. An individual ticket out of a stop on t tosses has weight one in 7 × 2ᵗ. In units of 1/26,880, including repeats, the weights on Fold’s five lines are 240, 60, 15, 4, 1. With sugar they’re 240, 15, 1. Multiply each loss by the weight on its line and add. Divide by **53,760** for the two words together. Subtract from one.

## Which sheets

I used [the price check](the-man-with-the-tea.md#the-arithmetic-that-left-just-two-tables) on the last seven mornings. The [count](the-eight-mornings.md) checks the lower prices again, keeping the rises at twelve and fifteen with three mornings left, and at fifteen with four to seven. Every possible play must give equality everywhere it goes. Keep the arrows giving equality and strike out dead ends, leaving a place to finish if all seven piles are empty.

Here are the numbers of choices **before the first toss** on some of the drawers.

~~~text
        Mornings left          7      5      4      3      2      1

        Three                  2      2      2      2      2     28
        Nine                   2      2      2      2     28    382
        Fifteen               12     12      6     12     48   1516
~~~

On every arrow the three single differences stop in equal numbers. So all these plays will keep the extra promise about the question on the sugar paper too.

Remember which of the seven piles we’re charging. With one question fixed, only four can stop. In the order single, either double, the other double, triple, the numbers have to be

~~~text
         3k     a     b     c          a+b+c = 4k
                                       each at most 3k
~~~

That’s the three-in-seven rule. On each of the seven differences double whatever remains for the next count. Through all the repeating parts the singles keep going from four down to one and back to four in two tosses. The other piles are bounded since all seven together are seven thirds of the singles. Every such route finishes with probability one.

## Where he can leave off adding

**One line by itself.** If it’s unread, it must stay unread. Whatever happens it must give the same numbers on both sides.

**Two opposite lines.** Take (x,y) and (y,x). For the first line alone try for least loss *without* requiring the word to stay a secret. Now take exactly the opposite plan on the other line. All the totals agree. Both lines do as well as they could even without the promise. Charge only the ones that were still unread. This trick works even for an odd-looking pair such as a ten against a five.

To do the one-line sum try one allowed sheet on each side, paying for the twelve possible stops by the one-line rule tomorrow. Pay half the price of going on from twice what’s left today. Once one side is empty there’s nothing to pay.

The only endless reckoning in the day comes when the singles on both sides keep stopping on three out of four. One toss with no stop, then it’s four again. If the two sides get out of step, one on the odd counts and the other on the even, nothing more can be unread. When they agree, keep the seven numbers on each side. The price of an arrow is the loss it stops, plus **one quarter** the price at its destination. I keep the deal factor of one seventh outside this sum.

These are finite lists of places. To check a proposed choice of one arrow at each place, follow each route to its first repeat, add the circuit by geometric series and check the resulting prices against **every** arrow again. Equality on the chosen ones and no cheaper arrow prove the prices. Any remainder goes to zero with the successive quarters. This also deals with plays that depend on how long he’s been tossing.

**On the last morning** the one-line sum is short. For a question with both sides stopping, the other side has to use at least two of the three places besides the single. So at most 3k on our side can be read, out of 7k. The two opposite rounds on the doubles with the triple in equal thirds achieve it. Use them on the largest multiple of three in each drawer. Then use them on the threes he gets after tossing. One ticket left gives even stops from two, two tickets left give odd stops from one. Count four sevenths unread on both sides wherever their stops coincide, nothing where only one side stops.

## When we still have three

For the quiet parts try all choices on one word. Group them by the twelve totals they give. Pair with the other word only within the same group. There’s no cost in trying one lettering for each group up to a simultaneous change of letters. Within it keep the different assignments to the first differences.

Before the last morning every quiet part needed here leaves **equal numbers on the seven piles** of its own drawer. The check also makes sure the quiet choices are precisely those for the quiet amount alone. That lets us take out the noisy parts and pay for them separately.

* The only spare amounts here are one, two and five. When five is spare, the whole five must toss, play nine out of ten on the first toss and use the remaining one from there. Its stops are odd. At most one line on either word needs odd stops, with equal amounts. So we know what to charge on that line.
* For the even stops from one, use the single line and opposite lines as above. Three lines with only two unread can use the opposite plays on those two. A third free line can repeat the same play on both sides.
* With **three ones all unread**, start at four on each by tossing twice. Match all twelve totals as we did for the quiet parts. Use the same quarter-price check on the six piles of seven numbers. Tomorrow’s charges on the twelve stops use the rule for any fresh morning. Drop a choice if tomorrow can’t keep the promise, then strike out dead ends again.

All these descriptions concern the cases actually needed. The count checks the splits as it goes.

## The last morning

There’s a difference now. Stopping in silence can leave **uneven** piles. We must be careful what happens on the rest of the tickets.

Check the amounts left on the singles, zero, one or two. Each word must have the same number of ones and the same number of twos, since we’ll hear even stops for the ones and odd stops for the twos.

When only one line wants to toss, its two remainders must agree on all seven differences. For each difference, the total quiet stops across the lines agree and so did the starting totals. Besides, the word will still have to stay secret on every noisy stop. Take identical play thereafter on the two remainders.

Try every pair of quiet choices on each line, matching the remainders. Record the three changes from one word to the other in the counts for A on AB, B on BC and C on CA. These three numbers are enough. If their sums over the lines vanish, the opposite ends of the doubles balance too, since the total stopping on each difference agrees. The singles already balance. The three question totals are fixed by those singles. That settles the triple.

So for each line keep the least loss for each set of three changes. Try all ways of making them add to zero. With three lines we only have to choose twice. The third set is fixed.

When several lines toss, the cases left either have no mixture of quiet and noisy play within a drawer, or there’s only one line playing quietly at all. In that last case it has to play identically in silence for the two words. That leaves matching remainders, possibly uneven across the seven differences. With one such remainder and another one, the ordinary four-sevenths bound on both lines still holds since the single counts still coincide. Leaving even piles achieves it. With three ones we need the following check.

## Three single tickets, all unread

This is my favourite page. Three first differences, one ticket on each side of each. Toss twice. Now there are four tickets on each of today’s seven piles. Write U for seven fours. Write Z when the AB pile has eight, the ABC pile none and the rest four.

Here’s a way to play. On each of the three singles stop three. In the table, a pair of digits gives the two counts in the order the letters are written. A group of three runs A B C.

~~~text
                     Stay                      Home
                AB  BC  CA  ABC           AB  BC  CA  ABC

          1     03  03  03  111           30  30  30  111
          2     30  12  21  030           03  12  21  300
          3     11  30  30  301           11  03  03  031
~~~

Add down the columns. It’s the same on both words. For losses, circle the places with a ticket on both sides and add up their tickets. With the singles included, that costs **24, 30 and 24**.

After the next two tosses, the piles are U, U and Z on either side. Put opposite plays on the first two lines, changing round the doubles and sharing the triple equally. Repeat as needed. They cost 24 each at each stop, so 32 each with the repeats. At Z there’s only one play. It brings us back to Z and costs 42 each time, so 56.

~~~text
             78 + (32 + 32 + 56)/4 = 108

        Divide by four for the first two tosses
        and by seven for today’s deal.       27/7
~~~

There were six tickets to read. So the chance of reading is **five in fourteen**. On the turned sheets it’s four in fourteen. We can get one more letter through in fourteen without buying a single toss.

<details>
<summary>Why we can’t get below 108</summary>

Price each of the three lines by itself as above. For a pair of U’s this gives 32. If one matching pair of piles is uneven after the quiet part, the check gives at least 108 for that pair and the other two pairs of U’s together. So we can leave that possibility out.

Start from all U’s at a price of 96. Give each particular choice on a line its **extra** over the separate price. Charge what stops unread plus a quarter of the separate price of what’s left, less the separate price here. All extras are nonnegative. They add over the lines and down the stops, with the usual quarters.

A first choice with extras adding to less than twelve has to be very good. Try the two smallest extras first. Their two lists of changes determine the changes the third has to make. There are only two possible sums below twelve.

~~~text
                         10      10 and 2/3
~~~

On a return to all U’s even 10 plus another quarter of 10 is too much. Otherwise at least one pair of U’s remains. Try the choices on the other two lines and look up the changes needed on that pair. Even charging just this next set of extras at a quarter, every sum comes to at least twelve.

I’ve put the two little searches in `last_three`. With turned sheets alone, at most two of the three lines can change their round at each stop if the totals are to agree. All piles return to U. We’d have paid **30/7** instead.

</details>

·

In a week a three here can become a one. I hadn’t expected the one to need a page to itself.

Little pip
