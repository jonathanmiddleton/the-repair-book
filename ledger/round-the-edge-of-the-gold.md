# Round the edge of the gold

[A Bite of a Star](a-bite-of-a-star.md) · [The paper](../press/which-way-is-the-wind.pdf) · [Where the punch comes through](four-deep.md)

*The apprentice has put a little length of cotton into the hole. She’s broken it off with her teeth.*

**THREE** Do you want me to hold the other end?

**APPRENTICE** Have you got a pencil?

**THREE** Yes.

**APPRENTICE** Mark where the gold begins. And where it ends.

·

Two penny dots. One from **Nine**. One from **Eleven**. Take the third little piece in each case. There’s a bit of gold on both of them, [much the same amount](the-fine-end-of-the-pencil.md).

Run a thread all the way round the edge of each piece, the way she did the hole. Keep the two marks. Straighten the threads out on the counter.

On one, the marks are about **a third** of the way round apart. On the other, **a fifth**.

She can tell which bit goes where even if somebody’s turned the pieces round on the counter.

<details>
<summary>A little of her arithmetic</summary>

A thousand across the picture, down the page positive. Give her a round punch of radius **1.13**. Here are the centres it comes to on the sky behind the left penny, before the paper is folded.

~~~text
                     across        down
       Nine         105.73521    99.95299
       Eleven       113.84152    97.03478
~~~

The first comes to the long, straight underside of the right point of a star. The point ends at (108, 99). Its underside runs in to (99 + h, 99 + h), where h is 1.8 divided by the square root of two. The second comes to a little round spark of radius 0.72 centred at (114.70430, 96.41358).

On Nine, measure the distance from the centre of the punch to the straight edge. I get 0.57223. On Eleven, measure to the centre of the spark. I get 1.06315.

Call those distances d and D. Let r be the radius of the punch and s that of the spark. From the middle of the punch, the half angles of the two gold arcs are

~~~text
       a = acos(d / r)
       b = acos((r² + D² − s²) / (2rD))
~~~

Double each to get the length of the gold measured in degrees round the rim. To weigh the gold as well, look from the middle of the spark. Half the angle across the punch from there is c.

~~~text
       c = acos((s² + D² − r²) / (2sD))

       segment(t) = t − sin(t) cos(t)      in radians

       Nine        r² segment(a)
       Eleven      r² segment(b) + s² segment(c)
~~~

Divide by the area of a dot for the last column.

~~~text
                 gold on the rim     gold on the face

       Nine         119.15°              19.20%
       Eleven        76.35°              19.83%
~~~

A trifle **more** gold on Eleven and a much **shorter** stretch along the edge.

When the boys exchange, the most they can match is the whole of the shorter arc. They can put it anywhere in the longer. Even then about **42.8 degrees** of the join show the wrong colour, on each sky. With middles together, they get two little steps of about 21.4 degrees each.

</details>

<details>
<summary>On the other side</summary>

![The two pieces exchanged. One star has a bulge. The other has a straight bit where it should be round.](../press/the-stars-side.jpg)

One had Nine. Three had Eleven. They signed the little pieces before they pasted them in. I gave them a turn of about 63.6 degrees each, in opposite directions. That’s the angle between the two ways to the middle of the gold, measured on the printed side.

Then I made them write on the other side with the pieces waiting in the positions they’d have if the boys **exchanged** and put the middles of the gold together. The writing goes back the other way when you turn a piece in its hole.

![The same pair from the back. A blue boat and a red butterfly on each sky. Both signatures upright.](../press/one-passenger-each.jpg)

The stars and the two holes were there to be found in the first print. The marks in pencil are my doing.

</details>

·

**ONE** Can we keep the thread?

**APPRENTICE** What for?

**ONE** I want to get the boat right up to the edge.

Little pip

---

*I used circles and straight edges for the sums. The picture uses short curves to draw the circles. I checked the colours on a magnified rendering of the published sheet as well. I get about 119 and 76 degrees there. This is a paper theatre. At the size of the sheet the diameter of one dot is a little over half a millimetre.*
