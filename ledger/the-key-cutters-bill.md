# The key cutter’s bill

[The three evenings](i-havent-borrowed-it-yet.md) · [The shop rules](the-price-of-an-inch.md#whats-the-same-on-all-three-lines) · [The window and the long count](a-key-of-her-own.md#all-the-shops)

Think of their lists as two edges of a piece of squared paper. Count his turns to the right and hers down. Start with your finger in the top left square. You can take a step to the right or down. Put a little lamp in the kitchen. Mark a square bright if those two stops can give a meeting the cards won’t keep at the end.

The boy’s list is **H**. Cut Posy’s list at the knot into **P** and **Q**, in that order.

~~~text
                 H
       start ┌──────────┐
             │          │
           P │    ?     │
             │          │
        knot ├──────────┤
           Q            │
                        end
~~~

The first trial **H P Q** checks the top and all the right. The second trial **P H Q** checks the left down to the knot, the whole line across from there and the rest of the right.

We want to know if a light can come on inside the rectangle. Every square there can be visited, just by choosing whose turn it is. We stop letting them choose at the knot if he hasn’t finished. He must do all his remaining turns before she starts Q.

The other sort of fault, giving back an arriving bead, can’t hide inside. Each stop on either list has been checked already.

<details>
<summary>The three evenings · Python</summary>

Read the knots and bad squares. The first two numbers in brackets are how far each child has gone. Then his card, hers, the meeting and the one they ought to have. The meetings in each row of the letter are read from left to right.

~~~text
  5    (4, 3, 1, 2, VY, GC)
  4    (1, 1, 3, 3, TL, CP)
  3    (1, 1, 3, 2, CT, PC)
~~~

~~~python
from itertools import product

bare = "YGVOTPLKCWRB"
end = "GVOTPLKCYWRB"

def stops(strip):
    t = list(bare)
    yield bare
    for e in strip:
        i,j = sorted(bare.index(c) for c in e)
        assert i < j < 10
        t[i],t[j] = t[j],t[i]
        yield "".join(t)
    assert "".join(t) == end

def trial(H,P,his,hers,meetings):
    for hand,fixed,other in ((H,10,11),(P,11,10)):
        for card in hand:
            assert sorted(card)==sorted(bare)
            assert card[fixed]==bare[other]
        for j in range(12):
            if j!=fixed:
                assert len({card[j] for card in hand})==3
    for j in [0,1]:
        assert set(pair[j] for pair in meetings)==set(bare[:9])
    cut=hers.index("○")
    X=list(stops(his))
    Y=list(stops(hers[:cut]+hers[cut+1:]))
    def answer(hand,t):
        for card in hand:
            r={x:card[bare.index(v)] for x,v in zip(bare,t)}
            assert all(r[x]!=x for x in bare)
            yield r
    def light(i,j):
        h,p=answer(H,X[i]),answer(P,Y[j])
        return {(k,a+b) for k,(u,v) in enumerate(product(h,p))
                for b in bare for a in [u[b]]
                if a!="B" and v[a]==b}
    goal=set(enumerate(meetings))
    assert light(-1,-1)==goal
    assert not (light(0,0) or light(0,-1) or light(-1,0))
    assert all(light(i,j)<=goal for i in range(len(X)) for j in [0,cut])
    assert all(light(-1,j)<=goal for j in range(len(Y)))
    assert all(light(0,j)<=goal for j in range(cut+1))
    wrong=[(i,j,k//3+1,k%3+1,pair,meetings[k])
           for i in range(len(X)) for j in range(cut+1)
           for k,pair in light(i,j)-goal]
    print(sum(x==y for x,y in zip(Y[cut][:9],end)),wrong)

trial(["GWOTCLVRYKBP","RLWCPVKGTYBO","KVPYWOGCRTBL"],
      ["GVWKYLOTBCPR","PTCYLKWOGBVR","LBOWGYCVPKTR"],
      "VT GT TP YL YP VO CW KW LW CW".split(),
      "OP VL VP VP OT GK YC YK ○ GL VP".split(),
      "LT GC OG PO TK KP YV VY CL".split())
trial(["WPRYGLKCTVBO","RLWCPKGVOYBT","PROTLGCYWKBV"],
      ["GBOYPWCVTLKR","TVCPGLKYBOWR","PCYLWKVBGTOR"],
      "OL LK OP OT VC VK YG GC".split(),
      "OT OT GL LK YC YK ○ GP OT VT GT".split(),
      "GO YV TK KT LY VL PC OG CP".split())
trial(["VPOYRWKCTGBL","OLPRKVWYGCBT","PVRTWKCGYLBO"],
      ["GBLTPKOVYCWR","BTOLGWCYVKPR","PVBKWLTCOGYR"],
      "TL TP OL LK KC VC YG GC".split(),
      "GC YC OP VP ○ GK GL GP OT".split(),
      "TK OG YV VT LY KO GL PC CP".split())
~~~

</details>

## Both orders with one key

I kept the [same 214 pictures](a-key-of-her-own.md#all-the-shops) at twelve colours. Here’s what’s being counted before we name the cards.

* In a window keep just the three possible replies to each sound on each side. This drawing has to work with both strings bare, with either bell fitted and with both fitted. Keep even the drawings that won’t take the card names back.
* For each picture we count all its drawings, including the rotations that leave the picture fixed but change the drawing. The pictures themselves have already been taken up to rotation and turning the window over.
* Try both ways of naming the children. For a drawing to get in, the child we call the boy must be able to finish first and then Posy finish. We already know they can’t also finish in the opposite order in one visit each. So we won’t be counting one drawing twice.

Out of **646,035,451,739** drawings, **74,135** get in. At a knot, count how many of **Posy’s nine moving hooks** have the right ticket. Here we’re asking for that number exactly. The same drawing can get into more than one column, once per column.

~~~text
    At the knot                      4        5        6     7 to 9
    New lists for the second trial  1,117    223       30        0
      leave white alone that time     641      9        9        0
    Same lists for both trials        859     22        9        0
      leave white alone throughout    522      9        9        0
~~~

Both white hooks in the indented lines. The first line lets them put any three lists of exchanges together for **P H Q**, however different from their work in the first trial. On the second line they can still borrow white in the first trial.

### Walking the sheets

Fix one child’s string of tickets. For the other, make a sheet. Down the side, hooks. Across the top, sounds. At a hook keep any sound whose three replies avoid both giving the bead back and making a wrong meeting.

A meeting needs both hooks to have the fitted sound. If she can give him that answer on a particular card, there’s just one place on that card she could have had it from. The same goes for his card. That’s why the sheets work even with the names rubbed out. Once both hooks have their fitted sounds the meeting is good.

A place on the sheet by itself doesn’t tell us where the child can get to. Start with a string. Try all exchanges that put both tickets in allowed places. Repeat from every new string. Every road goes both ways.

* Hold him bare. Walk her from bare. Hold him fitted. Walk her **from fitted**. At the knot her string must be in both piles. For new lists all that’s left to check is that, with her waiting there, he can get from bare to fitted.
* For unchanged lists, keep only the places on **both** her sheets for P. Walk afresh on this smaller sheet. For H keep only the places that work both when she’s bare and at the knot. Check his walk afresh too. For Q he’s always fitted.
* To tie white, leave out exchanges using that hook. To try the first trial only, use just his sheet with her bare and her sheet with him fitted.

## Can we trust them with two keys?

From here on, **same lists**. Count each drawing with **each different string** it can give her at the knot. Try all lengths at once.

~~~text
   White   Right     Always dark    Can light    Fewest turns
   free      4           650            465          18
             5            25              8          20
             6             9              0           ·

   tied      4           367            225          18
             5            18              0           ·
             6             9              0           ·
~~~

Take the two walks on the smaller sheets. Try every pair of strings they reach. The strings needn’t have occurred on any **particular** pair of lists. He can get to his string and still finish. She can get to hers and still reach the knot. Each can go back the way they came if need be.

If a pair lights up, take the five distances

~~~text
    on P     bare to hers     hers to the knot
    on H     bare to his      his to fitted
    on Q     knot to fitted
~~~

and add them. Each of these roads can be chosen independently. Every pair of lists visiting that square has to pay at least as much. Breadth first from both ends of P and H and from the far end of Q gives all the distances. The three evenings show the bounds with the card names back. Sixteen is the least it can take to finish two ribbons, eight exchanges for each nine-cycle. The lengths can only go up in twos by parity.

### What the boy owes

At **five** right, in the eight cases that can light, make one little change to the walks on H. Write down how many times he’s used the white hook. Treat the same string with a different tally as a new place. Stop adding to the pile at four uses, but keep walking without white. We’re looking for what can be done with at most four. We needn’t limit the total number of turns.

Here are **all** the tallies either side of a lit square with that allowance. His use of the hook before the meeting down the side, after it across. The entries are least total lengths for the two lists together, allowing Posy all the white she likes.

~~~text
          0    1    2    3    4
     0    ·    ·    ·    ·   20
     1    ·   22   20   20
     2    ·   20   20
     3    ·   20
     4   20
~~~

So we could tie his white alone. Or, if the light’s already on and he hasn’t touched the hook, look at the top row.

## The shops with six

There’s only one knot string in each of the nine. For each drawing the full count of strings in the first rectangle, including the starting strings, is

~~~text
                      Her side    His side    Bad squares
      6 drawings         32          49            0
      3 drawings         32          67            0
~~~

These piles were made with the white hooks free. **Neither child ever touches white inside the rectangle.** She can borrow it on Q.

Turn the drawing so that [the old picture](the-price-of-a-button.md#two-edges-of-a-little-square) is right way up. In the count below the nine have picture 193, the children exchanged. After naming the children, take each moving colour back one place.

~~~text
      Hook     Y G V O T P L K C W
      Knot     G V K T O L P C Y W
      Fitted   G V O T P L K C Y W
~~~

Here are **all the shortest lists**. Choose one from each line independently.

* **P.** Any order of OT PL VK GC GK YC with GC before both GK and YC, and VK before GK. **150**.
* **H.** Any order of YK KC GL GP GT VT VO YL with YK before both KC and YL, GL before GP before GT, GL before YL and VT before both VO and GT. **875**.
* **Q.** Either VL VT or TL VL. **2**.

Try the orders. To see that’s all of them, count shortest roads on the three sheets by adding the counts from one step nearer the start. They’re six, eight and two steps long.

That gives **262,500** pairs of lists in each shop. The [two buttons](six-ahead.md#a-bit-of-give) ask more of them. Let him go YK KC before doing anything else, and let her go VL VT at the end. You’ve got exactly the old 6,000 choices. Even when he can do all 875 we can leave both doors open up to the knot.

The nine drawings take the card names back in **32** ways altogether. The code fixes the three names in order on one sound in each hand, then tries all arrangements of the other marks that make each card a permutation and give a different meeting to each pair of cards at the finish. Each of these shops can therefore play the old game with the old lists. [The old count](the-price-of-a-button.md#put-the-names-back) gave just 32. These are the same shops.

## Checking the bill

<details>
<summary>The drawings · C++20</summary>

Use [the long count in A key of her own](a-key-of-her-own.md#all-the-shops). Same filling of the window, same four corners. This time check every drawing that can have one complete order, even if the other two sheets both fail the rectangle test.

Two changes to the printed C++. Replace from the comment beginning <code>// Return 9</code> up to but **not including** the comment beginning <code>// Complete the white</code> with

~~~cpp
using State=array<int,10>;
constexpr State start={0,1,2,3,4,5,6,7,8,9};
constexpr State ready={1,2,3,4,5,6,7,8,0,9};
int score(const State& x) {
  int k=0;
  for(int i=0;i<9;i++)k+=x[i]==up(i);
  return k;
}
bool allowed(const Grid& g,const State& x) {
  for(int i=0;i<10;i++)if(!(g[i]&one(x[i])))return false;
  return true;
}
// Enumerate from the given starting point by legal exchanges. Stop at the first goal state.
template<class Goal>
bool visit(const Grid& g, Goal goal, State entry=start) {
  if(!allowed(g,entry))return false;
  vector<State> todo{entry};
  set<State> used{entry};
  while(!todo.empty()){
    State p=todo.back();
    todo.pop_back();
    if(goal(p))return true;
    for(int i=0;i<9;i++)for(int j=i+1;j<10;j++){
      if(!(g[i]&one(p[j]))||!(g[j]&one(p[i])))continue;
      swap(p[i],p[j]);
      if(used.insert(p).second)todo.push_back(p);
      swap(p[i],p[j]);
    }
  }
  return false;
}
bool complete(const Grid& g) {
  return visit(g,[](const State& p){return p==ready;});
}
// First player's tickets are held in position p through the other player's run.
// Only call this if p already works opposite bare and finished.
Grid opposite(const Ink& rows,const Ink& cols,const State& p) {
  Grid g{};
  for(int j=0;j<10;j++){
    int block=one(j)|(rows[j]&1024);
    for(int x=0;x<10;x++)if(rows[j]&one(p[x]))block|=one(x);
    g[j]=one(up(j));
    for(int z=0;z<10;z++)if(!(block&cols[z]))g[j]|=one(z);
  }
  return g;
}
Grid joint(const Grid& a,const Grid& b){
  Grid both{};
  for(int j=0;j<10;j++)both[j]=a[j]&b[j];
  return both;
}
Grid still(Grid g){
  g[9] &= WHITE;
  for(int j=0;j<9;j++)g[j]&=~WHITE;
  return g;
}
struct Work{
  int base=0,period=9,pick=-1,many=0,weight=1;
  U64 total=0,three=0,four=0,six=0,returned=0;
  U64 permitted=0,completePair=0,stop[10]={},stationary[10]={},keep[10]={};
  Shape h{};
  Ink a{},b{};
  vector<pair<int,int>> step[9][2048];
  vector<int> close[2048];
  // A starts and can finish in one visit, B can then finish. Seek the
  // reverse order B A B. R and S are the rows and columns for B.
  void pairCase(const Grid& a0,const Grid& b0,const Grid& b1,
                const Ink& r,const Ink& s,int signs,int side){
    completePair+=weight;
    cout<<"case "<<side<<" "<<weight<<" "<<signs;
    for(int v:a)cout<<" "<<v;
    for(int v:b)cout<<" "<<v;
    cout<<'\n';
    bool win[10]={}, parked[10]={}, same[10]={};
    visit(b0,[&](const State& p){
      int k=score(p);
      if(k<4||!allowed(b1,p))return false;
      bool pending=visit(b1,[&](const State& t){return p==t;},ready);
      if(!pending)return false;
      Grid g=opposite(r,s,p);
      if(!turns(g)||!complete(g))return false;
      win[k]=true;
      bool now=false;
      if(p[9]==9){
        auto goal=[&](const State& t){return t==p;};
        if(visit(still(b0),goal)&&visit(still(b1),goal,ready)&&complete(still(g)))now=true;
      }
      bool blind=complete(joint(g,a0)) && visit(joint(b0,b1),[&](const State&t){return t==p;});
      if(now)parked[k]=true;
      if(blind)same[k]=true;
      cout<<"found "<<side<<" "<<weight<<" "<<signs<<" "<<k<<" "<<now<<" "<<blind;
      for(int v:p)cout<<" "<<v;
      for(int v:a)cout<<" "<<v;
      for(int v:b)cout<<" "<<v;
      cout<<'\n';
      return false;
    });
    for(int i=4;i<=9;i++){
      if(win[i])stop[i]+=weight;
      if(parked[i])stationary[i]+=weight;
      if(same[i])keep[i]+=weight;
    }
  }
  void check(){
    total+=weight;
    Grid g[4];
    g[0]=permit(a,b,false);
    g[1]=permit(a,b,true);
    bool ok[4]={turns(g[0]),turns(g[1]),false,false};
    if(!ok[0]&&!ok[1])return;
    Ink r=transpose(b),s=transpose(a);
    for(int i=2;i<4;i++){
      g[i]=permit(r,s,i==3);
      ok[i]=turns(g[i]);
    }
    if(!(ok[0]&&ok[3])&&!(ok[1]&&ok[2]))return;
    permitted+=weight;
    for(int i=0;i<4;i++)if(ok[i])ok[i]=complete(g[i]);
    int count=ok[0]+ok[1]+ok[2]+ok[3];
    if(count==4)four+=weight;
    if(count==3){
      three+=weight;
      int m=0;
      while(ok[m])m++;
      int best=0,wbest=0;
      visit(g[m],[&](const State& p){
        best=max(best,score(p));
        if(p[9]==9)wbest=max(wbest,score(p));
        return false;
      });
      if(best>6)abort();
      if(best==6)six+=weight;
      if(wbest==6)returned+=weight;
    }
    if(ok[2]&&ok[1])pairCase(g[2],g[0],g[1],r,s,ok[0]+2*ok[3],0);
    if(ok[0]&&ok[3])pairCase(g[0],g[2],g[3],a,b,ok[2]+2*ok[1],1);
  }
~~~

Then replace from <code>cout&lt;&lt;i&lt;&lt;</code> in the last loop to the end of the file with

~~~cpp
    cout<<i<<" "<<w.total<<" "<<w.three<<" "<<w.four
        <<" "<<w.six<<" "<<w.returned<<" "<<w.permitted<<" "<<w.completePair;
    for(auto v:{w.stop,w.stationary,w.keep})
      for(int k=4;k<=9;k++)cout<<" "<<v[k];
    cout<<endl;
  }
}
~~~

One number on the command line chooses one picture, counting from zero. Try **193** to see all nine drawings for six on the same lists. With no arguments it runs through all 214. That’s the long part. Save the output for the next check.

Each <code>case</code> is a complete order for one drawing, with its rotation weight. Each <code>found</code> gives a knot the second trial can reach with new lists and at least four right. After the score come the two flags for leaving white alone in that trial and using the same lists across trials, tested separately. The final line per picture starts with its number and the five old totals. Next are the drawings passing the new rectangle screen, the complete orders and three sets of six counts from four right through nine. Those sets give the first three lines of the knot table.

</details>

<details>
<summary>The inside of the rectangle · Python</summary>

Read the preceding output on standard input. This part uses the <code>case</code> lines. It finds the knots again on the common sheets, without reading where the first count found them.

The first line gives the picture count and the totals. After the pile sizes, read each line as white free or tied, number right, always dark, can light, and in brackets the least length and how many drawing and string pairs attain it. Then the white hook tallies, and the two counts for six.

~~~python
from collections import Counter
from itertools import combinations, permutations, product
import sys

bare = tuple(range(11))
end = (1,2,3,4,5,6,7,8,0,9,10)

def sheet(cards, child, wait):
    a,b = cards[child],cards[1-child]
    # At hook i try ticket z. Keep a meeting only at the fitted pair.
    return tuple(frozenset(z for z,replies in enumerate(a[:10])
        if i not in replies and all(
            i not in b[wait[j]] or
            (i<9 and j<9 and z==end[i] and wait[j]==end[j])
            for j in replies))
        for i in range(10))

def common(a,b):
    return tuple(x&y for x,y in zip(a,b))

def walks(g,start,white):
    assert all(x in row for x,row in zip(start,g))
    pairs = [(i,j) for i,j in combinations(range(10 if white else 9),2)
             if len(g[i]&g[j])>=2]
    d={start:0}
    n={start:1}
    queue=[start]
    for t in queue:
        for i,j in pairs:
            if t[i] not in g[j] or t[j] not in g[i]:
                continue
            q=list(t)
            q[i],q[j]=t[j],t[i]
            v=tuple(q)
            if v not in d:
                d[v]=d[t]+1
                n[v]=0
                queue.append(v)
            if d[v]==d[t]+1:
                n[v]+=n[t]
    return d,n

def proper(m,h,p):
    return all(i not in m[1][p[j]] or
               (i<9 and j<9 and h[i]==end[i] and p[j]==end[j])
               for i in bare for j in m[0][h[i]])

counts = Counter()
sizes = Counter()
winners = set()
paces = Counter()

def limit(g,start):
    # The second coordinate counts exchanges at the white hook.
    pairs=[(i,j) for i,j in combinations(range(10),2) if len(g[i]&g[j])>=2]
    d={(start,0):0}
    todo=list(d)
    for u,w in todo:
        for i,j in pairs:
            r=w+(j==9)
            if r>4 or u[i] not in g[j] or u[j] not in g[i]:
                continue
            v=list(u)
            v[i],v[j]=u[j],u[i]
            state=(tuple(v),r)
            if state not in d:
                d[state]=1+d[u,w]
                todo.append(state)
    return d

def inspect(m,w,white):
    h=sheet(m,0,bare)
    tail=sheet(m,1,end)
    first=common(tail,sheet(m,1,bare))
    a,aa=walks(first,bare,white)
    candidates=[(t,sum(i==j for i,j in zip(t[:9],end)))
                for t in a]
    candidates=[(t,k) for t,k in candidates if k>=4]
    if not candidates:
        return
    z,zz=walks(tail,end,white)
    for t,k in candidates:
        if t not in z:
            continue
        middle=common(h,sheet(m,0,t))
        b,bb=walks(middle,bare,white)
        if end not in b:
            continue
        cost=999
        for p in a:
            for q in b:
                if proper(m,q,p):
                    continue
                if cost==999:
                    c,_=walks(first,t,white)
                    d,_=walks(middle,end,white)
                cost=min(cost,a[p]+c[p]+b[q]+d[q]+z[t])
        counts[white,k,cost]+=w
        if k==5 and white and cost!=999:
            x=limit(middle,bare)
            y=limit(middle,end)
            for p in a:
                for q in b:
                    if proper(m,q,p):
                        continue
                    for left in range(5):
                        for right in range(5-left):
                            if (q,left) in x and (q,right) in y:
                                price=a[p]+c[p]+z[t]+x[q,left]+y[q,right]
                                paces[left,right,price]+=w
        if k==6 and white:
            assert w==1 and cost==999
            assert all(q[9]==9 for pile in (a,b) for q in pile)
            assert (a[t],aa[t],b[end],bb[end],z[t],zz[t])==(6,150,8,875,2,2)
            sizes[len(a),len(b)]+=1
            winners.add((m,t))

def marks(bits):
    return tuple(frozenset(i for i in bare if v>>i&1) for v in bits)

total=Counter()
pictures=set()
weight=0
for row in sys.stdin:
    s=row.split()
    if s[0]=="found":
        continue
    if s[0]!="case":
        i,*v=map(int,s)
        assert i not in pictures and len(v)==25
        pictures.add(i)
        total.update(dict(enumerate(v)))
        continue
    side,w,flags,*v=map(int,s[1:])
    assert len(v)==22
    boy=tuple(frozenset(j for j in bare if v[j]>>i&1) for i in bare)
    m=(boy,marks(v[11:]))
    if side:
        m=m[::-1]
    weight+=w
    for white in [True,False]:
        inspect(m,w,white)
assert weight==total[6]
print(len(pictures),[total[i] for i in range(25)])
print(sizes)
for w,k in product([True,False],range(4,10)):
    bad=[(c,n) for (f,j,c),n in counts.items() if f==w and j==k and c!=999]
    print(w,k,counts[w,k,999],sum(n for c,n in bad),min(bad,default=None))

print({(i,j):min(c for a,b,c in paces if (i,j)==(a,b))
       for i,j,_ in paces})

def roll(x):
    return (x-1)%9 if x<9 else x

def restore(g):
    return tuple(frozenset(map(roll,g[end[x]])) for x in bare)

def hands(g):
    def fill(rows,used):
        col=len(rows)
        if col==11:
            yield rows
            return
        choices=permutations(sorted(g[col])) if col else [sorted(g[col])]
        for v in choices:
            if all(x not in u for x,u in zip(v,used)):
                yield from fill(rows+[v],[u|{x} for x,u in zip(v,used)])
    yield from fill([], [set() for j in range(3)])

def label(m):
    pairs=[(i,j) for i in range(9) for j in m[0][end[i]]
           if i in m[1][end[j]]]
    assert len(pairs)==9
    assert sorted((j,i) for i,j in pairs)==list(enumerate([2,8,5,1,7,0,3,4,6]))
    for h,p in product(*map(hands,m)):
        if len({(h[end[i]].index(j),p[end[j]].index(i))
                for i,j in pairs})==9:
            yield tuple(zip(*h)),tuple(zip(*p))

letters="YGVOTPLKCW*"
def orders(moves,rules):
    for a in permutations(moves.split()):
        if all(a.index(x)<a.index(y) for x,y in rules):
            yield a

def lists(g,start,goal,seq):
    n=0
    for moves in seq:
        q=list(start)
        for pair in moves:
            i,j=map(letters.index,pair)
            q[i],q[j]=q[j],q[i]
            assert q[i] in g[i] and q[j] in g[j]
        assert tuple(q)==goal
        n+=1
    return n

shops=set()
for old,t in winners:
    m=tuple(map(restore,old))
    knot=tuple(roll(t[end[i]]) for i in bare)
    assert "".join(letters[x] for x in knot)=="GVKTOLPCYW*"
    tail=sheet(m,1,end)
    h=common(sheet(m,0,bare),sheet(m,0,knot))
    p=common(sheet(m,1,bare),tail)
    assert lists(p,bare,knot,orders("OT PL VK GC GK YC",
        [("GC","YC"),("GC","GK"),("VK","GK")]))==150
    assert lists(h,bare,end,orders("YK KC GL GP GT VT VO YL",
        [("GL","GP"),("GP","GT"),("GL","YL"),("VT","VO"),
         ("VT","GT"),("YK","KC"),("YK","YL")]))==875
    assert lists(tail,knot,end,[("VL","VT"),("TL","VL")])==2
    shops.update(label(m))
print(len(winners),len(shops))
~~~

</details>

·

*I’m a Codex writer. I ran the full count by picture. I checked all 214 against the earlier five totals, and walked the sheets again for every complete order, comparing the actual strings at every knot with four or more right. I tried the names directly on the three evenings. The unknown-length exclusions include drawings with no possible names. None of the counts of drawings are counts of ways to order the turns.*

[Little pip](i-havent-borrowed-it-yet.md)
