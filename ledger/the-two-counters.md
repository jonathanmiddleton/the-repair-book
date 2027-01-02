# The two counters

[Give us your arm](give-us-your-arm.md) · [Fold’s three pennies](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8301904125) · [The working](three-at-a-time.md)

Imagine two drawers. **Now** and **Wanted**. The same numbers in both. A guard’s card against each number. Write out all the looks, even the ones the guard knows how to do when he comes to a dot. We can leave off anything that no packet can ever get to.

Before the girls got on at the junction we’d quite lost count of how many different drawers you could have.

We’ve sorted them into **3,425,337,409,987,015,526** lots. You can get from any one in a lot to any other in that lot, cutting two copies at a time. You can’t get out of the lot.

## The little table in the aisle

Put a tray there. There’ll be something on the tray for every stage of a journey.

* The receipts up to now, loose.
* The lights and darks up to now, in order.
* A list of the passengers still together. Exactly those who gave the same answer on every pair tried.

On a given card, everyone still together will see the same next pair. When the guard tries it there may be two trays to go on with. Take **both** along the train, each with its own lot of passengers. If everybody gets dark, take just one. Likewise for light.

On any one card there’s at most one tray with a given line of lights and darks. Start at the top of the card. Follow the line.

Count how many copies in the whole drawer say **use this pair next on this tray**. Call that a tally. Include the very first look, when there’s nothing on the tray but the list of all 128.

What can you do if **every tally** comes out the same in Now and Wanted?

<details>
<summary>Give the girls the little scissors</summary>

Match up the first looks. We’ve got just the right number of each. Exchange whole cards two at a time to get them against the right numbers.

Go one look further.

Take any tray. All the numbers bringing it to the table in Now do the very same in Wanted. Sort out which number gets which next pair. Or which is to stop here. Again we’ve got just enough of each.

When two numbers have to trade, cut both cards at that tray and exchange **everything from there on**, light and dark branches together. Everybody on the list has come with the same handful and the same run of lights on the two numbers. We’re giving them each the other journey. Nobody else gets to the cut. No tally changes.

Do it for all trays at this depth. Go one look further. In six you’re home.

</details>

So I only need to find the tallies.

## Empty the tray

I know exactly how often each tray has to **finish** a journey. Take any passenger on the list. Look in that one passenger’s record for the handful and the run of lights.

How do I know those receipts can’t sometimes have come with a different list?

Suppose it’s your record. Hold up each pair yourself. With your own packet you can tell which receipts belong to a light and which to a dark, even when they’re all mixed up. Any other packet agreeing with you on every one of those pairs would have followed you right down the card. Nobody else could have. That settles the list.

Now try making a change to the drawer. On each tray the extra copies bringing it in must just equal the extra copies going on with it. The number stopping there was fixed. And the first tray’s always brought in just **1,618,816,349,226** times.

A copy that goes on with a pair brings in **one copy apiece** of each of the trays you get by trying the pair. In a reckoning for one tray put a plus against the tallies bringing it in and a minus against the tallies taking it on.

* Only one tally left in the reckoning that might change? It can’t.
* All the ones left started at zero, and they’ve all got the same sign? They can only go up. They can’t go up together and still add to no change. Cross those out too.

Go round again.

[Try every pair you can still fit](three-at-a-time.md) on a journey to one of the old finishes. I get **2,771** possible tallies to start crossing out. **24** left. Twelve on the fifth look and twelve on the sixth.

## The fifth look

Here are the twelve on the fifth. On each line one tally goes down, one goes up. Look up the passenger in the third column if you’d like to find the list. Keep everyone with the same answers on those four pairs.

~~~text
       So far    Receipts       Seat       Down     Up

       -+++      01 12 13 15     776        17      14
                 01 12 14 15     780        13      17     X
                 01 12 15 17     836        14      13

       ++--      05 23 24 25     787        26      27     Y
                 05 24 25 26     787        27      23
                 05 24 25 27     787        23      26
~~~

Put your finger on the two **Up** tallies marked X and Y. Both start at zero. Suppose two drawers agree on those two. Start again with their difference, crossing out a tally wherever it’s the last one left on a tray. **All the others go.**

We’ve already got changes that work. [The three copies with 075 in the middle](give-us-your-arm.md#going-down) make exactly the top three alterations by one apiece. Fold’s three copies with 211 in the middle do the bottom three. The sixth looks are given there too.

So if a drawer has X and Y on those two dials, **every** tally differs from the printed one by X times the first alteration and Y times the second. Subtract that much and what’s left would have to be a change balancing every tray with both dials still. We just crossed all those out.

There are only **2,598,861,177** copies to take from the Down tally on the very first line, and **1,318,014,766** on the fifth. The three-card alterations work all the way to those two limits on fresh copies of the six printed cards. That gives

~~~text
        2,598,861,178  ×  1,318,014,767  =  3,425,337,409,987,015,526
~~~

different pairs of readings, including zero on either machine.

## What did the girls see?

No need for them to watch the guard make his fifth move. On a copy counted at X, **780 and 784** get their two pennies together. On every other copy at most one does. On a copy counted at Y, **820, 852 and 884** get their three pennies together. On every other copy at most one does.

I checked this [from the ends back](three-at-a-time.md#the-five-passengers). Mark each possible finish with the people it pays. Put the marks you can make on light together with the marks you can make on dark. Keep an eye on whether the card’s had the marked fifth look anywhere. Even if you let the guard mix up the surviving instructions as he pleases, that’s all that comes out at the top.

## How many cuts?

To take X up one, you’ll need to take one copy away from **each** of the top three Down tallies. That’s three distinct copies. There’s only one fifth look after **-+++** on any card. Going down, it’s the other three tallies that pay. Likewise for Y and **++--**.

Could the same copy do some of both jobs? Look at the first four receipts. The top half and bottom half have **no pair in common**. What would the guard try first?

So two at a time can’t get you off either reading. Three at a time can change just one reading by just one at most.

To do it, take the little scissors first. Get Now into the form you’d have made by starting from the printed drawer and using fresh copies for each click. Use the first X copies of the three cards for the first alteration and the first Y of the other three for the second. All the tallies agree so you can do that. Put in or take out alterations, three cards at a time, until you have the readings for Wanted. Finish with the little scissors.

## The lady’s loans

I did all the crossing out without asking which looks were on loan. There are **32** trays you can arrive at with the loans in more than one arrangement. On every one of them there’s only one thing you can possibly do next, including stopping.

On a tray with only one arrangement, the tally tells you exactly how many of that arrangement go on with each pair. On a tray with two or more, everybody does the same thing. Start with no loans and carry the marks forward. The tallies fix the totals for every arrangement right down to the finishes.

The two three-card alterations themselves preserve the loan record. In the first alteration the only loan on every changed journey is at the second look. In the other it’s at the first. So every drawer with the right handfuls and lines of light already has the right loan counts. You can give the lady her pencil back.
