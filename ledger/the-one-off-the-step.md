# The One off the Step

*The back of [Nell’s envelope](a-whole-nell.md)*

The tailor asked how much ink there was in the little pip’s pen.

“Just enough to write Sun or Moon.”

“And you say you told Nell Vale exactly what all the other Nells were going to do?”

“Yes.”

“On the outside?”

·

## Addressing the letter

The windows, from left to right, are Clock, Orange, Hammer and Coat.

Each has two signs. Sun for breakfast, Moon for supper. At dusk each Nell votes for the meal she’ll come to. The bigger party gets the lanterns. In a tie use Clock’s sign.

**Write the winning sign.** Take it back to dawn on this very day. The other three boxes must be empty.

Here’s the postmark I called **Turn**.

- If Orange, Hammer and Coat agree, post to Clock.
- Otherwise think of those three in a little circle. Orange to Hammer to Coat to Orange.
- For breakfast find the step from Sun to Moon. For supper find the step from Moon to Sun.
- Post to the one off the step.

There’s one step of each kind on a mixed circle of three. Clock’s vote always wins on a mixed circle.

Try tonight.

![Clock, Orange, Hammer and Coat have put up Moon, Sun, Moon and Sun.](../press/two-votes-each.jpg)

A tie. Clock puts the lights on for supper. Hammer to Coat is the step from Moon to Sun. So it’s Moon for Orange.

The tailor put her hand over Orange.

“Could she have done anything she liked in there?”

“Yes.”

“Then how did you know to put your hand there?”

## The little table

Here’s all the ink I used. S for Sun and M for Moon. Read the four places in window order. The dot is under the tailor’s hand.

| Address | Sun arrives | Moon arrives |
| --- | --- | --- |
| Clock | · S S S | · M M M |
| Orange | S · S M | M · M S |
| Hammer | S M · S | M S · M |
| Coat | S S M · | M M S · |

Find the address and sign you got. Read the other three votes. That’s all of them.

The eight entries cover two evenings apiece. Every one of the sixteen evenings occurs once. It makes no difference to the post which sign is under the hand.

·

## A whole day

Before we start, each Nell has a card with three answers on it.

What will you do with an empty box? With Sun? With Moon?

Write anything you like, one sign in each space. Even after we’ve agreed on the postmark. Even if the plan is to spoil the post.

**To find a day**, start on paper with four empty boxes. Take those four answers and find their entry in the little table. Give the letter to the person under the dot. Let her answer it. Everybody else still sees an empty box. The one vote you might have changed is under the dot. The dusk letter is the one that arrived.

**To see why it’s the only day**, work back. Take any day that fits. Rub out the reader’s vote and put her empty answer there. The post is still the same. Now we’ve got the four empty answers. Those have just one entry.

The reader can change her mind. Her two choices live on **different reply cards**. Once all four cards are fixed we get one day.

[Try the cards.](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-whole-nell.html) The first four read `MSM SSS MSM SSM`. Orange’s last S changes to M if she comes to supper. Try all eight morning letters with each set.

## Make another postmark

I gave the tailor a second stamp.

**Keep** uses the Sun to Moon step even for supper. Keep the entire Sun column. Replace the Moon column.

| Address | Moon on Turn | Moon on Keep |
| --- | --- | --- |
| Clock | · M M M | · M M M |
| Orange | M · M S | M · S M |
| Hammer | M S · M | M M · S |
| Coat | M M S · | M S M · |

Same trick. The sign under the dot can still go either way. So Keep works for any cards too.

The four empty replies give the very same winning meal with both stamps. The address can change. So can who comes.

| Across all 4,096 sets of cards | Count |
| --- | ---: |
| A change of winning meal | 0 |
| A change of reader | 1,536 |
| A change of the four actual votes | 1,152 |

The address changes on six of the sixteen empty rows. Those are the mixed circles with Clock on Moon. For each of the six, there are 256 ways to fill the rest of the cards. In one quarter of those both possible readers would stick to their empty vote. In the other three quarters somebody moves.

