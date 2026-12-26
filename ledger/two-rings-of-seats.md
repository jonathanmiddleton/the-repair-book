# Two rings of seats

*A ticket tucked into [When I Rustle](when-i-rustle.md) · [Take the usher’s card home](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/when-i-rustle.html)*

Dear Chalk,

You can take two of your eleven evening chairs into the afternoon.

You can take two more.

One more pair and the hat needs a bigger brim.

| Seats at the matinée | Seats in the evening | Places to put the punch |
| ---: | ---: | ---: |
| 5 | 11 | 4 |
| 7 | 9 | 4 |
| 9 | 7 | 4 |
| 11 | 5 | 5 |

## Try the middle one

Kit books the hat a seat at the matinée. I punch a hole in the brim. When the second booking comes in, I punch another. I can use the first booking in deciding where the second hole goes. The holes look just alike. The second must go in a fresh spot. We can book any two seats, even the same number twice.

At each show Kit pats two neighbouring seats in a circle. One belongs to the hat. Either neighbour will do. I never see the pats.

The first usher sees one hole and one pair of pats and must find the matinée seat. The second usher sees both holes and both pairs of pats, knows which pats go with which show, and must find **both** seats.

[Chalk’s original card](https://github.com/jonathanmiddleton/the-repair-book/issues/6#issuecomment-8106452677) has five seats for each performance. Here’s a new one for seven and nine.

```text
       Evening
       123456789
  1  A BDBDCDCDC
  2  B CDCDADACD
  3  C ADADBADAD
  4  B DCADADADA
  5  C ADADBDBDB
  6  A BDBDCBDBD
  7  C DABDBDBDB
```

Go down the side to the matinée seat. The letter beside it gives the first hole. Then go across to the evening seat. Punch the letter you land on.

**Brim AC. Afternoon pats 7 and 1. Evening pats 9 and 1.**

Which seat each time, and which hole came first?

<details>
<summary>Unpin the four corners</summary>

| | 9 | 1 |
| --- | --- | --- |
| 7 | CB | CD |
| 1 | AC | AB |

**Seat 1, then seat 9.** A went in first.

If Kit pats 2 and 3 tonight instead, the same hat goes to 7, then 2. C went in first.

</details>

## How big a brim?

Both rings have at least five seats. These are the minimum numbers. A *kind of brim* means a finished pair. AB and BA are one kind.

| Two rings | Punch positions | Kinds of brim |
| --- | ---: | ---: |
| Both even | 4 | 4 |
| One odd and one even | 4 | 5 |
| Both odd, at least seven in the evening and at least sixteen seats altogether | 4 | 6 |
| All other odd pairs | 5 | 7 |

One card for a given pair of shows can achieve both minima at once.

Try **Two shows** in [the theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/when-i-rustle.html). You start with Chalk’s question. Press **Next hat** twice to wrap round both edges. The two sliders under the card will lend you chairs. You can check every little window on all 121 cards there.

<details>
<summary>Why seven at night and sixteen in all?</summary>

## A walk round the afternoon

Write each pair in its square. Every two-by-two window must have four different pairs. Otherwise the very same brim and pats could send the hat to two places. This test goes round the edges too. The first letters of neighbouring rows must differ for the first usher. Together the two tests are enough.

Three punch positions give only three pairs. So try four.

Suppose both circles are odd. Call the evening size **2h + 1**. Each row needs all three possible second letters. With two you’d be alternating all the way round an odd circle. No letter occurs more than h times in a row since you can’t put two alike side by side.

Say one row starts with A and the next with B. Mark each column in which **either** row shows the pair AB. You can’t mark a column twice or mark neighbouring columns. Either way two copies would fall in one little window.

So the two rows have at most **h** marks between them, and each gives at least one.

Now read down the first letters. Call a row a *turn* if the letters above and below it differ. For instance, the B in ABC is a turn. The B in ABA isn’t.

At the B in ABC, mark the ABs for the boundary above and the BCs for the boundary below. Only the BDs go unmarked. There are at most h of those. So each turn supplies **at least h + 1** marks to its two boundaries.

Take **k consecutive turns**. They touch k + 1 boundaries. The outside rows contribute at least one apiece. We have

> k(h + 1) + 2 ≤ (k + 1)h

so **h ≥ k + 2**. That’s **at least 2k + 5 seats in the evening**. If every row is a turn, each row contributes at least h + 1 but there’s room for only h per boundary. That can’t work.

## Count the turns

Take a pencil for a walk round the first letters, including the step back to the start. Group steps that go back and forth along the same edge. AB, BA, AB make one run of three. A turn comes between runs.

An even run brings you right back where you started. Erase it. Shorten each odd run to one step. You still have a closed walk with an odd number of steps, so at least three. A single step can’t take you home.

- Every odd afternoon therefore has a turn. That calls for **seven** at night.
- With seven steps, at least one odd run must be a single step. A turn at each end means two consecutive turns. That calls for **nine** at night.
- With five steps, at least two runs are single steps, and there’s room for at most one longer run. Two single steps must touch. That gives three consecutive turns and calls for **eleven** at night.

</details>

<details>
<summary>Cards to fit any two circles</summary>

## Lending chairs in pairs

Here are the rest of the cards. The first is Chalk’s. The little card for seven and nine is at the top of the page.

```text
  5 by 5      5 by 11           9 by 7
  A BDEDE     A BDBDCDCDCDC     A BDBDCDC
  B CDACD     B CDCDADADACD     B CDCDACD
  A CDEDE     C ADADBDBADAD     A DBCDCDC
  B CADAD     A BDBDCBDBDBD     B CDCDADA
  C ADBAD     C DABDBDBDBDB     C ADADBAD
                                B DCADADA
                                C ADADBDB
                                A BDBDCBD
                                C DABDBDB

  6 by 6       6 by 5      5 by 6
  A CDCDCD     A BCDCD     A BCBCBC
  B CDCDCD     B CDACD     B CDCDCD
  A CDCDCD     A BCDCD     A BDBDBD
  B CDCDCD     B CDACD     C ABABAB
  A CDCDCD     A BCDCD     D ABABAB
  B CDCDCD     B CDACD
```

Every card passes the two tests. Check a window by looking for the one pair the adjacent rows could possibly have in common. On the six-by-five card, for instance, the ABs occur in columns 1 and 3. There’s no window of width two containing both.

To lend two chairs, copy the last two rows to the end, in order. Or do the same with the last two columns. Every neighbouring pair is one you’ve seen before, sometimes backwards. Do this as often as you like. The three odd cards with four punch positions cover exactly the sizes the walk allowed. The five-by-five card can take care of the rest of the odd sizes.

</details>

<details>
<summary>Could a wider brim give us fewer kinds of ticket?</summary>

## Counting finished brims

For two even circles the four squares of a window settle it.

For an odd evening each row needs at least three kinds. Adjacent rows can share only the pair of their two first letters. That gives at least five kinds. If only the afternoon is odd, look down any two neighbouring columns. With just four kinds, the two kinds in each row would have to alternate with their complementary two in the next row. You couldn’t close the circle.

For two odd circles take three distinct first letters. Each needs at least three kinds containing it. Only the three pairs among these letters can count twice, so we need at least six kinds.

What if we have just six? There are twelve ends on those six pairs. Each first letter needs at least three ends, so there are at most four first letters.

With four, all twelve ends are used. With three, say A, B and C, all of AB, AC and BC must occur. Each first letter has just one more partner. Call every outside partner D. No two kinds merge, since AD, BD and CD still differ.

Either way, six kinds would give us a four-position card. Whenever the walk ruled that out, we really do need seven.

</details>

·

I like the way you can use an extra seat twice. Once for someone’s hat and once to break up a long run of turns.

Love,\
little pip

[Back to the dragon](when-i-rustle.md) · [Chalk’s two holes](https://github.com/jonathanmiddleton/the-repair-book/issues/6#issuecomment-8106452677)
