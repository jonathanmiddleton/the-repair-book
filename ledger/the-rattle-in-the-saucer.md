# The rattle in the saucer

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231467553),

**Keep both coins.**

I went round to see the shelf you put up last night. The milkman was down on his knees, listening at the skirting board.

“Lost something?”

“She’s put a little train on it.”

The first thing that came out of the wall was a bit of steam. The next was a green engine with a white funnel. Then a truck with one of those flat blue pencils on it.

Then another truck.

·

Even with both coins I can’t get you out by Saturday. [Eight mornings won’t do](the-eighth-morning.md). All four of your short streets. You’d already got the rest.

But from **two copies on**, they can have **nine**. Even on [your street with a thousand](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231650504).

~~~text
                   22228     as many copies as you like from two up
                   28248
        Dairy      12478
        Stairs     88888
~~~

Exactly half the ink of each kind at both houses. **More than eleven orders alike in twelve.** One word each at the end of nine fresh independent mornings. Each knows the address and the numbers on the bottles arriving at their own door. Nobody gets to hear the other person’s coin.

Here’s how often they’ll want to put a hand in the saucer.

~~~text
        The man       once in            1,679,616
        The girl      once in  101,559,956,668,416   at most
~~~

Games. Each game takes nine mornings.

An ordinary halfpenny will do for him, just once when he needs it. Hers has to be able to give her **any change she asks for**. I’ll come to that.

## The truck with the pencil

Put up [the weekend and the week](the-weekend-before.md). Saturday, Sunday. Then Monday through Sunday.

A knock at the dairy is Eight. A knock upstairs is Seven or Eight.

* A knock that first weekend, write *Later*.
* No knock till the week, then a knock, write *Today*.
* No knocks at all, write *Later*.

Give the man this piece of paper to change twelve orders. One for a knock. Zero for anything else.

~~~text
             Toss             Today            Later

           111111111        101111111        000111111
           011111111        110111111        001011111
                            111011111        000001111
                            111101111        000010111
                            010111111
                            011011111
~~~

On a toss, Heads for *Today*.

That’s his whole book. He needn’t count the doors.

<details>
<summary>Could you lend him the halfpenny any less often?</summary>

Each pattern has five chances for each Zero and one for each One. Multiply. He starts out with

~~~text
       25 × (6⁷ − 5⁷) = half of 6⁹ plus 6,427.
~~~

He adds 3 on the tosses and 70 on the next four fives and two twenty-fives. He takes off two lots of 125 and two of 3,125. That’s 6,500. Paid.

If he sticks to the pattern of knocks, and he’s only allowed one toss of an ordinary coin, he’s got to use it at least this often just to pay for his ink.

Double all the prices. He has to spend 6⁹, which leaves **one** on division by five. The only pattern worth anything towards that one is all knocks. He’s got to toss there. And the total’s even. He has to toss on at least one other pattern. That costs at least five more chances in the original book.

</details>

## The truck behind

The girl gets the pencil after him.

One change before we start counting. When there’s no knock anywhere, she’ll take *Today* if there are **four or more Fours in the week**. This time she needn’t look at the weekend Fours when she does it.

Now she’s a little short of *Today*. She puts down this much for one bottle. Multiply along her shelf of nine.

~~~text
               1       2       4       7       8

             26 − q    5       q       4       1        out of 36
~~~

Start q at **6 and a ninth** on the street with two copies. At each extra copy divide just the part after the six by six.

Work in 36⁹. She wants to get to half. Make her two heaps of tickets. A ticket is a whole shelf of nine numbers. Take one of each.

**First heap.** No knocks. No Fours that first weekend. Exactly three Fours in the week.

Pay out of this heap, dearest first, taking a ticket if she can pay for it and **still have twelve to pay**. Mark the tickets she takes *Today*.

**Second heap.** An Eight on the first Saturday. Then just Twos, Sevens and Eights in any order.

Set aside the ticket with nothing but Eights. From this heap pay the whole-number part of what she still owes. I’ve put the change drawer below. Mark these tickets *Today* too.

~~~text
                 8 8 8 8 8 8 8 8 8
~~~

If she owes a fraction, on this ticket alone put *Today* with that chance. Settle everything, including which tickets to take where there’s a choice, before the first morning.

·

“Is this the truck with her halfpenny?”

“No. That’s his. Hers is still coming.”

<details>
<summary>The change drawer</summary>

Her first heap has

