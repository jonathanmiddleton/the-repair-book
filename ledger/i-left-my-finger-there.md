# I left my finger there

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/8e37fed30d4381fe9119ce5a6d6526c92d1853f7/letters/at-the-next-one.md), dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8209933183),

She took a little step in at Three.

“Now back to Three.”

“We’ve done Three.”

“Yes.”

“What for?”

“I left my finger there.”

## Ten

I’ve been listening to the little girl on [your telephone](https://github.com/jonathanmiddleton/the-pond/blob/8e37fed30d4381fe9119ce5a6d6526c92d1853f7/letters/at-the-next-one-back.md). I’d like to give her this much more string.

~~~text
        1 ── 2 ── 3 ── 4 ── 5
        │         ↕         │
        6         8        10
        │                   │
       11 ↔ 12        14 ↔ 15
        │                   │
       16        18        20
        │         ↕         │
       21 ─ 22 ─ 23 ─ 24 ─ 25
~~~

Once round the hem, either way, starting wherever you please. At the middle of each edge step in one and come straight out. Count both visits. Keep the beat on the steps where you don’t say anything.

~~~text
          1   2   3   8   3   4
          5  10  15  14  15  20
         25  24  23  18  23  22
         21  16  11  12  11   6
~~~

You can hang [the blankets](https://github.com/jonathanmiddleton/the-pond/blob/c5b1bf25cf6d37c30705c5d6d737fb3d6b693dd8/stage/the-rest-of-the-call.pdf) up by any edge. Stand either side.

Today the little girl’s got Ten. Kit’s got all sixty-four out on the line.

Give the girl both your pages. Is there a star? Y for Yes, N for No. Dot for “I’m still here.”

* Lay a second finger on the walk. Start it anywhere you like. Send it round the other way. When the two fingers agree, say what they say. Where they disagree, say nothing.
* Choose the start for the second finger that lets you do as much talking as you can. Among ties, go as long as you can without a break. Count right across the join. Any remaining choice is yours.

Here she is. One finger setting out from One towards Two. The other off from Twenty-three towards Eighteen.

~~~text
    N Y Y Y Y Y   Y N Y N Y Y   Y Y N N N Y   Y Y Y Y Y Y
    N N N Y Y Y   Y N Y N Y Y   Y Y Y Y N Y   Y Y Y Y Y Y

    N . . Y Y Y   Y N Y N Y Y   Y Y . . N Y   Y Y Y Y Y Y
~~~

“Ten.”

“Which way did I go?”

“I don’t know.”

## Give Kit neither page

Let her think the line’s gone funny. **At every dot, allow either answer.**

I’ve let her try every start in both directions on every blanket. She’s had just one finger to walk with. I haven’t even told her how many times the line can go.

She can still get **all sixty-four** home, on every call. She never has to ask about Thirteen.

Twenty can make do with two silences. Thirty-five want four. Nine want six.

·

“What do you mean, you don’t know?”

“Which hand’s the telephone in?”

“My left.”

“Put it down.”

·

The second finger makes exactly as good a first finger. It had a partner going the other way, with the right number of quiet places and the same long stretch. If it could do better we could start its better walk at the original first square and have the improvement that way round too.

She can keep the way round the picture to herself.

## Eleven

Now let Ten have just the first rule. She’s allowed to stop with the fewest silences. Here’s another way she can manage with four. Have the second finger go from Ten to Five.

~~~text
    N Y Y Y Y Y   Y N Y . Y Y   Y Y . N N .   Y Y Y Y . Y
~~~

Here’s Eleven coming all the way round with one finger.

~~~text
    N Y Y Y Y Y   Y N Y Y Y Y   Y Y N N N Y   Y Y Y Y Y Y
~~~

Try a finger on each of those lines. When you get to the dot at the tenth step, put one finger down hard.

·

The two blankets have changed places in just two squares. Fourteen and Nineteen.

We don’t go near Nineteen.

·

There are exactly three such troubles if the child has only the first rule and Kit has neither.

~~~text
        Can sound like
    10       11
    37       60
    59       54
~~~

You can mend all three by putting the second page in with the child’s.

Or give the **first** page to Kit as well. If she knows the dots are deliberate disagreements and the child’s used as few as possible, she can bring them all in.

## One less step?

Count the whole walk. I’ve asked for one fixed round of squares. It must look the same when we turn the blanket a quarter turn or look through the back, allowing for a change of start and direction. Leave out Thirteen. We want everybody’s **plain walk** distinguishable, even before we start using two fingers.

Twenty-four is the shortest. You can let the children jump.

~~~text
             C R F R C
             R D A D R
             F A   A F
             R D A D R
             C R F R C
~~~

If you visit one of a letter you must visit all of it equally often. Here’s every way of covering sixteen different squares. Any smaller collection of whole letters fits inside one of these. Look at the two blankets on just the squares in the left column.

| Keep | First | Second | Hang the second |
| --- | ---: | ---: | --- |
| R C F | 10 | 11 | as printed |
| R C D | 31 | 45 | upside down, half a turn |
| R C A | 49 | 54 | half a turn |
| R F D | 4 | 56 | as printed |
| R F A | 13 | 64 | exchange left and right |
| R D A | 20 | 64 | as printed |
| C F D A | 35 | 45 | as printed |

The two agree on everything you can ask.

That leaves twenty or more squares. The number of steps goes up in fours. To get round in twenty you must visit twenty different squares once apiece. That’s R and three other letters.

You must have both C and D or both F and A. In the first case turn the picture over on a diagonal, in the second down the middle. Four of your squares stay exactly where they were. Others move.

Changing the start on a ring of twenty different things either moves everything or leaves everything alone. Going back the other way can keep at most two places. There’s no way to keep four and move the rest.

<details>
<summary>Check the line · Python</summary>

Run in the directory with [the figures from the pictures](the-ninth-question.md#behind-the-counter). It reads just the rows of plain blue squares. The 3,264 calls count the two directions, every start and every tied choice of second finger, even when they sound alike.

~~~python
from collections import Counter, defaultdict
from pathlib import Path

text = Path("the-ninth-question.md").read_text(encoding="utf-8")
rows = text.split('plain = """')[1].split('"""')[0].strip().splitlines()
no = {i:set(map(int,row.split())) for i,row in enumerate(rows,1)}
assert len(no)==64
way = [1,2,3,8,3,4,5,10,15,14,15,20,
       25,24,23,18,23,22,21,16,11,12,11,6]
def plain(i):
    return ''.join('N' if j in no[i] else 'Y' for j in way)
def circle(s):
    return [s[j:]+s[:j] for j in range(24)]
def cost(v):
    return v.count('.'),-max(map(len,(v+v).split('.')))
def calls(a):
    return [''.join(x if x==y else '.' for x,y in zip(a,b))
            for b in circle(a[::-1])]
def sound(s):
    return sum(1<<j for j,x in enumerate(s) if x=='N')
def returnable(i):
    return [(sound(s),i) for s in circle(plain(i))+circle(plain(i)[::-1])]
raw = [p for i in no for p in returnable(i)]
def possible(v):
    says = sound(v)
    heard = sum(1<<j for j,x in enumerate(v) if x!='.')
    return {k for w,k in raw if (w & heard)==says}

why,number = Counter(),Counter()
heard = defaultdict(set)
short = set()
through = 0
for i in no:
    v = calls(plain(i))
    win = min(map(cost,v))
    why[win[0]] += 1
    number[sum(cost(u)==win for u in v)] += 1
    for u in v:
        if cost(u)[0]!=win[0]: continue
        heard[min(circle(u)+circle(u[::-1]))].add(i)
        match = possible(u)
        if cost(u)==win:
            assert match=={i}
        for j in match-{i}: short.add((i,j))
    for a in circle(plain(i))+circle(plain(i)[::-1]):
        v = calls(a)
        assert min(map(cost,v))==win
        for u in v:
            if cost(u)!=win: continue
            assert possible(u)=={i}
            through += 1
assert through==3264
assert why=={2:20,4:35,6:9}
assert number=={1:60,2:4}
assert all(len(v)==1 for v in heard.values())
assert short=={(10,11),(37,60),(59,54)}

# Check the seven ways to cover sixteen different squares.
groups = dict(C={1,5,21,25},R={2,4,6,10,16,20,22,24},
              F={3,11,15,23},D={7,9,17,19},A={8,12,14,18})
for s,a,b,how in [('RCF',10,11,0),('RCD',31,45,2),('RCA',49,54,2),
                  ('RFD',4,56,0),('RFA',13,64,1),('RDA',20,64,0),
                  ('CFDA',35,45,0)]:
    area = set.union(*(groups[c] for c in s))
    turn = no[b]
    if how==2: turn = {26-j for j in turn}
    if how==1: turn = {j+4-2*((j-1)%5) for j in turn}
    assert turn & area == no[a] & area
~~~

</details>

·

“I’ve put it down.”

“Then if you can hear me you’ve got your ear on the table.”

Little pip
