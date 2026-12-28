# Where Was CF?

[After You](after-you.md) · [The sorting office](who-goes-first.md) · [Take a reading](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/after-you.html)

Dear CF,

I’m afraid you can ask every single person who was standing between you and the man with the very large handkerchief on the evening of *WAIT*, except for two.

You can ask the clerk to lend you her best glass.

You might as well keep your hands in your pockets.

·

## The thirty-eighth hand

BDE has just let go of the button.

Of our two pictures of **AFTER YOU**, which one is this?

~~~text
    0.33711245175435
    0.22910901531843
~~~

<details>
<summary>BDE shows us the other hand too</summary>

The other evening, I mean.

~~~text
    0.33711245175446
    0.22910901531855
~~~

A difference of one part in 8,796,093,022,204 on each line, before rounding.

In the first, Nobody will sign. In the second, the porter will.

</details>

[![The last two hands. Both gloves are in sight and the porter has just reached the pearl.](../press/the-porter-first.jpg)](who-goes-first.md)

The words agree. All thirty-eight people so far are the same and in the same order. The difference in what comes back on the button has been halved thirty-nine times, counting DE. It’s still there.

If you know where somebody stood, **any** of those forty people can give you the whole telegram and tell you who signs. One look at either the glove or the button, just after they touch. DE can do it too.

## How

A glove comes away with a pair of readings. The button has the same pair the other way round. Use the glove’s order below.

Number the red people from 1 to 40. DE comes at 0. Let B(k) be the readings after contact number k multiplied by 8D, where D = 2⁴¹ − 1. Use [the clerk’s Z](who-goes-first.md#the-writing-comes-back) for the totals of all forty in order. Let z(k) be the pair on the red glove in eighths just **before** it presses.

~~~text
    B(0) = Z
    B(k) = (B(k−1) + D z(k)) / 2
    B(40) = 2Z
~~~

That last step back to DE halves it once more. So both columns are integers throughout. To see it directly,

~~~text
    2ᵏ B(k) = Z + D ( z(1) + 2 z(2) + … + 2ᵏ⁻¹ z(k) ).
~~~

Modulo 2ᵏ the bracket already gives Z and D gives −1. The right hand side is divisible by 2ᵏ.

Round the printed readings times 8D to the nearest integers. Even with fourteen-place rounding the error is below 0.088 of a unit. Multiply by 2ᵏ and take remainders on division by D. That gives Z modulo D. Each column of Z is odd because the first hand is ordinary. Each is below 3 × 2⁴⁰, hence below 2D. Keep the remainder if odd and add D if even. **That’s Z.**

Read [as usual](who-goes-first.md#how-to-read). Check that the hand, its place and the printed figures really do come back. If you’ve lost your place, try every one.

The office keeps fourteen places for everything so you can use the same forms. The instrument in this story is a very good one.

## Five ways of reading one glove

This is CF’s.

~~~text
     0.12505577670390
     0.25005790425467
~~~

In units of 1 / 17,592,186,044,408 the exact figures are **2,200,004,489,703** and **4,399,065,173,523**.

Here are all the answers. The right column gives the nine bytes in order in hexadecimal. On every one the porter signs.

~~~text
     CF    The first 26                The next 12     Telegram

     5     00001012122221112221113233  357463330000    4D 36 62 A5 1B 49 2E FA E7
     6     00000101212222111222111323  335746333000    FE F0 12 95 0D 63 6E 1E AB
     7     00000010121222211122211132  333574633300    62 26 C5 AB 62 05 E4 3C 55
     8     00000001012122221112221113  233357463330    DA B6 A0 FD 6C F3 07 70 14
     9     00000000101212222111222111  323335746333    57 41 49 54 00 00 00 00 00
~~~

The last one says **WAIT** with five empty boxes.

<details>
<summary>Who else could be in the queue?</summary>

Try the two possible signatures, worth 5 and 7 lots of 2³⁸ per column. After taking off the signature the first 38 totals must each be below 3 × 2³⁸. Their sum must fall in the strip [the clerk uses](who-goes-first.md#the-words-without-reading-the-name). Count the zeros in the first 26 sorts by pairing the low bits.

~~~python
D = 2**41 - 1
for k in range(41):
    pair = [(n << k) % D for n in [2200004489703, 4399065173523]]
    z = [a if a % 2 else a + D for a in pair]
    for tail in (5, 7):
        ab = [t - tail * 2**38 for t in z]
        if min(ab) < 0 or max(ab) >= 3 * 2**38:
            continue
        if not 9000 * 2**26 <= sum(ab) < 24006 * 2**26:
            continue
        a, b = [(t + 1) // 2 for t in ab]
        zeros = sum(((a | b) >> i) % 2 == 0 for i in range(26))
        print(k, tail, zeros)
~~~

The rows it gives are

~~~text
     place   last two   zeros
       5         7        5
       6         7        6
       7         7        7
       8         7        8
       9         7        9
      12         5       11
      20         5       13
~~~

There are only nine ordinary zeros available. That leaves the five at the top. For each, the directory gives the string in the table above. You can check them in **Read** by selecting *Glove*, *CF lost her place*, then *Read the glove*. Ask for *Check the numbering* under any one of them, or give the office those nine bytes and follow the queue yourself.

I tried them independently too, putting the writing on the original hands and doing all four dances with fractions. All five give those very same integers on CF. Elsewhere I checked the calculation back to Z at all 41 places on each of the 2,188 signed telegrams in [the clerk’s trial](who-goes-first.md#at-the-counter).

</details>

## Whom to ask

Lay out the sorts in these five queues. Here’s all the middle you need.

~~~text
    101212222111222111323335746333
~~~

Put eight zeros round it, four at each end. Add Nobody and the porter to the right. That gives the first evening in the table. Each time you move one zero from the right to the left you get the next evening.

A zero is a pair of **ones** in eighths. Sliding one round the ends changes each Z to

~~~text
    2Z + 1 − 8 × 2³⁸  =  2Z − D.
~~~

The doubled old ending was worth fourteen lots of 2³⁸, with one more lot from the displaced zero. The new ending is worth seven. That accounts for the eight taken away.

Now give the new first hand its turn. On both lines it leaves

~~~text
    (2Z − D + D) / 2  =  Z.
~~~

That’s just what DE left the last time. **The entire middle goes by with the same marks.** It’s one place later.

There is one zero in the middle. The person who supplies it changes. Each of the other twenty-nine places is taken by the same person all five times, because we always draw from the left of each pigeonhole. They could show you all twenty-nine pairs of exact readings, with names attached. They couldn’t tell you which of the five telegrams they’d sent.

Here are the eleven to ask instead.

~~~text
    D   F   FG   BEG   BE   B   BF   BCDEF   BCDE   Nobody   BDEG
~~~

I compared every pair of these five evenings, hand by hand. Any one of the eleven settles the whole thing. You can see for yourself in the [post office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/after-you.html). Or give a friend the last of the [four sheets](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/after-you.pdf).

·

CF looked round at the girl in the yellow hat.

“What did I say?”

“Wait.”

“Only I’ve been here some time.”

“I know,” said Nobody. “You said it to me.”

·

Little pip
