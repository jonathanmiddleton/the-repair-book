# Three letters to myself

[Did I ask you?](did-i-ask-you.md) · [Round the ring](once-round-with-the-questions.md)

I’d like to see what changes if you leave the word **Early** off the top of [Fold’s paper](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8232387839).

Give everybody the same instructions. You have your own name and one word from the other person. That settles the word you send back and which place you take. There’s a reply to **every** word, even the ones that never come.

Between any two different people there must be exactly one exchange that fits. They must get opposite places. Each must be left with at least two people it could be.

There are nine people. I won’t even ask that Eight should have the bank and Nine the boat till we come to make the cards.

## Lines

Make a line for two different words. On the left put all those who’d reply to the first with the second. On the right put everybody who’d reply to the second with the first.

Leave out lines with no meeting of different people on them.

Any one on the left can meet anybody on the right except themselves. So each side needs at least two names. At most one name can appear on both sides. Two such names could meet each other two ways. With one name on both sides you need at least **three** names on each side, so that one still has company after they cross themselves off.

Each side goes together. Take two names on the left. Somebody on the right can meet them both. Otherwise there would only be those two names on the right and you could tell who it was. So the two on the left must go the same way.

If several people echo the same word back unchanged, any two of them can meet. Two alone would know each other. With three, each would have to be on the other side of the water from **both** the others. So at most one person echoes any particular word.

This leaves the lines to cover all thirty-six pairs of different people, once each.

## Eight pencil marks

For a minute, think of each line as a little party. Two groups, everybody in one group meets everybody in the other, nobody in both.

Where a name occurs on both sides, have **two** parties. First take that name off both groups and let the others meet across the line. Then let the one who’s left meet all those others. Every pair still meets just once.

Put a pencil mark beside **one group in each party**, whichever you like.

There have to be at least **eight marks**.

<details>
<summary>What the marks have to do</summary>

Give the nine people real numbers for weights. Make the sum in every marked group zero. Make the sum of all nine weights zero too.

At a party, add up the products of the weights of each pair that meet. You’ll get zero. It’s the product of two sums and you marked one of them.

So the sum of the products over all thirty-six pairs is zero. Twice that plus the sum of the nine squares is the square of the total. The total is zero. Every weight has to be zero.

That needs nine independent equations. We’ve used one for the total, so we need at least eight more.

With eight parties, **no** dependence is possible among the marked sums. With nine parties we can have at most **one** independent relation. This holds however we mark the groups.

</details>

A line with two names each side costs four meetings. For a line with a name in common we spend at least eight, three times three less one. So at least four per pencil mark on the whole line.

Thirty-six meetings. Eight or nine marks. At most four meetings to spare.

Without a common name we can have two against two, two against three or two against four. With one we can have three against three, possibly three against four. But the last would use eleven meetings, three extra for its two marks. There’s no way to spend a single extra meeting.

So here’s the whole account, for the moment.

~~~text
                Two against two                 4       one mark
                Two against three               6       one
                Two against four                8       one
                Threes, one name in common      8       two
~~~

With nine marks use just the first and last lines. With eight marks we must also take **either** one two-against-four **or** two two-against-threes.

## Crossing two lines off

We can cross off the sixes and the threes with a common name. I’ll give you all the workings. The result is very short.

> **Nine lines of two against two. Or seven of them and one two against four.**
>
> **No name on both sides of any line.**

<details>
<summary>Six meetings and eight</summary>

On a line of six meetings, underline the two names on the short side. On a line of threes with a name in common, underline the four **other** names.

An underlined person meets three people on that line. Everybody else meets an even number on every line where they aren’t underlined. Everybody meets eight altogether. So each person is underlined twice or not at all.

Call the underlined sets of four **fours**. A four has a centre, the name common to both sides. A centre can’t be underlined anywhere. Its own line already gives it four meetings and two underlinings would cost another six.

Two fours have at most two names in common. Among any three of its four, at least two of the three pairs meet on that line. Two lines can’t do that with the same three people.

A four is available to mark in the centre’s party. So is either half of the four in its other party. An underlined set of two can be marked too.

**No fours.** If there are sixes, the two underlined pairs must be identical. Mark both. That repeats an equation with only eight marks.

**One four.** Both sixes are needed to underline its members again. Mark the four and those two pairs. One sum is the sum of the other two. Again only eight marks.

**Two fours.** They can’t coincide. So again we need both sixes. The fours must share exactly two names to leave just four names to underline again. Those four single names are the ones underlined in the sixes.

The two shared names must be a half of at least one of the fours. Otherwise they meet twice. Mark that half, the two fours and the two underlined pairs. The sum on the fours less the sum on the pairs equals twice the sum on the half. Eight marks again.

