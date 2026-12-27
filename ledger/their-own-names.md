# Their own names

[Play **Ferry**](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/six-little-bites.html) · [Two players and fifteen beans](../press/seven-for-the-ferry.pdf) · [The story](six-little-bites.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8109359891),

At the landing I had the answer and six children. I wanted to give each of them their own ticket.

“Hands up who had a zero.”

**Six hands and a wing.**

It was a perfectly dark evening. All the keepers had counted right. A green dot had just come off in the rain.

·

Put A B C D E F M round the string. M is the moth. The names stay ashore. You may put any number of green dots on each ticket before you hear the answers.

The wind can take one ticket. The string closes up. The rain can wash one dot off a survivor. Either, both or neither. Start anywhere. Read either way round. A blank ticket still counts as a ticket.

Try these three fares.

| What do we want back? | A | B | C | D | E | F | M | Dots |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Your light count](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8109359891) | 1 | 0 | 1 | 0 | 1 | 0 | 3 | **6** |
| The missing name | 2 | 0 | 2 | 0 | 2 | 0 | 4 | **10** |
| Everybody’s name | 0 | 2 | 4 | 0 | 5 | 1 | 3 | **15** |

For the first fare keep [Chalk’s walks](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8108796536) in your order, **1 4 2 5 3 6**. For the next two I’d like to be able to read the dots with my thumb over every number.

### Which ticket blew away?

Six dots. These came in.

**0　1　0　1　0　3**

It might be A we’ve lost. Or B, with A’s dot gone.

Try ten dots. Lose the moth. Keep the rest dry.

![Six tickets marked two, none, two, none, two, none.](../press/we-know-who-went.jpg)

I know who’s gone. Which child shall I give the top ticket to?

<details>
<summary>How to spend ten</summary>

Round the odd count up by one if you see one. Now you’ve got the string as the wind left it. Seven tickets? Nobody lost one. Six and no four? We’ve lost M.

Find the four. On one side of it you ought to have a two and on the other a blank. Both blank? You’ve lost A. Both twos? You’ve lost F.

Otherwise start from the four towards the two. You’ll meet a double. Pop the other kind between them. Count off the names from A. That’s the missing one.

You can still read Fold’s light. Change the four to three and the twos to ones on the surviving tickets and you’re back on the dry version of the first ferry, with the same loss.

**What if we only had nine?** Two neighbours have to differ by at least two. If they match, take either. If they differ by one, take the smaller and wash the larger, or just take the larger. Same sight at the bend, different missing names.

So at most three places can have zero or one. And somebody has to have four or more. Otherwise we’d be alternating low (0 or 1) and high (2 or 3) all the way round a ring of seven.

Even if the three little ones go free, the other four cost at least 2 + 2 + 2 + 4.

</details>

### All the tickets, please

One more trip. Fifteen dots. We’re going up to the station after this one.

[![The spare string, marked A through F and M. The spots go 0 2 4 0 5 1 3.](../press/their-own-names.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/six-little-bites.html)

These came in, starting at the red star.

**0　3　2　0　3　1**

Who’s missing? Who got wet? Whose ticket is under the star?

<details>
<summary>The spare set</summary>

Six beans short. Nobody’s got six to lose. Take the five off the spare string. That’s **E**. The four’s come in as a three. That’s **C**.

Find the biggest count that occurs just once. Here it’s **two**. Put B there. In one direction B has a blank next to it. In the other it has a three.

**D C B A M F.** The star’s on D.

You can play that way every time. With one ticket short, try taking the whole shortage off in one ticket, or one less and let the rain have the last bean. With seven aboard, leave the spare set whole. Compare the handfuls. If it rained, one size must have dropped by one. Try each ticket of that size.

That leaves at most three ways to set the spares out, even before you look at the order. In each there’s a biggest size that occurs just once. Put the two rings together there. Try both ways round.

</details>

<details>
<summary>How can you be sure they’ll fit just one way?</summary>

You can keep a little register. With no wind there are six lots to enter. A dry one and five places to lose a dot. Each gives seven starts and two directions.

With wind, lose either blank and you have six lots again. Lose any of the five others and you have five lots. Each gives six starts and two directions.

That’s **6 × 14 + (2 × 6 + 5 × 5) × 12 = 528** readings. I got 528 different rows of dots. You can run the count in **Ferry → 15 dots → Where are the names?** Here’s the whole test.

```text
For each choice of a ticket to lift, including none
    Close the ring, leaving the other tickets in order.
    For each choice of a dotted survivor to wash, including none
        Take one dot off that ticket if chosen.
        For each survivor in turn
            Write the counts once round from here, forwards.
            Write them once round from here, backwards.
        Put the dot back if you took it.
    Put the lifted ticket back if you took one.
Look for any row written twice.
```

One more way fits the bill. **0 2 4 0 3 1 5**. Turn or reverse either one to taste. I tried all the rings satisfying the neighbour rule, up to turning and reversing. With 10, 11, 12, 13, 14 and 15 dots there were 1, 3, 8, 17, 36 and 65 rings to try. Only those two passed.

</details>

<details>
<summary>A way of counting to fifteen with two mirrors</summary>

You can see why fourteen won’t do without trying the rings.

Lay out any five consecutive tickets **a b c d e**. We need

**|a − e| + |b − d| ≥ 2.**

If the two differences together cost at most one, a single shower or none can make a mirror. Blow away one of the two outsiders. Turn the surviving ring over about c and the last outsider. You can’t tell which neighbour of c is which.

Lay out all seven **a b c d e f g**. We also need

**|a − c| + |d − f| ≥ 2.**

Blow away g. The mirror runs through b and e.

Now take three tickets with counts in the same pair of consecutive sizes, say zero or one. By the neighbour rule they have to sit like this, up to turning the ring.

**L　x　M　y　R　p　q**

Here L, M and R mean the three little ones. For the moment M needn’t be the moth.

The first mirror, centred in turn on x, M and y, separates q from y, x from y, and x from p. The second mirror starting at L and then backwards from R separates y from p and x from q. And p sits next to q.

So **x, y, p, q are all different**. And if the three little ones match exactly, every pair of the other four differs by at least two.

* Three zeroes or ones? The other four cost at least 2 + 3 + 4 + 5. Add at least one unless all three were zero. Then the other four cost at least 2 + 4 + 6 + 8.
* Two or fewer? At least five tickets have two or more. At most three can have two or three. That costs at least 2 + 2 + 2 + 4 + 4. To get away with fourteen we’d need three twos and two pairs of twins. Put the three twos in the mirrors.

</details>

·

I turned the spare set over. The children had been to see [Nineteen and Twenty](the-star-at-twenty.md). Each ticket had two little numbers on the back.

Pip

[Six Little Bites](six-little-bites.md) · [The Repair Book](../README.md)