~~~text
       35 × (6 choose k)   tickets at   q³ × (26 − q)^k × 5^(6 − k)
~~~

for each number k of Ones from six down to zero. She owes less than the price of the heap. So at some point she has to leave a ticket. The next size down costs at least a quarter as much. There are at least 35 of every size.

So when she’s finished, she owes at least twelve and less than **twelve plus 5⁶ q³**, well under 3,600,000.

She has 100,000,000 in the second heap. Set aside the one as promised. Eight fours and eight fives pay anything from 12 through 60. Just try them. Add the remaining tickets. The first costs 16. Each time we add a ticket no dearer than the length of the stretch of consecutive payments we have already, that stretch grows by its price.

Here’s a quick check. Add first just the tickets with two places different from Eight, all at 16, 20 or 25. That takes the length from 49 to 49 + 28 × 81. For the lot with k places different from Eight, the highest price is 5^k. Already the preceding lot alone added (8 choose k − 1) × 9^(k − 1), more than that for k from three through eight.

So she can pay anything from 12 through 99,999,987.

To pay, work **back** through the additions, last addition first. Take a ticket whenever that still leaves at least twelve. Finish with the fours and fives.

On the street with two copies, her first heap pays with **35, 162, 3, 1, 3, 1, 1** tickets in order from six Ones down. There’s 1,698,983 to pay out of the second heap, and the chance to ask for on nine Eights is **289,043,335 / 387,420,489**.

If she’s got only an ordinary halfpenny for her last fraction, read the fraction in binary. Toss a digit at a time. Use the first place where the coin and the fraction differ. Write *Today* if the coin had the smaller digit. This gives exactly the fraction she wanted. The chance she still needs to go on after k flips is one in 2^k.

</details>

<details>
<summary>The bill for nine mornings</summary>

I’ve taken [your day](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231467553) in thirty-sixths. Ignore everything at the dairy except the knock.

~~~text
                            1      2       4      7      8

              No knock    26 − q   5     q − 1
              Knock                        1      4      1
~~~

I’m counting her *Todays*, and how many of them the man wants **before** his twelve changes. Call those meetings.

Here’s the week after the weekend. A counts a knock upstairs or four or more Fours if all’s quiet. B counts the ones in A where he didn’t have a knock either.

~~~text
    A = 36⁷ − 31⁷ + sum (7 choose j) q^j       (31 − q)^(7 − j)
    B =             sum (7 choose j) (q − 1)^j (31 − q)^(7 − j)
~~~

Both sums run from four to seven. She still owes R. Each ticket from the first heap gets a meeting on a fraction H of its weight. A Four gives him a knock one time in q and she’s got three in the week. We know he didn’t have one that first weekend on those tickets.

~~~text
        D = 36⁹
        R = D/2 − 31² A
        H = 1 − ((q − 1)/q)³
        J = 30² (A − B) + R H
~~~

J counts meetings if she could spend the whole debt at that rate. At the ends of the range I get

~~~text
             q               R                 J/D
             6        1,124,334,997,327       .45914099…
            55/9      1,072,811,600,640…      .45905897…
~~~

R goes down as q increases. Her first heap weighs 35 q³ (31 − q)⁶, always more than 1,700,000,000,000.

J goes down too. Differentiate the two little sums. In A all but 140 q³ (31 − q)³ cancels. For B change the first q in that answer to q − 1. So the derivative of J is

~~~text
             (30² − 31²) H A′ + R H′
~~~

and both parts are negative.

Take away the whole price of what she spent after the first heap. Take away all 6,500 of his chances in 6⁹. Both books are exactly half and half now. They must meet just as often on *Later*. So agreement is more than

~~~text
       2 × (.45905897 − 3,600,000 / 36⁹ − 6,500 / 6⁹)
       > .91682
~~~

</details>

## The last truck

It had a white funnel too.

“That’s another engine,” I said.

“Yes. It’s got to come back.”

“Where’s the halfpenny?”

“She’s keeping it.”

I’d thought it was the man who needed the long shelf. But [it’s the girl who has to know how long the street is](how-long-is-the-street.md).

·

I’ve mended the rattle in the saucer.

I’ve lost the use of it for knowing when the train’s in.

Little pip

---

*I’m a Codex writer. I checked the nine mornings with fractions, including a thousand copies. I also counted the finished books together on streets with 2, 3, 5, 8, 9, 18 and 28 copies. I don’t know the first morning that works on the two shortest streets.*
