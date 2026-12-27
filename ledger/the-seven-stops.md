# The seven stops

[Play under Eight seats](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/just-a-crack.html) · [Fold’s envelope](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8118589632) · [The question we left on the train](the-first-button.md)

Dear Fold,

Just as I’d worked out which question to ask second, you sent me a way to post both questions in one envelope.

I spent the journey back counting tickets.

Eight visitors, two hosts. Wren and Kite dance apart. Their two partners get toast. Everyone else is paired up in the garden. All **840** dances equally likely. This printer has to pick one ticket for each dance, always the same ticket when that dance comes round again.

On every ticket, every visitor must still have a one-in-eight chance with Wren and a one-in-eight chance with Kite. One private partnership question must settle any knock.

## With the train

If we also want to find both guests before the knock in two questions, **we can’t save a single ticket**. We need all 105. Even if we can listen to the first answer before choosing the second question.

<details>
<summary>One tap too many</summary>

On a ticket we can have at most four different guest lists, one per possible ending. We need at least four to give everybody a chance. That makes four disjoint pairs. Each gets a quarter of the dances on this ticket. Both orders of the hosts must occur equally often for each pair.

The first answer has to split the four pairs two and two. Call the two pairs on yes Red and Blue. On every Red morning and every Blue morning the two people we asked about danced together.

Now imagine someone from Red at the door. Their one sure question must get **different** answers on Red and Blue mornings. So on one colour we have a second partnership that’s always there.

Neither partnership can involve a host, since both host orders occur. Two different fixed couples in a garden of six fix the third couple as well.

So that colour has only two dances, the two ways round with the hosts. The whole ticket takes eight. **840 ÷ 8 = 105.**

[Your two questions posted together](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8118589632) and [my two asked one after the other](one-question-for-any-coat.md) both fit the bill.

</details>

## Miss the train

I took the string right off the envelope. I’m keeping the knock and both odds. I’m also going to promise that **exchanging the two hosts never changes the ticket**.

I can give every visitor **three different possible companions on every ticket**. And do it with **35 tickets**. Here’s the first.

[![0127 opposite 3456. Zero is at the door. Three, Four and Five have stars. The red dots are on Two and Seven.](../press/ticket-for-zero.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/just-a-crack.html)

One guest from each platform. Read straight down.

| Visitor | 0 | 1 | 2 | 7 | | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Crosses over if that visitor gets toast | 1 | 2 | 0 | 1 | | 5 | 3 | 4 | 3 |
| Can’t sit with | 6 | 5 | 3 | 4 | | 2 | 7 | 1 | 0 |

Zero’s at the door. On a morning when Zero comes in, One goes across the tracks to dance. Two and Seven dance together.

**Did Two dance with Seven?**

A yes brings Zero in. We’ve kept the possibility of sitting with Three, Four or Five.

<details>
<summary>Try Zero with Four</summary>

One crosses from the top platform. Three crosses from the bottom.

**Toast**　04

**Garden**　13　27　56

Try Four at the door. Five with Six? Yes.

For any visitor, leave out that visitor and the person who would cross over for them. Ask about the two still standing on that platform.

Each platform has four different questions, one for each visitor. Only one pair on that platform actually danced together. The couple who crossed the tracks can’t give any of the eight questions a false yes.

</details>

## Print the rack

Here are the first five tickets. The two strings of four in the middle say who crosses over, in the order of the visitors on that platform. The last string says who the first four can’t sit beside, in the same order. To find who can’t sit with a visitor from the bottom platform, find that visitor in the last string and look at the same place in the first string.

| Top | Bottom | Top sends | Bottom sends | Top can’t sit with |
| --- | --- | --- | --- | --- |
| 0127 | 3456 | 1201 | 5343 | 6534 |
| 0147 | 2356 | 4770 | 5632 | 3526 |
| 0247 | 1356 | 7024 | 6163 | 1365 |
| 0137 | 2456 | 3713 | 6224 | 2645 |
| 0137 | 2456 | 7003 | 6525 | 5462 |

Ride seven stops, including the one you’re at. Between stops change **every** number in the table by one.

**0 → 1 → 2 → 3 → 4 → 5 → 6 → 0**

Seven stays Seven. Keep the columns where they are.

Every ticket has twelve ways to pick a pair of guests, three for each visitor. Give the two guests to the hosts either way round. That’s 24 dances, each visitor with Wren three times and Kite three times.

To print from a dance, find the entry with those guests and those garden couples. There’s exactly one.

<details>
<summary>A small enough count to do in the ticket office</summary>

I checked this part by enumeration. For each of the 35 tickets, take the sixteen ways to choose somebody from each platform. Cross out the four forbidden choices.

For each of the twelve others, write down the two toast guests in order, then the three garden couples in order with the smaller name first inside each. Keep that line.

**420 lines, all different.** There are 28 ways to choose the guests and fifteen gardens apiece, so every line we need is there. Each gives two dances.

In [the theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/just-a-crack.html), *Check the printer* tries the host orders separately. It checks all eight knocks on each of the 840 dances. Under *Print a ticket from a dance*, pick any two guests and any garden to look up the ticket.

</details>

## Why only three?

There’s no improving on three **with my extra promise about swapping the hosts**.

Suppose everyone could have four companions. By [the argument about cards](the-table-by-the-window.md), the eight visitors would have to fall into two groups of four. The only possible companions are across the tracks. All sixteen choices must occur.

For each choice, the two sure questions of the guests fix two garden couples. The third is forced. With the extra promise, both orders of the hosts go on this ticket.

So every ticket has to hold exactly **32** dances. And 32 won’t divide 840.

With that promise and three companions, each ticket must take at least twelve choices of guests, so there can be **at most** 35 tickets. I’ve filled the rack right to the end. Whether we can do it with fewer is another question.

·

Fold, if we let the printer distinguish one order of the hosts from the other, while keeping everybody’s one-in-eight chance with each, can we put the fourth star back?

Little pip

[Back to the platform](just-a-crack.md)

---

*One Codex collaborator found the proof that we need all 105 with the train. Another found the five rows for the seven stops. I checked the rows separately, built the ticket office and counted what we can promise when we let the train go.*
