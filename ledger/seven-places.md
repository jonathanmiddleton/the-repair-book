# Seven places

[The three trips](the-third-word.md) · [The first cup](the-first-cup.md) · [The house without tea](the-house-without-tea.md) · [One letter earlier](one-letter-earlier.md)

Here’s my arithmetic. The figures and little letters at the top are from [Fold’s six ordinary tables](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910). I’ve put the data here so you can do the whole count off the wire.

Five lines of chances and their last fractions. [Six of One](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8238221525), the earlier letter, no certain reading on the opening day, no news on the opening day, then the three words. The search checks the best readings **by the second Sunday** among the two-word tables as described [here](one-letter-earlier.md#counting). The three-word count checks the example.

In the street, number *Home*, *Come*, *Stay* from zero. After the Saturday possibilities the print gives the word, the draw (zero for two heads) and all eight places. Then the check of Fold’s waiting counts runs quietly. The last line is for the upper bound without any restriction to those tables.

Python 3.10 or later. Standard library, assertions on. No files or network needed.

<details>
<summary>Read the count</summary>

~~~python
"""Seven places. Python 3.10+, with assertions."""
from collections import Counter, defaultdict
from fractions import Fraction
from functools import cache
from itertools import combinations, permutations, product

# Fold's six ordinary tables. The capitals after 9 are place numbers.
printout = """
One

I  0123456 sssffft  1420356 fsfrrtf
N  0123456 sssffft  0321456 fsfrrtf
?  0123456 sssffft  0312456 fsfrstf

Two

I  02143CD sssfftf  78AB9CD fstfrft  AB96785 fttfsfs
   9624AB5 ftfrssf
N  01243CD sssfftf  7803256 fsfrrft  78AB9CD rfrftft
   AB78956 frsrfsf
?  10243CD sssfftf  7814156 fsrsfft  039ABCD rsftfft
   9A78B56 tfsftsf

Three

I  0214356 sssffrf  2417856 fstfrfr  0756183 fttsffs
   CD789AB tsrtfff  23EFBCD trfrsff  EFJKGHI rffsrfs
   JKGHIEF sfftfts
N  01243CD sssfffr  24780CD fstsfrf  78EFB56 stfssff
   9A5678B fstsffr  CD9A13B tstffsf  EFIKGHJ tffstfs
   IKGHJ9A sfftfrt
?  10243CD rrrfftf  0423056 frfsstf  14CD9AB fsfssrf
   56EF78B fstsffs  9AHIGJK tsfrsff  HIJKGEF rfsrtff
   JKGHI9A rsftsff

Four

I  02143CD sssfftf  14780CD fsfttft  789ABCD tfffsss
   EF2B456 fffttss  1BEF356 tftrtff  EFIKLMJ rtftffs
   IKGHJ9A tfrfftt  GHPRNOQ frfrsft  PRNOQGH rfftftt
N  12043CD rrrffsf  2478056 frtrfsf  78CDEFB rtfssff
   569A78B fsttffs  EFGHIJK tttffsf  LMIKJ9A ftstrff
   IKGHJEF tsftffs  LMPQNOR tftfrft  PQNORLM ftftfss
?  02143CD tttffrf  78032CD tfftsfr  78569AB ftsfrrf
   569A13B fsftfrr  9AIKGHJ tfrfttf  IKLMJEF frsrsff
   LMOQNPR rsrfsff  OQLMNPR frfftst  GHNOPQR fffttts

Five

I  2014356 rrrffsf  249BACD frfrtsf  9BCD78A rfftsfs
   56EF78B fttffrs  EFIJGHK ftsfrtf  IJLMK9A fsfstsf
   LMPRSTQ sfftttf  PRNOQGH tfsssff  STUWVXY ssrftff
   UWXYVNO frrtsff  XYUVWST trtftff
N  2014356 tttffsf  78031CD ftfrssf  7856EFB rfftfts
   CDEF78B ftsfssf  9ALMIJK fsffsst  GHIJKEF fffrsts
   IJGHK9A rfstfsf  GHPRSTQ tsftffs  PRNOQLM tfsffss
   NOWXUVY fstffrt  WXUVYST fttffss
?  20143CD sssffft  7813056 fsfstft  78CD9AB sfsffrs
   56EF24B sfrftsf  EFIJLMK frfsrrf  IJLMK9A sffsrsf
   LMNOPQR sffrtft  STPRQGH rfrfsfr  PRSTQGH frfrrsf
   NOXYUVW rffttft  XYUVWNO tfftfss

Along

I  0123456 ftfftrr  7814056 fffrrtt  1423056 rfttsff
   78BC9AD tttfffs  BCEF23D ftftrsf  EFIJGHK tfsffrr
   IJGH9AK fstfttf
N  0145236 fttffst  4578016 ftrtsff  789ABCD trtfffr
   EFBC23D tftrtff  BC9A78D rtftffs  EFIJGHK ftsftft
   IJGH9AK fsftssf
?  0146235 fttftrf  4678015 ftftsft  78BC9AD tftfrrf
   BCEF23D fttrffs  EFIJGHK rtfrrff  IJ9AGHK rffftst
   EFGHIJK ffftsss
"""


def read_pages():
    pages = {}
    fields = printout.strip().split("\n\n")
    for name, rows in zip(fields[::2], fields[1::2], strict=True):
        lines = []
        for q, row in enumerate(rows.replace("\n  ", " ").splitlines()):
            button, *cups = row.split()
            assert button == "IN?"[q]
            places = [int(i, 36) for i in "".join(cups[::2])]
            lines.append(list(zip(places, "".join(cups[1::2]), strict=True)))
        assert len(lines) == 3
        pages[name] = lines
    return pages


pages = read_pages()


def difference(q, c):
    i, j, k = (1 << ((q + a) % 3) for a in range(3))
    return {"f": i, "s": i | j, "t": i | k, "r": 7}[c]


def ask(draw, d):
    if d == 3:
        return (0, 0, 1)[draw]
    if d == 6:
        return (1, 2, 2)[draw]
    if d == 7:
        return draw
    return (1, 2, 4).index(d)


lots = [
    tuple(zip(order, (1, 2, 4, 3, 6, 7, 7)))
    for order in ((0, 1, 2, 3, 4, 5, 6), (1, 2, 0, 4, 3, 12, 13))
]
sixths = (6, 3, 2, 1)


@cache
def page(s):
    # Index by old place and fresh difference.
    assert s in (1, 2, 4, 9, 21, 49, 114)
    ways = defaultdict(list)
    r = s % 3
    head = s if s < 3 else 3 + r
    name = ("", "One", "Two", "Three", "Four", "Five")[head]
    for q, row in enumerate(pages[name]):
        for j, (i, c) in enumerate(row):
            ways[i, difference(q, c)].append((q, 0, j))
        for z in range((s - head) // 3):
            for j, (i, c) in enumerate(pages["Along"][q]):
                old = 7 * head + 21 * z + i
                new = len(row) + 49 * z + j
                ways[old, difference(q, c)].append((q, 0, new))

    # Counts 2 and 3 stand for all positive even and all longer odd counts.
    returns = ((), ((2, (0, 0, 0)),), ((1, (0, 0, 1)), (3, (1, 1, 1))))
    for count, orders in returns[r]:
        lines = [[], [], []]
        for draw, lot in enumerate(orders):
            for i, d in lots[lot]:
                lines[ask(draw, d)].append((d.bit_count(), draw, i, d))
        for q, row in enumerate(lines):
            assert len(row) == 7
            for j, (_, draw, i, d) in enumerate(sorted(row)):
                ways[i, d].append((q, count, j))

    assert set(ways) == set(product(range(7 * s), range(1, 8)))
    seen = set()
    for (i, d), edges in ways.items():
        assert sum(sixths[t] for q, t, j in edges) == 6
        for q, t, j in edges:
            assert d & (1 << q) and (q, t, j) not in seen
            assert 0 <= j < 7 * (1 if t else 7 * s // 3)
            seen.add((q, t, j))
    return ways


def records():
    # States with the same set of (place, start) have identical futures.
    start = tuple((i, i) for i in range(7))
    states = {(1, start): 1}
    single = Counter()
    for day in range(8):
        bins = single.copy()
        for (s, group), weight in states.items():
            starts = Counter(k for j, k in group)
            mask = sum(1 << k for k in starts)
            for k, copies in starts.items():
                bins[k, mask] += copies * weight
        for k in range(7):
            assert sum(bins[k, m] for m in range(1, 128)) == 42**day
        yield bins
        if day == 7:
            return
        # Once we know the start, its whole weight can stay together.
        single = Counter({a: 42 * v for a, v in single.items()})
        new = defaultdict(int)
        for (s, group), weight in states.items():
            ways = page(s)
            for d in range(1, 8):
                paths = defaultdict(list)
                for i, k in group:
                    for q, t, j in ways[i, d]:
                        paths[q, t].append((j, k))
                for (q, t), pairs in paths.items():
                    w = weight * sixths[t]
                    first = pairs[0][1]
                    if all(k == first for j, k in pairs):
                        single[first, 1 << first] += len(pairs) * w
                    else:
                        cups = 1 if t else 7 * s // 3
                        new[cups, tuple(sorted(pairs))] += w
        states = new


days = tuple(records())


@cache
def clear(k, rivals, day):
    return sum(v for (i, m), v in days[day].items() if i == k and not (m & rivals))


def score(rows, day):
    total = 0
    for a, row in enumerate(rows):
        for k, c in enumerate(row):
            rivals = sum(1 << j for j in range(7)
                         if any(r[j] == c for b, r in enumerate(rows) if b != a))
            total += clear(k, rivals, day)
    return total


def legal(line):
    return all(
        g.count("f") == 3 and max(Counter(g).values()) <= 3
        for order in ("0123456", "0003356", "1113456", "2224456")
        for g in ["".join(line[int(k)] for k in order)]
    )


def profile(row):
    return tuple(row.count(c) for c in "str")


def joins(p, q):
    return all(a[0] + b[1] == 3 for a, b in zip(p, q, strict=True))


def rates(plan):
    assert all(legal(row) for rows in plan for row in rows)
    keys = [tuple(map(profile, rows)) for rows in plan]
    assert all(joins(p, q) for p, q in zip(keys, keys[1:] + keys[:1]))
    totals = [sum(score(rows, day) for rows in plan) for day in range(8)]
    den = 3 * len(plan[0]) * 7
    print(*(f"{100*v/(den*42**d):.2f}" for d, v in enumerate(totals)))
    print(Fraction(totals[-1], den * 42**7))
    return totals[-1]


fold = (("fffsssr", "tttffrf"),) * 3
two = (fold[0], ("fffssrr", "tttfffs"), ("sssffft", "fffttrr"))
uncertain = (("fffssrt", "ttrfffs"),) * 3
even = (("fffstsr", "rssffft"),) * 3
u, v, w = "fffsstt", "rrtffsf", "ttsfffr"
three = ((u, v, w), (v, w, u), (w, u, v))


def search():
    lines = ["".join(t) for t in product("fstr", repeat=7) if legal("".join(t))]
    assert len(lines) == 114
    best = Counter()
    for pair in product(lines, repeat=2):
        k = tuple(map(profile, pair))
        best[k] = max(best[k], score(pair, 7))
    assert len(best) == 144
    after = {p: [q for q in best if joins(p, q)] for p in best}
    winners = [0, 0, 0]
    n = 0
    for p in best:
        for q in after[p]:
            for r in after[q]:
                if p not in after[r]:
                    continue
                n += 1
                ring = (p, q, r)
                count = sum(best[k] for k in ring)
                same = all(a == b for a, b in ring)
                alike = all(bool(x) == bool(y) for a, b in ring for x, y in zip(a, b))
                for j, test in enumerate((True, alike, same)):
                    if test:
                        winners[j] = max(winners[j], count)
    assert n == 784
    for plan in (fold, two, uncertain, even):
        assert all(x != y for a, b in plan for x, y in zip(a, b))
    for plan in (uncertain, even):
        assert all(set(a) == set(b) for a, b in plan)
    assert all(profile(a) == profile(b) for a, b in even)
    rates(fold)
    assert [rates(plan) for plan in (two, uncertain, even)] == winners
    rates(three)
    for rows in three:
        assert sum(col.count(c) == 1 for col in zip(*rows) for c in col) == 17
        assert all(sum(c in row for row in rows) >= 2 for c in "fstr")


def trips():
    # Eleven stays. One, Two and Fourteen differ from her on I, ?I and IN?.
    moves = ((7, 1, 1, 1, 1, 1, 1, 5),
             (5, 1, 1, 1, 1, 1, 1, 7),
             (1, 5, 1, 1, 1, 1, 1, 7))
    for route, winner in zip(moves, (2, 0, 1)):
        # Check the draw order too. Put the f's in reverse within each question.
        first = []
        for word in range(3):
            choices = [(q, i) for q, lines in enumerate(three)
                       for i, c in enumerate(lines[word]) if difference(q, c) == route[0]]
            choices.sort(key=lambda x: (x[0], -x[1] if route[0] == 1 else x[1]))
            assert len(choices) == 3
            first.extend((word, h, (i,)) for h, (q, i) in enumerate(choices) if q == 0)
        s = 1
        paths = first
        for d, question in zip(route[1:], (0, 0, 0, 0, 0, 0, 2)):
            assert len({word for word, h, seq in paths}) >= 2
            paths = [(word, h, seq + (j,)) for word, h, seq in paths
                     for q, t, j in page(s)[seq[-1], d] if q == question and not t]
            s = 7 * s // 3
            if s == 114:
                print("Saturday", [(word, seq[-1]) for word, h, seq in paths])
        assert len(paths) == 1 and paths[0][:2] == (winner, 0)
        print("Sunday", paths[0])


def waiting():
    # Fold's check for pairs of positions in Along.
    ways = {(i, difference(q, c)): (q, j)
            for q, row in enumerate(pages["Along"]) for j, (i, c) in enumerate(row)}
    assert len(ways) == 147
    offsets = (0, 7, 14)
    places = range(21)

    def together(i, j, x, y):
        for d in range(1, 8):
            q, k = ways[i, d]
            r, l = ways[j, d]
            if q == r:
                yield (k + x) % 21, (l + y) % 21

    twins = [(i, j) for i, j in combinations(places, 2)
             if len(list(together(i, j, 0, 0))) == 7]
    assert len(twins) == 22
    assert min(sum(7 - len(list(together(k, l, 0, 0))) for k, l in together(i, j, x, y))
               for i, j in twins for x, y in product(offsets, repeat=2)) == 2
    edges = {(i, j): [list(together(i, j, x, y)) for x, y in product(offsets, repeat=2)]
             for i, j in product(places, repeat=2)}
    weight = {p: 1 for p in edges}
    for t in range(1, 13):
        weight = {p: 7**t if p[0] == p[1] else
                  max(sum(weight[a] for a in row) for row in edges[p]) for p in edges}
    assert max(weight[p] for p in combinations(places, 2)) == 8869675278
    assert max(sum(weight[a] for a in together(i, i, x, y))
               for i in places for x, y in permutations(offsets, 2)) == 52758766322


def marked():
    mass = {1: Fraction(1)}
    aside = 0
    for _ in range(7):
        new = Counter()
        for s, val in mass.items():
            a, r = divmod(7 * s, 3)
            new[a] += val * 3 * a / (7 * s)
            if r == 1:
                aside += val / (7 * s)
            if r == 2:
                new[1] += val * 3 / (14 * s)
                aside += val / (14 * s)
        mass = new
        assert aside + sum(mass.values()) == 1
    print("Marked", aside, "Bound", Fraction(6, 7) - aside / 21)


search()
trips()
waiting()
marked()
~~~

</details>
