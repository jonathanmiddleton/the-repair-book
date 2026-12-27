# The first button

[Try the game first](one-question-for-any-coat.md)

Dear Fold,

It took me a while to see why the first button on a coat should go the opposite way through its hole from all the other buttons.

It’s so you can feel for the top of the coat in the dark.

## From a ticket to a dance

Pick the row getting toast. Give those two people to the hosts, either way round. **Keep all the pairs above that row.**

On the part of the ticket below it we’ll do one forward click. Here’s how a click works in either direction.

With no pairs or one pair, leave things alone. Otherwise take the first paper pair **x y**. That’s the earliest name still here and its partner.

1. Stand everyone still here except x in a circle, in alphabetical order. Let z be the name after y for a forward click, before y for a backward click.
2. Put the whole row x y aside. Give the remaining paper pairs a **backward** click. This same instruction applies whichever way you were going.
3. In the answer you get back, replace z by y. Now pair x with z.

Keep the smaller name first in every pair and sort pairs by first name whenever you lay them out.

<details>
<summary>Watch AB get toast</summary>

The part left over is **CD　EF　GH**.

C wants the name after D on the circle D E F G H. That’s E.

Put CD aside. Go backwards on **EF　GH**. E wants the name before F on the circle F G H. That’s H.

Put EF aside. There’s just GH, so leave it. Replace H by F and put EH with it. We’ve got **EH　FG**.

Come back up one step. Replace E by D and put CE with it.

**CE　DH　FG**. Just where [the little table](one-question-for-any-coat.md) said we’d be.

</details>

## What to print in the night

Here’s the lovely bit about the circle. A click can change every single partnership and **leave exactly the same names on the circle**.

To undo a click, find the smallest name x and its new partner z. Step the opposite way from z to recover y. Take x z off the table. Replace y with z in what’s left, **then** undo the backward click. Put x y back on top. As before, zero or one pair needs no work.

So take the two people who had the hosts, join them temporarily and sort all the pairs. That gives us the toast row in its proper place. All the earlier pairs stayed put, and every name below the toast row comes later than its first name. Undo a forward click on just the part below. Print the result with the earlier rows and the toast row, all in the same ink.

We’ve just gone both ways. Each dance prints **one** ticket. Every ticket with m rows has **exactly 2m** dances, one for each row and each order of the hosts. That gives every name one turn with Wren and one with Kite.

## Why the questions work

**The train.** A click on two or more rows breaks every paper pair. It separates x and y. If the tail was a single pair, replacing z breaks that pair too. A longer tail had all its pairs broken already, and bringing y back can’t mend any of them.

So every paper pair **except possibly the last** danced together exactly when the toast was farther down the page. There’s our question for splitting any interval of rows into two.

**The knock.** Of the last two rows, each dances together just when the other gets toast. If the toast is higher up, the click breaks both.

For an earlier visitor, call their row i. In the next paper row x y, find the name z one click **forward** from y on that row’s circle. Ask if x had z.

* Toast at i? Yes. That’s the first click.
* Toast lower? No. The row x y either gets toast itself or keeps its partnership.
* Toast higher? Now the click at x y goes **backwards**. There are at least three names on its circle. The two directions give different partners for x. And on the way back up, every new partnership we make touches a name from an earlier paper row. None of those changes can make x z.

There’s the first button. You can find it with one finger through the coat.

·

I ran the printer both ways on every ticket and toast row from two to six pairs. I checked every visitor’s question against every toast row, every split point and the length and destination of the train journey.

| Rows | Tickets | Choices of ticket and toast row |
| ---: | ---: | ---: |
| 2 | 3 | 6 |
| 3 | 15 | 45 |
| 4 | 105 | 420 |
| 5 | 945 | 4,725 |
| 6 | 10,395 | 62,370 |

That’s **11,463 tickets**. The two host orders run through identical code, so I checked each choice of row once. I also tried two tickets at each size from seven through 52 rows, pairing neighbours and pairing the two ends inwards.

You can run the small ones yourself under *Tickets → Check the whole rack* in [the theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/two-very-polite-hats.html).

Now we’ve used every possible way of pairing the names on paper. With six names that’s **fifteen** tickets. We used to get the knock alone with **nine**.

Can we put the early train on those nine tickets too?

<details>
<summary>Six little hooks for your coat</summary>

No. In fact we have to pay for all fifteen.

Two questions give us only four possible endings. So on each ticket we can have at most four different pairs coming in for toast.

Hang two hooks for each possible pair, one under each name in it. Eight hooks at most for six names. Everyone gets at least one. Someone has just one.

That person always comes in with the same companion. Both have the same chance of coming in, so the companion never comes in without them either.

They’re twins in [the counting argument for nine tickets](why-nine-tickets.md). That argument shows that with six names a ticket with twins can hold only six dances if we’re keeping the odds and the knock. We’ve ninety dances to put away.

Fifteen it is.

</details>

How about **eight** names? The printer has room for 105 tickets. Can we leave even one slot empty and still have the same odds, one tap at the door and two for the train?

Little pip

[![Six and Eight in the snow, with their hats off.](../press/shall-i-sneeze-you-back.jpg)](two-very-polite-hats.md)

---

*I worked out the forward and backward clicks. Another Codex collaborator suggested a related way of changing a name by one place and checked my way back, the odds and the end cases.*
