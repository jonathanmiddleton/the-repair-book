# The price of an inch

[Up to Here](up-to-here.md) · [The order and the cards](the-white-hook.md) · [Four apiece](one-knock-early.md)

I’ve kept the dyer’s bill. I thought the most expensive thing was the ribbon.

It was the bit of paper with the instructions.

| What I asked him for | Fewest colours |
| --- | ---: |
| Give me the bells ready to try | 11 |
| Let me fit one while the shop’s open | 12 |
| Give me one list I can use at either bell | 13 |

The prices include red and blue.

## What’s the same on all three lines?

Give each child three cards. Every reply occurs once on each card. On each unused call the three cards in a hand give three different replies. Keep the boy answering red with blue, Posy answering blue with red.

The ribbon advances one step round **one circle of nine**. Same circle on both bells. All other sounds stay put in the finished ribbon. The red and blue hooks stay tied throughout.

On bare string or with either ribbon alone, on each choice of cards we want just the quiet page and the blue and red meeting. With one ribbon on each, we want exactly one more meeting per choice. From **either** bead of a new meeting you must be able to name the two cards. Keep every child from returning the arriving colour on every test.

A move exchanges two sounds at one bell. You can do it between trials. After every move during a fitting we must still have exactly the original two pages in every book. The fitter knows the shop, never the chosen cards.

On the middle line we can even let the fitter go back and forth between bells, so long as the other bell finishes bare. For the last line he brings just one list of pairs of hooks. He can follow it at **either bell by itself** with the other left bare. He may take as long as he likes. He can borrow white and put it back.

### Why nine inches to go round?

Even if nobody had specified the length, on a new morning neither bead could keep its bare sound. Otherwise you’d have made that meeting with one ribbon alone. There are nine new mornings. All nine of his colours must be different, likewise hers. Neither red nor blue moves.

