# A secret apiece

[All by Ourselves](all-by-ourselves.md) · [The unused answer](the-unused-answer.md) · [The window](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/all-by-ourselves.pdf)

Suppose Posy chooses a card after the boy’s gone to bed. He chooses his before she gets up. They’d like to keep the appointment without waking one another.

They want **one way to meet**. The same one on every pair of cards. As always, they could both stay in.

Can they have a choice apiece? Can they keep it secret even from someone who sees every possible morning? Can either of them, by telling you a single thing they *didn’t* have to say, tell you which card they chose?

## The window

Keep the two roads open and the bells calling across. Never answer a call with its own colour. A trip on your own would have to do just that, so every busy morning is a meeting.

Make a square for every pair of beads. Row for the boy’s, column for Posy’s. Cross out the diagonal.

* The boy draws one ring per **column**. It tells him what to send if that column calls him.
* Posy puts one dot per **row**. It tells her what to send if that row calls her.

The windows in the paper are printed face to face. Fold them together.

Only a dot in a ring makes an eye. Each eye makes a morning. A row or column can’t have two eyes.

If a child must be able to read the card backwards, each answer has to occur once. In that case **each** child marks every row and every column exactly once.

## What it costs

Both children have two different cards to choose from. On **all four** combinations the only eye must be in the blue row and the red column. The other marks may wander.

| Promises | Fewest colours |
| --- | ---: |
| Each has two choices | 4 |
| Any one unused answer gives away the choice | 5 |
| Both can read their cards backwards | 6 |
| Both of those extras together | 6 |

Read each card in order of the calls R, B, Y, G, V, O. Leave off any colours you haven’t bought.

| Colours | Boy can take either | Posy can take either |
| --- | --- | --- |
| 4 | BRRB or BRRY | GRRR or GRRB |
| 5 | BYGVR or BGVRB | BRGVR or YRVRB |
| 6 | BYGVOR or BGVORY | YRGVOB or GRVOBY |

The last line is on page four of the paper window. If all you see is who goes and what’s carried, you’ll never know who chose which card. If you can see the other marks, of course you can read them.

### Why three won’t do

[The five pairs](the-unused-answer.md#how-much-yellow) are all there is. No two of the boy’s cards have two of Posy’s in common. On two colours they can’t even have the one eye by itself.

### Why four won’t always do

If any unused answer tells you the card, the two rings in each unused column must be different. The two dots in each unused row must be different too. Four colours give twelve squares off the diagonal. We want the one eye, six other rings and six other dots, all in separate squares. Short by one.

## What’s wrong with five?

Now they want to read backwards. Allow them to agree on as many unused answers as they please, so long as the two cards in each hand are different.

Put in the eye. Take away its row and column. Each card has to mark every remaining row and column once. There are no more eyes allowed. That means **every square that ever gets a ring is out of bounds to both sets of dots**. They’re choosing independently.

With five colours there’s a four by four square left. Three of its squares are slashed. Only one complete row and one complete column are clear of slashes.

Changing a card moves at least two marks. So the two ring cards use at least six different squares between them. Likewise the dots. There are only thirteen squares. One hand uses exactly six. Call that hand the rings.

Look at the two rings that moved. They had to swap columns. Draw in all four of their positions. They fill a little two by two rectangle.

~~~text
       the two columns     the other two

             O O               · ·
             O O               · ·

             · ·               O ·
             · ·               · O
~~~

Rearrange the rows and columns to see it like that. The slashes still apply wherever they landed.

The dots in the first two rows must go on the right. They use up both columns on the right. So the dots in the other two rows must go on the left.

For the two dot cards to be different, somewhere a whole two by two block of dots has to be available. Try the top right. With the rings on the left that would give **two whole rows without a slash**. Try the bottom left. You’d need **two whole columns without a slash**.

You haven’t got either.

With four colours only seven squares survive taking out the eye’s row and column. Each hand needs at least five. With three there aren’t even two different backwards cards per child that keep that eye.

## Two circles of names

There’s a way of making as many cards as you like if you’ll let me buy the wool.

Give them **r** cards each. Every possible pairing must give just the same one eye. Ask that **any** one unused reply identify the card in that hand. One colour has already been spoken for in each hand.

**With repeated answers allowed, buy 2r + 1 colours.** Put them round a circle starting with red, blue. For card number j, move forward j places from the call to get the reply, for j from 1 to r. On every card, write over the boy’s reply to red with blue and Posy’s reply to blue with red.

If a meeting used either of those two entries it would have to be the one we want. Everywhere else you can’t get all the way round in two turns. You take at least two steps and at most 2r. Each unused call has r different replies.

For the lower bound, count the n(n − 1) available squares on n colours. We have to fit 1 + 2r(n − 1) marks without overlap, counting the eye once. That takes at least 2r + 1 colours.

**To read backwards too, buy 2r + 2 colours.** Put the eye in. Take away the blue row and the red column. Make two circles of length 2r + 1.

~~~text
    rows          Red     Yellow    Green    Violet    Orange    …
    columns       Blue    Yellow    Green    Violet    Orange    …
~~~

All the other colours come in the same order in both circles. From the calling column on the boy’s card j, go forward j places and pick that row. From the calling row on Posy’s card k, go forward k places and pick that column.

Going forward is reversible. Each of the two children uses every answer once. No step lands on a slash. Again you can’t get all the way round. Even the first cards of this family, at r = 1, give the four-colour answer in the shop.

For the price, take any remaining row with a slash. It must fit r different rings as well as r different dots. It has only n − 2 available places. Two colours can’t give a single eye, so there’s such a row whenever we need one.

·

With six colours he can ask Posy how she’d answer yellow.

She could say green. She could say violet.

He never sent yellow. It’s still a very good question.

<details>
<summary>The dyer’s bill and a way to check it</summary>

Keep the children distinct. Count eyes only. For the whole book add the quiet page.

| Colours | Cards | No eyes | One | Two | Three | Four |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2 | Either rule | 0 | 0 | 1 | 0 | 0 |
| 3 | Repeats allowed | 2 | 30 | 30 | 2 | 0 |
| 3 | Backwards | 2 | 0 | 0 | 2 | 0 |
| 4 | Repeats allowed | 828 | 3,096 | 2,268 | 360 | 9 |
| 4 | Backwards | 24 | 24 | 24 | 0 | 9 |

Here’s a short check for any particular eye. Keep cards that change every colour. For the backwards rows keep only permutations. For each of the boy’s cards f, list the cards g for Posy on which the two entries make the desired eye and no other. Try all calls x. An eye is in row f(x), column x exactly when g(f(x)) = x.

Pick two different cards of the boy’s. Take the corresponding lists, even if their contents coincide. If they have h cards in common they allow h(h − 1)/2 choices of a pair for Posy. Sum over unordered pairs of the boy’s cards. For the blue row and red column I get 3,231 ways with four colours allowing repeats. Reading backwards I get none on four or five, then 12,432 on six.

The shop tries whole departures and tests the calls they receive. I separately checked the resulting lists against the counts by type of journey in [The unused answer](the-unused-answer.md#put-something-on-the-wire), including the identities, colours and times of those travelling. Through four colours, allowing every answer, both wirings and all four positions of the finger including off the board, that was 530,256 settings and 1,458,204 mornings.

</details>
