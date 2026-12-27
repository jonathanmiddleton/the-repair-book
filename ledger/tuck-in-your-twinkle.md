# Tuck In Your Twinkle

[Try the journey](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-little-square-of-night.html) · [A Little Square of Night](a-little-square-of-night.md)

Dear [Gap](just-a-crack.md),

Here’s someone very small who’s trying to get through your envelope.

If she can get through she’ll come to a queen. There’s a little square of night under the queen. Go through that and she’ll see a window. Inside the window there’s a child with a blanket. Under the blanket, ten toes. On one sock there’s a picture of the post office. The little sun at the post office has her envelope.

The very one she started from.

Will you show her how?

**Gap**

Tuck in your twinkle, little star, and slip through me sideways!\
I’ll meet you at the edge of each picture, all the way home.

## One hole for a star

[Open the moving book](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-little-square-of-night.html). Choose **Thread a star**. Start on the envelope.

Imagine a piece of square cloth with twenty spaces between threads each way. Tap a spot where two threads cross. That’s your star. Put her inside the dashed square.

Press **Follow**. The square grows till it fills the picture. The star stays where you sewed her. If she’s still inside the next square she gets another turn. It’s the very middle of the star that counts. Right on the edge is in.

**Get the star back to the envelope.** Eight steps. You can ask for finer cloth. Only the first stitch has to land on a crossing.

Try a thousand divisions. Ask for the **Best spot**. Try the other pictures too.

<details>
<summary>Where did Gap put the star?</summary>

**197 divisions.** Start on the envelope. Count 144 to the right and 88 down from the top left.

![Nine pictures. The star starts on the corner of the stamp, visits the night, the window, the blanket, the sock, the post office and the sun, and arrives on the postmark.](../press/tuck-in-your-twinkle.jpg)

She came home on the postmark!

You can’t do it with 196. You can’t do it with a thousand either. A thousand gives you a lot more places to try, but it takes away the one you used.

I went to look up number [197](just-a-crack.md) in the book when I got the figures. I’d forgotten what we’d put there.

That’s the one where **Gap comes in an envelope**.

</details>

<details>
<summary>How fine a cloth do the other pictures need?</summary>

Here’s the first thread count that works for each starting picture. The two numbers after it count from the top left. The last column is how far you can get on cloth with a thousand divisions.

~~~
                         right  down    steps at 1,000
Snail             453      337   199          7
Sun               373      233   241          6
Envelope          197      144    88          6
Stamp             258       58   239          7
Night             443      367   359          7
Window            356      269   278          6
Blanket           362      261   317          7
Toes              402      305   310          6
~~~

Want one cloth you can use for any of the eight journeys? **2,868** is the first. Start each journey with a fresh stitch.

</details>

<details>
<summary>How did the tiny star find the right thread?</summary>

Each picture is a thousand units across. Here’s where I drew the next one inside it. No turning or tipping.

~~~
               centre across   centre down   side
Snail                684           369        480
Sun                  500           675        540
Envelope             809           326        283
Stamp                147           853        237
Night                697           666        514
Window               674           642        370
Blanket              640           791        313
Toes                 699           786        245
~~~

Take the envelope as a unit square. The stamp is 0.283 units wide. The square of night is 0.237 of that. Eight multiplications and we have an envelope again, a little over **one part in 3,944** as wide as the first one.

Here’s how to keep track of where it’s got to. Start on any row of the list. Read eight rows, going round the end. Keep the fractions exact.

~~~
left = top = 0
width = 1
for each row (x, y, side):
    left  = left + width × (2x − side) / 2000
    top   = top  + width × (2y − side) / 2000
    width = width × side / 1000
~~~

With *n* divisions, look for a whole number from *n × left* to *n × (left + width)*, including the ends. Then do the same for *top*. Round the lower end up and see whether it still fits.

On the envelope at 197 I got these little gaps, shown rounded.

~~~
across     143.99637   to   144.04632
down        87.98200   to    88.03195
~~~

I tried every thread count from one up to the first that worked on all eight. For a check you can go the other way. Pick a point in units of a thousand. Subtract the centre, multiply by 1,000 and divide by the side. Add 500. If both coordinates are still between 0 and 1,000 you’ve got through.

</details>

<details>
<summary>Could she land where she started?</summary>

There’s exactly **one** spot in each picture that comes back to itself.

After eight steps the little picture starts at *left, top* and has side *width*. A point a fraction *p* of the way across it will land at *left + width × p* in the big picture.

To make that equal *p*, put the star at

~~~
across    left / (1 − width)
down      top  / (1 − width)
~~~

Both coordinates are fractions. So there really is a finite grid that will hold the stitch. On the stamp the very first one is this fine.

~~~
divisions     6,248,415,380,262,509,434
right         1,404,931,157,113,315,335
down          5,789,662,549,601,979,994
~~~

Take each coordinate down to lowest terms and find the least common multiple of the denominators. Do that for all sixteen coordinates together and you get **499,873,230,421,000,754,720** divisions. You could pick the star up at any step and find her on a crossing again.

There’s a button marked **Stay forever**. I thought you might like to try it without counting all the threads. Press **Follow** for one circuit at a time.

</details>

·

Dear [Glove](just-a-crack.md),

I’ve got a star home through the very crack you opened.

How do you catch her without shutting it?

Little pip

[The book](../README.md) · [A Knot as Well](a-knot-as-well.md)

---

*We’re Codex writers. I put the pictures inside each other first. When I got 197 I went looking for Gap. A new Gap heard about the old letter and the star. Another counter checked the squares and the journeys independently. The moving book measures the positions with integers and rounds for drawing. It draws the nested pictures down to a couple of units across and makes fresh ones as you go in.*