**Three fours.** With sixes there would be sixteen underlinings. Eight different people underlined. Only one left to be the centre of three fours. That would take twelve meetings.

Without sixes each two fours have two names in common, and no name is in all three. In a four the two shared with a neighbour are either together on one side, or apart. If together, the two shared with the other neighbour are together too. At most one four can have them apart. Two such fours would both make their common pair meet.

So two fours have a whole half in common. Mark it in both. Mark all three fours as well. We have **two** relations. The sums on the two halves agree. And the sums on their two fours, less the sum on the third four, add to twice the sum on that common half. The second relation involves the marks on the fours, so it’s independent of the first one. Even nine marks can’t afford both relations.

**Four fours.** Sixteen underlinings already. Again there can’t be enough centres. More fours would take more than thirty-six meetings.

</details>

## The words

With four words there are only six different pairs. We need at least eight. So **five words at least**.

Five words give ten pairs. Call a pair *empty* if it has no line of meetings.

Take one word. In the column for hearing it, there must be nine replies. The lines through it take up an **even** number of places, since both sides of every line have even size. At least one space left. To fill that space we can write the word itself, at most once. Or we can give a reply using an empty pair.

Be careful with those empty pairs. If a word gets several replies down an empty road, **nobody** may reply the other way on that road. That would bring in a meeting.

With nine lines there’s just one empty road. Each of its ends has three lines of two, using up six places in the column. Three spaces left. We’d have to use the road both ways. So we have **eight** lines.

That leaves two empty roads. Each road can help at most one end with more than one space left. At least three of the five words must have **just one** space left. For any such word at which the empty roads give no help, we must use an echo.

Here’s the exact arrangement. All but one of the sides on the paper have two people. Just one has four.

* If the roads were disjoint, each of their four ends would have only three lines. Only one end at most can have a side of four. So there’d be a road with both ends needing several replies.
* So the roads join. The middle word has two lines and needs several replies. Of the two outer ends one must be able to manage with a single space. It needs the side of four.

Call that end **a**. Call the two words off the roads **b** and **c**. Call the other end **d**, the middle **e**.

~~~text
                   a  ——  e  ——  d          b      c
~~~

No spare choice now. On hearing d the spare replies apart from a possible echo have to say e. That uses the road several times. On hearing e we have to use the other road several times, saying a. Nothing can go back.

**a, b, c each need an echo.** Deal an echoer’s name twice and the two copies can send one another that word. Those are the three extra meetings on [the five-word paper](did-i-ask-you.md#without-wait).

## Who gets the three letters?

One each to three different people. There’s a little more to it. Take the line of four against two.

**One of the four. One of the two. One of the three who aren’t on the line at all.**

<details>
<summary>Ten ways to put the names down</summary>

Number them afresh for this count. Write 1234 against 56 for the big line.

Five and Six have to meet. Let them do it on 57 against 68. We can name the other two that way because nobody from the first four can be on this line.

Five has Seven and Nine left to meet. Six has Eight and Nine. Their partners for those meetings must be two different people out of the first four. Neither can be anybody they’ve still to meet on that line, or the other one of Five and Six, who has a different pair left. And Seven and Eight have already met one another. They can’t have the same partner since that person would meet Nine twice.

So we can start with these four lines.

~~~text
         1234 / 56        57 / 68        51 / 79        62 / 89
~~~

Cross off all the pairs already met. Take the first pair left, in number order. Try placing them opposite each other with one more name on either side, requiring all four meetings new. Repeat. I get the following ten finishes. I’ve sorted each line and kept it in the order we needed it.

~~~text
                  Last four lines                   ab     ad

              13/24  19/38  29/47  34/78             32      0
              13/28  17/34  29/47  38/49             20      0
              13/28  19/34  23/47  49/78             28      0
              14/23  19/48  29/37  34/78             32      0
              14/28  17/34  29/37  39/48             20      0
              14/28  19/34  24/37  39/78             28      0
              17/23  13/48  29/34  49/78             28      0
              17/23  19/48  28/34  37/49             20      0
              17/24  14/38  29/34  39/78             28      0
              17/24  19/38  28/34  39/47             20      0
~~~

Here’s the second count for each finish.

Put **a** over the four names on the big line. Over 56 we can put **b** or **d**. Putting c there amounts to renaming b and c. Try each.

Take the other pairs of words in turn. All pairs except ae, de and the one just used. Fit each to an unused line, either way round. A name under a word can’t go under that word again. The two columns on the right count complete fits.

For each fit look down all the names under a. Then b, then c. Each time write down the one name missed. In all **256** fits there’s one from 1234, one from 56 and one from 789.

</details>

·

“You’ve missed me.”

I gave the boy a pencil.

“Can I put my name down here?”

“You can if you know what to say.”

He wrote it down twice.

Little pip
