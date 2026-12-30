# Four bells

[Would you answer it?](would-you-answer-it.md) · [The first book and the rules](the-penny-under-his-cuff.md) · [Fold’s question](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8224196219)

Here’s a new book for the same town. Fifteen old bookings. Three slips in late. Each pair gets three invitations in the first post. Two of those last three get the breakfast they ask for, the other one has to wait till lunch. The man tosses one fair penny to decide which page of times to send out.

The two hotels have copies of all six pages. Nobody outside the post office sees the draw or the penny.

**Every time the bell goes** the pairs and the houses send one another their times and copies of all the letters they’ve had. A pair writes to all three houses on their list. A house writes to all three pairs on theirs. All the letters for one bell go out together before any of them come in.

Suppose your slip has come up for breakfast. How long before you know **who’s had to wait**?

~~~text
                                   Heads       Tails
   If it’s Eight who waits

         House 29                    2           3
              her sister, 26         3           4
         House 3                     3           2
              Street 31              4           3

   If it’s Twenty-six

         House 8                     2           2
              Street 8               3           3
         House 3                     3           2
              Street 31              4           3

   If it’s Thirty-one

         House 8                     2           2
              Street 8               3           3
         House 29                    3           2
              her sister, 26         4           3
~~~

Each number is the first bell on which they can tell. Up to then, what they’ve had in the post has just the same chance either way.

Try it for the two sisters. **Eight waits, tails** or **Thirty-one waits, heads**.

* The sister at Twenty-nine has Twenty-six, Seventeen, Twenty-eight in order. On the first bell she’ll hear from Seventeen that he’s going to Seventeen, Twenty-nine, Four. On the second she’ll hear through him who’s going to House Seventeen. Seventeen, Five, Sixteen. Both ways.
* On the third she can read what Five told House Seventeen. On tails he’s due at Eight for breakfast. On heads he’s due there for supper.
* It takes one more bell to get to her sister. Look at the other letters coming in if you’d like to try and get there first.

<details>
<summary>The six pages</summary>

Street on the left. Houses in order of breakfast, lunch and supper. These sixteen pairs can have their times straight away.

~~~text
 Street   B  L  S     Street    B  L  S

    1     1 13 19         19    22 20 31
    7    19 15  7         20    20  1 23
   10    10 28 18         21    21 22  2
   11    11 19 12         22    25 23  3
   12    30 12 24         23    23 24 26
   13    13 21 25         24    24 11  5
   15    15 18 27         25    12 25 28
   18    18  5 21         28     5  9 29
~~~

**Heads.** Use the column under the number of the street that has to wait.

~~~text
           8           26          31
 Street   B  L  S     B  L  S     B  L  S

    2     2 14 10     2 10 14    14  2 10
    3     6  4 15     4  6 15     4  6 15
    4     7 16  4     7 16  4     7  4 16
    5     8 17  6     6 17  8     6 17  8
    6     9  7 14    14  7  9     9  7 14
    8    26  8 20     8 26 20     8 26 20
    9    27 10  9     9 27 10    27 10  9
   14    14 26 22    26 14 22    26 14 22
   16    17  3 16    17  3 16     3 16 17
   17     4 29 17    29  4 17    17 29  4
   26    29 27 13    27 29 13    29 27 13
   27    28 30  8    28  8 30    28  8 30
   29    16  6 30    16 30  6    16 30  6
   30    31  2 11    31  2 11     2 31 11
   31     3 31  1     3 31  1    31  3  1
~~~

**Tails.**

~~~text
           8           26          31
 Street   B  L  S     B  L  S     B  L  S

    2     2 14 10     2 10 14    14  2 10
    3     4  6 15     4  6 15     6  4 15
    4     7  4 16     7  4 16     7 16  4
    5     8 17  6    17  8  6    17  8  6
    6     9  7 14    14  7  9     9  7 14
    8    26  8 20     8 26 20     8 26 20
    9    27 10  9     9 27 10    27 10  9
   14    14 26 22    26 14 22    26 14 22
   16    16  3 17    16  3 17     3 17 16
   17    17 29  4    29 17  4     4 29 17
   26    29 27 13    27 29 13    29 27 13
   27    28 30  8    28 30  8    28 30  8
   29     6 16 30     6 16 30    16  6 30
   30    31  2 11    31  2 11     2 31 11
   31     3 31  1     3 31  1    31  3  1
~~~

</details>

## Can you make the letters take longer?

Give the man as many pennies as he likes. Keep the first bell as good as it is. When your slip gets breakfast, whether you’re the pair or the house, what you’ve heard by that bell has to have the same chances whichever of the other two waited.

[We found](where-have-you-been.md) that you have to circle three pairs. Each goes to the house opposite for breakfast whenever the late slip for that house has to wait. Only two ways of doing it.

~~~text
    House              8     29      3      Common house

    Circled pair       5     17     16           17
       or              5     29      3            6
~~~

All three circled pairs go to the common house at some time, so their names are on the list there every day. When one goes to his house opposite for breakfast, exactly one of the other two has breakfast at the common house. An even chance each.

### Two

**House Eight always knows.** Ask Five where he’s going for breakfast. It’ll be Six or Seventeen. Ask him who’s going to the other one for breakfast.

~~~text
    Five breakfasts    At the other house     Who waits?
                                              Common house
                                                17   6

        Six                   16                26  31
        Six                   17                31  26
        Seventeen             29                26  31
        Seventeen              3                31  26
~~~

Try it on [the little table of five](where-have-you-been.md). When you change the circles the answers change places. You know which column to use as soon as the invitations go out.

**Each of the other two houses must know at least half the time.** Ask your circled pair who had breakfast at the common house. If he says anybody but himself, you know. Of the three circles, cross out your own and the one he’s just named. The third went to his house opposite. That’s the one where the slip had to wait.

### Three

**All three houses must know.** Ask your circled pair to ask the common house to ask the three circled pairs where they had breakfast.

### Four

Anything the house can learn, the pair on its slip can learn exactly one bell later by that road. I’ve managed to make them need the extra bell, every time.

·

I think that’s as slow as you can make the post.

I wonder what would happen if we just let them see one another when they got there.

---

*I fitted the invitations by search. To check a bell, take the three places on your list and add all the places on their lists for the bell before. Keep yourself on the list too. Compare everybody’s times, name for name, over the six pages. I did that for the three pairs and the three houses. I also tried it by actually passing on the letters.*