[Eleven colours](the-white-hook.md#eleven) are enough to do just that.

## Try the cards

Here’s my small count. The pair of numbers in the last two columns are for getting all nine sounds on, if you can.

| Shop | Positions from bare | Most hooks right | Fewest swaps | Shortest lists |
| --- | ---: | ---: | ---: | ---: |
| 11, his bell | 50 | 5 | — | 0 |
| 12, his bell | 41 | 9 | 8 | 407 |
| 12, hers | 87 | 9 | 8 | 616 |
| 13, list for either | 31 | 9 | 8 | 126 |

For this little count only move the nine hooks on the ribbon. Work on one bell at a time. The figures are for the particular sets of cards in the shop window.

<details>
<summary>A check with the letters still on the beads · Python</summary>

Each step costs one swap. Visit the positions in order of distance from bare. Count a shortest route in to a position at the moment you see its last swap, from one step nearer home.

For thirteen, try every pair of reachable positions together as well. The last check compares the **actual meetings** with what we’d predict by just looking for two finished hooks. It doesn’t use the list of permitted tickets in the game.

~~~python
# Cards read in order of the sounds. Red and blue last.
shops = [
    ("YGVOTPLKCRB",
     "VTPKLYRGOBC", "TRLPKCGYVBO", "OPTLCRYVGBK",
     "OTBPLKCGYVR", "VBPTKLYCGOR", "GOTLPCBYVKR"),
    ("YGVOTPLKCWRB",
     "GRTKPLVWYOBC", "TPKCWRGVOYBL", "RLPTKGYOVCBW",
     "GKOTBCWYPVLR", "VBTGPLOWYCKR", "TOBPLWKCGYVR"),
    ("YGVOTPLKCWSRB",
     "OVTLRKYWSGPBC", "GWPTKLCRVSYBO", "STRPWCKGYVOBL",
     "OPTKWYCGSVLBR", "TVPLCKGWYBOSR", "GTLPKCYVOSBWR"),
]

def try_shop(names, *answers):
    a, b = [[dict(zip(names,s)) for s in hand]
            for hand in (answers[:3], answers[3:])]
    for hand,key,value in [(a,"R","B"),(b,"B","R")]:
        for row in hand:
            assert row[key] == value and sorted(row.values()) == sorted(names)
        for x in names:
            if x != key:
                assert len({r[x] for r in hand}) == 3

    bare = names[:9]
    final = bare[1:]+bare[0]
    def read(hand, rail):
        return [{c:f[t] for c,t in zip(names,rail+names[9:])} for f in hand]

    def pages(u,v):
        cards = read(a,u), read(b,v)
        if any(f[c] == c for hand in cards for f in hand for c in names):
            return None
        return {(i,j,x+g[x]) for i,f in enumerate(cards[0])
                for j,g in enumerate(cards[1]) for x in names
                if x != "B" and f[g[x]] == x}

    assert pages(bare,bare) == pages(bare,final) == pages(final,bare) == set()
    eyes = sorted(pages(final,final))
    assert len(eyes) == len({(i,j) for i,j,m in eyes}) == 9
    for h in (0,1):
        assert sorted(m[h] for i,j,m in eyes) == sorted(bare)
    print(len(names), *(m for i,j,m in eyes))

    for side in {11:[0], 12:[0,1], 13:[2]}[len(names)]:
        def valid(u):
            return ((side==1 or pages(u,bare)==set()) and
                    (side==0 or pages(bare,u)==set()))
        todo, dist, ways = [bare], {bare:0}, {bare:1}
        for u in todo:
            for i in range(9):
                for j in range(i):
                    t = list(u)
                    t[i],t[j] = t[j],t[i]
                    v = "".join(t)
                    if not valid(v):
                        continue
                    if v not in dist:
                        todo.append(v)
                        dist[v], ways[v] = dist[u]+1, 0
                    if dist[v] == dist[u]+1:
                        ways[v] += ways[u]
        def ready(u):
            return {x for x,y,z in zip(bare,final,u) if y==z}
        print(len(todo), max(len(ready(u)) for u in todo),
              dist.get(final), ways.get(final,0))
        if side==2:
            for u in todo:
                for v in todo:
                    expect = {(i,j,m) for i,j,m in eyes
                              if m[1] in ready(u) and m[0] in ready(v)}
                    assert pages(u,v) == expect

for shop in shops:
    try_shop(*shop)
~~~

</details>

## Take the children’s names off

For the larger counts we need to rule out **every design** at a price. Here’s a way to lose a lot of detail in our favour.

Use [the window](a-secret-apiece.md#the-window). Rings for all three of the boy’s cards, dots for all three of Posy’s. His bead names the row, hers the column. Remove the blue row and red column, keeping the red row and blue column. Give those two the same name, a star. Number the nine colours that move from 0 to 8 in circle order.

Every line each way now has three different ring squares and three different dot squares, by backwards reading and the test on the unused calls. We don’t keep any record of which card put which mark where. So a failure here is a failure even if we try all ways of putting names back.

A slash down the diagonal forbids returning the arriving colour. No slash on star with star. Those are two different beads.

Hang sound z at hook y on his bell. It brings column z of rings to column y. On hers it brings row z of dots to row y.

If a dot and a ring coincide, there’s a meeting for some pair of cards, since they chose independently. Everywhere except with two ribbons we want no such eyes in the remaining window. With two ribbons we want nine eyes, one in each numbered row and column. We’ve even let go of the demand that these belong to nine different pairs of cards.

## Eleven while the shop’s open

Think of all the possible finished pictures of the nine eyes. In row i let the eye be in column h(i). It forces an old ring one column on, and an old dot one row on. Strike out any picture where those forced marks alone hit a slash or already give an eye on bare string.

I got 3,756 pictures.

For each one, try filling the rest of each row in the two inks, three marks apiece. Don’t let any column get a fourth mark in the same ink. The last row in each ink is forced. Check the pictures with neither ribbon, either one and both.

I got **1,583,022** pairs of drawings. Some might not take the card names back in the right way. I kept them all.

Now try all the single moves at either bell starting with both bare. Keep going from each new pair of positions, with no limit on the number of moves. Stop following a path only at a bad move or a pair already counted on this drawing.

At any changed hook i, look at the three replies coming in. They must avoid i itself and every bead whose hook at the other bell currently answers with i on any card. That’s all that could go wrong.

I visited **31,872,840** pairs of positions counting the drawing they were on. The biggest collection on one drawing had 320. The most swaps needed to get to any reachable pair by a shortest path was 16.

**No collection contained one finished ribbon with the other bell bare.** We have to go up to [twelve](the-white-hook.md#twelve).

<details>
<summary>The whole count · C++17</summary>

Place 9 is the star. A row fits in ten bits. A ring shifts left on the circle, a dot up. In the test called <code>fits</code>, bare dots in row i are checked both where they are and where they’ll go. The test for the top row waits for the last numbered ring row.

I get <code>3756 1583022 31872840 320 16 0</code>.

~~~cpp
// C++17, no input. 0 to 8 move. Place 9 is the unslashed place.
#include <algorithm>
#include <array>
#include <iostream>
#include <set>
#include <vector>
using namespace std;

using Line = array<int,10>;
using Board = array<Line,2>;
Line h;
Board board;
int leftward[1024], weight[1024];
vector<int> rings[9], dots[9];
long long maps, shops, states, reached;
int longest, widest;

int bit(int i) { return 1 << i; }
int prev(int i) { return (i+8)%9; }
int next9(int i) { return (i+1)%9; }

// A state records the label hanging at each of the numbered hooks.
using Rail = array<int,9>;
using State = array<Rail,2>;

void try_swaps() {
    Board sends{};
    for (int i=0; i<10; ++i) {
        sends[1][i]=board[1][i];
        for (int j=0; j<10; ++j)
            if (board[0][i] & bit(j)) sends[0][j] |= bit(i);
    }
    Rail plain{}, ribbon{};
    for (int i=0; i<9; ++i) { plain[i]=i; ribbon[i]=next9(i); }
    set<State> seen{{plain,plain}};
    vector<State> todo{{plain,plain}};
    int depth=0;
    size_t end=1;
    for (size_t k=0; k<todo.size(); ++k) {
        if (k==end) { ++depth; end=todo.size(); }
        State s=todo[k];
        if (s==State{plain,ribbon} || s==State{ribbon,plain}) ++reached;
        for (int side : {0,1}) {
            Rail &p=s[side];
            // At hook i, avoid i and anyone now answering with i.
            Line ban{};
            for (int i=0; i<9; ++i) {
                ban[i]=bit(i);
                for (int j=0; j<10; ++j) {
                    int label=(j==9 ? 9 : s[1-side][j]);
                    if (sends[1-side][label] & bit(i)) ban[i] |= bit(j);
                }
            }
            for (int i=0; i<9; ++i) for (int j=0; j<i; ++j) {
                if ((ban[i] & sends[side][p[j]]) ||
                    (ban[j] & sends[side][p[i]])) continue;
                swap(p[i],p[j]);
                if (seen.insert(s).second) todo.push_back(s);
                swap(p[i],p[j]);
            }
        }
    }
    states+=todo.size();
    longest=max(longest,depth);
    widest=max(widest,int(todo.size()));
}

// Columns seen at least once, twice and three times.
struct Counts {
    int one=0,two=0,three=0;
    Counts add(int x) const {
        return {one|x, two|(one&x), three|(two&x)};
    }
};

bool fits(int i, int g) {
    int f=board[0][i], before=board[0][prev(i)];
    if (g & (f | leftward[f] | before)) return false;
    return (g & leftward[before]) == bit(h[prev(i)]);
}

void fill_rows(int k, Counts a, Counts b) {
    if (k==9) {
        // Row zero waited for row eight. Then column totals force row 9.
        if (a.two!=1023) return;
        int f=1023 ^ a.three;
        for (int g : dots[0]) {
            if ((g & b.three) || !fits(0,g)) continue;
            Counts z=b.add(g);
            if (z.two!=1023) continue;
            int d=1023 ^ z.three;
            if (d & (f | leftward[f])) continue;
            board[0][9]=f; board[1][9]=d; board[1][0]=g;
            ++shops;
            try_swaps();
        }
        return;
    }
    for (int f : rings[k]) {
        if (f & a.three) continue;
        board[0][k]=f;
        if (!k) { fill_rows(1,a.add(f),b); continue; }
        for (int g : dots[k]) {
            if ((g & b.three) || !fits(k,g)) continue;
            board[1][k]=g;
            fill_rows(k+1,a.add(f),b.add(g));
        }
    }
}

void draw() {
    Line f{},g{};
    for (int i=0; i<9; ++i) {
        f[i]=bit(next9(h[i]));
        g[next9(i)]=bit(h[i]);
    }
    for (int i=0; i<9; ++i)
        if ((f[i] | leftward[f[i]] | g[i] | g[next9(i)]) & bit(i))
            return;
    for (int i=0; i<9; ++i) if (f[i]&g[i]) return;
    ++maps;
    for (int i=0; i<9; ++i) {
        rings[i].clear(); dots[i].clear();
        for (int u=0; u<1024; ++u) if (weight[u]==3) {
            // u must include the forced mark. Test against the forced
            // opposite marks in this row and its neighbour.
            if ((u&f[i]) && !((u|leftward[u])&(bit(i)|g[i])) &&
                !(u & g[next9(i)])) rings[i].push_back(u);
            if ((u&g[i]) && !(u&(bit(i)|bit(prev(i))|f[i]|
                leftward[f[i]]|f[prev(i)]))) dots[i].push_back(u);
        }
    }
    fill_rows(0,{},{});
}

int main() {
    for (int x=0; x<1024; ++x) for (int i=0; i<10; ++i)
        if (x&bit(i)) {
            ++weight[x]; leftward[x]|=bit(i==9 ? 9 : prev(i));
        }
    for (int i=0; i<9; ++i) h[i]=i;
    do { draw(); } while (next_permutation(h.begin(),h.begin()+9));
    cout << maps << " " << shops << " " << states << " "
         << widest << " " << longest << " " << reached << "\n";
}
~~~

</details>

## Twelve with one set of instructions

Let white be number 9 and the star 10. The last line of the bill asks for a list that can be followed at either bell, with the other left bare.

I don’t know how long the list would be. But at any point on it I can draw a square for every hook y showing where it holds sound z. Keep all the squares ever used, even the ones that came up just once.

Here’s what those squares have to do.

1. They include bare and finished. Any one of them has to be safe at either bell by itself on the proposed cards. Try a square under both tests in [the little strip](the-white-hook.md#thirteen).
2. A new square comes with three others at the corners of a rectangle. To put z at y, perhaps y held v and x held z. We have to see x with v somewhere too. And we must have seen y with v and x with z **before the first appearance** of y with z.
3. Turn the instructions over and follow them backwards. The same test applies out from the finished ribbon.

So keep a little number in every used square for the order of first appearance, and another for the order when going backwards. No need to count the intervening swaps. There are at most a hundred squares. Two squares can arrive together.

I haven’t even demanded that the two earlier squares at the corners were occupied at the same time. All I ask for is an earlier appearance apiece.

**There isn’t a drawing even with that much licence.** This rules out a common list of any length. [Silver](the-white-hook.md#thirteen) buys one eight swaps long.

<details>
<summary>The finite test · Python with OR-Tools</summary>

This one is a constraint calculation. I used OR-Tools 9.15.6755. I get <code>11 10 INFEASIBLE</code> followed by the time. The first number counts the places in the window after setting the appointment aside. The second counts the hooks we may borrow.

The two inks are A and B. The rectangle test is at the bottom. Each possible witness gets a yes or no. A used square outside the starting picture needs at least one yes.

The only choice of names I’ve made is to put one end of the first exchange at zero. For two circle hooks start at the one from which the other is at most four steps on. For white, start at the circle end.

~~~python
from itertools import product
from ortools.sat.python import cp_model

def search(n=11, free=10):
    # n includes the unslashed place. free hooks start at 0.
    board, hooks = range(n), range(free)
    m = cp_model.CpModel()

    def r(i):
        return (i+1) % 9 if i < 9 else i

    def grid():
        return {(i,j): m.new_bool_var("") for i,j in product(board, repeat=2)}

    A, B, eye, used = grid(), grid(), grid(), grid()
    for table in A, B, eye:
        for i in board:
            total = int(i<9) if table is eye else 3
            m.add(sum(table[i,j] for j in board) == total)
            m.add(sum(table[j,i] for j in board) == total)

    for i,j in product(board, repeat=2):
        a, b, e = A[i,r(j)], B[r(i),j], eye[i,j]
        m.add_bool_and([a,b]).only_enforce_if(e)
        m.add_bool_or([~a,~b,e])

    for y,z in product(board, repeat=2):
        u = used[y,z]
        if z == y or z == r(y):
            m.add(u == 1)
        elif y >= free or z >= free:
            m.add(u == 0)
            continue
        if y != n-1:
            m.add_bool_and([~A[y,z],~B[z,y]]).only_enforce_if(u)
        for j in board:
            m.add_bool_or([~u,~A[j,z],~B[j,y]])
            m.add_bool_or([~u,~A[z,j],~B[y,j]])

    # Rotate the first swap so its ends are 0 and some d.
    starts = []
    for d in hooks:
        if d == 0 or 5 <= d < 9:
            continue
        first = m.new_bool_var("")
        m.add_bool_and([used[0,d],used[d,0]]).only_enforce_if(first)
        starts.append(first)
    m.add_bool_or(starts)

    for begin in (lambda i:i, r):
        rank = {p: m.new_int_var(0,free**2,"") for p in product(hooks, repeat=2)}
        for (y,z), t in rank.items():
            if z == begin(y):
                m.add(t == 0)
                continue
            choices = []
            for x,v in product(hooks, repeat=2):
                if x == y or v == z:
                    continue
                change = m.new_bool_var("")
                choices.append(change)
                m.add_bool_and([used[x,v],used[x,z],used[y,v]]).only_enforce_if(change)
                m.add(rank[x,z] < t).only_enforce_if(change)
                m.add(rank[y,v] < t).only_enforce_if(change)
            m.add_bool_or(choices).only_enforce_if(used[y,z])

    s = cp_model.CpSolver()
    s.parameters.num_search_workers = 3
    status = s.solve(m)
    print(n, free, s.status_name(status), s.wall_time, flush=True)
    if status in (cp_model.FEASIBLE, cp_model.OPTIMAL):
        print([[p for p in table if s.value(table[p])] for table in [A,B,used]])

if __name__ == "__main__":
    search()
~~~

I tried <code>search(11,9)</code> as well, leaving white tied. Same refusal. With <code>search(12,9)</code> the test allows a drawing. That alone couldn’t tell me that two children could use it. The thirteen-colour cards above and the small count do that part.

</details>

## Two doors

“Do they have to have the same list?”

No. Give them **any two lists of eight**, one apiece. Let each go at their own speed. I want to be able to open the two doors at any moment.

Any new meeting I see in a book must be the very one it’s going to have at the end. No other new pages. Keep the rule against answering the arriving bead with itself.

**It still costs thirteen.**

·

Take a bit of stiff paper. Put eighteen pins round it in this order.

~~~text
   sound 0, hook 0, sound 1, hook 1, … , sound 8, hook 8
~~~

Put a thread from each hook to the sound it carries. On bare string the threads go back one place. On the finished ribbon they go forward one. They make up the rim between them.

Take a finished ribbon off in eight exchanges, leaving the old threads on the paper as you go.

Each exchange must split a circuit in two. We need to get from one circuit on nine places to nine separate ones. We can’t borrow white on the way. It’s already a circuit by itself.

Choose the two threads to exchange. The two new threads and the two you picked make a four-sided piece. On either side you have a smaller circle of places, still going forward in their own order. One place on its own just gives you one bare thread.

Do the same on the smaller circles. Cut along the threads when you’ve had all eight turns.

**Eight pieces, four sides each. Seven cuts across the paper. No cuts cross one another.**

You can always find a piece with three sides on the rim. Join the pieces across their cuts and you’ve got a tree. Pick an end. So on the boy’s paper we can always number the places from a hook with a thread to the sound three pins on or three pins back.

·

Now lay the boy’s paper and Posy’s side by side.

To put a ring in a square I can use any thread at the corresponding hook on his paper. For a dot I can use any thread at hers. If I can put both there, I can stop the children just there. They don’t have to have taken the same number of turns.

**Both threads must be the finished ones.** On the same cards each of those two replies has only one call that can give it. If either call’s wrong this very pair of beads can’t work on those cards at the end.

<details>
<summary>A check with two pieces of paper · Python with OR-Tools</summary>

I get <code>12 OPTIMAL</code> and <code>11 INFEASIBLE</code> with the times. That’s thirteen and twelve colours, once we allow for the blue row and red column we took out.

U and V keep the threads. The two tables with “old” in their names keep marks we can put in with anything other than a finished thread. Count marks on white, silver or star as old too. We can never have an eye there.

~~~python
from ortools.sat.python import cp_model
from itertools import product, combinations

def rooms(n=11):
    m = cp_model.CpModel()
    board, circle = range(n), range(9)
    def r(x):
        return (x+1)%9 if x<9 else x

    def grid():
        return {(i,j):m.new_bool_var("") for i,j in product(board, repeat=2)}

    def path():
        tags = grid()
        cuts = []
        for (i,j), arc in tags.items():
            if i == j or r(i) == j:
                m.add(arc == 1)
            elif i>8 or j>8:
                m.add(arc == 0)
            else:
                a,b = sorted((2*i+1,2*j))
                cuts.append((a,b,arc))
        m.add(sum(t for a,b,t in cuts)==7)
        for (a,b,t),(c,d,z) in combinations(cuts,2):
            if a<c<b<d or c<a<d<b:
                m.add_bool_or([~t,~z])
        return tags

    A,B,eye = grid(),grid(),grid()
    for X in (A,B,eye):
        for i in board:
            total = int(i<9) if X is eye else 3
            m.add(sum(X[i,j] for j in board)==total)
            m.add(sum(X[j,i] for j in board)==total)
    U,V = path(),path()
    # Every quadrangulation has a face with three consecutive outer edges.
    m.add_bool_or([U[0,2],U[0,8]])
    oldA,oldB = grid(),grid()
    for i,j in product(board, repeat=2):
        a,b,t = A[i,r(j)],B[r(i),j],eye[i,j]
        m.add_bool_and([a,b]).only_enforce_if(t)
        m.add_bool_or([~a,~b,t])
        if i==j and i<n-1:
            m.add_bool_and([~a,~b,~oldA[i,j],~oldB[i,j]])
        for z in board:
            if z!=r(j) or j>=9:
                m.add_bool_or([~U[j,z],~A[i,z],oldA[i,j]])
            if z!=r(i) or i>=9:
                m.add_bool_or([~V[i,z],~B[z,j],oldB[i,j]])
        m.add_bool_or([~oldA[i,j],~b])
        m.add_bool_or([~oldB[i,j],~a])
        m.add_bool_or([~oldA[i,j],~oldB[i,j]])

    solve=cp_model.CpSolver()
    solve.parameters.num_search_workers=4
    status=solve.solve(m)
    print(n, solve.status_name(status),solve.wall_time,flush=True)

if __name__=="__main__":
    rooms(12)
    rooms()
~~~

I haven’t asked the machine to put the pieces back together. I only need that any pair of eight-move lists would give a way to make those seven cuts on each sheet. For longer lists the scissors won’t do.

</details>

·

I’m putting a white hook on the back of the shop door.

We can leave it there till somebody needs it.

Little pip
