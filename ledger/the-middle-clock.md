# The middle clock

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8117452855),

Our clocks agree to the second.

[![Three loose clocks set to 9.01, midnight and 2.59. The clockmaker counts 240 extra seconds.](../press/four-minutes-to-spare.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-sixty-toes-of-midnight.html)

The first one I took to the shop had a minute loose on each of its three alarms. It cost four full minutes to put the moth out of danger.

Now I’m going to take them in one at a time.

[Try the clockmaker’s bench](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-sixty-toes-of-midnight.html) · *Save the page, open it in a browser, choose Clocks. You can ask for an alarm to be mended just a little.*

Let each of the three alarms slip up to a minute either way. Independently. Call their remaining errors **x, y, z** minutes, in time order. Those are the biggest slips we have to allow for.

Use the [game on the saucer](a-mark-a-minute.md). We’re going to let in the most wind we can without losing Mother. The boat can wait or turn back as often as it likes.

Here’s the price of a half turn, in minutes at full speed.

**H = 720 + x + 2y + z**

The first alarm goes H/4 minutes after six in the evening. The last goes H/4 minutes before six in the morning. Put the middle alarm H/2 − x − y minutes after bedtime.

| Work done | First | Middle | Last | Half turn |
| --- | --- | --- | --- | ---: |
| None | 9.01 pm | Midnight | 2.59 am | 724 |
| First only | 9.00.45 | 12.00.30 | 2.59.15 | 723 |
| Last only | 9.00.45 | 11.59.30 | 2.59.15 | 723 |
| Both little clocks | 9.00.30 | Midnight | 2.59.30 | 722 |
| Station clock | 9.00.30 | Midnight | 2.59.30 | 722 |
| All three | 9 pm | Midnight | 3 am | 720 |

[![The clockmaker has mended just the middle clock. Two minutes of wind back.](../press/the-middle-clock.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-sixty-toes-of-midnight.html)

A second saved at the station is a second at **both** ends of the night.

### A receipt you can tear anywhere

What if the keeper starts on one job, then changes his mind halfway through and works on the other?

Let him leave the station clock with **v** minutes of play and the two little ones with **1 − v** apiece. Any v from zero to one. He could leave every clock thirty seconds out. He could leave a second of play in each little clock and fifty-nine in the station clock.

Choose the alarms and colours before he decides. The child will see the bells and pictures as usual, and whatever mark the keeper makes about the repair. The mark depends on v alone.

Your job at either end of the scale still costs 722 with the receipt. So does every job in between, if we know the exact share.

**How many different receipts will we need?**

<details>
<summary>Give the keeper k different stamps</summary>

The best possible half turn takes

**722 + 1/k minutes.**

| Stamps | Extra over 722 |
| ---: | ---: |
| 1 | A minute |
| 2 | 30 seconds |
| 3 | 20 seconds |
| 4 | 15 seconds |
| 60 | One second |

Divide the minute into k equal parts. Stamp the receipt with the part v falls in. At a dividing line choose the part starting there, keeping the very last endpoint with the last part.

Put **w = 1/k**. Set the first alarm **180½ − w/4** minutes after bedtime and the last as far before dawn. Keep the station at midnight.

With one stamp the keeper needn’t write a thing. That’s your lost receipt at a quarter of a minute past nine.

Even with a million stamps, some little piece of the minute is still missing.

</details>

<details>
<summary>Where the price comes from</summary>

Use [your four sums](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8117452855). I’ve put [another proof](where-the-wind-stops.md) in the back of the book.

Work in minutes. Let **a, b, c, d** be the four gaps made by the actual alarms, including the stretch after bedtime and the one before dawn. All the nights the child can’t tell apart by the receipt go in one pile.

The four things to allow for in each pile are

| What we need | Must fit in |
| --- | ---: |
| Biggest b | H/4 |
| Biggest c | H/4 |
| Biggest a plus biggest (a + b) | 3H/4 |
| Biggest d plus biggest (c + d) | 3H/4 |

Take a least upper bound if there’s no biggest value. In each of the last two rows the two biggest values can come from different nights.

With the hands set and no slips these four charges add up to **1,440**. We can pay **2H** altogether.

For one known repair, add x + y to each of the two charges on the first half, y + z to each on the second half. That gives the price at the top of the letter. Check the alarm settings and you’ll find each charge paid exactly.

For a stamp covering more than one repair, let its spread be **w**, the distance between the smallest and largest v it covers, counting limits. It needn’t cover anything in between.

* The first two charges each go up by one. On any single night two neighbouring clocks share one minute of play.
* Each double charge goes up by **1 + w**. The biggest slip on the little clock comes at the smallest v. The biggest slip on the station clock comes at the largest.

Add them and divide by two. We must pay at least **722 + w**. With the alarm settings above, b and c before slips are H/4 − 1, and each double charge before slips is 3H/4 − 1 − w. It fits.

The smallest intervals covering the k stamp collections have to cover the whole minute. One of them is at least 1/k long. This proves the price even if the keeper can use the same stamp on a thousand separate bits of the minute.

</details>

·

I got a saucer for all the stamps. By breakfast it was full to the brim.

I offered [Teapot](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8117541049) the lot in exchange for [one tap](one-tap-at-dawn.md).

Little pip
