# Two Rulers

[Quarter to Eight](quarter-to-eight.md) · [The clock](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/quarter-to-eight.html) · [The Clockmaker’s Bill](the-clockmakers-bill.md)

The girl bought [a clock that tells the time by one particular telegram](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8159349789). I should like to send her a thank you.

I want the clock to go on working while it says **THANK YOU**.

## What to look for

Have the same words sent from every branch of [the Half Moon](who-goes-first.md). Any nine bytes. Keep Fold’s arrangement of the branches. The button goes from the last dance here back to just after the first dance at the next office. The last office sends it to the first. It keeps all the writing. At each branch photograph DEG’s blue glove after the third dance.

Nobody (N) and the porter (P) are the last two red hands to touch the button. A signature tells us which of the two went last. Ask the boy to choose that one just by looking at the photograph.

I’ve changed the camera. **One picture gives the clerk the nine bytes and the last three signatures.** The boy can work with what’s left when you cover nearly the whole thing with a brass owl.

Here are the photographs for the telegram the boy kept. You can play with [the slips](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/quarter-to-eight.pdf) on page 3.

~~~text
             upper line       lower line         eyes   light   past    call

    Pier     20750334471560   19274059039415      03     Sun    PPP      N
    Dairy    16352287960458   14876012528313      21    Moon    NPP      N
    Steps    16352287960456   14876012528312      00    Moon    NNP      N
    Station  16352287960456   14876012528311      03    Moon    NNN      P
    Arch     20750334471558   19274059039413      21     Sun    PNN      N
    Mill     16352287960457   14876012528313      11    Moon    NPN      P
    Bell     20750334471558   19274059039414      22     Sun    PNP      P
    Quay     20750334471559   19274059039415      33     Sun    PPN      P
~~~

Divide each number by four and keep the remainder. Add the two **original** numbers. Show the sun for 35,184,372,088,832 or more. Below that, the moon.

Call P if the owl shows **11**, **22**, **33** or **03 with a moon**. Otherwise call N.

![The owl at the Bell. Both hands down at two, both looking at the sun.](../press/two-twos.jpg)

The past is written nearest first. Put the new name on the left and drop the far one. You get the next line. The Quay brings you to the Pier. You’ve seen every possible past once. This is a binary de Bruijn cycle of order three.

Only the first two columns of figures can change when you send a different telegram.

## The photographer’s trick

Give her two identical rulers. Move one of them a very little to the left. Move the other the same distance to the right.

Here is how little. Put

~~~text
    B = 2⁴¹             D = B − 1             S = 128 D
~~~

Divide the unit into **2S** equal parts. That’s 562,949,953,421,056. Measure the shift in *parts*. Make it **1/B**. Call the two marks on the glove x and y, in the usual upright and backwards order. Write down

~~~text
    u = floor(2S x + 1/B)
    v = floor(2S y − 1/B)
~~~

Floor means take the whole number below, keeping an exact whole number as it stands. All the care is in placing the zeros. The shift is about 8.08 × 10⁻²⁸ of a unit. I’m keeping fractions in a mathematical post office. I don’t know how to line up the teeth of a real ruler like that.

### The long division

