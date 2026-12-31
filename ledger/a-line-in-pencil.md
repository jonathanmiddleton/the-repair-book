# A line in pencil

[The boy’s hat](the-mans-other-hand.md) · [The two squares and the prices of pairs](two-little-squares.md#a-map-of-the-shop)

The man writes three questions before hearing any answers. He can choose his last question when he’s heard all three.

Call the two places he might still ask at the **pencil places**. On each set of answers, four papers are possible in the shop. He can leave one pair of papers and the pair beside it, or turn the square round a quarter turn and leave the other two pairs. Each time he takes the cheaper way.

Here are the only weights in the middle hat.

~~~text
                 Two each    C    X    Y    Z    Z₃   Z₅
                 One each    O    X₃   X₅   Y₃   Y₅
~~~

## Why the boy gets at least two

**Both checks in pencil.** The man knows the whole map address. Just on Z he has to pay two whether he leaves Z₃ or Z₅.

**Two places on the map in pencil.** Give him both checks right. He knows just one place on the map.

* If he knows the first, look at the left square. Both ways round he pays three. Two on the C pair and one on the O pair.
* If he knows the second, give him a 1 there. He’s looking at Y, C, V and Z. He has to leave C with Y or Z. Both cost two.
* If he knows the fourth, give him a 2 there. He’s looking at X, C, U and Z. The same two.

**One check and one place on the map in pencil.** Suppose he’s got the other check right. He can see which two neighbours they are on the map.

If they agree, ask the remaining check. No charge. If they differ, call the star S, the other paper B and the remaining check j. Asking the check puts S against B. Asking the map place puts S against Sⱼ. The cost is the lightest of the three papers.

~~~text
    Map place       Pairs to pay on         What he pays

        1                 CZ                       2
        2             CX  OY  WV               1   1   0
        4             CY  OX  WU               1   1   0
~~~

Two again.

## Why he needs seventeen

Suppose the man must pay at least two on every choice of pencil places.

* Leave the first and either check in pencil. There’s only CZ to worry about. We need at least two each on **C, Z, Z₃ and Z₅**.
* Leave the first and fourth in pencil. On a 0 at the second the man can leave the first out for nothing. On a 1 there’s only C against Y or Z. So we need at least two on **Y**.
* Leave the first and second in pencil. Likewise at least two on **X**.

Twelve so far.

Give O weight o. For either check j give the copies Xⱼ, Yⱼ, Uⱼ, Vⱼ together weight pⱼ.

Take j with the second and j with the fourth. He has to pay at least four between the two plays. He need never pay more on a pair than the weight of its star’s copy. And on OY and OX he need never pay more than o.

As in [the ink reckoning](two-little-squares.md#four-in-ink), for **each** j we get

~~~text
                    2pⱼ ≥ 4
                 pⱼ + 2o ≥ 4.
~~~

If o is at least one then o + p₃ + p₅ is at least five. If it’s less than one the same sum is at least 8 − 3o, more than five.

**Seventeen.** To stop there we need o exactly one and each pⱼ exactly two. As before the U and V copies only come in once, so have to weigh nothing. Xⱼ and Yⱼ have to cover O and so weigh one apiece. We’ve spent everything. The hat is full.

<details>
<summary>Counting the man’s choices</summary>

I checked the three hats a second way. Count every order, even on answers he’ll never hear from this hat. Give him the best guess after hearing the fourth answer.

~~~text
                             Orders     Wrong guesses in the whole hat
                                      1        2        3        4       5

       One by one          1658880   635904   718848   304128        ·      ·
       Last line free        15360        ·     3840     6144     3840   1536
       All in ink              120        ·      120        ·        ·      ·
~~~

For the first row he can choose any of five shutters. On **each** answer he can choose any of four. After those, three choices in each of four places. Then two in each of eight.

For each choice at a fork keep the two little counts, one for each reply. Put every order on one side with every order on the other. Add their mistakes. At the bottom count the lighter paper if the answers differ, zero if they agree. For the second row fix the first three shutters in order, then take both options separately at each of the eight places.

</details>

Little pip
