# Nine less a half

For [the corner of the envelope](the-corner-of-the-envelope.md). I’m using [the map](two-little-squares.md#a-map-of-the-shop) and [the pencil](a-line-in-pencil.md). It’s the same [five shutters](five-lots-of-two.md#try-it-with-five).

Let N be the weight of all the papers. It can count copies, or take N equal to one and let each weight give the chance of drawing its paper. In either case I’m adding up the weight the man gets wrong. L if he sends **three questions and then one**, S if he sends **two and then two**. Give him his best play in each case.

At the end he’s left just one shutter shut. If that gives him two papers saying different things, charge him the weight of the lighter paper. Missing papers weigh nothing.

## The map again

We want to know if there are two waiting or five. For two we need 1 at shutter three and 0 at shutter five. These are the buttons. With both buttons right use the map. Stars say two. Everything else says five.

~~~text
                        First 0                 First 1

       Second          0       1               0       1

       Fourth 0        O       Y*              W       V*
       Fourth 2        X*      C               U*      Z*
~~~

I use a letter for the paper with both buttons right, and also for its weight. X₃ is X with the third shutter changed, X₅ with the fifth changed. So X is 00120, X₃ is 00020, X₅ is 00122.

## S can’t be more than L

If there’s a button in the long first letter the man can put it in the second instead. Choose the rest of that letter assuming the button is right. If it isn’t, he’s got his answer anyway.

If he’s saved both buttons for last, he pays at least the least of Z, Z₃, Z₅. With two each he can do that well. Ask two and four first. Unless they’re 1 and 2, ask both buttons. Otherwise the map comes down to C and Z. Ask the first and whichever button leaves him the cheaper pair.

## What has to go in the hat

These six must weigh **at least L apiece**.

~~~text
                   C    X    Y    Z    Z₃    Z₅
~~~

Leave the first shutter and a button until the last question. The only difficulty is C against Z. He can leave those two or Z against the copy missing that button. That gives the four requirements on C and Z and its copies.

To get X, leave the first two shutters. On 0 at the fourth he can leave the first. On 2 there he can ask the first. On the map row with Fourth 2 only X and C can cost him. Exchange two and four for Y.

Now for the other five papers of the seventeen. I claim each weighs at least

~~~text
                            t = 9L − N.
~~~

Here’s why. Leave one button j and either the second or the fourth shutter for the last question. Suppose the other button is right. At two neighbouring map places saying different things, he can choose to pay for that pair or for the star and its copy missing j. At two saying the same thing he just asks for the button. These are all the costs, each bracket giving the least weight inside it.

~~~text
      Second and j      (C X Xⱼ)    (O Y Yⱼ)    (W V Vⱼ)
      Fourth and j      (C Y Yⱼ)    (O X Xⱼ)    (W U Uⱼ)
~~~

Each row must cost at least L, since the man could use it to play the long first letter. Try charging the brackets to these papers, k being the other button.

~~~text
      Second and j        Xⱼ           O            Vⱼ
      Fourth and j        Yⱼ           Xⱼ           Uⱼ
      Fourth and k        Yₖ           Xₖ           Uₖ
~~~

With the first six that makes at least 9L. We’ve used **just Xⱼ twice**. So Xⱼ weighs at least t. Likewise both copies of X and Y.

For O, take both rows for **each** j. In each row charge the middle bracket to O and the other two to the copies. Everything but O is charged at most once. Along with the first six this gives

~~~text
                          10L ≤ N + 3O.
~~~

We know [17L ≤ 2N](a-line-in-pencil.md#why-he-needs-seventeen). So 10L − N is at least 3t. That settles O. It also follows that **2t ≤ L**.

Now if t is positive the boy has a whole packet D inside his hat, at weight t. The first six at twice t, the other five at t. With two questions each time that packet will cost the man at least 2t, as we’ll see below. Any extra weight can only put up his bill. So even allowing t to be zero or negative,

~~~text
                        S ≥ 2t = 18L − 2N

                         N ≥ 9L − S/2.
~~~

## How the packets play

Here are the contents again. A, B, D for the two packets of nine and the double one of seventeen.

~~~text
                    First six     O     X₃  X₅     Y₃  Y₅

             A       1 each       1      1   ·      ·   1
             B       1 each       1      ·   ·      1   1
             D       2 each       1      1   1      1   1
~~~

**If he doesn’t put shutter one in his first letter**, give him the answers on C. Whichever one he leaves he’ll pay the full weight of C. Leave the first, second or fourth and C is up against Z, X or Y. Leave a button and Z is up against its copy. Z agrees with C on the first letter.

**If he does put shutter one in**, try the following.

* For **A, long first letter**, he has two places left to choose from. If they’re both buttons, give him the answers on Z. If they’re missing the fifth place, give him X. Move from X on the second, third or fourth and you get C, X₃ or O, all in the packet. Likewise if they’re missing the third, give him Y, with O, C and Y₅. He pays at least one.
* For **B, two each**, give him Y. At two, three, four and five it’s got O, Y₃, C and Y₅ against it. He pays one.
* For **D, two each**, use both X and Y. If he’s asked one and a button, they’ve given the same answers. Leaving two or four puts one of them up against C for two. Leaving the remaining button puts each against its copy for one apiece. If he’s asked one and a map place, the two give different replies. On each the star has all three neighbours he might need, at least one apiece, as in B.

This proves the lower bills. S can’t be more than L so that takes care of the long letter on B and D too.

**The same two plays work on all three packets.**

* For the long first letter always leave the first shutter shut. Only C and Z cost him.
* For two each ask one and two. On 00 leave five. On 01 leave three. On 10 or 11 leave four. His only charges are X against X₅ and Y against Y₃.

In the last play always guess with the star in those two pairs. He’s wrong on **neither copy in A**, **one in B** and **both in D**. For C and Z he can guess the same way throughout too. On the other pairs where the answers would differ at most one paper is present in the whole mixture. Guess with that one. 00000 can go in any number of times. Even with one place changed it still says five.

He can do this after mixing. And whatever he does on the mixture he’ll pay at least each packet’s bill on the papers belonging to it. So the two bills add separately, however much of each packet we use.

## The two hats

Nine times the difference L − S is at most N − 17S/2. So to get a ninth of N we need S zero and **N exactly 9L**. Measure in units making L one.

At least one of the ten papers C, X, Y, Z and the six copies of X, Y, Z with one button wrong must be missing. If all ten were present the man couldn’t get out for nothing [even with four letters](two-little-squares.md#one-question-at-a-time). The first six are there. By symmetry suppose X₃ is missing.

Use the three rows charged to X₃ above. We’ve spent all nine. In particular W, U, V have nothing on them, so the last bracket in each row pays nothing. Now the second shutter with button three needs O and Y₃ to weigh at least one each. With the other button the two copies X₅ and Y₅ must weigh at least one between them.

That’s all nine again. So O and Y₃ weigh one each. If Y₅ had anything on it we’d have every paper of packet B present. Impossible for S zero. All the last unit goes to X₅.

Exchange the two buttons to get A, [Fold’s nine](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8242250163). Exchanging X and Y brings us the same two hats.

[The boy at the counter](the-corner-of-the-envelope.md)