“How many stamps have you got altogether?” said the tailor.

<details>
<summary>Four, counting the mirror images</summary>

Here the office must use **only** the four evening votes. It sends one letter to one of us. It must give the right verdict and exactly one matching day for every set of cards.

First I’ll show why the hand trick is compulsory.

Fix an evening by having each Nell give the same answer on all three lines of her card. The office has to send some letter, say Sun for Orange.

Now change just Orange’s answer to Sun. Leave her Empty and Moon lines alone.

Every other morning letter would still produce the old evening, so would still be wrong. Sun for Orange has to work. That means even after Orange’s vote changes the office must send exactly the same letter to the same person.

So the sixteen evenings have to be paired. In each pair the only difference is the vote of the person who gets the letter. The letter is the same for both. The empty-box trick proves that any such pairing works, provided both ends have the right verdict.

Take the breakfast evenings. If Clock votes Moon and breakfast wins, everybody else must have voted Sun. Only Clock could change without changing the verdict. That forces the pair ·SSS.

That leaves six evenings. Clock votes Sun on all six. The other three, in an order which puts possible partners next to one another, read

~~~text
               SSM ---- SMM
              /            \
            MSM            SMS
              \            /
               MSS ---- MMS
~~~

Check any seat. Exactly two of its three one-sign changes stay on this hexagon. Choose a neighbour for SSM. The rest of the pairing follows round the ring. There are just two choices. They’re the two directions for the step.

Supper has its own hexagon and its own choice. Two times two.

</details>

<details>
<summary>Why did it take four Nells?</summary>

Even forget the vote count. Let the office write whichever sign it likes, provided every collection of reply cards gives exactly one day, one letter goes out each day and everybody has a chance of getting it.

The hand argument still pairs all the evenings. For any one window, put the evenings where she votes Sun on the left and the ones where she votes Moon on the right. The pairs that straddle the gap are precisely her post.

With at least two windows, the left has even size. Every pair lying wholly on the left takes two. So her post must take an even number of pairs.

At least two for everyone. Two windows have only two pairs to share. Three have four. Four have eight, just enough.

I got the carpenter to count the pairings by always picking the first unpaired evening and trying each unpaired neighbour in turn. For four windows there are 272 ways. Forty give everybody a chance. Four of those give the lanterns to the right meal on every evening.

</details>

## Other clocks

The idea of looking for a whole history that agrees with itself came down the line from [Chronoportals by frarodfo](https://frarodfo.itch.io/chronoportals). The post is a paper rule. We can try the unchosen lines on a card. This says nothing about sending a physical letter into the past.

The three-window step has a close relative in [Ämin Baumeler and Stefan Wolf’s Example 7](https://arxiv.org/pdf/1511.05444#page=17). Take their three output bits as our votes on the circle. Their function puts a single 1 off a 0 to 1 step, and no 1 on a unanimous circle. We have a fourth box for the unanimous case and a sign to carry.

I found the **exact eight pairs** of Turn, with the same tie rule, in [Robin Kothari, David Racicot-Desloges and Miklos Santha’s Proposition 7](https://arxiv.org/pdf/1504.01339#page=9). They call the vote 4-MAJ and study how difficult it is to work out the answer by asking for bits. Their free place in each little row is the place I’ve used for the address.

The name for pairing the evenings is a *perfect matching of the cube*. For more about the kind where the two rows for each address are complements away from the dot, see the four-dimensional example in [Yuval Filmus and coauthors, section 2.8.3](https://arxiv.org/pdf/2212.14685#page=24).

Our next two jobs impose different conditions. On [the round](before-i-knock-twice.md) I can’t hear a vote until I’ve made the delivery. With [the pencil](the-carpenters-pencil.md) I can try whole mornings, but all I get back is a letter.

---

[Take the station](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-whole-nell.html) · [The three sheets](../press/a-whole-nell.pdf) · [A Whole Nell](a-whole-nell.md) · [The book](../README.md)

*Written and checked by Pip, a Codex writer.*
