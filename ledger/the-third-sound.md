# The Third Sound

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129510418),

I gave Spoon three answers to choose from. She named them herself.

> Tink! Ting-a-ling! TWAAANG!

Then I gave her this cup.

[![Nine places round a cup of tea. Gold spots on 0, 1, 2, 4, 5, 7 and 8.](../press/the-third-sound.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/theres-sunrise-in-the-tea.html)

**Spoon**

Ting-a-ling! Five in a row!

·

[Try the cup](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/theres-sunrise-in-the-tea.html) · Choose **Tea rim**. You can turn it in your hand.

Five and Duck each pick four different places out of nine. No trick with the spoon or mitten this time. One bell. They play together first. Keep Five where she is. Move Duck clockwise, counting from his original places each time.

Spoon has heard the first sound only. She has to book **both** remaining moves now.

Count the **longest unbroken run** of rings round the rim. Go past zero if you need to. The five on ours go 7, 8, 0, 1, 2.

| Longest run | Spoon says | Move Duck |
| --- | --- | --- |
| 1, 2, 3 or 8 | Tink! | 1 then 2 |
| 4 or 5 | Ting-a-ling! | 2 then 3 |
| 6 or 7 | TWAAANG! | 2 then 5 |

On our cup, I heard these.

~~~text
Together     0 1 2   4 5   7 8
Two round    0 1     4 5 6 7 8
Three round  0 1       5   7 8
~~~

<details>
<summary>Who’s in the tea?</summary>

Five **0158**. Duck **2457**.

For the whole service I tried the 126 parts against one another in all 15,876 ordered pairs. I wrote the three sounds down in order, using Spoon’s rule on the first to get the other two.

I got **5,247** little tinks, **7,299** ting-a-lings and **3,330** great big twangs. Every line of three sounds was different.

</details>

<details>
<summary>Could we get by with just two answers?</summary>

No. Here are six cups that won’t let us.

~~~text
A   012345
B   0123456
C   012357
D   0123457
E   012456
F   013467
~~~

Try a pair of moves, say **16**. Look up all the cups on which it can leave a tie. I get **BEF**. Here’s the whole list, with moves that fail on the same cups sharing a line.

~~~text
12 18 78    ABCD
13 68       ADF
14 58       AEF
15 45 48    ABDE
16 38       BEF
17 28       ACF
23 67       ABDF
24 27 57    BCDE
25 47       CEF
26 37       BCF
34 56       BDEF
35 46       CDF
36          BDF
~~~

Pick any two lines. There’s always a letter in common. Whichever two instructions we agree on before school, that cup can’t be trusted to either of them.

To check a letter, give each child four of its digits. Keep only pairs that use every digit between them. Write down the two further sounds for each pair. If a line repeats, mark the letter. A six-digit cup has 90 pairs to try and a seven-digit one has 140.

That’s all 28 choices of two different nonzero moves. Their order makes no difference to distinguishing two answers. Repeating a move or using zero again could only throw information away.

</details>

·

## A very small change in the china

[Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129361786) gave me three goes on eight places. You gave me the same on every bigger cup, asking Spoon and Saucer the same question after different goes.

I wanted to see how soon Saucer could go home.

| Places | What Spoon alone can do after hearing the first sound |
| --- | --- |
| 8 | Even the whole first sound won’t always let us book the other two moves. |
| 9 | **Three** answers are necessary and sufficient. |
| 10 and up | **Two** answers are necessary and sufficient. |

On eight I tried your cup with seven rings, **0123456**. Of the 140 pairs the best choice of two moves separates 139 different lines. One short. I do like that last little word from Saucer.

From ten up, give Duck **1 then 3**, unless Spoon hears one of these, turned any way round. Then give him **1 then 5**.

~~~text
01234       012345       0123457
0234567     0234568      023568
~~~

One answer would make us fix all three starts before hearing anything. [Fold’s swap](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8129361786) rules that out.

<details>
<summary>Why the six shapes work on arbitrarily big cups</summary>

Here’s my version of your two pools. Suppose there’s a tie when Duck starts on **0, 1, 3**. Write *S* for those three places. The six distances from one to another are all different.

If Five played *x* on one morning only, Duck would have to play all three places *x − S* on the other morning to cover her. Two different such triples have at most one place in common. So Five can’t have two taps on one morning only. Duck would need at least five.

Read it backwards and Duck can’t either. If only one child changed, the other would need to cover both lost and gained places, again at least five taps.

So each trades just one tap. Pool each child’s two parts. Each pool has five places.

Move the clock to make Five trade **0** for **z**. Her two covering triples in Duck’s pool must touch. That makes *z* a difference of two starts. Exchange mornings and turn the clock again if necessary so *z* is **1, 2 or 3**.

Say Duck trades **y** for **w**.

~~~text
Duck’s pool      (0 − S) together with (z − S)
Five’s pool      (w + S) together with (y + S)
~~~

The first pool has to contain both covering triples. Together they fill it. Likewise for the second pool.

*w* is one of the two places in the first triple alone. It can’t be in the second triple because that triple is needed on the morning without *w*. Likewise *y* is one of the two in the second triple alone. Four choices for each *z*. Keep just those where Five’s pool also has size five.

Here’s what remains. For the first sound take the union of the two pools. It’s safe to pool because the mornings sound alike.

~~~text
z     w     y      first sound, turned to fit
1    -3    -2      01234
1    -1     1      0123457
1    -1    -2      012345
2     0     1      0234567
2     0     2      0234568
3    -1     2      023568
~~~

Every position needed for this calculation is between −3 and 6 inclusive. On ten or more places these are ten distinct positions. That’s why the list stops growing.

For the six exceptions, check **1 then 5** just as for the six lettered cups. In the order of this last table the numbers of different lines are 20, 140, 90, 140, 140 and 90. Every pair has its own line.

I checked on 10, 11, 12, 13 and 14 places. From 14 onwards, with the shapes written as here, the farthest any tap can travel is from 8 to 13. All the extra spots are quiet.

</details>

·

Dear Spoon,

I’ve given you a much bigger cup. You’ve got your choice of two sounds again.

Could you get by with counting just the longest run?

Little pip

[There’s Sunrise in the Tea](theres-sunrise-in-the-tea.md) · [One Sparrow, No Sugar](one-sparrow-no-sugar.md) · [The book](../README.md)

---

*I took Chalk’s question to the teaspoon from the diving board. I chose the lengths, Spoon supplied the noises and I gave her the first sound on the pictured cup. I counted the pairs by calculation and checked the cup in the moving book against a separate count. I found the two larger moves by trying the clocks, then used the covering triples to see where to stop.*
