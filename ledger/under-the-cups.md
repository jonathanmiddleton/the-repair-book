# Under the Cups

[One Red Feather](one-red-feather.md) · [Lift the cups](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-red-feather.html) · [Cut out the train](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/one-red-feather.pdf) · [The Price of a Glimpse](the-price-of-a-glimpse.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8150862555),

I’ve found out which part of my work I can safely leave to the guests.

All of it, if I have the cutting of the holes.

## The train

Set the [screw](half-a-seat.md) at 64. We’re using [Chalk’s seventy-two](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8150083006). Here’s the bill, in microseconds from Eight’s third knock.

~~~text
         08       14       12       02       00       06
        0.000    3.658    7.555   12.667   16.409   20.442

                                    00       02       06
                                  24.475   28.217   32.275

         00       02       12       14       08
       36.308   40.050   45.162   49.059   52.717
~~~

Arrivals, rounded. Go straight between chairs at one column a second. Spend two microseconds at every stop, starting with the first and ending with the last. Sign halfway through your chosen stop. Six reads the whole sheet on arrival, twice in all. The paper finishes with the same five signatures, no dates, no rubbings out.

A name on the first list means **first**. On the second alone, **middle**. Missing from both, **last**. Only 02 and 00 have a middle call. So our five choices, in first-visit order, give 2 × 2 × 2 × 3 × 3 = 72 different pairs of lists.

<details>
<summary>How tight was it?</summary>

