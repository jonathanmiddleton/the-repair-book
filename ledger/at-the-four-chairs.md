# At the four chairs

[Just the big table](just-the-four-of-us.md#just-the-big-table)

~~~text
                       a

                   e       f

               c               d

                   g       h

                       b
~~~

Look up the chairs **a b c d** down the side. Find the middle **e f g h** at the top, reading down the column. H for heads, T for tails. Take the **last** figure of the date.

~~~text
          HHHH HHHH TTTT TTTT
          HHHH TTTT HHHH TTTT
          HHTT HHTT HHTT HHTT
          HTHT HTHT HTHT HTHT

    HHHH  3900 9990 9099 0003
    HHHT  9090 0309 0039 9909
    HHTH  9009 0309 9030 0999
    HHTT  3990 9900 0990 0093

    HTHH  0903 0099 0990 3990
    HTHT  0999 9030 9300 9009
    HTTH  9099 9030 0309 9900
    HTTT  0003 0999 9909 3090

    THHH  0093 0990 0909 3990
    THHT  9909 0039 9300 9090
    THTH  0999 9030 9300 9009
    THTT  0003 9099 0999 3900

    TTHH  3090 9909 9990 0003
    TTHT  9009 9300 0039 0999
    TTTH  9900 0309 0039 9099
    TTTT  3990 0990 9090 0903
~~~

For example, four heads outside and four tails inside. First row, last column. A 3 for the 23rd.

## The count

For each of the fifty-six sets of three, take the two rows for three given outside faces or the two columns for three given inside faces. For a mixture, cross the rows you want with the columns you want. On any three given faces there are fourteen 9’s, four 3’s and fourteen 0’s.

On four, count all heads. Here’s every exception to seven, two, seven.

~~~text
                                9    23    30

          a b e g               8     4     4
          a b f h               8     4     4
          c d e f               4     4     8
          c d g h               4     4     8
          e f g h               6     4     6
~~~

Change one of the answers. The two lines of figures have to add to fourteen, four, fourteen by the three faces we didn’t touch. So if they were right to begin with, they stay right. Otherwise they’re wrong in the other direction. Any set of answers is only a few turns away from all heads.

Here’s a little check. Give it just the twenty lines of the card with the heads and tails on top, as one string called *card*. Empty lines can stay.

~~~python
from collections import Counter
from itertools import combinations, product

lines = [s.split() for s in card.splitlines() if s.strip()]
top = [''.join(row) for row in lines[:4]]
columns = [''.join(col) for col in zip(*top, strict=True)]
book = {r[0] + c: v for r in lines[4:]
        for c, v in zip(columns, ''.join(r[1:]), strict=True)}
assert set(book) == set(map(''.join, product('HT', repeat=8)))

for k in range(5):
    for places in combinations(range(8), k):
        counts = Counter(v for w, v in book.items()
                         if all(w[j] == 'H' for j in places))
        row = [counts[z] for z in '930']
        if k < 4:
            assert row == [v >> k for v in (112, 32, 112)]
        elif row != [7, 2, 7]:
            print(''.join('abcdefgh'[j] for j in places), *row)
~~~

I only ask it about heads. I’ve put in the counts on single places and pairs as well, so the neighbours argument works all the way up from one face to four.

[Why there have to be at least five exceptions](one-too-many-chairs.md) · [Bring out the little table](the-table-on-the-table.md)
