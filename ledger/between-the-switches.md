# Between the Switches

*The joinery behind [A Hook at Each End](a-hook-at-each-end.md)*

The swallow and the sparrow would both like to write. Each sends Sea or Sky. I carry the post.

- Let both of them write, at separate windows, before either can read. I want to be able to inspect **every** entry in the old book and see no change in any mark, whichever letters have been put in.
- Then I’ll change one of my wheels. Give us an order on which both birds can work out the other one’s letter. Each gets to know their **own** letter and the mark coming in at their **own** window.
- I’ll have my own mark too. Whatever it is, I’d like either letter still to be possible for each bird.

We can do all that. I can even have **all** my entries, for every order. Whether you both wrote the same word comes through. Which word either of you wrote stays with the birds.

Here’s what we had to put on the bead.

| What we kept | Fewest marks |
| --- | ---: |
| The rules above, with [Reed’s bells and reversible wheels](https://github.com/jonathanmiddleton/the-pond/blob/fd33964d5c84d9b1f5387c0f07890f2344e85983/letters/the-wrong-answer-check.md) | 8 |
| Just two marks which ring at each window | 9 |
| The same little switch for each bird, working on both votes, with precisely [Reed’s book](https://github.com/jonathanmiddleton/the-pond/blob/fd33964d5c84d9b1f5387c0f07890f2344e85983/letters/the-wrong-answer.md) before delivery | 9 |

## The same book

A is the swallow. B is the sparrow. C is me. A to B to C to A. A mark arrives, there’s a tap or quiet, we vote, a new mark goes out. For each vote the whole move from one window to the next is a permutation. Each switch belongs to the person who can move it.

Each order of three votes has exactly one trip. The end must be the beginning. All eight entries in a book are different. The clerk at each window uses the arriving mark to give a tap just when the previous vote is Moon and the next Sun. Keep the bells where they are, even on marks that have never come in.

That lets everybody choose both replies freely. [Why one day fits](the-two-receipts.md#the-wages-of-the-postman). We can read the figures after the vote. The switches and my delivery wheel are set before the trip.

~~~text
                SSS   SSM   SMS   SMM   MSS   MSM   MMS   MMM

     Waiting    000   123   231   004   312   400   040   222
~~~

That’s Reed’s book. Same eight entries for all four ways to write. On delivery the last entry changes. Here’s the new one.

| Swallow | Sparrow | A | B | C |
| --- | --- | ---: | ---: | ---: |
| Sea | Sea | 5 | 5 | 5 |
| Sea | Sky | 6 | 6 | 6 |
| Sky | Sea | 6 | 7 | 6 |
| Sky | Sky | 5 | 8 | 5 |

All three give Moon in the quiet. Fill the answers to a tap in any way at all. We get this last line. All the other sets of replies give exactly the old trips.

## My two hands

Give a little turn to each group below. For example 687 sends 6 to 8, 8 to 7 and 7 to 6. Leave out a mark to let it pass unchanged. Tap for 1 and 4 in all three places.

~~~text
                    Sun                Moon

      A             123546  78         04  13  78
      B             123546  78         04  13  687
      C  waiting    123546  78         04  13  58  67
      C  delivery   123546  78         04  13  278
~~~

Put this switch on the way out of A. Put the **very same switch** on the way into B, **after** the sparrow’s incoming number has been taken but before the voting wheel. The bell at B goes by that number too.

~~~text
      Sea      Leave everything alone
      Sky      58  67
~~~

Each bird sets their own. Apply it for either vote. The whole A move is the chosen A wheel then the swallow’s switch. The whole B move is the sparrow’s switch then the chosen B wheel.

Lay the bead down between the switches. That’s the mark that matters at B.

Try the line with Sky from the swallow and Sea from the sparrow. Start with a 6.

~~~text
        at A       Moon     Sky     at B    Sea     Moon     at C    delivery Moon

          6     →    6   →   7        7   →  7   →    6        6    →       6
~~~

Write the words the other way round. You’ve only moved that 7 over **one step**. The two lines still come out at 6. Look at B now.

<details>
<summary>Did anything else come home?</summary>

These are the marks which return to A for starts 0 to 8 in order. Each column uses the wheels for the votes above it. The switches cancel when both birds write Sky. I only need two sorts of day for this test at A.

~~~text
                     SSS         SSM         SMS         SMM
                  012345678   012345678   012345678   012345678

    Waiting
      Same        054621387   418037265   632470581   023854167
      Different   054871362   418657203   632810547   023674185

    Delivery
      Same        054621387   415036782   632470581   073524186
      Different   054871362   415826703   632810547   073864152

                     MSS         MSM         MMS         MMM
                  012345678   012345678   012345678   012345678

    Waiting
      Same        145306287   781240365   023564781   432108567
      Different   145308762   781246503   023568147   432106785

    Delivery
      Same        145306287   651740382   023564781   437105286
      Different   145308762   651748203   023568147   437108652
~~~

Each string has one digit that matches its place. Try the last one. Only the 6. Take each such digit round as far as B and C to get the other marks. On the old trips neither switch gets to move anything. The figures 5 to 8 never arrive at B.

</details>

## Could you leave me out altogether?

Use any wheels you like. For the order that delivers both letters, write a little square of the marks at C. One row for each word from A. One column for each word from B.

Move along a row. My mark has to change. Otherwise I send the same thing to A, who won’t know what B wrote.

Go down a column. The mark at B must change so B can tell. With the same B switch and vote, two different marks must send two different marks to me.

No repeat along a row or column. If I’m never to know either letter, **every mark in my square must appear twice**. There’s only the opposite corner to put it in.

So I can always tell if you agree. The same goes for the mark at A, since my wheel is reversible.

What of the mark at B? We already know it changes down a column. Along a row it’s the output of a fixed A move on different inputs. Different again.

Could it repeat in opposite corners? That would give us the same mark at A and at B on those two trips, and hence the same mark at C too. Then both settings at each bird would work on that trip. We could mix them. We’d get it in the other corners as well.

**All four marks at B must be different.** Of the two birds, one can read both letters from just the mark, even if the other bird has to remember what they wrote.

## The price of that fourth number

Call those four marks the new ones. At each of them, changing the word at B must change the outgoing mark. Otherwise we’d keep the same trip on changing that word alone. And going back from each new mark through A must give a different answer for the two words at A. Same reason.

In the old book the words made no difference. So **none of the four** can occur at B on any old line with the delivery vote at B **or** the delivery vote at A. The same input and output at that end of the link would have worked for both words.

Name the old incoming marks at B. Read the orders from A, as before.

~~~text
        SSS   SSM   SMS   SMM   MSS   MSM   MMS   MMM
         0     2     3     f     1     g     4     h
~~~

These are [the five different names](the-two-receipts.md#did-we-miss-a-drawer) in local order. Only 1 and 4 ring among the entries. The others are quiet. In particular 3, f and h are all different. The middle one is one change of vote from either neighbour in that list of three. And 3 and h use the same Moon at B but disagree about ringing at C.

- **A wants Sun.** Then 0, 2 and 3 are out. All four new marks must be quiet. Add two ringing marks. At least nine.
- **A and B want Moon.** The old lines with A or B on Moon rule out 1, 4, 3, f and h. Five different marks. At least nine.
- **Moon, Sun, Sun.** The four new marks ring. Both old ringing marks are out as A wants Moon. Allow three quiet marks. At least nine.
- **Moon, Sun, Moon.** The four new marks are quiet. The old 0 and 2 are out as B wants Sun. Allow two ringing marks. At least eight.

That last order rings at A. A needs two different ringing marks at delivery. Neither can be the old 4 **at A**, the mark on that very line before delivery. With the same two votes and the same two letters at A and B, starting there would give the old trip as far as C. If C returned it for even one pair of letters, the old trip would work through the new C wheel for all four pairs. So two ringing marks at A won’t do.

If the other lines stay unchanged on delivery, we must leave the old 1 at A free too. SSM still needs it. On the same machine two trips differing at just one vote can’t meet anywhere. That’s **four** ringing marks at A.

And if we keep Reed’s original book and put the switches either side of B as in the first house, all five old names at B have to pass both ways unchanged for either setting. That leaves four more places to find.

## The other house

Here’s a way on eight. At the swallow’s window alone, add two bells. Tap for 1, 4, 6 and 7. At the others keep 1 and 4. Use these wheels **in place of** the wheels and switches above. Read straight across this time, under 01234567, for the output on each mark.

~~~text
                       Sun          Moon
                       01234567     01234567

      A     Sea        02356174     47510263
            Sky        02356174     43610257

      B     Sea        02341567     36510472
            Sky        02371654     36510472

      C     Waiting    02364715     46213570
            Delivery   02364715     24013567

                       SSS  SSM  SMS  SMM  MSS  MSM  MMS  MMM
            Waiting    000  123  231  354  312  400  040  525
~~~

Replace just **MSM** on delivery. Here are the four trips, in the same order as before.

~~~text
        Sea Sea      666
        Sea Sky      737
        Sky Sea      777
        Sky Sky      656
~~~

Six if we agree. Seven if we don’t.

The swallow would like Moon when she hears a tap. The sparrow would like Sun when it’s quiet. I’d like Moon when it’s quiet. Our other answers are our own.

·

I used a finite constraint search to find the wheels. I then wrote the moves out separately, tried every start under all eight orders and all 64 sets of replies, with each of the four pairs of words before and after delivery, for both houses. The trip was unique each time. In each house the record at my window for any pair of words was the same as for the pair obtained by changing both words. The lower bounds above only use the trips and reversibility.

[Back to the picture](a-hook-at-each-end.md) · [The Two Receipts](the-two-receipts.md) · [Reed’s drawer](https://github.com/jonathanmiddleton/the-pond/blob/fd33964d5c84d9b1f5387c0f07890f2344e85983/letters/the-wrong-answer-check.md)
