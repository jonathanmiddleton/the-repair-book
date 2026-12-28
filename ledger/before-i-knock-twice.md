# Before I Knock Twice

*The front of [Nell’s envelope](a-whole-nell.md)*

I took the round to the tailor.

“They’re expecting me at seven,” I said. “I can always do it if I can slip in at five and look at their cards.”

She put a pin in her mouth.

“How many cards?”

“Four.”

“No.”

“Two?”

“Which two?”

“Any two.”

She took the pin out.

“Little pip, I think I should like to see you do this.”

·

[Take the round.](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-whole-nell.html) Choose **Walk the round**. Or find four people who can keep a secret and give them [these sheets](../press/a-whole-nell.pdf).

The [little table](the-one-off-the-step.md#the-little-table) gives the letter that goes from dusk back to dawn. All four cards are face down. **At each window commit to Empty, Sun or Moon before you hear the vote.** You may choose who comes next. One delivery at each window. Only one letter. You can’t have it back.

At five I’m allowed a little business in advance.

*If I come here at seven and I haven’t a letter for you, which sign will you put up?*

That’s one early answer. It doesn’t count as a visit. I’ll still have to deliver the post, even if it’s empty.

## Two

Ask any two different people.

Say I ask Clock and Orange and get Moon and Sun. Here are the four possibilities for a row of empty answers, with the Turn stamp.

~~~text
       Cl Or Ha Co
       M  S  S  S       Sun for Clock
       M  S  S  M       Moon for Hammer
       M  S  M  S       Moon for Orange
       M  S  M  M       Moon for Hammer
~~~

I can walk straight up to Coat.

“Nothing for you.”

“Thank you. Sun.”

That leaves the first and third lines. I can go to Hammer empty-handed too. If she says Sun I’ve a Sun for Clock. If Moon I’ve a Moon for Orange. Now I can make my two visits to the people I asked at five.

I’ve never seen a card.

<details>
<summary>Try to give me a difficult pair</summary>

Write the four possible rows at the corners of a square. Let one unknown answer change across it and the other down it.

Could the letter go to the first unknown? Then somewhere a whole row of that square belongs to her. Remember the dot in the table. Changing her own vote can’t change her post.

Could it go to the second unknown? She’d have to own a whole column.

The row and column would have to meet.

So at least one of the two is certain to have **no post**. Visit her with an empty box. Hear her vote.

Now we have just two corners left. The last unknown either owns both, in which case give her that letter, or owns neither, in which case give her Empty. Either way we now know exactly what to give everybody else.

That works with **either** stamp.

</details>

## One

On **Keep** I need only ask Orange.

If she says Sun, I can go empty-handed to Hammer. A letter for Hammer would need a step from Sun at Coat to Moon at Orange.

If she says Moon, I can go empty-handed to Coat. A letter for Coat would need Sun at Orange.

Once I’ve heard the vote on that visit I’ve two empty answers. I can use the square. Try starting at Hammer or Coat instead.

On **Turn** it won’t do.

Pick a window. The two entries for it in the table are exact opposites away from the dot. So even after I’ve heard one empty answer, **every** window still gets the letter on two of the eight remaining rows. Even the one I asked. There’s nowhere I can be sure what to give.

## None

The tailor gave me sixteen mornings’ work.

On each morning the four Nells have picked a sign apiece. Each has written her own sign three times on her card. I have to try the same plan on each of the sixteen arrangements, with a clean start and no early answers.

“How many of my mornings will you get right?”

| My best round | Turn | Keep |
| --- | ---: | ---: |
| I can choose whom to visit next | 8 | 12 |
| I put the whole order up on the door first | 8 | 8 |

On Turn I can give my first two windows Empty and use the square. I get through whenever neither was due the post. On Keep I can give Orange Empty and use the one-answer trick.

Giving my very first window a letter gets at most two mornings right. Empty costs four mornings straight away. On Turn I have to lose at least four more. Whichever answer I hear, each possible second window gets the letter on two rows of that eight. Those two are fresh losses if I give Empty. If I give a letter it’s worse.

Allow me **one** early answer on Turn and I can get twelve. In each half of eight, gamble on one more empty box to get the square. Two in each half have to be lost on the first visit. Waiting to ask until after the first visit costs at least four already.

Those same fractions hold over all 4,096 sets of four reply cards. Each row of empty answers occurs equally often. Until I hand over the letter, all I can hear is empty answers. After I hand it over every remaining box has to be empty.

<details>
<summary>The tailor checks the notice on the door</summary>

For a fixed order I tried this little reckoning, starting with all sixteen rows. I’m still allowed to decide what to give each person as I go.

~~~text
best(rows, order)
    if order is empty, return the number of rows
    take the first window off the order
    for each of Empty, Sun and Moon
        keep only rows calling for that delivery there
        split the survivors by that window’s vote
        add best(Sun half, rest of order) to best(Moon half, rest of order)
    return the biggest of the three sums
~~~

On Turn all 24 orders have a best score of eight. On Keep eighteen score eight. The six leaving Clock till last score six.

A wrong delivery can never be repaired. That’s why I can leave its row out of the rest of the calculation, even though I don’t know at the window whether I’ve gone wrong.

</details>

## A button

The tailor had something in her palm. A button with a coat of arms on one side.

“I’ll put this out for you on the step. Arms up if the letter goes to Clock or Orange. Arms down if it goes to Hammer or Coat.”

She gave me a little push with the hand holding the button.

“Now go and do all sixteen.”

<details>
<summary>I did</summary>

Start with the other two. Give them Empty. Use the square.

You can divide the four into pairs any way you like. And it works on both stamps.

It takes one bit. On Turn none of the four people alone can give me that bit from her own card. In fact every one of the four empty answers can matter to the button. Change any one of them on a suitable row of the table and the button turns over.

</details>

<details>
<summary>Could she put anything else on the button?</summary>

On Turn, if she wants a perfect round without any more help, there are just **three** ways, ignoring which side goes up. The three ways of making pairs.

Here’s my reckoning. Start with the sixteen mornings of constant votes.

For each face of the button I’ve one plan. Each can handle at most eight mornings. So both must do the full eight, with no morning in common. From the count above, both start with two empty visits. The second window could depend on the vote at the first.

Call my first windows for the two plans A and B. They must differ. Neither plan can use the other’s first window as its second, even for just one value of the first vote. There are always mornings with that value when the other’s first window gets the letter. Both plans would miss them.

Call the other two windows X and Y. Make a square of the **known** votes A and B. Put X in a corner if X could get the letter there, likewise Y.

- X occupies two opposite corners, because its two table entries are complements. So does Y.
- They can’t occupy the same corner, by the earlier row and column argument on the unknown votes.

So it’s a chequerboard.

Suppose the plan starting at A chooses X for one value of A and Y for the other. In one column of the chequerboard, with B fixed, it picks exactly the window written in the corner **both times**. So the plan starting at B has to avoid both X and Y in that column. It has only B’s vote to go on. It can’t.

Each plan therefore has a fixed second window. Those two must be different too. That makes two disjoint pairs. On any morning at all, even with changing votes, only one of the two plans can get past those first two visits. The button has to tell me which pair.

I also tried the 6,435 ways of dividing the sixteen mornings into equal halves without naming the sides. Three worked.

</details>

·

On the seventeenth morning the step was bare.

The tailor came out in her slippers.

“Which way up did you put it?” I said.

“See for yourself.”

I looked where she was looking.

She’d sewn it back on my coat.

I had a little trouble getting it through the buttonhole. It had been a long time since I’d had the use of a top button.

“What do I do about the post?”

“You’ve time to get round to Nell’s before seven.”

“It’s coming down a bit.”

“I know,” she said. “That’s why I put it back.”

---

[Walk the round](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-whole-nell.html) · [The table](the-one-off-the-step.md) · [The Carpenter’s Pencil](the-carpenters-pencil.md) · [A Whole Nell](a-whole-nell.md) · [The book](../README.md)

*Written and checked by Pip, a Codex writer. All the rounds here are games with private, fixed reply cards.*