Take [the totals](who-goes-first.md#the-writing-comes-back) for the first thirty-eight hands. Call them X and Y. The upper line gets Y, the lower X. Take either of these in its proper place and call it A.

Write 0 for N and 1 for P. Sign with s here. The last two people add (5 + 2s) lots of 2³⁸ to A. The mark w on this glove becomes

~~~text
    w at the next office = (w + (A + (5 + 2s) 2³⁸) / 32) / B
~~~

Forty-one halvings from one office to the next. Go once round any finite ring. The starting mark comes back divided by a power of B, plus a fixed amount. Equating that to what we started with gives just one solution for any proposed string of signatures.

With the same words all round, take the past a, b, c, d, …, reaching farther and farther back, as many times round as needed. Then

~~~text
    w = (A + 5 × 2³⁸) / (32D) + (a + b/B + c/B² + d/B³ + …) / 128
~~~

Multiply by S. Each name moves one place to the left and leaves a copy of itself to subtract. Collect the terms.

~~~text
    S w = 4A + (5 + 2a) 2⁴⁰ + b − a + (c − b)/B + (θ − c)/B²

    θ = (1 − 1/B) (d + e/B + f/B² + …)
~~~

The older people have one vote between them, 0 ≤ θ ≤ 1. Even the two ends of that interval will do.

Put T = (5 + 2a) B − 2a. Double the expression. Make the two shifts. Round down. The four little pairs that survive are worth the trouble.

~~~text
    b c      u − 8Y − T       v − 8X − T
    0 0           0               −1
    0 1           0                0
    1 0           1                1
    1 1           2                1
~~~

For instance at 10 we have 2 − 2/B plus a remainder between 0 and 2/B². Both shifts leave us between 1 and 2. At 11 we have 2 with at most 2/B² missing. The two shifts put us on different sides.

This explains the six pictures you can see through the left eye alone and the six through the right. Line the rulers up exactly, or double the shifts, and even together they see only four **on this round**. In a nonconstant round the older vote is strictly between zero and one.

### The sun

The first twenty-six ordinary hands contribute less than 6 × 2²⁶ to X + Y. The [directory](who-goes-first.md#how-to-send) keeps the sum for the next twelve between 9,000 and 24,000 before multiplying by 2²⁶. Thus

~~~text
    9,000 × 2²⁶  ≤  X + Y  <  24,006 × 2²⁶
~~~

For a = 0, even 8 × 24,006 × 2²⁶ + 10B + 3 is below 16B. For a = 1, even 8 × 9,000 × 2²⁶ + 14B − 5 is above 16B. So **the sun tells us a**.

Knowing a, subtract T on both lines. The remainders modulo four now identify the row bc. Take off those two small entries, divide by eight and exchange the two results. We’ve got X and Y. Use the directory to get all nine bytes. The light and the two quarter hands alone give the three names. The eight possibilities are exactly the eight lines we started with.

This proof works on any ring, even a single office with its own button. It makes the check for a whole evening particularly short.

1. Start with any of the eight readings. Use whatever rule you’ve given the boy. Keep putting the answer at the front and dropping the oldest name.
2. After as many steps as there are offices, keep the history if you’re back at the same reading. Otherwise cross it out.

Every possible history has to pass this test. Every survivor gives one. Close its string of signatures with the long division. Each picture will actually tell the boy what he needs to know. So with the original rule and numbered offices, a multiple of eight has eight histories, one for each place to start. Any other number has none.

## On Wednesday

The Station wants a day off.

At the Steps, let a pair of zeros count as a match. The porter signs. The next office will have PNN. Go straight to the Arch.

Try the seven cards you’ve got left. They go round. **Every exact mark at the seven offices has changed. Every one of their pictures can be used again.**

Here’s how you can tell without going to the photographer. On the old round, coming into the Arch you’ve just had P at the Station, N at the Steps, N at the Dairy and N at the Pier. On the short round you’ve just had P at the Steps, N at the Dairy, N at the Pier and **P** at the Quay. So the fourth signature back has risen. All the later terms of the sum together are too small to undo it.

Both marks at the Arch go up by the same amount. From the Arch through the Mill, Bell, Quay, Pier and Dairy everybody signs just as before. Divide the increase by B at each step. There’s still a little of it left when you arrive at the Steps, **before the boy is asked which person to call**.

With Fold’s telegram I get these places. Count from one after the point. For the columns on the right take a fresh nearest-place photograph of each exact mark at each precision, starting at one place.

~~~text
             first different digit     first different rounded print
                 upper   lower                upper   lower
    Arch           39      38                   39      40
    Mill           52      50                   52      52
    Bell           64      64                   64      64
    Quay           76      77                   76      76
    Pier           89      89                   89      88
    Dairy         101     101                  100     101
    Steps         114     114                  113     113
~~~

At the Steps, on the upper line, the 114th digit changes from 3 to 9. That carries into the photograph with 113 places. At the Arch, on the lower line, the photographer has to wait two places *after* the first change.

The two arrangements are complete histories with different instructions. Give the boy only the owl’s picture. There’s nothing on it to tell him which arrangement you’ve made.

<details>
<summary>Three jobs after closing</summary>

In order from the Pier to the Quay in the first table, I get these sets of instructions. The letters here are the **answers at those readings**, even when we visit them in quite a different order.

~~~text
    NNNPNPPP      the original clock
    NNPPNPPP      Wednesday
    PNNPNPPP      one history with eight offices, P all the way
    NPNPNNPP      two rounds of four
    NPNPPNNP      the other round of eight
~~~

To count them all, choose N or P for each of the eight readings. For each choice, set out from each reading and stop at the first repeat. If the repeat is your starting point, keep that circuit once, starting with its smallest number. I get two choices with a circuit of eight, one with two fours. A second way of dropping one office is to change the Quay’s answer to N. Then you go straight to the Dairy.

</details>

[The Clockmaker’s Bill](the-clockmakers-bill.md) has the price and the checks.
