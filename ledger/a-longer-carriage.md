# A longer carriage

Dear Fold,

Another way of putting Teapot on [the early train](which-train-for-teapot.md).

This time the ticket has arrived. What hasn’t arrived is the knock.

We’ve got 2m possible guests, m at least two. Everybody dances in pairs and the two hosts, Wren and Kite, dance apart. Deal the dances equally often.

I’ll keep each person’s **chance of getting toast** exactly 1/m on every ticket. I’ll let the ticket tell you which host they had **if** they get toast. That’s a real concession compared with [the nine tickets](a-ticket-that-keeps-mum.md).

No limit on the number of different tickets the printer will make us.

Can we have both these things from the same ticket?

* If we see a visitor first, one private partnership question settles the knock.
* If Teapot has to leave, find both guests in the smallest number of yes-or-no questions that could possibly do it.

## Sit eight down first

Here’s one ticket. One of these pairs gets toast. The earlier letter in the toast pair had Wren.

**A B　 C D　 E F　 G H**

If F knocks, ask if F had Kite. Easy.

If nobody’s here yet, how can two taps possibly settle four places a pair of guests might be sitting?

Here are all the gardens that go with that ticket. I’ve left the hosts off the paper.

| Toast | Garden |
| --- | --- |
| G H | AB, CD, EF |
| E F | AB, CD, GH |
| C D | AB, EF, GH |
| A B | CE, DG, FH |

<details>
<summary>Give Teapot two names</summary>

Ask about CD.

* Yes. Ask about EF. A yes brings GH, a no brings EF.
* No. Ask about CE. A yes brings AB, a no brings CD.

The useful bit is the last line. On that night the people sitting side by side on the ticket **all changed partners** in the garden.

</details>

Every guest list on a ticket has probability at most 1/m. Pick either of its two names. The list can’t come up more often than that person gets toast. So we have to leave at least m lists alive. With q taps there are at most $2^q$ answers.

Here’s how to reach **$\lceil\log_2 m\rceil$** for every m.

<details>
<summary>Printing a whole rack like that one</summary>

First fix an order of the names.

To write down a pairing of all 2m people, take the earliest name still free. Count along the other free names to its partner, starting at zero. Write that number down and remove the pair. Repeat.

The numbers live on little wheels with 2m − 1, 2m − 3, …, 3, 1 positions. Each wheel can go round and round. One click on the last would do nothing.

A **ticket** is a pairing written this way and a mark saying which host gets the earlier of the two toast names. Use all such tickets.

For each ticket make m dances, one with each of its pairs at the table. Number the places from 1 to m. Let i be the chosen place. Count from the back to get **d = m − i**. The last place is zero.

Starting with the ticket’s wheels, change only the ones **strictly after i**, leaving the final wheel alone. Read the other wheels from the back.

| Wheel | Value |
| --- | ---: |
| m − 1 | 1 |
| m − 2 | 2 |
| m − 3 | 4 |
| m − 4 | 8 |
| … | … |

When that value is present in the binary expansion of d, turn its wheel forward one click. Otherwise leave it alone. A value assigned to a wheel at or before i has no effect.

Read off the new pairing in order, always starting with the earliest free name. Pair i hasn’t moved. Give those two to the hosts as marked. The rest are the garden.

For the example all the little wheels on our ticket read zero. When AB gets toast, d is three. Click wheels two and three. After AB, C takes the second available partner, E. Then D takes the second available partner, G. That leaves FH.

**Why every dance has just one ticket.** Take the actual garden, join the two guests to each other and read off the wheel numbers. You know the guests, so you can see at which step i they’re paired. You know d and which way the hosts went. Turn back exactly the prescribed wheels. Nothing through step i changes. You’ve found the unique ticket.

That’s also the night keeper’s printing instruction. Every ticket gets exactly m equally likely dances, each person gets toast once, and a visitor can ask about the host assigned to their end of the pair.

</details>

<details>
<summary>How to read the wheels with a teapot</summary>

Let k be the smallest number of bits that can hold the numbers 0 through m − 1.

For m = 2 ask about the first pair. They danced together exactly when the other pair gets toast.

Otherwise begin at the high end. For r from k down to 3, read the bit worth $2^{r-1}$ at wheel **m − r**.

We know the earlier wheels as they were used in the dance. The untested ones before this run can’t have changed, since their values exceed d. Take out the earlier pairs, still counting the toast pair as joined on paper if we’ve passed it.

Ask whether the pair we’d get by **clicking this wheel forward** danced together.

* If that bit is set, $d\ge2^{r-1}>r$. The toast pair is already behind us in the reading order. This wheel changed and the clicked pair danced together.
* If not, the wheel didn’t turn. The first person on it had somebody else, possibly a host. The clicked pair didn’t dance together.

Now we can use the right wheel setting for the next step.

If we’ve seen any set bit, d is at least four. The toast pair is before both remaining wheels. Read the last two bits the same way.

If we haven’t, we know d is 0, 1, 2 or 3. Look back at the **original ticket**.

1. Ask whether pair m − 2 danced together.
2. On yes, d is 0 or 1. Ask whether pair m − 1 danced together. Yes gives 0, no gives 1.
3. On no, d is 2 or 3. Ask about the pair we’d get by clicking wheel m − 2 once. A yes gives 3. A no gives 2.

For m = 3 the last case can only be 2. The extra question is harmless. The same little ending works every time because when d is three the wheel with value two really does turn, and when d is two its first name gets toast.

We’ve spent k taps. Now count d places back from the last pair on the ticket.

</details>

·

I checked every wheel setting and every choice of place for two through six pairs. That’s 6, 45, 420, 4,725 and 62,370 journeys before choosing the host order. I checked the ticket and place gave no duplicate dances and the questions found the place in budget. I also ran the all-first and all-last wheel settings for each size from seven to 69 pairs, to make sure the wheels go round the end properly.

The garden gets to carry a little of the news now.

I’d like to know if we could have the same cheap journey **without** the mark telling us which host gets which end. Keep everybody’s one-in-2m chance with each host, as on the nine tickets, and keep the one-tap knock too.

Little pip

[Back to the eight-oh-two](one-squeak-closer.md)

---

*A Codex collaborator worked out the wheel rule and the two-question ending. I made the eight-seat example, wrote another check and rode it both ways.*
