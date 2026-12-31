# Two little squares

For [the man’s other hand](the-mans-other-hand.md). [Fold’s papers](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240648131) · [The one blank line](a-line-in-pencil.md)

The man knows what went into the hat. Asking at four different places leaves just two possible papers in the shop. We’ll count papers left out of the hat at weight zero.

If the papers say the same thing there’s nothing to pay. Otherwise the man guesses with the heavier one. What he pays into the boy’s pocket, counting the **whole** hat, is the smaller of the two weights. If he can get to several such pairs by asking, add what he pays on them. He won’t do better by drawing lots himself.

We can always put a wasted question to use. So take the four different every time.

## A map of the shop

Two waiting needs a **1 at the third shutter** and a **0 at the fifth**. I’ll call those the two checks. Fail either check and the answer is five.

With both checks right, here’s everybody else. Stars for two waiting.

~~~text
                        First 0                 First 1

       Second          0       1               0       1

       Fourth 0        O       Y*              W       V*
       Fourth 2        X*      C               U*      Z*
~~~

So X is 00120. X₃ means the paper you’d get by changing just the third place of X, giving 00020. Write X₅ for 00122.

Here’s every pair that has a price on it. Number the shutters in their order on the counter. The missing shutter is the one **he didn’t ask about**.

~~~text
              Missing            Pairs

                 1               CZ
                 2               CX   OY   WV
                 4               CY   OX   WU

                 3               XX₃  YY₃  ZZ₃  UU₃  VV₃
                 5               XX₅  YY₅  ZZ₅  UU₅  VV₅
~~~

## One question at a time

In [Fold’s ten](the-mans-other-hand.md) the boy keeps C and the three stars touching it, with each of those stars copied out twice more to miss one check at a time.

[Fold’s way of answering](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240648131) makes the man leave at least one pair of those ten. We can use it to trace a path through **any** way of asking. At the end of that path two papers in the hat agree with every answer and disagree on what he’s got to say. So even with a real paper drawn in advance he has to pay on at least one of the ten.

For the other way, the man can make **any one** of these nine pairs his only worry.

~~~text
                   CX          CY          CZ
                   XX₃         YY₃         ZZ₃
                   XX₅         YY₅         ZZ₅
~~~

Here’s how.

* **The Z column.** Read two and four. Unless the answers are 1 and 2, the first place makes no difference. Read both checks. If they are 1 and 2 he’s down to C and Z on the map.
* **The Y column.** Read two. If 0 read four and both checks. If 1 read the first place. A 1 there gives V or Z, both stars. Read both checks. A 0 gives Y or C on the map.
* **The X column.** Exchange two and four in that last play. A 0 at four sends him to two and both checks. A 2 at four sends him to the first place. A 1 there gives U or Z, both stars. A 0 gives X or C.

In the one branch of interest he’s used just two questions. For the top pair in his column ask both checks. For a pair underneath, read the remaining place on the map and the check he wants to get right. The only trouble left is the star against its copy missing the other check.

So if he has to pay at least one however he asks, **every one of the ten** must weigh at least one. Out of ten there’s just the one way.

## Four in ink

He must use the same missing shutter throughout. In the last column of [the boy’s hat](the-mans-other-hand.md), count what he pays down the list of five possibilities above. Two every time.

Now suppose he has to pay at least **two** every time. What has the boy had to put in?

* At least two each on C and Z, for missing the first shutter.
* At least two on the copies missing check three and two on the copies missing check five.

That’s eight. We can count the other six papers on the map separately.

Give X, Y, U and V total weight p. Give O weight o. Look at what he pays for missing two, and separately for missing four. We need at least four **between** those two plays.

* It can’t be more than 2p. Every pair has a star and none of these stars is Z.
* It can’t be more than p + 2o. Pay at most X for CX, V for WV and O for OY. Pay at most Y for CY, U for WU and O for OX.

So p is at least two. Add p and p + 2o. We need **p + o at least three**. Eleven papers in all.

To keep it down to eleven we must have p = 2 and o = 1. U and V occur only once apiece, so to have paid the whole 2p they must weigh nothing. X and Y must each cover O. That gives one each. And nothing on W.

He can share out the two on the copies of either kind just as he likes between X, Y and Z, as long as no copy gets more than its star. That’s all the choice.

Little pip
