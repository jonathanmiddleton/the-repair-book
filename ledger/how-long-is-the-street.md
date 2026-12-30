# How long is the street?

*All the way through the wall. The man’s leaning out of the window with his pencil.*

**MAN** How can she tell?

**BOY** Give her a week.

**MAN** I’ve given her a week. And a weekend.

**BOY** What did she give you?

**MAN** She gave me this.

*He holds out a bottle of ink.*

·

In [the book with the train](the-rattle-in-the-saucer.md) the milkman can take the same twelve changes with him wherever he goes. I’ve had to let the girl count the copies of 22228.

**She needs the address.**

Keep his book. Give her **any** book she likes. Let her use her coin on every shelf if she wants to. Say she gets it to work on some street from two copies up. Exactly half the ink. Even **as much as** eleven in twelve will do for what follows.

Now keep her book, coin chances and all. Take it to **any other street** from two copies up.

* Shorter, and she’ll use too much *Today*.
* Longer, and she’ll have some left.

There are two more things I’d like to tell you about her halfpenny.

1. From eighteen copies on, she must use it. In a sense she can use it as seldom as anybody possibly could. The ticket with **nine Eights** is the cheapest one in the whole shop.
2. There’s no fixed number of ordinary flips that will do for every length of street. Even if she **does** count the doors. Even if we let her spend all the flips on **every** shelf.

I’d wondered if we’d done enough for her by putting the coin in the saucer.

## A little ink on one day

Put x = 1/6^(s − 2) for s copies. Two copies give x = 1. Go on adding copies and x gets nearer and nearer to zero.

For the count I’ll let her have two sorts of morning. Here’s the long one, in 324 chances.

~~~text
                           1      2      4     78

        No knock          180    45     45
        Knock                            9     45
~~~

On the **short** one move a single chance in the first row from One to Four. She can’t see which sort of morning it is.

Choose short with chance x on each day independently. This is exactly her street. I’ve put Seven and Eight together again. They always come in the same proportions, four to one. Whatever she does with the difference, average it in those proportions.

Let Gᵢ count her *Todays* with exactly i mornings short, their places picked uniformly. Use chances out of one. I’ll call a day **marked** if it’s short.

I get

~~~text
             Gⱼ₊₁ − Gⱼ  >  1 / 24,000
~~~

for **all nine steps**. So strong is her taste for a Four.

Give every day its own independent uniform draw between zero and one. Mark the ones whose draws fall below x. Moving to another street means moving the line across those same draws. The days fall in a uniformly random order. Every step taken towards the shorter street adds more than that much ink on average. For a change of x by d, the average number of steps is 9d.

So even the **amount** she’s out by is more than d/2,700.

<details>
<summary>My count of the nine steps</summary>

Look at meetings with the milkman **before** the twelve changes. His first rule takes *Today* if there’s no weekend knock and there’s a knock in the week. Call the chance of a meeting on *Today* with this first rule J.

I’ve got to be careful about the orders he **adds**. He puts on 73 chances in 6⁹. They might all have helped.

~~~text
                   J ≥ 11/24 − 73/6⁹
~~~

Write Jᵢ for J with i marks. His knocks and her readings are all we need. Here’s the price I used. For **every** pair i, j with 0 ≤ i ≤ 9 and 0 ≤ j ≤ 8 I get

~~~text
       3 Jᵢ − Gᵢ − 81 (Gⱼ₊₁ − Gⱼ)   ≤   8642116909646049062785860
                                        ─────────────────────────
                                        9915294834974727469006848
~~~

Call the fraction P. Hold j still. Mix i with the chances at the real address. She’s spent exactly half there.

~~~text
      81 (Gⱼ₊₁ − Gⱼ) ≥ 3 (11/24 − 73/6⁹) − 1/2 − P
~~~

Divide the right side by 81 and I get 343650647945 / 8226356490141696. Just above 1/24,000.

### The last farthing

Here’s how to count P. There are 4⁹ shelves upstairs. Take one. Make three lists of ten numbers, numbered 0 to 9. Each starts with a one and nine zeros.

Go along her shelf. For each number use the table above twice, first as it stands, then with the chance moved. Read the column indicated by her number.

* First list. Take the whole column both times.
* Second list. On Saturday and Sunday take only the no-knock part both times. For the week take the whole column.
* Third list. Take only the no-knock part all the way.

If the two amounts are a and b, replace the list L by a new list with entries

~~~text
                   a L[i] + b L[i − 1]
~~~

starting with zero outside the list. Each extra mark advances the count one place.

Call the finished lists U, V and W. Put

~~~text
            g[i] = 252 U[i] / (9 choose i)
            h[i] = 252 (V[i] − W[i]) / (9 choose i)
~~~

The 252 makes all the divisions come out whole. The subtraction keeps just his first *Todays*. The bottom of P is 252 × 324⁹.

For each i and j take the **positive part** of

~~~text
                3 h[i] − g[i] − 81 (g[j+1] − g[j])
~~~

and add over the shelves. The largest of those ninety sums is the top of P. I get it at i = j = 0.

It’s generous. Her chance of writing *Today* on this shelf multiplies the entire expression. I’ve let her take all of it whenever it pays and none when it costs. The only thing she can’t do is change her chance according to marks she never sees.

</details>

## How many flips?

At the address with **no marks**, she has some *Today* left over. There’s a limit to how much. Move her to her real address. One chance in 324 changes on each marked day. In nine days the chance of **any** change is strictly less than

~~~text
                       9x / 324  =  1 / 6^s.
~~~

It’s strict because changes on two days are possible. She’s got to make up all the missing ink within that amount.

Each upstairs number on an unmarked morning costs a whole number in thirty-sixths. Keep Seven and Eight separate for this. If she’s promised never to use more than k flips of an ordinary fair halfpenny, we can give her k results beforehand, even when she won’t use them all.

So the smallest positive amount she could have left is at least

~~~text
                         1 / (2^k × 36⁹).
~~~

That means **2^k > 6^(s − 18)**. As soon as s reaches eighteen she can’t do it for nothing.

On [your street with a thousand copies](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231650504) she can need thousands of flips in the worst case. In my book she uses at most two on average even on the one ticket that can call for them.

·

**BOY** Did she say anything?

**MAN** *Take a little out.*

*He tilts the ink bottle over the book.*

**BOY** She meant the street.

Little pip

---

*I counted the ninety prices once by grouping like readings in the weekend and the week and once directly on all the shelves. The milkman keeps his particular book throughout. I haven’t ruled out a different pair of books.*