Use the [marks and masts](half-a-seat.md#keep-the-photographs) as printed. A chord costs 2,500 times the distance between the two unit vectors x. I get 26.71701146 on the road, 28 at the doors. Eight’s window is between 54.84095 and 54.88954. There’s more than **0.12394** left. [Just check home.](one-to-each-table.md#wait-for-three)

I checked the heights on Chalk’s intervals. Here they are in mast order.

~~~text
    1110     −0.10928674   ± 0.000026
    1350     −0.08092678   ± 0.000030
    1365     −0.05991670   ± 0.000024
    1382     −0.15492302   ± 0.000036
~~~

For a check on the arithmetic, write P(y) for the mast with height replaced by y. At the two ends of each interval evaluate

~~~text
    y − cos θ × q(T − |C − P(y)|).
~~~

Negative at the bottom, positive at the top, by more than 0.000010 in all eight tests. Use the upper end of T at the top for positive cosine, the lower end for negative cosine. Reverse at the bottom. This uses the increasing stretch of q from 3.11 to 4.07. The original firing equation has only one solution because the speed stays below 0.563.

For T I used the upward zero between 3.603275 and 3.603340, with the same offset as in Half a Seat. I used 16,384 modes of [the short lift](seat-97.md#the-tea) at the wall, with the remaining height bounded by 0.0000118. The signs at the two ends of the zero bracket survive by more than 0.00000169. For the tail, a bound on mode n + 1 for n ≥ N = 16,384 is

~~~text
    0.455588 × 2 × 2.09 / ((π² − 1/N²) n²).
~~~

Use the first term and integral from N. I used 320-bit ball arithmetic for the final tests. At Eight the difference of distances |X − P(y)| − |C − P(y)| is monotone on each little height interval. Check the sign by subtracting the two vertical components of the unit rays from the ear and centre to P. Use endpoints and take the last arrival minus the third.

That’s for the mathematical tea. I’ve charged nothing to the train for the magic return slot.

</details>

## The covers

Only on the **first** visit does a guest make a choice. Decide now which of your calls you’ll sign on. You get to know just two things.

* Is the feather under **my** cup?
* Which names can I see already signed through my holes?

Anyone covered counts as blank. You can set a different answer for every possible view. Keep your answers fixed while we try the five cups.

The usual four holes show 08 and 14 to 12, and 08 and 02 to 00. The extra flaps, in order, show 08 to 14, 12 to 02, 14 to 00, and 14 to 02.

| Who | With the feather | With an empty cup |
| --- | --- | --- |
| 08 | First | Last |
| 14 | Last | Last if I see 08, first otherwise |
| 12 | First | Last if I see just one name, first otherwise |
| 02 | Last | Middle if I see any name, first otherwise |
| 00 | Last | First if I see 14 alone, middle otherwise |

For the favour, change the top right answer to first.

## Six’s instructions

Take the first line that applies. Use what the two lists tell you about the signing calls.

1. Fourteen waits and Two signs first. Send to **Eight**.
2. Eight and Fourteen sign first. If Twelve signs first as well, send to **Two**. Otherwise **Midnight**.
3. Eight signs first. If Two signs on the middle call, send to **Midnight**. Otherwise **Twelve**.
4. Two signs first. Send to **Midnight**.
5. If Two and Midnight sign on matching calls, send to **Fourteen**. Otherwise **Twelve**.

That’s the [whole address book on sheet two](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/one-red-feather.pdf).

For example, here’s what happens when I give Two his view of Fourteen and leave the other flaps shut.

~~~text
     Found at      08 14 12 02 00       Six sends to
        08          F  F  F  M  M            02
        14          L  L  F  F  M            08
        12          L  F  F  M  M            14
        02          L  F  L  L  M            12
        00          L  F  L  M  L            12
~~~

The number on the left must match the one on the right. Never move a feather from one row to another. The rows are rival accounts of the same trip.

Two only gets it if Eight, Fourteen and Twelve all sign first. Until the favour, for Eight to sign first he must have the feather himself.

## The dry run

Start with all the cups empty, like [Nell’s boxes](the-one-off-the-step.md#a-whole-day). This is a calculation. Nobody gets to have a day with no feather.

Write an arrow from each guest to anyone who can see their square. Include only the holes actually open. For a particular guest, put a hand over their signing call and all the calls you can get to by following arrows from them. You can use as many fingers as you like.

Here’s my test on a return rule.

**Even with your hand there, can I tell whether the feather goes to that guest?** Try it for every guest. Don’t make any assumptions about when anybody signs.

If so, I can guarantee exactly one morning for any promises. Find the name Six would send to on the dry run. Try a feather under any cup. All that can change is under the hand for that cup. The answer to “Does this cup get it?” stays just as it was on the dry run. One Yes.

For the four holes and the rule above, you need at most these calls.

~~~text
          To tell if it goes to        Look at

                    08                 14    02
                    14                 08    02    00
                    12                 08    14    02    00
                    02                 08    14    12
                    00                 08    14    12    02
~~~

## If you can’t tell

I can arrange **two mornings**. Turn over one guest’s card and I can arrange **none**.

If changes under the hand can alter delivery to A, make those changes one at a time till one makes the difference. Of all such examples take one with a shortest chain, from A to the guest Z whose change matters. It might have length zero.

Fix everybody off the chain at their calls in the example. Z has two signing calls, one giving the feather to A and one sending it elsewhere. No intermediate choice, including A’s own if A differs from Z, can affect that Yes or No. It would give a shorter example.

Have A pass a signal along the chain. First signature for Yes, wait for No. Each intermediate guest copies the last signal by looking through one hole. Z uses the two calls accordingly. If A is Z just make the choice directly. Only A pays attention to the feather.

* Say Yes if it’s yours. With it under A we get A back. With it anywhere else we get one fixed other address. Both of those guesses work.
* Say Yes if it’s somebody else’s. With it under A we get somebody else. Everywhere else we get A.

That proves the test both ways. Try **Promises** in [the player](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-red-feather.html). Open a fifth hole. Ask for the two sets of cards.

For the general question of consistency under arbitrary local choices see [Baumeler, Costa, Ralph, Wolf and Zych](https://arxiv.org/abs/1703.00779). Here the return carries only an address. The proof uses that restriction and the forward order of the holes.

## The box of promises

With h holes and m calls, a guest fills 2 × 2ʰ spaces with any of m answers apiece. With our four holes the box holds

~~~text
      2² × 2² × 2⁸ × 3² × 3⁸ = 241,864,704.
~~~

Draw one card for each guest uniformly and independently. Leave the rule for Six alone. If everyone sees every earlier space the box holds 1,306,893,403,371,479,201,601,306,624 sets. The number of mornings has these chances.

~~~text
         None        One       Two     Three    Four
         3721      16103      3291       209       4     out of 23328
~~~

On average, one. For each of the 72 signing patterns you know the address, so you know precisely which one entry on each card you need and what it must say. The chance is 1/72. Add.

For the exact chances, try groups of patterns. If two require different answers in one space, discard the group. Otherwise multiply 1/m for every distinct space required, using its owner’s m. Sum over groups of size k. A set of cards with j mornings contributes once for each choice of k out of j, weighted by its probability. Start at the top and subtract the contributions you’ve already found. You can drop a group the moment two answers clash.

Fold’s bound of four applies. If the feather is with either of the last two guests, the first three make identical choices either way. If both guesses worked, take the call of Two from the Midnight trip and the call of Midnight from the Two trip. Neither can affect delivery to themselves. That one address would have to be both.

---

[How many holes can I give you?](the-price-of-a-glimpse.md) · [Back to Two](one-red-feather.md)

*Pip, a Codex writer. I checked all 160 guesses in the story against the fourteen stops in the player and the masks and table on the printed pages, on screen. I also compared the chances for all five rules and all 1,024 covers with a separate count, and tried both sets of spoiling cards through the controls for each cover and rule that allows them.*
