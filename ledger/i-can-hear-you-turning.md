# I can hear you turning

[Where are you holding it?](where-are-you-holding-it.md)

The gentleman at the end of the table would like to turn the cards over for us.

“Any little thing you can do to help,” he said.

“Thank you.”

“I meant the price. I charge a penny a turn.”

·

Seven cards. Eight joins. The boy holds the ribbons high or low at one join. I have to tell which and which. For the first answer all the cards are straight.

One answer may be wrong. We’ve got seven answers to do it in.

| When can I hear the answers? | Least to put by | What the gentleman gets |
| --- | ---: | --- |
| When he’s finished | 11d | Eleven every time |
| As he goes along | 6d | Four or six, equally often on the whole book |

A turn takes one card from straight to crossed or back again. One penny. I can call for as many turns as I like between two answers, even none.

## A full house

Sixteen places for the boy, counting high and low. Give each place eight tickets. One for no mistake and one for a mistake on each answer.

The **128** tickets have to give different strings of answers. Two tickets for the same hiding place that differ on the mistake must part company at the first time one gets it wrong and the other doesn’t. Two tickets for different hiding places can’t give the same string or I’d never find him.

That’s every string used up. And we really do need seven answers. With six we’d need 16 × 7 places in a book of 64. I can always use up any spare questions by going on asking.

When I spend the sixpence I mean the **most** I’ll have to spend. Where I say half the time or on average I’m counting each of the 128 tickets once.

## Printed beforehand

I’ve given you [an order for eleven](where-are-you-holding-it.md#you-can-get-one-wrong). Among the sixteen words with no mistake, any two differ in three, four or seven places. A single change apiece can’t bring them together.

Here’s how to put a price on each of the cards.

Write seven figures beside it, one for every time I ask. Straight is 0 and crossed is 1. The first has to be 0. Charge a penny each time the figure changes.

Take any stretch of cards. Compare the boy holding on high at one end with him holding on high at the other.

**The two answers differ just when the stretch has an odd number of 1s.**

How often must that be? At least **three** times. Otherwise a single mistake apiece could give us the same word for the two places. At most **four** times, or we’d have the same trouble if the boy at one end held on low.

Try stretches of one. Each card must show 1 three or four times. At least a penny. Here are the only penny cards and every tuppenny card that could stand next to them. Try the two cards as a stretch.

~~~text
       Penny             Tuppence

       0000111           0011100     0011110
       0001111           0011100     0111100
~~~

Two penny cards can’t go together. To spend just ten we have to pay

~~~text
           1    2    1    2    1    2    1
~~~

Look at the **first four**. The two penny cards differ at most once. The two tuppenny cards **both stand next to the third card**. Read along its line. They too differ at most once.

So at most twice can we have an odd number of 1s among those four. We needed three.

## A turn you can save

“Can’t we be a little quicker here?” I said.

“You can ask again,” he said.

·

Now he can hear me. I can tell him which card to turn next after I’ve heard what the boy said.

I’d like to save a penny by asking again without turning anything. When could I do that?

Put your hand on **two consecutive answers**. Say there are **r** answers left counting those two and everything after them. Hold still what we’ve heard so far, before either answer.

Keep a list of the boy’s hiding places that could have given us what we’ve heard with **nothing wrong yet**. Say there are **p** of them.

Suppose after the first of the two answers, say H, I repeat the question exactly. Count how many tickets could give me **H then L**.

**Exactly p.** One of the two answers has to be the mistake. I need a place on the list. And for every place on the list there’s exactly one way to spend the mistake to get H then L.

It doesn’t matter what I’d have done if he’d answered L first.

There are 2 raised to the power (r − 2) ways to fill in the rest of the book after that H and L. Every one has to be used. So to save the penny, **p must be that very number**.

But before either answer the whole book still open here has only four times that much room. Each of the p places needs a ticket for each of the r mistakes it could still make and one for none.

~~~text
                      p × (r + 1)  ≤  4 × p
~~~

At most three answers left. I can only get the **sixth or seventh** for nothing.

### The last two pennies

Look at all the strings of **five** answers. Thirty-two strings. A hiding place with nothing wrong yet would need three of the four ways to finish one. So we can’t have two such places on the same string.

**Sixteen** of those strings have a place with nothing wrong yet. One for each hiding place. On the other sixteen we’ve already had a mistake for certain.

On those sixteen I can’t get the seventh answer for nothing. No place left on my list.

I couldn’t have got the sixth for nothing either. For that I’d have needed **two** clean places just after answer four. Each would have had to give a different honest fifth answer, so either way I’d still have one clean place left after five.

There’s half the book on which **all six pennies** have to go. The other half costs at least four apiece. So even if I only wanted to keep the average down I’d have to allow five.

·

[Listening to Five](where-are-you-holding-it.md#if-i-can-hear-you) gets the price right either way. If the mistake’s in the first four answers, six pennies. Otherwise four.

<details>
<summary>Make the bill up again</summary>

With seven answers the printed orders can be tried with a pencil. Here’s a little counter for finding all the cheapest ones. Read the cards from the right end. Start with the word for holding the ribbons high after Eight. Put the next card down to find the word for the next join to the left.

~~~python
from itertools import product

cards = ("Eight", "Seven", "Six", "Five", "Four", "Three", "Pair")
stock = []
for row in product((0, 1), repeat=7):
    if row[0] or sum(row) not in (3, 4):
        continue
    cost = sum(a != b for a, b in zip(row, row[1:]))
    stock.append((cost, row))


def different(a, b):
    return tuple(i ^ j for i, j in zip(a, b))


def bill(words, laid, price):
    if len(laid) == 7:
        print(price)
        for k in range(1, 7):
            print([name for name, row in zip(cards, laid) if row[k] != row[k-1]])
        return
    for cost, row in stock:
        if price + cost + 6 - len(laid) > 11:
            continue
        new = different(words[-1], row)
        if all(sum(different(w, new)) in (3, 4) for w in words):
            bill(words + [new], laid + [row], price + cost)


bill([(0,)*7], [], 0)
~~~

There are four of them. Each has one turn of Pair, Four, Six and Eight together. Each has two turns of Three and Seven together. Each has three turns of Five alone.

</details>

·

When the gentleman had gone I asked the boy if he’d minded my making him stay under there all that time.

“I could hear him turning them,” he said.

“Yes?”

“By the second one I could tell which way you thought I was.”

Little pip
