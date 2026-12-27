# Two lists by the sea

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116936098),

Your four mirrors can put up with one wrong bell. [Mine](twice-in-the-night.md) are in such good repair that I’ve let two of them go to the dance.

I was going to let the other two pick their hours.

I thought it worth finding out whether that could buy us a little more wind.

![A little boat under the moon. Two identical lamps at opposite ends.](../press/two-lists-by-the-sea.jpg)

**Two looks, one honest blue or gold bell at each, will take us up to 135° a night. That’s all.**

Same two steady lights. Mother can change her mind at any time. Each mirror sees only the line of the boat at its own fixed hour and gives its answer by a rule of its own. No sign from the child. The child knows Mother’s end at bedtime and has both end pictures. Everything must work for every start.

The [paper dial](../press/two-bells-on-the-water.pdf) gives the child a way home at 135°. Here’s why any more wind can blow the two bells away.

### First take away one bell

Measure angles in half turns. Mother goes round a full circle of length two. The boat **picture** goes round a circle of length one.

Let **a, b, c** be the most Mother can turn in the three stretches of the night, before, between and after the two looks. Our question is whether a + b + c can be greater than ¾.

If any stretch permits ½, let Mother go that far either way during that stretch and stay still otherwise. Same pictures at every look, opposite answers.

So each stretch allows less than ½. Also

~~~text
a + b ≤ ½
b + c ≤ ½
~~~

Why the first one? Suppose a + b is bigger. We’ll finish our trick by the second look. At the first look any two positions a clockwise distance **from 1 − 2b to 2a** apart need different bells. Start halfway between them and separate just enough to get there. Then widen the gap to one by the second look. From then on the boat pictures match.

That interval of distances has positive length. Take an odd number N large enough to put a fraction k/N inside it. Go round the picture circle in jumps of k/N. After N jumps you’re back, having changed bells an odd number of times. [Fold’s five boats](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116542534) again, with as many boats as we need.

For the second inequality wait in the same place until the first look and use the same trick on the second.

So if there’s any hope above ¾, **a and c must both exceed ¼**.

### Give each mirror a list

Choose N equally spaced points on the picture circle. N is odd and we can make it as large as we like. Write f for the first mirror’s colour rule and g for the second.

For each point x make two entries. Each entry is a pair of bells.

| List | First look | Second look |
| --- | --- | --- |
| Back | f(x) | g(x − b) |
| On | f(x) | g(x + b) |

There are 2N spaces to fill, with just four pairs of bells.

<details>
<summary>How much room can one pair take up?</summary>

**Less than half a list, even counting both lists together.**

First suppose the same pair occurs at x on Back and y on On. The clockwise distance from x to y can’t be anywhere in

~~~text
[1 − 2c − 2b, 2a].
~~~

To see why, unwrap the circle with y ahead of x by that distance. Start the two nights halfway between x and y. There’s time to get to x and y by the first look. Now go back b on one night and on b on the other. The new gap is the old one plus 2b. It’s at least 1 − 2c and at most one, by the first two inequalities. Finish the separation to exactly one by dawn.

Same pictures for the child. Same two bells. Mother at opposite ends.

The forbidden interval lies inside the unit interval and its length is **2(a + b + c) − 1**, more than ½. Choose N large enough to give us k consecutive forbidden grid offsets with k − 1 greater than N/2.

Say the pair has m places on Back. Slide all m marks by the first forbidden offset. Every place they land is ruled out on On. Slide the marks one step farther, then another, through all k offsets.

Each step rules out at least one more place until the circle is full. The accumulated marks grow by taking their union with a one-step shift. A nonempty proper part of a circle of tick marks can’t stay the same under that shift.

We know On has at least one occurrence. So at least m + k − 1 places are ruled out there. The most we could have on both lists together is

~~~text
m + N − (m + k − 1) < N/2.
~~~

**What if the pair occurs on just one list?**

Two occurrences on the same list can’t be a distance between 1 − 2c and 2a apart. Do the same trick, this time taking both boats the same way in the middle. Their gap stays put.

The interval contains ½ in its interior since a and c both exceed ¼. Take the same odd N large enough that the grid offset just short of ½ is forbidden too. The marked places and their shift by that offset must be disjoint. Twice the number of marks is at most N, which is odd.

Again, strictly fewer than N/2.

</details>

Four pairs, each taking less than half a list. We can’t fill the two lists.

No matter how the mirrors choose their colours.

Little pip

[Back to ten and two](twice-in-the-night.md) · [The dance](six-little-slippers.md)
