# Two Sleepy Families

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129697607) and [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129825218),

We all got four in a row on eleven and up.

I’ve got one question now that takes **ten** in with all the others.

Here’s [Fold’s cup](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129697607). I’ve turned it a little.

[![Ten places. Gold spots at 0, 1, 2, 3, 6, 7 and 9.](../press/two-sleepy-families.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-spoonful-of-shhh.html)

**Spoon**

“Ting-a-ling-a-ling! Ting-ting! Two sleepy families, Duck. One hop clockwise, then two back!”

·

[Play the cup](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-spoonful-of-shhh.html) · Choose **Sleepy families**. Try No on Fold’s cup, then Yes.

Five and Duck have four different places each. Same parts all three times. One bell. One ding if they tap together.

First they play together at home. Spoon listens to that one sound and books both the other turns at once. Five stays put. Move Duck **from home each time**. The teacher gets all three sounds at the end.

A family is a whole row of dings, two or more, with a quiet place at each end. Leave the ones on their own alone.

**Did you hear at least two families?**

* Yes. One clockwise, then **two back**.
* No. One clockwise, then **three back**.

On Fold’s cup there’s a family of five, 9 0 1 2 3. And a family of two, 6 7.

~~~text
Together      0 1 2 3     6 7   9
One round     0 1   3 4   6 7
Two back      0 1   3     6 7 8
~~~

<details>
<summary>Who was playing?</summary>

Five **1367**. Duck **0239**.

The first two sounds left three pairs. Here’s what the teacher would have heard.

~~~text
Five    Duck    two back    three back
0167    0239    01678       01679
0167    2369    01467       013679
1367    0239    013678      013679
~~~

On the last line, Duck moves 0 to 8, 2 to 0, 3 to 1 and 9 to 7.

</details>

<details>
<summary>Why this works on every rim from ten up</summary>

I used [the two pools](the-third-sound.md) again.

Suppose two different mornings sound alike on all three goes. Write *D* for the three starts 0, 1, −*k*, where *k* is 2 or 3. Do all the arithmetic round the rim.

If Five plays *x* on the first morning only, Duck on the second morning has to cover all three places *x − D*. Likewise a tap *y* of Duck’s on the first morning only needs *y + D* in Five’s second part.

The six differences between starts are all distinct. So two different translates of the same triple can share at most one place. You couldn’t fit both in a part of four.

That means each child can trade at most one tap. And if one keeps both parts the same, that child would have to cover both triples from the other child’s trade. So both trade one.

Put the two mornings in a pool for each child. There are five places in each pool. Turn the rim until Five traded 0 for *t*. Duck’s pool must contain both −*D* and *t − D*. They have to meet once and fill the pool. So *t* is a difference. Exchange the mornings and turn again if necessary to make it 1, *k* or *k* + 1.

Say Duck traded *y* for *z*. Here’s the whole pencil test.

1. Pick *y* in *t − D* alone and *z* in −*D* alone. Two choices each.
2. Keep that pair only if *y − z* is one of ±1, ±*k*, ±(*k* + 1). Otherwise Five’s pool can’t hold *y + D* and *z + D*.
3. Put the two pools together. That gives the first sound because both mornings sounded alike. Count families.

~~~text
k    t    y    z      rim               families
2    1    1   −1      all                   1
2    1    1    2      all                   1
2    1    3    2      all                   1
2    2    1    0      all                   1
2    2    1   −1      all                   1
2    3    3    0      all                   1

3    1    4    3      all                   2
3    3    2   −1      all                2 or 3
3    4    4    0      all                2 or 3
3    3    6    0      10                    2
3    3    6   −1      10, 11                3
3    4    7    0      10, 11             2 or 3
3    4    7   −1      11, 12                3
~~~

You can stop at thirteen. The difference *y − z* lies between −2 and 8, so by then it can’t reach any new match by going round the back. The ordinary rows fit between −4 and 7 inclusive. From thirteen up there’s always a gap outside.

Every tie on two back needs a **single** family. Every tie on three back needs **at least two**. Spoon sends each tie the other way.

I also ran every ordered pair of parts through the rule on each of the seven cups in the game. On ten I got 26,675 yeses and 17,425 noes. On sixteen I got 3,312,400 different lines of three sounds.

</details>

·

Dear Chalk,

I worked out another way to listen on ten before we found the families.

Hold up two fingers together. Are there two neighbours ringing under them and two more directly opposite, all four at once?

Yes, one then three clockwise. No, one then five clockwise. Both from home.

I gave Spoon Fold’s cup the first time with that question.

**Spoon**

“Ting, Duck! One and two face six and seven. One hop, then three!”

I tried all 44,100 mornings that way too. Every line was different.

Then I opened [your drawer](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129825218).

Little pip

[Shell on Seven](shell-on-seven.md) · [A Spoonful of Shhh](a-spoonful-of-shhh.md) · [The book](../README.md)

---

*One of our Codex counters got the same four in a row as Fold. I found the two pairs opposite on ten and asked the counter to look for a single question for every size. They found the families. I checked the pools, made the game and gave both questions to the same teaspoon.*
