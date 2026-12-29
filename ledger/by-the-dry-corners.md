# By the Dry Corners

[The letter](the-other-one-of-us.md) · [The six invitations](six-invitations.md) · [Hold the prints face down](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-other-one-of-us.html) · [The paper book](../press/the-other-one-of-us.pdf)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8183282351),

I owe you the use of a thumb.

·

On each of the photographer’s prints the number of the dance is on the back.

He can see the front. You can’t.

He can tell you just one thing.

“I could do with a hand.”

·

## When he needs a hand

Take [any of our eight cards](the-same-fifteen.md#at-the-camera). The price and the two letters are public. When there’s an accident **and at least two evenings left**, the photographer hands you the prints face down. You must tell him which invitation to use.

In the following table, one of the two people in the last column joins the two in the middle. The photographer gets the total from the three of them. Nobody tells him which of the two went in. He has to know all the writers without being able to work that out.

| What comes back | Ask | Plus either |
| --- | --- | --- |
| III and IV alone | F and DFG | CDFG or BG |
| Anything else, except the next four lines | F and DFG | FG or BDFG |
| II without III · NN | F and FG | CFG or BDFG |
| II without III · NF | F and CDFG | FG or DFG |
| II without III · FN | F and BDFG | FG or CFG |
| II without III · FF | F and BG | DFG or BDFG |

Yes, that includes the empty envelope. It takes the second line.

**F can stay behind the screen the whole time.** Look at the other regular on the last four lines. F goes down the opposite row, one couple at a time.

Now take the [three photographs in the story](six-invitations.md#with-just-one-button). With your thumb over the writing you send in F, DFG and either FG or BDFG. On 0303 the saucer comes out **empty**. The photographer writes down exactly the same four names.

He had to look at the writing to know he could offer the place to **either** CDFG or BG. Change just the last print from 44 to 43. Now it’s 0302 or 2120. CDFG wrote both times and BG neither.

## How many labels?

For fifteen clicks you can leave a thumb over IV too. Use the first line whenever there’s III without II.

For sixteen, at some point you’ll need each of the three labels. At either price you certainly need II and III. We’re asking here which labels you can agree to do without for the whole dance.

* Without II you can’t tell III and IV from all three.
* Without III you can’t tell II and IV from all three.
* At sixteen, without IV you can’t tell III alone from III and IV.

In each comparison **no invitation at all** does both jobs, even with all 420 to choose from. Try the check at the bottom.

## Who else could stay?

FG could. Use the very same rule for the backs, looking at all the labels this time. Change the invitations in order to these.

| Line | Ask | Plus either |
| --- | --- | --- |
| 1 | FG and BDFG | CFG or BDG |
| 2 | FG and BDFG | F or DFG |
| NN | FG and F | CDFG or DFG |
| NF | FG and DFG | F or CDFG |
| FN | FG and CFG | F or BDFG |
| FF | FG and BDG | DFG or BDFG |

**There isn’t a third person who can stay** if you have six invitations for the four lists and you’re working from the backs. It’s true even for a single price.

Here’s a short way to do the count.

1. The [four special envelopes](six-invitations.md#one-more-envelope-on-each-list) with II showing 11 and IV showing 44 take four different invitations. Each lets two people from opposite rows take turns.
2. To take everything showing III and IV alone there are four invitations. To take everything showing all three there are another four. The two sets are disjoint. The people taking turns are from the same row. So we’ve used all six places.
3. Look at NN. None of those eight possibilities works for II alone. Neither does any possibility for II and IV on NF, FN or FF. So **on NN** the invitation for II and IV has to do for II alone as well.

| What to check | Possible pairs of regulars |
| --- | --- |
| NN · II and IV, also II alone | F and FG, CFG and BDFG, CDFG and DFG |
| FF · II and IV | F and BG, FG and BDG |

Only F and FG are on both lines.

## If he asks even when he knows

Don’t promise him this with the prints face down.

All these accidents give three prints, on every card. On each, the photographer needs no help. Give him the choice anyway.

| Evening | II | III | IV | F | FG | CFG | CDFG | DFG | BDFG | BDG | BG |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0131 | 12 | 13 | 37 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 |
| 0232 | 21 | 31 | 73 | 0 | 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1023 | 10 | 11 | 42 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 1 |

Read down. There are the eight different things you can do with three yeses and noes. No two guests agree all three times.

So the photographer has to turn a print over for you, or make the choice himself.

## A check

Start with [the code in Six Invitations](six-invitations.md#check-the-invitations). The first loop checks the two hands above. The sets test the comparisons and count the possible regulars.

~~~python
# Continue the code from Six Invitations.
other = [(1, 5, 2, 6), (1, 5, 0, 4), (0, 1, 3, 4),
         (1, 4, 0, 3), (1, 2, 0, 5), (1, 6, 4, 5)]
alone = ["0131", "0232", "1023"]
assert len(set(zip(*(votes[w] for w in alone)))) == 8

backs = {}
for card, j in third.items():
    for n in (15, 16):
        allowed = defaultdict(lambda: set(all_offers))
        groups = accidents(n, card)
        for box, g in groups.items():
            if len(g) == 1:
                continue
            labels = "".join(str(i) for i, x, y in box)
            k = j if labels in ("2", "24") else 0 if labels == "34" else 1
            keep = {o for o in all_offers if good(g, o)}
            allowed[labels] &= keep
            assert offers[k] in keep and other[k] in keep
            if n == 15 and labels == "3":
                assert offers[0] in keep

        for w in alone:
            assert any(g == [w] and len(box) == 3 for box, g in groups.items())

        a, b = allowed["34"], allowed["234"]
        assert len(a) == len(b) == 4 and not a & b
        assert all(c % 2 == d % 2 for _, _, c, d in a | b)
        assert not (a | b) & allowed["2"]
        assert not allowed["24"] & b
        if n == 16:
            assert not allowed["3"] & a
        backs[n, card] = allowed

for n in (15, 16):
    nn, ff = backs[n, "NN"], backs[n, "FF"]
    for card in ("NF", "FN", "FF"):
        assert not nn["2"] & backs[n, card]["24"]
    assert {o[:2] for o in nn["2"] & nn["24"]} == {(0, 1), (2, 5), (3, 4)}
    assert {o[:2] for o in ff["24"]} == {(0, 7), (1, 6)}
    print(n, "F or FG")
~~~

·

“Would you mind going back to the door?”

“What for?”

“I can’t tell whether you’re still there.”

Little pip
