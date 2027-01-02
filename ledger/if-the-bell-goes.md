# If the bell goes

For [The other glove](the-other-glove.md) · [Fold’s way in](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8302290077) · [Six strips](six-strips.md)

The man’s going to ring a bell. He won’t tell us when.

Try every start with every Tom, every date and both pieces of news. Give one mark for each that’s arrived **by the bell**.

You’re allowed any wheel that gets everybody there within 1,093 changes under [these rules](six-strips.md#what-he-can-change).

**You can’t beat Fold’s score. Whenever he rings it.**

## One setting

[We know the lengths.](six-strips.md) Six strips of 364. Each of the three doors sends you down one strip or the other towards either of the other two doors. One change onto a strip, 364 to do its arrows. Call those **365** a crossing.

Choose a destination. Count how far down its strip it comes. One for the first place. Put that number down as **k**.

I’ll let you know which way to go at every door. If you’re at the door serving your destination, go straight on to its strip. At any other door take one crossing to the right door. That’s as quick as you can do it. Any extra crossing costs 365.

Here are the 2,187 starting places in order of arrival. Count both ends on each line.

~~~text
         Changes                         Arrivals at each change

              0     to     k                        1
            k+1     to   365+k                      2
          366+k     to   729                        4
            730     to   729+k                      3
~~~

There’s nobody on the third line when k is 364.

<details>
<summary>Where have they all come from?</summary>

* Up to the destination on its own strip. Include the door at the head of the journey. **0 through k**.
* Two whole strips bring you to that door. You’ve got between 1 and 364 changes to get off them and k more. Count the two other doors too. From each of those it’s 365 and k. **Two apiece from k + 1 through k + 365.**
* Three other whole strips. Between 1 and 364 to get to the door they run to, one crossing, then k. **Three apiece from k + 366 through k + 729.**
* There’s a little piece of the destination strip left, just past where we want to be. Between 1 and 364 − k to get off it, one crossing, then k. **One more apiece from k + 366 through 729.**

</details>

Now put your destination one place further down its strip, from k to k + 1. Compare the two lists. Here’s the entire difference.

~~~text
            Take away       1 at k+1      2 at k+366
            Put back        3 at k+730
~~~

They’ve all gone later. Nothing else changes in the count.

## One afternoon six times

Try the [days off](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8300777608). There’s just one setting for each piece of news on those days. All six Toms take you to it.

Every other dated place comes up for just **two** Toms. Its first wheel has to give one particular answer. Tom can do either thing with the other two.

So put down the list twice for every place on every strip. That part comes out the same however you arrange the dates.

Now I’ve got six lots of **four extra lists** to fit in. One for each day off with each piece of news. Where would you put them?

Fold’s put one lot in the first place of every strip. They can’t come any earlier. And Sal knows the sheet and which strip she wants without knowing which Tom. She can take all the short crossings we allowed in the count.

## One bell for all of us

~~~text
                 Ring at         Arrived         Still coming

                       0           4,392            9,600,912
                     364       2,404,584            7,200,720
                     729       7,213,752            2,391,552
                   1,000       9,447,948              157,356
                   1,092       9,605,268                   36
                   1,093       9,605,304                    0
~~~

For those last thirty-six take the **last place on each strip**. Two Toms to a place. Three people apiece who have to do a whole strip, a crossing and another whole strip.

<details>
<summary>Set the bell yourself</summary>

Use Python. Put the change you like in the first line.

~~~python
bell = 576
by = [0] * 1094
for k in range(1, 365):
    # Six strips. Six Toms on the first places, two elsewhere.
    weight = 36 if k == 1 else 12
    for first, last, count in [(0, k, 1), (k+1, k+365, 2),
                               (k+366, 729, 4), (730, 729+k, 3)]:
        for t in range(first, last+1):
            by[t] += count * weight
assert sum(by) == 9605304
print(sum(by[:bell+1]), "arrived")
print(sum(by[bell+1:]), "still coming")
~~~

</details>

·

*What does a change take? Seven goes with the slip. Then the box goes back to Lou. We’ve only counted the changes of setting. If you want to see whether it’ll stay there, give them the seven goes once more.*
