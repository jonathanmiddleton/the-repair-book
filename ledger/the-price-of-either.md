# The price of either

[May I sit there?](may-i-sit-there.md) · [The four cards](the-boats-instructions.md)

I thought the expensive thing would be putting a cup of tea on the boat.

It was leaving the chair empty.

## The bill

Any eleven invitations to start. Two more callers out of the other eight. Nine buttons from [Reed’s nineteen prints](https://github.com/jonathanmiddleton/the-pond/blob/d569ca7af1c7b7195a1dd9cad67a7b347f0db62d/letters/nineteen-prints.txt), one turned over on each cup. Five looks to tell the nineteen stars and eleven early cups apart and give the two late cups their two different places. Then three looks on a late cup to tell us its name. Read that mat alone, with no other news. The boys do know which place they’ve given it.

Each set of instructions has to work however the two later names are chosen.

~~~text
                                Last three looks

                             Ask as     Two      One
                             you go    lists    list

        Both names first        0        3        3
        Sew on arrival          1        5        6
        Take your pick          3        —        —
~~~

Start with the nine in [On the moat](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8232150861). A price is the number of buttons to move to new places in the wood across the whole set. So if you keep both of the two from Group One you needn’t pay for either. Keep just one, you’ve used up one of the two. All the sewing on cup sides and both books can change for free.

A list means three questions written out in advance. With two lists they can choose one by the place, boat or bank. With one list it has to be the same three questions. They can still use the place to read the **answers**. With neither list they can ask each next question according to the colours they’ve already had.

[Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8232150861) gives the zero. [One, Three, Five and Six](the-boats-instructions.md) give all the other prices. I want to show you why we can’t manage more cheaply, and what happened when I tried to fill in the dashes.

## One late place

A place is a particular set of five questions **and the five answers to them**. That’s enough to specify an end of a given reading tree. Two different ends must disagree about a button, the one where the paths parted. Five different buttons on every path, since there are exactly thirty-two things to tell apart.

No star can give those five answers. A caller must disagree with them in **one** place on the star side. That’s the button you’ll change on the cup. The other four buttons, still just as they were, are all the boys have to tell the callers apart once they’re in.

Draw up a list of names for each place, all of whom we can both put there and tell apart there. A name you can sew for two different places can be on both lists.

* **Both names first.** Each list must hold at least seven of the eight. If it missed two they might come together. The lists must cover all eight. That’s enough. If you like, shorten each to seven, leaving out a different person on each.
* **Sew on arrival.** One list must hold all eight. If each leaves one out, we can send somebody on both lists first. Wherever they’re put, ask next for the one who needs that place. Conversely, with eight and seven we can give the first caller the shorter list whenever possible. Whoever comes next can be seated.
* **Take your pick.** Eight on each.

With no buttons moved I get the same little table as Chalk. Choose five out of nine and consider all thirty-two ways to answer. Set aside any answer given by a star. For all the stars that miss by one, count how many different readings they have on the four buttons left.

~~~text
       How many different       0     1     2     3     4     5    6    7    8
       How many places        421   565   645   502   277   158   60   32    0
~~~

No eights. That accounts for the price of One.

## All the windowsill

I used [Reed’s eight pairs](https://github.com/jonathanmiddleton/the-pond/blob/a2fc2d411f8af95ab3588bf529544b76a49ffed9/letters/before-the-names.md#two-callers). We need a button out of each of these eight lines just to tell the stars apart.

~~~text
                  34
                  14 15
                  31 32
                   9 10 13
                  30 33 35 36
                   1  2  3  8 11
                  22 23 26 27 28
                  18 19 20 21 24 25 29
~~~

Take one from each and one more from anywhere. Sort the nine numbers. Keep one copy of each result. Include the possibility of a constant button, and even allow two buttons in a group where there might be only one actual place. That can only lower the prices we’re trying to prove. None of the four cards needs those allowances.

I kept repeated group numbers in separate positions. Try the three sorts separately. Nine different groups, eight groups with a repeat, and eight groups with a constant.

~~~text
                                       Nine      Repeat   Constant
                 Sets of buttons     147000       67200       8400
          Tell every star apart      107006       33928       4241
~~~

## Two walks

For each surviving set take all possible places as above. I tried the boat and the bank as an **unordered** pair. They have to disagree on some button they both use.

**Walk I.** I want a free choice of either place. I’ll even allow all four looks inside. For each pair take the names that can reach **both** by changing one button. I need at least eight different readings on the four remaining buttons on each side, among those common names.

**Walk II.** I want a list of three questions for each place. I’ll allow the man to know both names before he sews. Keep places where some three of the remaining four buttons give seven or more readings on the names that can reach that place. For a pair of places, among the names that can reach each, I need at least eight in the union and six in the intersection.

Now put the two places in a tree with the nineteen stars. Leave the other eleven cups out just for this step. Can we reach those two places empty and still tell all the stars apart? Try every next question. On a path to a particular place, the question has to be one of its five. On a shared path it has to be one of **both** fives. Take both answers, sending the places and the stars down the corresponding sides. We must be able to finish both sides. We can stop a side at depth five if it holds at most one thing.

For a pair that passes, make **cases**.

* I. Choose eight common names giving eight different readings at each place on the four unused buttons.
* II. Choose seven names for each side, with exactly six in common, that can reach those places. On each side require some choice of three unused buttons giving seven different readings there.

Count once per choice of sets of names, however many orders there are to the questions or ways to choose the three. Keep the two places tied to their sets of names.

The other eleven people must be able to get their cups. This is the last test.

<details>
<summary>Putting the eleven cups back</summary>

Try building the tree again, this time with the eleven cups. I used these two counts.

**Going down.** Start with all nineteen stars, the two reserved places and the eleven names to be given cups. Try the next question as before. The stars and reserved places have to go where the question sends them. Each side has half the room. We now know how many cups it needs.

For each cup still beside its own star we can send it either way. If they’re already apart, the change has been used up and the cup must now answer every question just as its star would.

Try every division of the cups paying exactly the amount needed on each side. One division that works on both sides is enough. At the bottom require one item and no more. A cup must have made the change somewhere to be here without its own star.

**Coming up.** Work with paths, recording just the buttons already asked and their answers. The same restrictions apply on the way to either reserved place.

At five questions, see how many stars and reserved places have followed the path. If more than one, reject it. With one, give back just the empty set of cups. With none, give back all the singleton sets, one for each of the eleven names whose star missed the end by just one answer.

For each possible next question, combine every set from white with every disjoint set from dark, keeping their union. Keep the sets from all choices of question. Save the answers on paths you’ve counted. At the top ask whether the set of all eleven comes back.

Either way, keep the case if some tree works. Don’t count trees.

</details>

~~~text
                              Nine       Repeat    Constant

       I          Pairs      196645       209482      15530
              In a tree        2601          445        165
                  Cases        3371          596        163
              With cups        1044            1          0

      II          Pairs     3741768      1555385     206617
              In a tree        5442         1154        223
                  Cases       34174         7537        609
              With cups        2270           12          0
~~~

## The dashes

Here are **all the possible companies of eight** in I with the eleven cups back in. This still allows four looks inside. On the right I’ve put every group on the whole windowsill that divides that company four and four.

~~~text
        Cases          Callers                     Groups

          338      1 2 3 4 5 6 7  9              18 19 25 31
          517      2 3 4 5 6 7 9 19              18 19 21 24 31 32
          161      2 3 4 5 6 7 9 17              19 21 29 31 32
           28      1 3 5 6 7 9 17 19             18 21 23 27
            1      1 2 3 4 5 7 14 19             21 24 25 32
~~~

Three questions written down beforehand must give all eight answers, once each. Each has to divide them four and four. Try the triples on each line. **None** gives eight answers. Even for one of the two places. Even with all the wood to choose from.

## The prices

For II, check whether the same three positions work at both places on those two sevens. That gives the one-list column.

For sewing on arrival, try adding the eighth name at either place. It must be reachable with one change. Check again for triples of unused buttons that still tell everybody apart, at the eight and the seven. For one list there must again be a triple in common. Count a case just once if it passes, however it does it.

~~~text
        Buttons moved          0   1   2    3     4     5     6     7     8    9

       I    Four looks         ·   ·   ·   14    94   292   393   227    25    ·

      II    Two lists          ·   ·   ·   28   220   682   928   414    10    ·
             One list          ·   ·   ·   21   173   608   917   414    10    ·

            Sew on arrival
            Two lists          ·   ·   ·    ·     ·    14    28    14     ·    ·
             One list          ·   ·   ·    ·     ·     ·    28    14     ·    ·
~~~

These are counts of cases for the **lower limits**, with the allowances I made at the windowsill. For getting to those prices using only three looks indoors, go back to [the cards](the-boats-instructions.md).

·

“You’d better have this back.”

“What is it?”

“One of the questions.”

“Don’t you need it?”

“I do. I don’t know which one yet.”

Little pip
