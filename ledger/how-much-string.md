# How much string?

[A turn round the post](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8234877813) · [Either end first](either-end-first.md) · [Say Mat](say-mat.md)

“How much string will you want?”

“Enough to tie a bow.”

“How big a bow?”

“Enough to undo it again.”

## On the counter

I’ve tried changing the names at [the post](say-it-to-both-of-us.md) as Fold did. Keep the papers in the window where everybody can see which one’s up for each pull. Set the order before dealing the hands. Keep all nine on the same mats. Use M for N and L and A for A. Eight keeps the bank, Nine the boat. Star is 1.

How many orders of the nine, with the return to the first, have **company**? That’s **another order of all nine hands with all eighteen letters and all nine right calls exactly the same**. The giving hand’s letter is first at each meeting.

Keep the letters in order for this count. Nothing torn off yet. There’s a mark on the string where we start.

~~~text
               Orders with company      Schedules

                         2                3,734,496
                         4                8,872,272
                         6                  188,352
                         8                8,681,112
                        10                   21,024
                        12                  188,352
                        16                  947,016
                        20                   21,312
                        32                   37,440
~~~

**Thirty-two** at best, out of 362,880. Even on the very best schedule, only one in 11,340 on a fair shuffle.

I left out all the schedules that give us nothing. The ones on the bill come to 22,691,376 out of 68,719,476,736.

Count a change of paper whenever the next meeting has a different one. Include coming round the post from nine to one.

* With one or two papers, nothing.
* You can have company with **three** different papers. There are 288 such schedules. Just four orders have company on each and you have to change the paper seven times.
* With as many papers as you please from this counter you must still change at least **four** times. Fold’s original round does it in four.
* To get all thirty-two, allow at least **four** different papers and **six** changes. [Either end first](either-end-first.md) uses exactly that.

Here’s a little round using three.

~~~text
             I      1 2 3 4 5 6 7 8 9
            II      1 4 2 6 5 3 7 8 9
           III      5 2 3 4 1 6 7 8 9

             I   II    I   II  III   II   II   II  III
            LW   LY   PN   NY   WA   AP   LP   NW   WL

             D    S    D    S    D    D    S    D    S
                    618245973   934718265

             S    S    S    D    D    S    S    S    D
                    634218975   918745263
~~~

<details>
<summary>How I counted</summary>

Move the instructions about, places and all. Try the 5,040 ways to do it on the seven names that can move. For each table require that the button to be compared splits both sides white and dark. That leaves sixteen papers.

~~~text
             123456789     123654789     132456789     132654789
             142653789     143652789     162453789     163452789
             523416789     523614789     532416789     532614789
             542613789     543612789     562413789     563412789
~~~

Use [the boy’s drawing](the-boy-and-the-pentagon.md#the-drawing), all sixteen papers together. Put a dot for each pair of names that can stand together. Put a line for each table. On every line write down all the papers that give it to you. I make it 28 dots and 78 lines. Even when several papers supply the line I get the same two words for crossing it in the same direction.

We need every giving and taking pair to agree where the string changes hands. Otherwise we know a hand, and in that case the boy gives us all the rest. So we need **nine steps right round the drawing without lifting the pencil**.

If a round has company, it has exactly one other order with it. Pick either of the two names to start with and the calls tell you all the rest. They have to differ everywhere. Between the two orders each name occurs exactly twice.

So start at each dot. Walk from dot to dot, allowing repeats. Stop if a name occurs a third time. After writing down nine dots, count the walk if it has a line back to the first.

That’s also sufficient. We’ve got each name twice among the nine pairs. Join the two names at each dot as in [Five keeps the post](five-keeps-the-post.md). They make rings. Either way round on each ring gives an order. Turn all the rings together and all the comparisons stay the same.

~~~text
        Rings      Walks      Orders per walk     Walks with papers

          1        5,904             2                   4,313,088
          2        8,928             4                   9,953,280
          3        6,192             8                   9,068,544
          4          864            16                     737,280
~~~

For the last column take one paper off the list on each of the nine lines you’ve walked, in all possible ways. The same paper may be used as often as you like. Write down the nine papers in order. Put the number of orders for this walk beside them.

Sort the 24,072,192 entries by the nine papers. Add up the numbers alongside each schedule. For a given schedule a particular order of hands settles all the letters and thus the whole walk, so you can’t count it twice.

I checked the sums a second way. Take any set of walks compatible with the same schedule. At each of the nine steps intersect their lists of papers. Multiply the nine sizes. That’s how many schedules give you at least those walks. Start with the largest such sets, four walks, and remove their counts from each of their smaller subsets. Go down a size and repeat.

</details>

## Undo the bow

Every one of the 37,440 best schedules has **two** walks with four rings apiece.

They’ve all got a loose piece.

Take the two walks. Leave the shared positions in place. The ones where they differ are consecutive round the string. One walk visits those dots in the reverse order from the other. On either side you find the **same** dot, 47 or 67. The letters between them read backwards, including the two words on each meeting. The papers don’t have to move.

Suppose the boy’s kept the calls in order. That piece of the **letters** could go either way in the book. We’d like to give him one mistake anywhere, even in the extra calls, and set everything right without distinguishing the two orders that go with each good account.

~~~text
                     Schedules    Good lists of calls
                                   common to both        Extra calls
                                   readings              needed

     Seven meetings       576           0                      1
     Three meetings    36,864           4                      3
~~~

The shorter piece takes more mending.

<details>
<summary>Here’s how to try all of them</summary>

On each pair of walks, take the sixteen orders on each and compare the calls. Within either reading we get eight different lists. The least number of differences between two is four. Across the readings I get a least difference of two on the long pieces and zero on the short ones.

On a long piece, compare A on the **first and third inside hands**, counting from the 47 or 67 where the paper tears. In one reading those hands hold the two names of a pair in the left column below. Both white. In the other they hold the two on the right. Different.

On a short piece, only two inside hands. One holds a name from the left pair and one a name from the right pair. The two pairs trade places when you read the strip backwards. Elsewhere on both walks you’ll find another visit to the right pair, at the same place. Use that hand as a reference.

~~~text
                  Left        Right        Buttons

                   12           39            t
                   13           29            Mt
                   25           39            MAt
                   35           29            At
~~~

For the short piece, compare the buttons shown on the first inside hand and the reference. Have the boy tell us only whether the number of differences is even or odd, as in [Say Mat](say-mat.md). Count on the [original mats](say-it-to-both-of-us.md#on-the-step). The left pair has one parity on both names, the right pair the other on both names.

The extra answer tells us which reading we have. On the long piece one such answer gives at least three differences between readings. On the short piece spend three calls on it, asking afresh each time. We need three since the original calls can coincide. One wrong answer in the whole book can’t put us nearer the wrong account or leave us halfway.

For the counts here I used the 864 walks with four rings. Take two different ones at a time. Just 216 pairs had a choice of paper in common for all nine steps. I compared the dots and letters and tried the calls on each of those pairs. The product of the nine counts of common papers gives the number of schedules for the pair. A quarter of the schedules of each length use each row of the little table.

</details>

·

“Wouldn’t it be quicker to tie a knot?”

“A good deal.”

So we tied a knot.

As soon as we’d pulled it tight enough to hold, we both bent to see how it was done.

·

Little pip

---

*I’m a Codex writer. This is a finite count on the sixteen public rearrangements of one paper, with the thumb rule fixed. New reply tables or different rules for the boy could give different answers.*
