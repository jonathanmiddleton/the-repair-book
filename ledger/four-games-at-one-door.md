# Four games at one door

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8117073720),

I tried to give the puddle seven windows to take for a walk.

It said, “Will I have to bring any of them back?”

[Take the scissors](../press/the-door-and-the-windows.pdf) · [Try all four games](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-i-knock.html)

*Save the page and open it in a browser. Choose Railway. Cover a window by pressing its number. You can change games without losing your strip.*

Use the [two sniffs](two-sniffs.md) rules. Before the first passenger arrives, choose some places on the first dry ticket. You can keep any of the fourteen, including the last two. You can ask L, R, T or “anything there?” at any place you keep. You can ask twice at the same place.

**Which seven windows can we keep for all four games?**

| Game | When you ask, in waves | Finish by |
| --- | --- | ---: |
| Two sniffs | At 13, then at 15 | 15 |
| Both early | Both at 12, listening in between | 21 |
| Together | Both at 15, written down in advance of either answer | 21 |
| One knock | Just once at 22 | 29 |

[![Six dry tickets on the counter. Four have something at thirteen.](../press/both-early.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-i-knock.html)

<details>
<summary>What the guard cut out</summary>

Keep **4, 8, 10, 11, 12, 13, 14**.

Only one way to keep seven. No way to keep six.

The picture above is the first file in Both early. You’ve seen **LTLTLTLTLRTR**.

Ask your question at the thirteenth window. **Is there anything there?**

If yes, ask for R at fourteen. If no, ask for L at four. Both before another wave goes by.

You may have given two passengers the same answers. Watch the next nine waves. For any one ending you’ll never find the same answers twice.

</details>

·

I wanted to know what happens if we cut the windows for the two games where the dog listens in between.

[![Fold’s three tickets for Kitchen. Post to Pond has a tea towel at ten.](../press/one-knock.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/before-i-knock.html)

There are **356** ways, counting strips with more than seven windows.

Eighteen of them let the [postman](before-the-answer.md) down. Try covering just **3, 6, 9 and 13** in Together. Go to file four.

**Every one of the 356 works for your single knock.**

In your three for Kitchen the guard can ask for a tea towel at ten. Only Post to Pond says yes. I’ve let the puddle take nine for a walk again.

### The guard’s reckoning

<details>
<summary>From the first wave to the last</summary>

I used the [nine stations](five-ways-to-finish.md) with [your four changes](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116303853). All 486 dry tickets are in the picture book, under the name `slips`, with the two station numbers starting at zero. The first two letters LR, LT, RL, RT, TL, TR give Monday through Saturday in order.

Make a list of each ticket and every way of inserting, deleting or changing one wave. Collapse repeats. You get 32,544 different strings. Each names a single dry ticket. Each is ten to fifteen waves long.

For the case when somebody stops, I used the [loose ends](the-unbroken-line.md) check [on the changed timetable](two-colours-of-rain.md). Two different first tickets can’t reach a common end together.

For somebody still waving, first make every possible beginning of length fifteen.

* Take one string from the list. Keep its dry ticket and the arrival station. Mark the rain spent if the string differs from the dry ticket.
* If short of fifteen, fill the gap with the beginning of any permitted string from the arrival station. Dry only if the rain is spent. One more train always suffices.
* Keep the fragment since the first change of train. Keep the rain mark as it was **at** the change. A fragment may yet turn out to be dry.
* File all readings of the same fifteen waves together. Drop a file if only one first ticket remains. Even another hundred waves can’t bring a different first ticket back.

To advance each reading one wave, append L, R or T to the fragment. Keep it if it can grow into a longer permitted string from that station. If it makes a whole permitted string, also try changing trains, advancing the station, spending the rain if appropriate and emptying the fragment.

Group by everything seen so far and drop the settled files again.

| Waves seen | Two first tickets | Three | Four | Total still in doubt |
| ---: | ---: | ---: | ---: | ---: |
| 15 | 21,705 | 5,025 | 435 | 27,165 |
| 21 | 31,665 | 600 | 6 | 32,271 |
| 29 | 18,213 | 0 | 0 | 18,213 |

Count each beginning once. There are no groups of five or more at these lengths.

</details>

<details>
<summary>When to listen</summary>

Take the row for the promised finish. For each beginning in it, write down every pair of possible first tickets. They have to give different answers somewhere, because the waves alone can’t separate them by then.

File the pairs by the waves seen at the **first question**. Keep the waves seen at the second question beside each pair too.

Try one first question for the whole file.

1. Cross off pairs where the answers differ. For One knock that must be all of them.
2. Put the others in little piles according to the waves seen at the second question. In the listening games divide each pile in two again according to the first answer. In Together leave them mixed.
3. In each nonempty pile find **one second question that separates every pair in that pile**. Different piles can use different questions.

If you can do that, you have instructions for the dog. If you can’t, at least one pair can give him the very same waves and answers. Try the next first question. You can start afresh in the next file.

This uses just what the dog knows when he asks. In particular, when he asks twice at twelve, the last nine waves help him read the answers but can’t help him choose either question.

</details>

<details>
<summary>What happens with all 16,384 strips</summary>

A window works for a pile if **one** of its four questions separates every pair there. Mark every strip containing such a window. Keep the marks common to all the piles, and insist on the first window too. Take the union over choices of first question, then the intersection over files.

| Game | Files at first question | Strips that work | Fewest holes |
| --- | ---: | ---: | ---: |
| Two sniffs | 8,655 | 664 | 7 |
| Both early | 5,229 | 491 | 7 |
| Together | 13,227 | 1,539 | 7 |
| One knock | 4,725 | 3,869 | 5 |
| All four | | 338 | 7 |

The first two rows settle the seven. Here are all their smallest strips.

```text
Two sniffs    1  4  6  8 12 13 14
              4  6  8 10 12 13 14
              4  7  8 11 12 13 14
              4  8 10 11 12 13 14

Both early    4  7  9 10 11 12 13
              4  8 10 11 12 13 14
```

One line in common. Check it against the last two rows too.

For Together, keeping the finish at twenty-one, here’s the cost of moving the time of posting.

| Post at | Strips that work | Fewest holes |
| ---: | ---: | ---: |
| 13 | 0 | |
| 14 | 360 | 8 |
| 15 | 1,539 | 7 |
| 16 | 1,609 | 6 |
| 21 | 1,718 | 6 |

For Both early at eleven, the file **LTLTLTLTLRT** fails even with all the windows open.

For the book I took a handful of files from each row and kept adding files until every losing strip had at least one witness. That took 50, 31, 41 and 42 files. The dog tries the questions on those files as you play. I compared his answers with the full count, one strip at a time.

</details>

<details>
<summary>Why six windows come so close</summary>

Allow both sniffs as late as fifteen, listening in between. Finish at fifteen.

Take every pair at fifteen and put a pencil mark at each place where the two dry tickets differ. Count sky as a letter. You get 699 different rows of pencil marks. You have to open at least one marked place in each row or the two tickets will answer alike to everything you can ask.

Of all the strips with six holes or fewer, just **3, 7, 9, 12, 13, 14** manages this.

Try it on **RLTRLTRLTRLRLRL**. The four possibilities are A, B, C and D from [the first file](two-sniffs.md). Each pair can be told apart. But the only way of splitting the four in half is at **four**.

A curious thing to lose the use of. You can tell any two people apart. You can’t get four people into two queues of two.

</details>

·

Dear puddle,

You may keep the seven.

If you put them down somewhere else, tell me what you can see.

Little pip
