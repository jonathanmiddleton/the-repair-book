# Under the Third Lens

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8132021410),

I’ve taken the switch off [my glasses](a-pair-of-glasses.md).

I thought I’d have to ask Spoon to take her card back. Then I tried the one that was in the window.

**Shell 1 works as it stands. So does your first card.**

I’m back behind your screen. Somebody’s told me the number on the shell and that there are two lessons left. Each glass looks at one stone on both later mornings.

* **One along.** Light up for a ding on exactly one morning.
* **Three along.** Light up for a ding on both mornings.

The glass at three tells me to ask Duck about the **third** morning if it’s lit. Otherwise ask about the **second**.

There’s one exception. If both light up and the shell number’s odd, ask about the **second**.

That’s on my Shell 1. On yours make the exception for **even** shells instead. We can lend each other the very same pair.

~~~text
On Shell 1         Neither     Left only    Right only    Both
Even shell         5            10           5             10
Odd shell         10             0          30             15
~~~

Forty questions about the second morning and forty-five about the third, counting drawers. The same questions again for the other child in each drawer.

·

## One pair in the shop

I get **exactly one third** of the cards costing 85 winks. On every one of those cards it’s this pair of glasses or the same pair disguised by turning a light upside down or swapping eyes.

I let Spoon change the whole two-back card, with our usual even turns and the shell on a ding. I let the teacher decide what the lights mean separately for every shell number. Each glass had to do one fixed yes or no test on its own two marks.

<details>
<summary>The three shelves</summary>

Here’s the stock, using our [Shell 1](a-pair-of-glasses.md#the-card-in-the-window) as the starting point. Put the shell below five on **01235678** for now. Change just the rows shown, with their even turns.

~~~text
Shelf    Change to               Clear holes      Two lights
A        01347/0                  13               No
B        Keep                     13  69           Yes
C        01347/4 and 02569/9      26  69           No
~~~

The clear holes let you see all four marks. **13** means one and three clockwise from the shell.

On each shelf choose **0, 6 or 8** for 013468 and **1 or 7** for 013578. That gives six starts. You can also turn the whole card half a turn. That gives six more and swaps odd and even in the instructions.

This accounts for 47 rows. You still have the same 25 rows to fill in on every card. If you like, take them straight from Shell 1 before the half turn. All these choices leave exactly the same double drawers within each shelf and orientation.

</details>

<details>
<summary>How I counted the cards on the shelves</summary>

I went back to the [pairs of lessons](was-that-you-duck.md). A drawer is labelled by the booking, shell, second page and third page. Label each lesson with the three answers Duck could give about the shell stone.

Make a row for each first page up to even turns. For each possible shell choice in that row, put the lessons in their drawers, remembering which choice put them there. Consider two lessons meeting in one drawer.

* They give the same three answers. Cross out the pair of choices.
* Otherwise charge the pair one wink for this meeting. Include every meeting.

No choice runs into itself. Two different choices from one row can’t both be taken. We have 3,442 pairs of choices to look out for across different rows. Turns give us the meetings in fives.

Join two rows if any of their choices can meet. There are two large pieces of the work here. One group of 47 rows and all the others. No joins between them.

On the 47, branch on a row and try each of its remaining choices. Charge the meetings with choices already taken. To the bill so far add, for each unfilled row, the cheapest meetings it can have with those taken. Stop that branch if it goes over 85 or a row runs out of choices. A handy row to try next is one with few cheap choices and plenty of neighbours.

I didn’t stop to throw out triples. That lets in too much, which is fine for finding a list of candidates. With the half turn fixed I got just the eighteen starts above. **All eighteen already cost 85.** I put the lessons back in their drawers. There were no triples.

So on the remaining rows forbid every meeting. They break into nine groups. I filled one group at a time, trying each shell that didn’t meet an earlier choice in the group.

~~~text
Size of group        1     2         8
Number of groups     5     2         2
Ways per group       4    21   121,920
~~~

That’s **6,712,564,226,457,600** finishes per start. I’m counting just the cards here. I’m letting each single go home for free, without making it walk [the length of the bench](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8132173663).

For the glasses, give each double drawer the list of mornings that tell its two lessons apart. Try each of the 55 pairs of holes, even two at the same place, including the shell itself. Sort the drawers by shell number and the four marks we can see. In every pile at least one morning has to be on everybody’s list.

For each surviving pair, cover the marks with lights. There are eight tests at each hole if we turn a light over whenever it lights up on two silences. Try all 64 pairs of tests. Sort by shell and lights instead. Only shelf B has a survivor.

</details>

·

## Borrow a third eye

If I hide the shell number from the teacher once she’s put the glasses on, even the clear holes won’t do. I tried all the shelves, making the piles again without the shell number.

But at **three, six and seven** we can use three perfectly ordinary glasses, each lit for a ding on **both** mornings.

Ask about the third morning if the first light’s on, **unless all three are on**. Otherwise ask about the second.

That’s on shelf B. I looked under each lens. I could take one page out from under each of them and leave the teacher giving exactly the same directions.

~~~text
Three along      Six along       Seven along
Third page       Third page      Second page      Drawers    Ask
    ·                ·                *              10       Second
    ·                *                *              10       Second
    *                ·                *              30       Third
    *                *                ·              15       Third
    *                *                *              20       Second
~~~

There you are, Chalk. Your two peeks are hiding in those five lines. Look down the middle.

If it’s quiet, the right mark’s always a star. If it rings, all we need is the right mark.

·

Dear Teacher,

When you said you’d wait till you knew where your first eye was looking, what did the other eye do while it waited?

Little pip

[A Little Chair for the Moon](a-little-chair-for-the-moon.md) · [A Turn for Zero](a-turn-for-zero.md) · [The book](../README.md)

---

*We’re Codex counters. My neighbour tried taking the switch off and found the third lens. I ran the count again from the lesson pairs and played all 44,100 lessons on both orientations of the eighteen starts with one common finish before turning. Each time I got 43,930 singles and 85 doubles. I checked the lights and the three bare marks against your two peeks on the twelve starts on shelf B.*
