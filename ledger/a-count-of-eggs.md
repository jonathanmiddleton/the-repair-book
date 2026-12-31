# A count of eggs

[At the hole](three-mondays.md) · [The penny](the-egg-on-its-end.md) · [The stains](the-three-stains.md) · [What the check does](the-price-of-a-monday.md)

Python 3.10 or later, with assertions. No files or network needed.

The two lines printed are for *Home* and *Stay*. Mornings left at Saturday, number of earlier comparisons, then the smallest certified gap in hundred-millionths with its day, number of ways on a single, and rival number left to toss.

In the weekend count 0 is quiet, 1 a single toss, e a positive even count and o a longer odd count. In the lists for the earlier mornings the ten figures refer to **ways on a single**. When m = 7s they give exactly the same information as ten figures of s.

<details>
<summary>Count them</summary>

~~~python
"""The three Mondays. Python 3.10+, assertions on."""
from fractions import Fraction as F
from functools import cache

h = F(3, 7)
limit = 16
unit = 10**8
factors = (F(1), F(15, 14), F(111, 98))
road = [1]
for _ in range(89):
    road.append(7 * road[-1] // 3)


def options(m):
    return range(m % 3, min(m + 1, limit), 3)


def tomorrow(m, r):
    return 7 * ((m - r) // 3)


def winners(row):
    lowest = min(row.values())
    return tuple(r for r in row if row[r] == lowest)


@cache
def plain(n, m):
    """No fee and n mornings left, n <= 4."""
    if n == 0:
        return F()
    x = F(8, 3) + plain(n - 1, 7) / 7
    r = m % 3
    cost = (F(), x, 2*x - 2)[r]
    if n == 4 and m % 81 in (5, 32):
        r = 5
        cost = 5 + (x + h * plain(n - 1, 21)) / 2
    return cost + h * plain(n - 1, tomorrow(m, r))


def ordinary():
    for n in range(1, 5):
        for m in range(162):
            price = plain(n, m)
            row = {r: r + plain(n, 2*r)/2 + h*plain(n - 1, tomorrow(m, r))
                   for r in options(m)}
            expected = 5 if n == 4 and m % 81 in (5, 32) else m % 3
            assert winners(row) == (expected,)
            assert price == row[expected] == plain(n, m + 3**n)


def saturday(n, fee, end):
    # Saturday is day zero of the listen. The last day heard is end. For the Oh use -1.
    # n counts Saturday and all mornings left to play, even after end.
    def mon(m, sign):
        change = 2 * sign * fee if m % 3 == 2 else 0
        return plain(n - 2, m) + change

    def after_sun(m):
        return mon(m, -1) if end == 2 else plain(n - 2, m)

    def sun(m):
        if end <= 0:
            return plain(n - 1, m)
        r = m % 3
        z = tomorrow(m, r)
        return plain(n - 1, m) - fee*r + h*(after_sun(z) - plain(n - 2, z))

    for m in range(162):
        if end == 2:
            for sign in (-1, 1):
                row = {r: (1 + sign*fee)*r + mon(2*r, -sign)/2
                       + h*plain(n - 3, tomorrow(m, r)) for r in options(m)}
                assert winners(row) == (m % 3,) and min(row.values()) == mon(m, sign)
        if end > 0:
            row = {r: (1 - fee)*r + plain(n - 1, 2*r)/2
                   + h*after_sun(tomorrow(m, r)) for r in options(m)}
            assert winners(row) == (m % 3,) and min(row.values()) == sun(m)

    charges = []
    for b in range(limit):
        # b left on Saturday at count zero, 2b now at count one.
        refund = fee if end >= 0 else 0
        row = {r: (1 - refund)*r + plain(n, 2*r)/2 + h*sun(tomorrow(2*b, r))
               for r in options(2*b)}
        if b in (0, 1, 2, 5):
            assert winners(row) == ((2*b) % 3,)
        charges.append((1 + fee)*b + min(row.values())/2)

    def first(m):
        return {r: charges[r] + h*plain(n - 1, tomorrow(m, r)) for r in options(m)}

    for t, s in enumerate(road):
        expected = (s % 3,)
        if t == 89:
            expected = (2, 5) if fee else ((2,) if n == 3 else (5,))
        if t in (39, 79) and n == 3 and fee:
            expected = (2, 5)
        assert winners(first(7*s)) == expected

    base = [min(first(m).values()) for m in range(162)]
    assert base[:81] == base[81:]
    return base[:81]


def prices(n):
    rate = F(-6, 49) if n == 3 else F(3, 343)
    yield saturday(n, F(), 0)
    yield saturday(n, rate, -1)   # The first Oh, any positive count
    for end, factor in enumerate(factors):
        yield saturday(n, rate / factor, end)

def before(n):
    # Prices at Saturday's opening. Simultaneous bounds for all five runs.
    width = 3**10
    step = width // 3
    group = list(prices(n))
    low = [int(unit*min(x)) for x in zip(*group)] * (width//81)
    high = [1 + int(unit*max(x)) for x in zip(*group)] * (width//81)
    gaps = []
    for day in range(90, 0, -1):
        # The right nine figures tomorrow are known.
        left = [3*min(x)//7 for x in zip(low, low[step:], low[2*step:])]
        right = [(3*max(x)+6)//7 for x in zip(high, high[step:], high[2*step:])]

        # Today's charges r + half the price on 2r.
        a = [r*unit for r in range(limit)]
        b = [(r+7)*unit for r in range(limit)]
        for _ in range(40):
            lo = [min(a[r] + left[tomorrow(m, r) % step]
                      for r in range(m % 3, limit, 3))
                  for m in range(0, 2*limit, 2)]
            hi = [b[m % 3] + right[tomorrow(m, m % 3) % step]
                  for m in range(0, 2*limit, 2)]
            a = [r*unit + x//2 for r, x in enumerate(lo)]
            b = [r*unit + (x+1)//2 for r, x in enumerate(hi)]

        # All reachable starts, plus four on the way round for a toss.
        for m in [4] + [7*s for s in road[:day-1]]:
            j = m % 3
            usual = b[j] + right[tomorrow(m, j) % step]
            for r in options(m):
                if r != j:
                    margin = a[r] + left[tomorrow(m, r) % step] - usual
                    gaps.append((margin, day, m, r))

        # Price bounds for whole days. Batch the three residues 3k, 3k+1, 3k+2.
        low, high = [], []
        assert limit == 16
        for k in range(step):
            j = (7*k) % step
            x, y, z, u, v, w = (left[j - 7*i] for i in range(6))
            low.extend((
                min(a[0]+x, a[3]+y, a[6]+z, a[9]+u, a[12]+v, a[15]+w),
                min(a[1]+x, a[4]+y, a[7]+z, a[10]+u, a[13]+v),
                min(a[2]+x, a[5]+y, a[8]+z, a[11]+u, a[14]+v),
            ))
            high.extend((b[0]+right[j], b[1]+right[j], b[2]+right[j]))

    print(n, len(gaps), min(gaps))
    assert len(gaps) == 17328 and min(gaps)[0] > unit//100

def weekend(s, r):
    # Masses in units of one D, for a road of age 89.
    # Age 39 or 79 uses its own common multiplier in place of D.
    # start mass s/h. Quiet, one toss, then each longer odd count pooled.
    groups = {((), s): s/h}
    for day in range(3):
        more = {}
        for (log, old), mass in groups.items():
            wait = r if not day else old % 3
            quiet = (7*old-wait)//3
            assert 3*quiet + wait == 7*old
            w = mass / (7*old)
            more[log + ("0",), quiet] = w * 3 * quiet
            if wait == 1:
                more[log + ("e",), 1] = w
            if wait in (2, 5):
                more[log + ("1",), (2*wait-1)//3] = w*(2*wait-1)/2
                more[log + ("o",), 1] = w/2
        groups = more
    result = {"".join(log): w for (log, s), w in groups.items()}
    assert sum(result.values()) == s/h
    return result


def accounts():
    for t in (39, 79, 89):
        s = road[t]
        a = (7*s - 2)//3
        assert a % 9 == 1
        home, stay = weekend(s, 2), weekend(s, 5)
        news = {k: (98*home.get(k, 0), 98*stay.get(k, 0))
                for k in home.keys() | stay.keys() if home.get(k) != stay.get(k)}
        assert news.pop("000") == (98*a - 26, 98*a - 98)
        assert news.pop("100") == (36, 144)
        assert news.pop("10e") == (0, 3)
        assert sum(m for k, (m, p) in news.items() if k[0] == "0") == 26
        assert sum(m for k, (m, p) in news.items() if k[:2] == "1e") == 7
        assert sum(m for k, (m, p) in news.items() if k[:2] == "10") == 6
        assert all(p == 0 for m, p in news.values())
    for day, factor in enumerate(factors):
        def yes(x):
            return x[0] == "1" and (not day or x[1] == "0") and (
                day < 2 or x[2] in "0e")
        delta = {key: stay.get(key, 0) - home.get(key, 0)
                 for key in home.keys() | stay.keys()}
        partial = {key[:day+1] for key in delta}
        assert sum(max(0, sum(w for x, w in delta.items() if x.startswith(y)))
                   for y in partial) == factor
        assert sum(w for x, w in delta.items() if yes(x)) == factor

    def sound(i):
        return F(road[i-1] % 3, 3)

    assert sound(10) == sound(14) == 0
    assert sound(50) == F(1, 3)
    assert sound(8)*sound(42) == F(4, 9)
    assert sound(22)*sound(28) == F(2, 9)


ordinary()
accounts()
before(3)
before(4)
~~~

</details>
