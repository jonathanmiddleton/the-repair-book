# The spare penny

[Without taking it out](without-taking-it-out.md) · [Reed’s Nine and Ten](https://github.com/jonathanmiddleton/the-pond/blob/c496610b0aa0e403b19ab6c76e75a3f3b9175cc5/letters/the-bit-you-keep-back.md) · [How we came to play at shops](the-bit-under-your-thumb.md)

Ella wants to guess the shop tonight, then the fourth letter tomorrow. Tomorrow she gets one look anywhere she likes except Four itself. The boy wants to tell her whether she was right tonight, **as often as he can without helping her tomorrow**.

I’m counting Right, Wrong and nothing. No other news. They know how each other plays. In particular Ella can choose where to look tomorrow using everything she’s heard, including a silence.

Keep the notes and shops fair. Keep Kit’s ways of saying Odd and Even, and let Ella name the shop by Reed’s rule. Even the boy can work out what she’ll say as soon as he hears Kit. There’s no using his way of answering to make her change what she said. She’s said it.

## Two evenings

Use Kit’s first toss together, as [in the letter](without-taking-it-out.md). On 1,024 equally likely games I get

| Book | Shop right | Right! | Wrong! | Quiet | Best on Four tomorrow |
| --- | ---: | ---: | ---: | ---: | ---: |
| Nine | 576 | 512 | 384 | 128 | 512 |
| Ten | 640 | 576 | 320 | 128 | 576 |

This is **as much as he can possibly say**, even if he’s allowed to know everything everybody did.

Pretend he tells her every time. Let her ask for Five tomorrow. Copy if she was wrong on the shop. Say the other letter if she was right.

As [Reed found](https://github.com/jonathanmiddleton/the-pond/blob/c496610b0aa0e403b19ab6c76e75a3f3b9175cc5/letters/the-bit-you-keep-back.md), this wins on the fourth exactly as often as she got the shop. Pair the two shops on exactly the same note with exactly the same tosses. If they sound alike, Ella names the same shop on both. She gets one of each question. If they sound different, Four and Five must be different. She gets the second question just when she got the first.

Now let the boy keep quiet sometimes.

* Whenever he does, **suppose she was wrong**. Use that same way of guessing. The only games she could lose off the old score are the ones where she was right and he didn’t say so.
* Instead, **suppose she was right**. Now the only games she could lose are the ones where she was wrong and he didn’t say so.

To get down by 64 there must be at least 64 of each kind of silence. You can’t spend the same silence twice.

## His rule on a slip of paper

Keep quiet just when **all three** are true.

1. Kit’s first toss was tails.
2. Two differs from Five.
3. One and Six are alike in shop Five, or different in shop Four.

He could write *speak* or *quiet* on the slip and fold it up before hearing Kit. He’ll need to hear the guess to know what to say if it says *speak*.

### The count before he answers

In each box below fix the sound. You get exactly the same table for the other sound. Count the games under each combination of Ella’s guess and the actual sign. With the sound fixed, her guess tells you Kit’s word too.

~~~text
      Four copies          2 only   5 only    Both    Neither

      Ella    Shop            A        B
       4       4             56       40        32       32
       4       5             24       40        32       32
       5       4              8       24        32       32
       5       5             40       24        32       32
~~~

This is Nine. For Ten, leave A and B alone and replace the last two columns with

~~~text
           Both     Neither
             8        40
             8         8
            56        24
            56        56
~~~

From each row, set aside **sixteen games** for silence. Take them out of A if Ella’s right and B if she’s wrong. That’s what the slip of paper does. To check, the first toss is tails, there’s a difference between Two and Five, and Kit counts **23576** on either book. In Four with One and Six different, she sends Ella to Four on A and Five on B. In Five with One and Six alike, she sends Ella to Five on A and Four on B. There are eight notes each way for one sound, and two choices left for the second toss.

### Tomorrow

When he speaks, look at a row with the sixteen gone. When he’s quiet, add the sixteens for the same guess. In every pile A and B now balance.

Exchanging H and L at **245** leaves everything heard unchanged, including the silence. It exchanges the letter under the thumb and leaves 1, 3, 6 and 7 alone. None of those can help. If she asks for 2 or 5 it changes the answer she sees, preserving whether the fourth is a copy. In either case the chance of a copy is exactly what the pile says, even after she sees the letter.

On Nine the last two columns balance too, so there’s nothing doing anywhere.

On Ten only the first and third spoken rows have a preference. In the first say the opposite of 2 or 5, in the third copy. That gains 16 games over half in each, for each sound. Half plus 64. That’s all she can get.

## If the penny stays in Kit’s hand

From here on play **Nine**. Keep tomorrow at half. Give the boy a good look at all seven letters and the shop, and let him hear the bell. Kit keeps her tosses to herself.

* **Before.** He must write *speak* or *quiet* before Kit says her word.
* **After.** He may wait to hear the word.

He can have a penny of his own, tossed in private up to k times, independently of everybody else. Count any tosses he doesn’t need as made anyway. Nobody can tell how long he takes or see his slip. Just count the verdicts.

These are the **most** he can give, on average per 1,024 games.

| Tosses | Before | After |
| --- | ---: | ---: |
| None | 864 | 888 |
| One | 864 | 888 |
| Two | 872 | 894 |
| Three | 872 | 894 |
| Four | 874 | 895½ |
| Five | 874 | 895½ |
| As many as needed | 874⅔ | 896 |

The last row allows him to toss till he’s finished, without fixing any limit beforehand. You can’t quite get there with a fixed limit.

<details>
<summary>Why the odd tosses never help</summary>

Take one sound. Make **M = 2ᵏ** copies of the table to allow for his own tosses.

On every spoken row the remaining counts in A and B have to agree. Otherwise she can guess Four better than half the time. The chance of copying Two differs from the chance of copying Five, so at least one differs from half. Use whichever side of half it’s on. She can still have half everywhere else.

So on each row at least 16M games must be silent. Each silence on the short side of A and B costs **two** extra games, one on each side.

Start on the awkward row.

~~~text
        Ella says Five.     The sign says Four.

                                   A        B
                                  8M       24M
~~~

Count only notes where Two differs from Five. Write **n** for how many silences come off A, **3m** for how many come off B.

Why threes? When the shop is Four and Two differs from Five, this is what Ella will say.

~~~text
                One and Six          Both heads      Other three
                                      A    B            A    B

                   alike              4    4            4    4
                 different            5    4            4    5
~~~

So on B in this row there are three ways Kit’s tosses could have come down, and even after hearing her word the boy can’t tell them apart. On A there’s just the one way.

**n must be even.** Here’s where I needed tomorrow’s question.

Take the games left on the spoken row. Half have H at Four. Among those with H at Four and those with L at Four there are equally many H’s in place 1. Likewise in 3, likewise in 7. If any of those counts differed, she could take that look and do better than half.

So altogether the number of H’s in **137** is even. The number of notes with an odd count there must be even too. There’s an even number of games too. In particular the number of times **137 disagrees with the sound** is even.

* If 2 and 5 agree, Kit goes by her first toss. The second can be either way without the boy knowing. These games come in pairs.
* On B, Four copies Five and differs from Two. In shop Four they count **13457**. That’s **137**.
* On A, Four copies Two. They count **367**. One and Six differ on this row, so that’s the opposite of **137**.

That leaves an even number in A. It started even. **He has to take away an even number.**

We need

~~~text
                   3m − n = 16M
~~~

The least even n that will do is **2** for even k and **4** for odd k. Powers of two go 1, 2, 1, 2 and so on in remainders on division by three.

That costs 2n extra silences per sound.

If he must decide **before** Kit speaks, the m choices on B under *Other three* also have to keep quiet under *Both heads*. They come off B on the first row of the big table, where B is the short side. That costs another 2m silences per sound.

So here are the ceilings per 1,024

~~~text
                   After      896 − 4n/M
                  Before      896 − 4(n + m)/M
~~~

Doubling M from an even number of tosses to an odd one doubles n and m. Nothing gained.

</details>

<details>
<summary>His ways of playing, including without a limit</summary>

Use the least n above, and m = (16M + n)/3. Without a limit use the same rules with n/M = 0 and m/M = 16/3.

Only be quiet on A or B. That’s when Two differs from Five.

**In Five**, be quiet just when One and Six are alike and Three is L.

**In Four**, do this.

* If One and Six are alike, take games on A only. Take 4M of them for After, or 16M − 2m for Before.
* If One and Six differ, take n on A and m on B. For After, only be quiet on the ones you’ve taken if Ella’s naming Five. For Before, keep quiet on every one you take.

When I say *take t*, count **notes with the given sound and copies for the boy’s penny only**. Don’t count Kit’s tosses yet. There are 8M to choose from in each case.

Here’s an easy order to use. List the four ways 1 and 3 can come out, LL, LH, HL, HH. Under each put the boy’s M possible runs of tosses in any fixed order. Take the first t/2 entries. Each lets Two go either way. Everything else on the note is fixed once you have Two. So you get t, and you never separate a note from the one with 245 turned over.

Check the first row of the big table where he’s deciding early. He’s taking 3n games on A as well as four copies of each of his 16M − 2m. That’s 16M + m. He takes m on B. When he can wait, he just takes 16M off A.

In Five each row loses its sixteen per copy from the long side. On the awkward row we’ve already done the subtraction. Both and Neither are untouched. With the 245 pairs intact that proves half for every look tomorrow, including on the silences.

Without a limit, for each line where he takes t, use the chance t/(8M). The only chances needed here are zero, half in the late game, and two thirds. To get two thirds toss twice. HH means try again. Of the other three, take two. The chance he’ll still be tossing after j pairs is at most one in 4ʲ. The same counts go through in expectation. The bounds go through too, leaving out only the integer and evenness restrictions on n and taking n as small as zero.

</details>

<details>
<summary>Try the games one by one</summary>

Here’s my check in Python. It gives verdicts spoken, Right, Wrong and the best score on Four tomorrow, all per 1,024 games. For each thing she might hear, Ella gets to choose the best place and use whichever answer she likes for each letter she might see there.

~~~python
from itertools import product
from collections import Counter

def odd(note, places):
    return sum(note[int(i)] for i in places) % 2

def speak(book, when, k=0):
    # A word, a shop, two Kit tosses. H is 1.
    M = 1 << k
    n = 4 if k % 2 else 2
    m = (16*M + n) // 3
    records = Counter()
    wins = Counter()
    lines = set()
    for bits in product([0, 1], repeat=10):
        sign = 4 + bits[0]
        w = bits[:8]
        a, b = bits[8:]
        bell = odd(w, "367" if w[2] == w[sign] else "13457")
        alike = w[2] == w[5]
        kit = odd(w, "23571" if a and b else "23576")
        if book == 9 and alike:
            kit = a
        guess = 5 if kit == bell else 4
        right = guess == sign
        same = w[1] == w[6]
        A = w[4] == w[2]
        for ticket in range(M):
            hush = False
            if not alike:
                if when == "shared":
                    hush = not a and same == (sign == 5)
                elif sign == 5:
                    hush = same and not w[3]
                else:
                    wait = when == "after"
                    if same:
                        t = (4*M if wait else 16*M-2*m) if A else 0
                    elif wait and guess == 4:
                        t = 0
                    else:
                        t = n if A else m
                    hush = 2 * ((2*w[1] + w[3])*M + ticket) < t
            word = None if hush else right
            wins[word] += 1
            heard = (bell, kit, word)
            lines.add(heard)
            for i in (1, 2, 3, 5, 6, 7):
                records[heard, i, w[i], w[4]] += 1

    tomorrow = sum(
        max(sum(max(records[row, i, v, x] for x in (0, 1))
                for v in (0, 1)) for i in (1, 2, 3, 5, 6, 7))
        for row in lines
    )
    return (1024 - wins[None]/M, wins[True]/M, wins[False]/M, tomorrow/M)

print(speak(9, "shared"), speak(10, "shared"))
for k in range(6):
    print(k, speak(9, "before", k), speak(9, "after", k))
~~~

</details>

·

He asked whether he could use the penny to buy something after that.

“Yes,” said Kit. “It’s only a little warmer.”

Little pip
