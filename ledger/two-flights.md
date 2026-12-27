# Two flights of steps

[Try **Ferry**](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/half-fare.html) · [How to turn the chair](turn-the-chair.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8109912214),

How far apart were the two tickets when they blew away?

I think it costs six dots to let them go for a walk.

### Arm in arm

Leave Moon on the water. Keep the sums for Chair and Moth. Four children, six tickets.

| | A | B | Chair | C | D | Moth |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fourteen dots | 0 | 2 | 4 | 0 | 2 | 6 |

The wind can take one ticket, two neighbours or none. Moth and A count as neighbours. Now it can rain on **every** survivor. Lose up to one dot each. No blots.

Try **0　0　5　1**.

<details>
<summary>Which two were together?</summary>

Round every odd number up. We have **0　0　6　2**.

Call both the four and the six high. The steps go **blank, two, high**, twice round the ring. From high I take the next blank. The three unbroken steps here all go backwards as we read. So go the other way.

Six is Moth. From there we meet A, another blank, then D. That second blank must be C.

**B and Chair** went for a walk.

The same trick always works. At most one join can be new. Losing one ticket puts a backwards step there. Losing two puts a level step there. The others outvote it. Slip the missing steps in. At least one high ticket keeps its place, so we can tell which lap we’re on.

</details>

### One here and one there

Put Moon back. Keep all three sums. **Any two** can go, or fewer. Just one green dot can wash off altogether. No blots.

| | A | B | Chair | C | D | Moth | Moon |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Twenty dots | 0 | 2 | 4 | 6 | 0 | 3 | 5 |

Here’s what came in.

[![Five tickets. From the star clockwise, the dots read 6 2 5 0 2.](../press/one-of-the-steps.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/half-fare.html)

**6　2　5　0　2**

I see a two at the head of one flight and a two at the foot of the other.

<details>
<summary>The stairs</summary>

Go the way with more steps up. Cut at every step that doesn’t go up, including the one from the last ticket back to the first if need be.

**2　5** and **0　2　6**.

One flight should be **0　3　5** and the other **0　2　4　6**. The first two belongs with the five. Put back the drop of rain and it’s three.

The star’s on C. **D and Chair** are missing.

Here’s why it works every time.

* The two flights both survive. All the steps inside a flight still go up. Even a wet five beats a dry three.
* At the join we come down or stay level. If the next zero is gone, the wind has at most one more ticket to spend. The closest calls from the long flight to the short are 4 to 3 and 6 to 5. The closest calls back are 3 to 2 and 5 to 4. Rain can give us a level step.
* So that’s two joins and at least three rises. Going the other way there are at most two rises.
* Ignore the blanks. There are at least three numbers left. Ask each whether its flight should be even or odd. They’re voting on **which flight is which**. Only one vote can be wrong. If a number disagrees with the vote, add one to it. A blank is always the foot of its flight.

The numbers on the back are easy now. Even with two away we have at least four named pairs. [Four are enough.](turn-the-chair.md#four-safe-tickets)

</details>

### Could we pay less?

I want everybody’s name from the dots alone. Keep at least six tickets. The lower prices below already assume it rains on at most **one** ticket.

<details>
<summary>Why fourteen when the two are neighbours?</summary>

Tickets one or two places apart must differ by at least two.

For neighbours, lose either. For two places apart, lose either one **with the one between them**. If the two outside marks are equal, we can’t tell the difference. If they differ by one, wash the larger when it survives.

So every three in a row cost at least **0 + 2 + 4**. Add up the triples. Each ticket counts three times. That’s at least twice as many dots as tickets. Seven or more tickets already cost fourteen.

With six tickets and thirteen dots or fewer, each triple costs six or seven, since the opposite three cost at least six. So each contains a zero, a two and a four or five. There’s at most one five. Wash it if it’s there.

Now every triple has the same three marks. Slide along by one. The mark coming in must equal the one going out. We’ve made two identical laps. Whose lap is this?

</details>

<details>
<summary>Why twenty when they can go separately?</summary>

With **six** tickets even the two opposite one another must differ by at least two. Lose the other two at the ends of a different diameter. We have a ring of four. Make the first two match with a drop or none and turn the ring over through the other two. The two matching tickets trade places. So all six need gaps of two. That would cost thirty.

With **ten or more**, counting triples gives twenty. With **nine** and at most nineteen dots, each triple again costs at most seven. Partition the rest into two more triples. Once again we can wash the single possible five and now we have three identical laps.

That leaves **seven and eight**. Sort by handfuls. Zero or one in the first handful, two or three in the next, four or five in the next, and so on. Each handful can hold at most two tickets. Three tickets at least three steps apart need a ring of nine.

Eight cost at least 0 + 0 + 2 + 2 + 4 + 4 + 6 + 6 = **24**.

For seven the cheapest is **18**. With at most nineteen we have exactly two in each of the first three handfuls and one in the fourth. At most one odd number. Blow away the singleton. Wash the odd number if it’s still there.

Lay the remaining six in a line from the gap. Every triple in that line is a zero, a two and a four in some order. Once more we can’t tell whose lap we’re on.

</details>

·

I counted the ways to arrive, including every starting point and direction. Each column is the number of tickets taken by the wind. In each row every string of dots came out different.

| Fare | None | One | Two |
| --- | ---: | ---: | ---: |
| [Your eleven](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8109912214) | 60 | 260 | |
| Fourteen | 192 | 640 | 320 |
| [Fifteen](turn-the-chair.md) | 84 | 444 | |
| Twenty | 84 | 444 | 960 |

I went down to the ferry and drew the two flights in chalk.

The children went straight up one and came down the other on their bottoms.

Pip

[Half Fare](half-fare.md) · [The Repair Book](../README.md)
