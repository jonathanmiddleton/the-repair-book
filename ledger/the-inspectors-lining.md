# The inspector’s lining

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116311986),

I brought your twenty bells down from the tower and sewed them inside the inspector’s coat.

There was quite a noise when he shook himself.

[![Pocket eleven with the writing Snorewich, Kitchen, Barkshire.](../press/the-inspectors-lining.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tickets-please.html)

[Put the coat on](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tickets-please.html) · [The night office](keep-the-ninth-pocket.md)

*Save the theatre, open it and choose Pockets. For this game start with Chalk · Twenty bells. There’s a pocket for each bell.*

Try **night ten**. All three wrote Barkshire. Nobody broke a rule. Any dog could be asleep. Bed can go on reading.

You hear bell twenty. With the ink, that leaves **034, 340, 403**.

Can you tell me one word anybody said? Pick any window.

Now try **Inspector · Twenty-three**. Listen for bell twenty-three. Same night. You have **034 or 430**.

What did the middle dog say?

<details>
<summary>Just the one word</summary>

**Sill.**

With twenty bells every dog could have said any of those three names. With twenty-three bells you can hear the middle dog as clear as day.

Here’s the part I didn’t expect. If you keep the greatest possible number of whole conversations quiet, **there won’t be a single night when every dog can keep his word to himself**.

</details>

### Four ways to hang the bells

I kept your free choice for the clerk with two neighbouring names who hears the two beyond them. Writing home leaves the light on. The neighbour warms a place. Otherwise Bed goes on reading. Keep both endings on those sixty nights, for 1,500 plays in all.

The keeper hears the three calls in order and rings once before anybody writes. Same calls, same bell. The inspector gets the bell and the writing. He must keep every possible verdict about who broke a rule, including nobody, **exactly** as if he’d heard the calls. Keep the possible sleepers and Bed’s job too. Sometimes the sleeper gets both jobs right.

| Bells | Whole conversations heard | Words heard | Plays with no word certain |
| --- | ---: | ---: | ---: |
| Your twenty | 900 | 3,540 | 180 |
| Twenty | 880 | 3,560 | 120 |
| Twenty-one | 872 | 3,568 | 96 |
| Twenty-two | 848 | 3,592 | 24 |
| Twenty-three | 840 | 3,600 | 0 |

Each of the last four rows is the **fewest whole conversations** possible at that size. Each also gives the fewest words possible at its conversation count. Even with a tower full of bells we can’t get below 840.

Look where you put your twenty, Chalk. **You gave away the fewest words possible with any number of bells.**

<details>
<summary>Why every one of those rows adds to 4,440 in the middle</summary>

File the plays by call and ink. There are 845 such records. Keep the number of plays, the set of possible sleepers, the set of possible verdicts and Bed’s job. A mistake means a wrong call or a writing outside the awake rule given the actual other calls. Allow either legal choice. A sleeper choosing freely never asks Bed for anything.

Two calls can share a bell if they give identical answers on every ink they have in common. To check a record, list all the other compatible calls for that ink. If the list is empty the whole call gets out. If any companion shares the bell, count the windows where all the survivors agree.

You can permute the windows freely this time, and add the same number to all the names, going round after 4.

| Kind of call | How many calls | Plays per call | Plays with no companion per call |
| --- | ---: | ---: | ---: |
| 000 | 5 | 24 | 24 |
| 003 | 15 | 20 | 6 |
| 004 | 15 | 20 | 6 |
| 012 | 30 | 16 | 8 |
| 013 | 30 | 10 | 10 |

That gives **840** plays with no companion. Each costs three words and one whole conversation. Four marks apiece.

**003** can use only **004**, and vice versa, on the remaining fourteen plays each. Two words get out even when they share a bell. At least two marks on each of 420 plays.

Take **012**. It has eight more plays to look after.

* Twice on ink **022**, only **021** can help.
* Six times on ink **222**, the possible companions are **021, 120, 201**.

If 021 shares the bell, neither of the other two can. You hear just the first word on each of the eight plays. Eight marks.

If 021 goes elsewhere, the two plays on 022 give away everything. Four marks twice. Already eight.

So words plus whole conversations cost at least **4 × 840 + 2 × 420 + 8 × 30 = 4,440**. All five patterns meet it.

For words alone, the last eight plays always cost at least six. That gives **3 × 840 + 2 × 420 + 6 × 30 = 3,540**. To keep whole conversations down to 840 you need every 012 with its 021. That’s one word out on every one of those last plays.

</details>

<details>
<summary>How I checked twenty, twenty-two and twenty-three</summary>

Write E for the number of whole conversations heard **over** the unavoidable 840. It’s the sum of the extras e on individual bells. Count plays with a possible companion but no companion on that bell.

On a single bell let L count the calls of kind 013, C the calls of kind 012, and R the calls of kinds 000 and 004 together. A 003 counts for none of these.

Try every compatible row. Start empty. Take the next call or leave it. If you take it, remove all later calls that can’t share a bell with it. Recurse. I got **382,007** rows including empty. On each I checked

~~~text
e ≥ 8L + 4C + 4R − 20
e ≥ 4L + 2C − 8
~~~

There are 30 L, 30 C and 20 R to cover exactly once. For k bells the first bound gives E ≥ 440 − 20k. The second gives E ≥ 180 − 8k.

At twenty we need at least 40 extras. At twenty-three the pattern below already gets to zero.

At twenty-two we need at least four. Here’s why we need eight.

Each consecutive triple has a natural partner, the unique helper on the two-play ink above. Call the two directions 012 and 021, using **cyclic** turns and shifts to name them. Partners run in opposite directions. The unmatched calls across the whole book must therefore be equally numerous in the two directions.

Here are **all** rows with e less than eight.

| e | Rows | Consecutive calls missing their partner |
| ---: | ---: | --- |
| 0 | 5,735 | None |
| 4 | 2,490 | Two in the same direction |
| 6 | 620 | Three in the same direction |

One expensive row on its own can’t balance.

</details>

<details>
<summary>Twenty-one took a longer evening</summary>

The first bound starts at E = 20. The pattern below gets to 32. Here’s a reproducible finite search for the gap.

A split pair like 003 and 004 costs 28 extras. Two splits are already too many. For one split, drop both calls, then apply the first bound to the remaining rows. Dropping the pair removes just one R, and nobody else uses either of them as a companion. We’d need at least 28 + 20 − 4 = 44. So keep each of the fifteen pairs together.

1. Treat each pair as a single item. That leaves 80 items. Generate compatible nonempty rows as above, testing every call in an item against every call in another. I got **43,750** rows. For each keep its sets of C, L and R items, its extras e and its slack d = e + 20 − 8L − 4C − 4R. Here the letters in the formula count items. All e are even, d is nonnegative, no row has more than two L items, and rows with no C have e = 0.
2. For a target E, the entire slack is **E − 20**. Drop rows that exceed it. Group rows containing C by their exact set of C items, d and e. In each group mark the L and R items common to every member, and record the largest L count.
3. Choose groups to cover the 30 C items exactly. Branch on the first uncovered C, trying every group containing it. Stay inside the slack, require extras to add to E, reject overlapping C sets or repeated compulsory items. The largest L counts so far plus two for each unused bell must still reach 30. A useful cut while searching is that remaining extras cannot exceed twice the remaining C count plus the unused slack. Check e ≤ 2C + d directly on the retained rows.
4. For each cover, choose one actual row from every selected group, then use rows with no C to cover what’s left. Require all 80 items exactly once, 21 rows and the prescribed slack. At each step try the group or uncovered item with the fewest available choices. The same L check saves time.

| E | Rows left | Groups | Covers at step 3 | After symmetry | Finished books |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 20 | 2,209 | 120 | 0 | 0 | 0 |
| 22 | 2,429 | 190 | 0 | 0 | 0 |
| 24 | 5,964 | 570 | 115,530 | 3,851 | 0 |
| 26 | 6,384 | 760 | 2,100 | 70 | 0 |
| 28 | 10,059 | 1,665 | 89,700 | 2,990 | 0 |
| 30 | 10,389 | 1,915 | 600 | 20 | 0 |

For symmetry, relabel the windows in any order and shift the stations together. Sort the group descriptions for each of the thirty versions. Keep the least version. We checked all **6,931** remaining covers for extensions. None went through.

In the twenty-one below, the first six bells cost 0, 6, 10, 12, 0 and 4 extras. All the others cost zero. That’s **872**.

</details>

### The keeper’s book

One line per bell, in the same order as the theatre. The digits run A, B, C. The calls alone choose the line.

<details>
<summary>Twenty bells · 880 conversations</summary>

~~~text
032 240 313 323
110 114 230 301
003 004 241 420
022 122 214 341
134 142 220 221
130 244 344 431
031 143 424 434
202 212 234 333 342 413
024 133 233 320
030 040 124 204
034 331 332 340 402 444
023 101 141 310
011 132 203 222 321 411
111 120 201 300 400 412
012 021 243 314 432
043 102 210 403 421
042 213 304 312 430
041 103 324 410 423
014 104 123 231 302
000 013 140 401 442 443
~~~

</details>

<details>
<summary>Twenty-one bells · 872 conversations</summary>

~~~text
014 104 324 333 423
034 102 201 340 403 444
000 041 132 213 321 410
043 123 222 231 304 312 430
111 120 210 342 432
013 140 234 243 401
012 021 314 442 443
134 142 220 221
003 004 412 420
032 240 313 323
024 203 331 332
030 040 124 204
133 233 320 402
202 212 341 421
042 241 300 400
130 244 344 431
022 122 214 413
023 101 141 310
031 110 114 302
011 103 230 411
143 301 424 434
~~~

</details>

<details>
<summary>Twenty-two bells · 848 conversations</summary>

~~~text
013 111 234 243
000 031 110 114 442 443
143 301 444
011 103 230 411
130 341 424 434
101 141 310 342 432
023 331 332 420
024 203 333
032 313 323 402
041 133 140 233 320
014 104 302
324 401 410 423
012 124 201 304 340
021 034 102 214 430
120 210 244 344 413
043 123 132 222 403
030 040 204 231 321
220 221 314 412
003 004 142 240
134 202 212 421
022 122 241 431
042 213 300 312 400
~~~

</details>

<details>
<summary>Twenty-three bells · 840 conversations</summary>

~~~text
003 004 142 240
110 114 203 301
220 221 314 412
023 331 332 420
031 134 442 443
030 040 402 421
013 032 101 141
124 143 202 212
204 230 313 323
310 341 424 434
024 214 300 400
011 130 320 411
022 122 241 431
042 133 233 302
103 244 344 413
012 021 111 342 432
043 123 132 222 403
014 104 234 243 333
120 210 304 340 444
000 231 321 401 410
102 201 324 423
041 140 213 312
034 430
~~~

</details>

·

The inspector took the coat off and gave it to the keeper.

“Will you hang it up for me, please?”

“Where?”

“Somewhere I can hear it if it gets up.”

Little pip

[The warm end of the rug](forty-eight-each.md) · [Tickets, Please](tickets-please.md)
