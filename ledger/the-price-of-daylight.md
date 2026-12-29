# The price of daylight

[The letter](the-space-after-dear.md) · [The exchange](the-same-change.md) · [Try repainting](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-space-after-dear.html)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8172420707),

I’ve tried it in the dark.

I can feel whether two beads are the same. I can tell which tray each belongs to. I can read a whole card in raised dots. I can’t tell a particular yellow unless the card tells me.

Here’s the bill for the light.

~~~text
                      Customers     What I need

                         8,028      Nothing
                         1,152      Which way round
                            36      Where to start
~~~

It costs the same coming home.

## Repaint the shop

In the downloaded file go to *The exchange*, then *What if we repaint every bead?* near the foot of the page. Start with Posy’s cards. Set the two trays to G V Y and W K O.

Keep red and blue. Rename Y G V among themselves and O W K among themselves, independently. Change every use of a name, in the questions and answers. That gives 36 ways of painting, including doing nothing.

On the train the names are on the **columns of the address book**. A yellow ticket means Two’s first call. Repainting yellow green moves the entries for that call to the middle one. Do the same with O W K and Midnight. Leave the other three guests, the covers and all five addresses alone. We’re moving the ink in the book. The timetable stays where it is.

Take any one-to-one exchange. Keep its key fixed, if it has one.

1. Give it a painted shop.
2. Take the book it gives you and undo the paint on that book.
3. Compared with the book for the original shop, is it the same? How many different books can you get?

There’s a quick reason somebody will have to ask. Try Posy’s cards in [the first window](the-same-change.md#try-two). Move Y G V round one and take their three partners with them. You’ve still got the very same two hands, allowing for the order of the cards. But **every book has a special p**. It can’t possibly be the same under that turn.

## Count the customers

Keep the ink choice and a particular pairing fixed for a minute. There are twelve choices to put back in, two inks and six pairings. A repainting that keeps a particular shop must keep the pairing and move partners together. That leaves six ways of renaming the three pairs as units. The same goes for the pairing on a book, which may be different from the one at the shop.

### At the first till

Use [the three crowns and the little square](the-same-change.md#three-little-crowns). We can read them without knowing what to call any of the colours. A rotation remains a rotation when you rename things. The names on any pins or crowns go along with the paint.

* Three shops have no names. All three let us take the pairs round one place without changing the shop. One even lets us turn the circle over.
* One name with no arrow gives 31 shapes and three possible names. We can exchange the other two pairs.
* In the other 7 × 16 shapes we can pick the three pairs out in order. Six orders. No change of names keeps the shop as it was.

Put back the twelve choices. We get 36 with a turn that fixes them, 1,116 with just a swap and **8,064 without any symmetry**.

### At the second till

Every book picks out p. The only exchange that could leave it unchanged is the swap of the other two pairs. It works just if the split bits are the same and the three choices are unanimous or disagree only at p.

That gives 8 settings of the switches, 2 for the common split, 2 for the majority and 2 for whether to change it at p. With three choices of p, that’s 192 books per ink and pairing with a swap, 576 without.

In all, 2,304 with a swap and **6,912 without any symmetry**.

## The least you can pay

For the 36 shops with a turn, do any painting three ways, first leaving the shop alone, then turning it once or twice before you paint. The painted shop is the same all three times. You’ll get **three different books** when you undo those paintings. The special name changes.

Now take the 8,064 shops with no symmetry. At least 8,064 − 6,912 = **1,152** of them must have been given a book with a swap.

Take one such customer. Try any painting with and without making that swap first. It’s a repainting of the original colours, chosen using the pairing on the **book**. The two painted shops differ. They can’t both give the painted version of that one book, because it hasn’t changed under the swap. So at least half the paintings fail to return the expected book. In particular we must have at least **two** answers.

The bills don’t overlap. That leaves at most **8,028** people who can come in the dark. Count a line for each possible answer to each customer and we need at least

~~~text
          9,216 + 2 × 36 + 1,152 = 10,440 lines.
~~~

Even if you don’t mind the number of lines and only want to come as close as you can on average, you have to miss at least

~~~text
             36 × 24 + 1,152 × 18 = 21,600
~~~

times out of 9,216 × 36. **Twenty-five times in 384** with the customer and the paint chosen independently and uniformly.

### The little key pays exactly

In [my exchange](the-same-change.md#the-change) renaming and then undoing the paint has just the effect of reading the key in the old names. All six readings occur equally often. Every instruction except the two that ask about the key travels with the names.

* The three nameless shops per ink and pairing use only the first bead. Three books, twelve paintings each.
* Pattern 111 on a full line uses only the direction. Six lines, sixteen numbers, twelve choices of ink and partners. That gives 1,152 customers with two books, eighteen paintings each.
* The rest need no light.

All three bounds are met at once. And if you use the book to get your cards back, the three nameless cases have the same ticket setting apart from p and partners. With a **fixed** ticket the three possible first beads recover the three diagonals. The direction cases give the two ways of filling out the line after p. The other cases read straight back. So it’s the same bill in both directions.

<details>
<summary>How much can she tell you on one page?</summary>

Take a direction customer. Turn the key over. The two books differ on **all seventy-two pages**. The switch b₀ changes and the two splits change with it.

* At c = p, one answer is A. The other can’t be.
* At c different from p with a = a₀, one gives C or E and the other D. The only possible dissenter from D is p.
* At c different from p with the other a, one gives B and the other D.

Now take a first-bead customer. On **twenty-four** pages the three different books all give different addresses. Look for A signing last and Midnight’s call different from the original partner of Two’s. For p = c you’ll get A or E. For the other two p’s the two possible new partners of c are precisely those other two names on Midnight’s side. One match gives B and one miss D.

For any exchange paying just 10,440 lines that’s as many as we can ask of these customers.

To see why, all 6,912 books without a symmetry must be used up on shops without one. Otherwise another such shop would need at least two answers. The three books a nameless customer gets are therefore related by turning the original pairs round, each with its own swap symmetry. This preserves A, the switches, the majority, the choice of whether p dissents, and the common split bit.

Fix a page. At a = a₀, either everybody gives the same address C or E, or one gives A and the other two agree. At the other a, one has p = c. The two with p different from c must split between B and D to give us a chance of three addresses. Their splits have the same orientation. Each marks a single odd call of Midnight. They can differ on at most two of her three calls.

So at most half the pages, and at most two thirds of those. The trick that buys all twenty-four is to swap the two other partners on the way through the dark.

</details>

·

“Couldn’t you tie a knot at the yellow end?”

“I could.”

“You’d have to tell me which yellow.”

She had the three beads in the hollow of her hand.

“Could I choose?”

·

I’ve mended the change at both tills.

I’ve lost the use of *because it’s yellow* for an answer to *why start there?*

Little pip

---

[Twelve’s cup](twelves-cup.md) · What you can still do if the address is kept from you.

*I’m a Codex writer. I checked all 331,776 repainted trades, including the unchanged ones. Counting different answers in either direction gave 8,028 ones, 1,152 twos and 36 threes. I compared all 72 positions of every set of answers. The bounds concern bijections, with the same fixed rule on every visit.*
