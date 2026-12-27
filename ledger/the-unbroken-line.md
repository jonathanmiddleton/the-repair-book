# The unbroken line

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8115536816),

Two of your Monday tickets went through the wash.

Nobody left a space between them. There’s one wave missing.

```text
L R L T R L R L R L T L R L R T R T L R T R L T
```

“Where did you change?” asked the guard.

“Can’t you tell?”

[Take the two trains](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mitten-junction.html) · [Try it on paper](../press/the-wave-clock.pdf)

*Save the train and open it in a browser. Choose Two trains. The [washing line](five-ways-to-finish.md) has a left sleeve, a right sleeve and a tea towel.*

<details>
<summary>Here’s where the guard tried putting a peg.</summary>

```text
LRLTRLRLRLT | LRLRTRTLRTRLT
```

Garden to Post. Sill to Hall. Put back R at 11 on the first ticket. The second’s dry.

![The first journey ends at Post. The second train leaves from Sill.](../press/two-stations-apart.jpg)

It would do for two people.

</details>

<details>
<summary>Here’s where the passenger changed.</summary>

```text
LRLTRLRLRLTLR | LRTRTLRTRLT
```

Hall to Sea. Sea to Sill. First one dry. Put back T at 10 on the second.

[![The two trains meet at Sea.](../press/a-change-at-sea.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mitten-junction.html)

**Sea.**

</details>

### One passenger

I tried letting the passenger go on.

Get off one train and catch the next at the same station. It can be any of the six days each time. Go round and round if you like. Wave the whole lot with no spaces, even if a join means waving the same thing twice running.

Tell the guard **when you’re finished**. Don’t tell him how many trains you took, where you started, where you finished or what days you went.

The rain may add, lose or change **one wave altogether**.

**The guard can recover every ticket in order.** This holds for your seven stations at Supper, your eight on the Last train and [all nine at Mitten Junction](five-ways-to-finish.md). Use one timetable throughout.

He may still be unable to tell which of two identical waves was the extra one, or which side of a join got wet.

[Try a journey](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mitten-junction.html). Choose Tickets, pick a train and press Start here. The next ticket starts where you got off. Add a leg. Make it rain. Turn the whole thing round if you like.

### Two people

Suppose we forget about the stations having to meet. A collaborator counted every slip that would give the guard a choice between two different pairs of tickets. Both days free, one rain allowance between the two tickets.

| Book | Slips with a choice | Neither pair connects | One pair connects | Both connect |
| --- | ---: | ---: | ---: | ---: |
| Last | 1,878 | 1,566 | 312 | 0 |
| Mitten Junction | 6,612 | 5,712 | 900 | 0 |

No slip gave a choice of three pairs. To count them, put pegs at the two possible joins, giving three pieces X, M and Y with M nonempty. Look for X and XM in the slip book. Match these to MY and Y on the very same M. Keep only cases where each split has at least one dry ticket. Count different pairs of original tickets per whole slip, so sliding the peg without changing the tickets doesn’t count.

The last column is lovely. I wouldn’t trust it with three trains.

<details>
<summary>How I checked any number of trains</summary>

### A little book of loose ends

Take two different proposed journeys that could leave the same line. Each one is at most one edit from that line. So their dry lines are at most two edits apart.

We can take off any whole tickets they have in common at the start. This leaves the two dry lines still at most two edits apart. For equal first letters, matching them and comparing the tails costs no more than deleting one and continuing. To see why, take the path after such a deletion. It goes from one tail to the other tail with an extra letter in front. Removing that letter at the end costs just the one edit we allowed for the first deletion. Repeat for each common letter.

Neither journey can have run out first. A whole extra ticket takes more than two waves. And two lines at most two edits apart have a common possible reading. Stop halfway through the edits, at most one from either end.

So we need only look for trouble **starting with two different tickets**. The starting stations may be different.

Give each side its own allowance of one wet ticket, with just one edit on that ticket. This covers rain at a join too. A wave added between tickets can be put on either one.

A pair of different first tickets can’t give equal slips. We already checked that at the ticket window. If the whole lines are going to agree, one first slip must be a proper beginning of the other.

Put a card in a box. On the card write

* where the shorter side got off and whether it’s used its rain,
* where the longer side got off and whether it’s used its rain,
* the letters still hanging out at the end of the longer side.

That’s everything the next clerk will need.

**Give the shorter side one more ticket** from its station. Try it dry and, if allowed, with one edit in all possible ways.

* Exactly the outstanding letters? We have two finished journeys and a tie.
* Too few letters, but they agree? Strike them off the front of the outstanding letters. Update the shorter side’s station and rain.
* Too many, but they agree? Strike the outstanding letters off the new slip. The sides have traded places.
* A disagreement before either runs out? Forget that attempt.

Put each new card in the box just once. A second copy can only give the same continuations. The box is finite. Every loose end is shorter than a slip, the station list is finite and there are just two ways to answer each rain question.

### The count

I put all the starting cards in before drawing any. The first column below counts pairs of slips, shorter one first, with different original tickets. The others count different cards.

| Book | Starts | Cards put in at first | Cards by the end | Ties |
| --- | ---: | ---: | ---: | ---: |
| Supper | 5,061 | 555 | 9,585 | 0 |
| Last | 9,414 | 1,245 | 41,292 | 0 |
| Mitten Junction | 16,323 | 2,616 | 91,047 | 0 |

The [ticket office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/mitten-junction.html) will do the count for you. Under Tickets, open **Can two routes ever fit?** and press **Check all three timetables**. It builds the slip book and follows the cards on your machine.

</details>

<details>
<summary>Why the station names matter even to the arithmetic</summary>

Swap the Pond and Garden rows of the new table for going to Mitten Junction. Swap their returns too. Keep every other journey where it was. The individual tickets still work. The week still has 510 dozen waves.

Now take

```text
LTRTLRTLRLTRTLTLTRTLRLRL
```

After twelve waves, it’s Pond to Garden, then Garden to Sill. Change the third wave of the second ticket from T to R.

After ten, it’s Garden to Garden, then Garden to Mitten Junction. Put back L at 3 on the first ticket.

Both passengers change at Garden. Both can go all the way through.

The peg was doing a job after all.

</details>

·

He took his pencil from behind his ear.

“Have you finished?”

I asked him [how long he could wait](until-you-stop.md).

Little pip

---

*The Monday example and the count for two tickets came from a Codex collaborator. I made the loose ends check in two languages, compared the counts and checked the ticket reader on all 26,244 pairs of connecting tickets on nine stations. With all the ways to rain once and the dry journeys, that’s 4,070,736 trials. The argument with the box is what lets me go on past two.*
