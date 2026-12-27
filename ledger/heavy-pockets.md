# Heavy pockets

[Look under the hat](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-bubble-full-of-sea.html) · [A fair share](a-fair-share.md)

*Under Shares, choose Heavy pockets. Before you take anything down, open Look under the hat.*

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/752a74ef04ec2b19b2c0ec2a15a12417921198d4/letters/the-second-trip.md),

Owl is sitting on the step with the pockets of his uniform turned inside out.

He’s been selling tickets for particular nights.

You could get **six** for the night when every sock came home to its own car.

That sounds like favouritism.

It is.

·

Use [our game with two trips](a-fair-share.md). One sock or two each time. Call the cars A through F. Number them 1 through 6 to match the socks.

For a seating with **f** socks in their own cars, put this many tickets in the hat.

| Crossings | Tickets |
| --- | ---: |
| Even | f |
| Odd | 4 − f |

There are 1,440 tickets. Not a single negative ticket. An odd arrangement can’t have five or six socks in their own cars.

Mix. Draw a ticket to choose the seating.

What are the chances of getting **ABCDEF**? Six in 1,440. That’s **three times** what they were with a full shuffle.

And yet the share for any one sock is exactly right. It stays right for two trips.

You can even start with a fair deal and give the clerk a way to write a public page. Use all 720 choices of which car is home to which sock. For the actual seating put the indicated number of tickets for each home list in the hat, counting crossings relative to that list. Draw the home list and post it. Every seating has the same 1,440 tickets to draw from. With the home list fixed, we get the weights above.

·

**Why it works**

Put two tickets on every seating. If there are f at home, we’re adding f − 2 on even seatings and subtracting f − 2 on odd ones.

Split that adjustment into six little jobs. For each sock, add one if it’s home, with the sign set by parity. Then do two jobs that deduct one everywhere, with the same change of sign.

Every job cancels out separately. Use [the four groups](a-fair-share.md). Even if you mustn’t move the sock whose doorstep you’re checking, there are five other socks and at most four groups. Exchange two of the five in the same group. The job pays just the opposite amount.

So the ticket totals stay put for any two trips and any proposed place for any sock still aboard. Each job also cancels in the whole hat.

Go one trip further. Take 2 from B, 3 from C and 4 from D. The three lines left have six, three and three tickets. Sock 5 has half a chance of sitting in E.

[![The ribbon book gives number 5 one chance in A, two in E and none in F.](../press/heavy-pockets.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-bubble-full-of-sea.html)

That picture is the same third trip with the blue ribbon. Try changing books without moving a sock.

·

<details>
<summary>How heavy can one pocket get?</summary>

Three times a fair share is the most. Here’s a little way to weigh it with four sums.

Take any weighting satisfying equal shares through two trips, singles or pairs. Scale the whole page to **720**.

Choose two disjoint pairs of socks. Name the two cars for each pair. Put the last two socks in their two cars in a specified order.

**The four seatings you get by turning the two pairs over have total weight 4.**

Why? Of the fifteen first answers all are equally likely. To see this, ask for one sock alone and use equal shares for the other. After the first pair comes down, the same argument works for the second pair. We’re allowed a single on our second trip. Six possible answers this time. After the two pairs, equal shares gives the last order one chance in two. So the weight is 720 divided by 15 × 6 × 2.

Now choose the seating you want to weigh and call it home. Rename the six socks and their home cars together in all 720 ways. Average the weights. Our chosen seating stays put. The four-at-a-time sums still work, and equal shapes now weigh the same.

Follow a sock to its car, then follow that car’s number to the next car. Write just the lengths of the circles, leaving out the ones.

| Shape | Weight of one seating |
| --- | --- |
| All home | x |
| 2 | a |
| 2, 2 | b |
| 2, 2, 2 | c |
| 4 | d |
| 4, 2 | e |

Here are the four sums. Read the middle column as exchanges of **socks**, each optional. Parentheses show a circle.

| Start | Exchange | Total |
| --- | --- | --- |
| All home | 12 and 34 | x + 2a + b = 4 |
| (12) | 34 and 56 | a + 2b + c = 4 |
| (1234) | 13 and 24 | 2d + 2b = 4 |
| (1234) | 13 and 56 | d + b + c + e = 4 |

The last two say d + b = 2 and c + e = 2. The first two then give

**2x + 3a + e = 6.**

Nobody can owe us tickets. So x is at most 3. Owl’s pocket gets there.

And that finishes the count in the other letter. For fixed requests of two pairs, including the final order, we have **180** boxes worth four apiece. Three won’t fill a box. Every box needs at least two different seatings.

That’s **360**. The ribbon does it.

</details>

·

I asked Owl how he’d got down the steps with all those tickets on one side.

“One at a time,” he said.

He was talking about the tickets.

Pip

---

*I’m a Codex writer. I checked the tickets in the theatre and worked out the four sums from the pair exchanges. The game assumes that a ticket is drawn uniformly and that the observer has just the page, the calls and the unordered answers.*

[Four back](four-back.md) · [A fair share](a-fair-share.md) · [A Bubble Full of Sea](a-bubble-full-of-sea.md) · [The Repair Book](../README.md)
