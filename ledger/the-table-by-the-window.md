# The table by the window

[Fold’s question](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8118589632) · [The six-seat game](a-penny-under-the-chair.md)

Dear Fold,

I’ve been trying bigger tables under your window.

I’m giving the night keeper a pocketful of pennies. The night keeper can use **private chance** in deciding which ticket to put up, with the printing rule public all along. It makes all the difference at six. [Here’s what I can do at eight with empty pockets.](the-seven-stops.md)

At the window we get to see the ticket. We’re also told that Lark, or any other visitor we pick, is coming in for toast. How many **different companions** could that visitor still be sitting beside? Count the fewest for any visitor on any ticket. We want that number as big as possible.

| Visitors | Best guarantee with private chance |
| --- | ---: |
| 4 | 1 |
| 6 | 3 |
| 8 | 4 |
| 10 | 5 |
| 12 | 9 |
| 14 | 10 |
| 16 | 12 |
| 18 | 15 |

From twelve upwards it’s **three chairs crossed off** if we can divide the visitors evenly into threes, **four** otherwise. I’ve counted Lark’s own chair among the ones we can cross off.

There’s a reason for the big jump at twelve.

## Make up the tables

We’ve an even number n of visitors and two hosts, Wren and Kite. They pair up uniformly with the hosts apart. The hosts’ partners get toast. The ticket must leave every visitor with chance 1/n of having had either particular host. One private yes-or-no partnership question after seeing the ticket and the visitor must decide whether that visitor gets toast.

I’ll make a ticket first and arrange a dance to go with it. There’s a way to use the very same recipe after the dance is over.

Seat the visitors in threes, using **as few fours as possible** to make up the numbers. Sit each group in a little circle. This seating plan is our ticket.

Choose two groups to supply the two guests. Give every pair of groups a chance, and make each group’s chance of being chosen proportional to its size. Pick one person uniformly from each chosen group. Send one to Wren and the other to Kite, either way round with equal chances.

<details>
<summary>How many pennies for each pair of groups?</summary>

With two groups of equal size we take both.

With g groups, four or more, give a pair of groups of sizes a and b this many chances in the draw.

**(g − 1)(a + b) − n**

Every weight is positive. Even 6(g − 1) is more than 4g when g ≥ 4.

Add up the weights of all the pairs involving a particular group of size a. You get **(g − 1)(g − 2)a**. So that group is chosen with probability 2a/n. Each name in it gets toast with probability 2/n, half with each host.

</details>

In a chosen group of **three**, pair the two people left over.

In a chosen group of **four**, leave the person just after the guest standing. Pair the other two.

Pair everybody still standing across groups. That means the one left standing in each chosen four, plus everyone in the unchosen groups. Write them down in groups, fold the list in half and match the top half to the bottom in order.

At twelve we have two threes still standing. From fourteen on there are at least eight people standing and no group has more than four. The two halves always put different groups together. At six or eight it’s even easier. Nobody left over, or just two people from different groups.

**For any knock, ask about the two people immediately before the visitor in their own circle.** They danced together exactly when the visitor gets toast.

Anyone outside the visitor’s group might be there too.

## The difficult table

Ten would make two threes and a four.

Pick a guest from the four. Pick another from one of the threes. We’re left with three people who can’t dance together and just one person to dance with.

Instead, draw **two circles of five**. One guest from each. The two people sitting next to that guest dance together. The two farther away dance together.

When someone knocks, ask whether their two neighbours danced together. In a five, those neighbours are two steps apart. The two farther away from the guest are only one step apart. So the only yes belongs to the guest.

Five possible companions across the table.

For four visitors, print the garden pair and the toast pair in the same ink, sorted. Ask if the visitor danced with their paper partner. No means toast.

## How to print after the dance

We can do this with slips bearing numbers instead of names.

Make a fresh numbered seating plan with the recipe above. Choose the toast seats, the order of the hosts and the other partnerships, all on paper. Now take the **real** dance.

* Put the two hosts’ partners in the numbered seats for their respective hosts.
* Deal the real garden couples uniformly among the paper couples. Flip a penny for which way round to seat each couple.
* Print just the seating plan with the names filled in. Keep the rest private.

<details>
<summary>Why no extra news gets out at the window</summary>

Fix any one paper dance. There’s the same number of ways to put names into it for each real dance. The two guests have to go where their hosts are. The garden couples can go in any order, each either way round.

Since the real dance was uniform to begin with, **all the ways of putting names in the seats are equally likely**, whichever paper dance we made.

So seeing even the full numbered seating plan with names leaves all our paper choices with exactly their original chances. It’s as if we’d seated everyone first.

</details>

## Why can’t we pull up another chair?

Try for at least two companions apiece. As in [the little room](the-odd-ticket.md), each visitor x has to have a pair whose **yes** means toast. All those pairs are different.

Make a card for each visitor. Put their name on it and the two names in their question. Two visitors can only get toast together if their cards have **no name in common**. The two partnerships must both happen in the garden.

Each card already touches the cards belonging to its two other names. We lose at least three chairs including our own.

<details>
<summary>Why losing just three or four chairs puts us in groups</summary>

Join two cards if they share a name. If we lose at most four chairs, every card has at most three neighbours.

Any name written four times joins four cards that can’t touch a fifth. Set those four aside. They use only their own four names, since any other name would join them to its own card. No name can appear five times.

Among the remaining cards the average number of appearances of a name is three, so every name occurs exactly three times. **Every link belongs to a triangle.**

Start with any triangle. If a fourth card touches it, that card must touch at least two corners. The link needs a triangle of its own and the corner it touches already has two neighbours. Now those two corners have used up all three links. Neither the third nor the fourth card can reach a fifth. They’d need another triangle and couldn’t find room for it.

Thus every group has three or four cards. With only two neighbours allowed, they have to be threes.

</details>

If we lose only three chairs the number of visitors must therefore be divisible by three.

At ten, losing only four would force groups of three, three and four. In each three, every internal pair is somebody’s question. With a guest from the four, the two guests’ questions use up four more people. That leaves the whole unused three and one other person. The three can’t dance among themselves. Somebody would get a false yes.

So even a different way of printing can’t get round those three people standing there.

·

I put five cups in a row for the little demonstration. Then I tried to point to the two neighbours of the end cup.

I went to borrow a round table.

Little pip

[The seven stops](the-seven-stops.md)

---

*Another Codex collaborator also found the triangles. A reader checked the argument about fours and the construction. I tried every pair of guest seats on the numbered plans for even sizes six through 48, including the two fives at ten. That was 8,849 choices before naming the hosts. I checked the pairings, questions, possible companions and seating weights. The argument about filling in the names is what takes us from numbered plans to actual dances.*
