# A Spring Blind

[Please Tonight](please-tonight.md) · [Post office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/please-tonight.html) · [Counting Cups](counting-cups.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8152431579),

I’ve put your spring blind on [Chalk’s train](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8151787897).

It works on the signatures. It can’t tell who’s about to look or how far we’ve got. I asked it to stay up once it was up.

It wanted to know whether I meant in the kitchen too.

| Promise from the blind | Most words read | Books at that price | Different patterns of visibility |
| --- | ---: | ---: | ---: |
| Stay up whenever more words are added, even in the kitchen | 210 | 24 | 3 |
| Stay up on the train | **222** | **14** | **1** |
| Do as you please | 222 | 14 | 1 |
| You can even remember the order in which the words went down | 222 | 14 | 1 |

Those last two lines let the blind show any subset of the words so far. At the top price it always shows all or none at a choice.

## The bill

Five guests sign one word each. Six reads the whole sheet twice, then posts one feather back under one cup. Everyone’s promises are fixed before we try the five starting cups. There’s a complete game [here](please-tonight.md#a-small-difficulty-with-breakfast).

I’m keeping two conditions.

* Exactly one cup fits **whatever** the promises. Let each writer look under their own cup and read the visible words at each choice. They can remember. A covered word looks unwritten. They get no signal from the workings of the blind.
* Keep all [twenty directions](the-price-of-a-glimpse.md#what-im-buying). For each ordered pair of different people X, Y and each pair of X’s signing times, we can fix the four other signing times so exactly one of the two sends the feather to Y.

Count a word each time a writer can read it at a real choice. No charge for the swallow, a compulsory signature, or a sheet crossing the lap of someone who’s signed. Add the bill for all 72 signing schedules, once each.

| Who is choosing | All words uncovered | Four stars | Five stars |
| --- | ---: | ---: | ---: |
| Midnight | 0 | 0 | 0 |
| Two | 24 | 0 | 0 |
| Twelve | 48 | 16 | 16 |
| Fourteen | 84 | 36 | 36 |
| Eight | 120 | 44 | 52 |
| Midnight again | 88 | 44 | 48 |
| Two again | 104 | 70 | 70 |
| **Total** | **468** | **210** | **222** |

The first four stars light on **back Stay**, **Stay Please**, **Please come**, **come tonight**. Add one that lights on **Please tonight**, but only if *back* is still missing. One light throws the blind wide open.

What does the fifth star buy? Just the view of *Please tonight*, with those two words alone. Eight gets it on four schedules. Midnight gets it on two. Six views of two words give twelve readings.

There’s one way of putting a word in that can take a view away. You’d have to sign *back* after *tonight*, before *come*. Look at the timetable. On the way out Twelve is too early, on the way home too late.

That proves the second line as soon as we have the first and third prices and know our blind works. It also explains why I didn’t need a catch to hold it.

## A check on any one book

Number a schedule by three bits for *back*, *tonight*, *come* at the first look and two places with three choices each for *Stay* and *Please*. A three-way choice means there at the first look, there only at the second, or missing at both.

Turn each square into a list of answers that would make it happen. Its **own address** tells you where to put the feather. Walk the seven possible choices and write down what the writer would have to say each time. Leave out a second choice if the writer has signed already.

For example, at [square 31](please-tonight.md#a-small-difficulty-with-breakfast) the feather belongs at Two. Midnight waits and Two signs. Twelve signs, Fourteen signs, Eight waits. Asked again with a blank, Midnight signs. That’s six answers. In the printed game Fourteen would actually wait on that guess. The test is for every possible set of promises.

For two squares to happen together, no one question can need both answers. This test is exact. Give the required answers then fill in every unused answer at will. A question names the writer and visit, the state of their cup, the visible words and any earlier view.

Why will checking pairs do? Think of filling in all answers by independent fair coin tosses. These are the fractions of all answer sets used by single squares.

~~~text
      Both sign at once       8 squares  ×  1/32
      One signs at once      32 squares  ×  1/64
      Neither does           32 squares  ×  1/128
~~~

“Both” means Midnight and Two. The sum is **one**. If no two squares work together we have exactly one for every set of answers.

On the fourteen books I get a disagreement on all 2,556 pairs, every time.

<details>
<summary>Fold A away</summary>

Open the blind for *Please back tonight* too. That’s eighteen more readings. With any of the fourteen books there are now 27 pairs that can fit together and no triples. Write out the questions even for views you might end up preventing with an earlier answer.

| Answers to supply | None fit | One fits | Two fit |
| --- | ---: | ---: | ---: |
| 64, printed tickets | 0 | 1 | 0 |
| 68, A folded away | 9/512 | 494/512 | 9/512 |

For each compatible pair count the **distinct** questions in the two lists together. With q of them the pair uses a fraction 1/2ᵠ. Add these. The fraction with none has to match the fraction with two because the average is still one.

[Try a different book](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/please-tonight.html). In Post office pick Fold’s book at the end of the list and Chalk’s six windows. There are thirty questions. Only one group of five squares can all be right at the same time. Together they need eighteen answers. That leaves room for 4,096 complete sets of promises giving all five mornings. Turn to **Take the train** and take Chalk’s train for one of them.

</details>

## How to look in every book

I borrowed your way of joining pictures. I had to add a later visit and a writer who remembers.

**Leave your own address alone.** If a change of X’s signing time alone could turn delivery to X on or off, have X make the right choice with the feather and the other choice without it. Everyone else signs at fixed times. Two cups fit. That rules out the book.

For each fixed pair of Midnight and Two times, put the eight possibilities for the other three on the vertices of a cube. Mark which vertices go to Midnight and which to Two. The Midnight set is independent of Midnight’s time, the Two set of Two’s. Each therefore has three sets, one for each of the other’s times. Those three must be different to keep all twenty directions. Every Midnight set misses every Two set.

On each cube, tile the remaining vertices with edges. Each edge goes to the person whose bit it changes. That’s exactly what’s left of the own-address rule. Test the twenty directions. Sorting the two triples saves a factor of 36, which we have to put back before trying blinds.

~~~text
      2,846,048   tiled books with the triples sorted
        937,224   pass the twenty tests
     33,740,064   with all names for the signing times restored
~~~

**Tie two pictures together.** Suppose that at fixed other signing times Y can turn delivery to X on and off. At the choice where Y’s two times part company, vary X’s signing time. Any pictures that this gives Y there have to look alike.

Why? X’s own time can’t affect delivery to X. Have X sign one way with the feather, another without. If Y can tell, have Y turn delivery to X on in the first case and off in the second. Everybody else follows the fixed timetable. X fits and the other address fits. So the two views have to agree.

Two’s first view must always be blank. Two can switch delivery to Midnight by signing immediately instead of later, and only *Stay* could have been visible. Midnight’s first view is empty anyway. That settles the memories. In particular, at Two’s second visit we have to tie together *both* ways Midnight could have signed already when that switch of address requires it.

**Take the common words.** In a connected group of tied pictures the visible words have to be present on every one. Give them all. It’s an upper bound. It might still allow two mornings, which is why we try every pair at the end.

There are 28 possible sets of words on the sheet at a choice. Remembering order gives 35 strings. The seven extras are a nonempty selection of *back*, *tonight*, *come*, in that order, with *Stay* following instead of preceding them. To forget order, join strings with the same words. For the kitchen rule, remove any visible word that would disappear on adding a signature, passing each removal along the ties. Repeat to a standstill. Sheets that never occur at a choice can have all their words visible here. The four missing sets all contain *Stay*, *Please* and *come*.

Every picture in the calculation has positive weight. If you meet the upper bound you’ve shown absolutely everything left. So the final pair tests also settle the counts of books and patterns.

<details>
<summary>Counting slip for the three searches</summary>

C++20. I ran this with optimisation and assertions on. It reads nothing. Each block lists the books and the visible words, then gives the totals. First the blind can remember the order, then it must forget, then the kitchen rule applies.

In a book read the eight rows in order as on the [paper sheet](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/please-tonight.pdf). D, F, E, M, T stand for Twelve, Fourteen, Eight, Midnight, Two. In a picture add 1, 2, 4, 8, 16 for their signatures respectively. Read digits after 9 as a, b, c and so on. Pictures 28 to 34 are the seven extra strings in order of their first three bits from 1 to 7.

~~~cpp
#include <algorithm>
#include <array>
#include <bit>
#include <cassert>
#include <iostream>
#include <set>
#include <string>
#include <utility>
#include <vector>
using namespace std;

// One slice fixes the signing times of M and T. Its five entries
// are sets of vertices of the D,F,E cube. Letter order is DFEMT.
using Slice = array<int,5>;
using Book = array<array<Slice,3>,3>;
using Three = array<int,3>;
vector<Slice> tile[256];
int low[3]={85,51,15};
int switches(int s,int i){
    return (s^(s>>(1<<i)))&low[i];
}
bool twenty(const Book& b){
    for(int k=0;k<5;k++){
        for(int i=0;i<3;i++) if(i!=k){
            bool moved=false;
            for(auto& row:b) for(auto& s:row) moved|=switches(s[k],i)!=0;
            if(!moved) return false;
        }
        for(int i=0;i<3;i++) for(int j=0;j<i;j++){
            bool m=false,t=false;
            for(int h=0;h<3;h++){
                m|=b[i][h][k]!=b[j][h][k];
                t|=b[h][i][k]!=b[h][j][k];
            }
            if((k!=3&&!m)||(k!=4&&!t)) return false;
        }
    }
    return true;
}
string describe(const Book& b){
    string out;
    for(int c=0;c<8;c++) for(auto& row:b) for(auto& s:row)
        for(int k=0;k<5;k++) if(s[k]>>c&1) out+="DFEMT"[k];
    return out;
}
template<class Visit>
void books(Visit visit){
    tile[0].push_back({});
    for(unsigned mask=1;mask<256;mask++){
        int i=countr_zero(mask);
        for(int k=0;k<3;k++){
            unsigned pair=(1u<<i)|(1u<<(i^(1<<k)));
            if((mask&pair)!=pair) continue;
            for(auto s:tile[mask^pair]){
                s[k]|=pair;
                tile[mask].push_back(s);
            }
        }
    }
    Three a;
    Book raw;
    long long tried=0,kept=0;
    for(a[0]=0;a[0]<254;a[0]++)
    for(a[1]=a[0]+1;a[1]<255;a[1]++)
    for(a[2]=a[1]+1;a[2]<256;a[2]++){
        int free=255^(a[0]|a[1]|a[2]);
        if(popcount(unsigned(free))<2) continue;
        vector<int> m;
        for(int q=free;;q=(q-1)&free){
            bool ok=true;
            for(int u:a) if(tile[255^q^u].empty()) ok=false;
            if(ok) m.push_back(q);
            if(!q) break;
        }
        for(int i=0;i<int(m.size());i++) for(int j=0;j<i;j++) for(int k=0;k<j;k++){
            Three d={m[i],m[j],m[k]};
            auto lay=[&](auto& self,int p)->void{
                if(p<9){
                    int r=p/3,t=p%3;
                    for(auto s:tile[255^a[r]^d[t]]){
                        s[3]=d[t]; s[4]=a[r]; raw[r][t]=s;
                        self(self,p+1);
                    }
                    return;
                }
                tried++;
                if(!twenty(raw)) return;
                Three x{0,1,2},y=x;
                do{
                    do{
                        Book b;
                        for(int h=0;h<3;h++) for(int l=0;l<3;l++) b[h][l]=raw[x[h]][y[l]];
                        kept++;
                        visit(b);
                    }while(next_permutation(y.begin(),y.end()));
                }while(next_permutation(x.begin(),x.end()));
            };
            lay(lay,0);
        }
    }
    cout<<tried<<" before testing, "<<kept<<" after testing and restoring order\n";
}

// Sheet numbers 0..27 are sets of signatures. For 28..34,
// subtract 27 for the set of D,F,E preceding a middle M.
int ink(int u){return u<28?u:u-27+8;}
int lateM(int c,int m){return m==2?c:m==0||!c?c+8:c+27;}
struct Classes{
    int parent[35],common[35];
    Classes(){for(int i=0;i<35;i++){parent[i]=i;common[i]=ink(i);}}
    int root(int x){while(parent[x]!=x)x=parent[x];return x;}
    void bind(int l,int r){
        int a=root(l),b=root(r);
        parent[b]=a;
        common[a]&=common[b];
    }
};
// Verify the upper bounds at equality. On each schedule collect
// the literal answers needed for delivery to its own address.
using Need = array<int,7>;
bool passes(const string& book,const string& visible){
    array<Need,72> test{};
    for(int j=0;j<72;j++){
        int c=j/9,m=j/3%3,t=j%3;
        int sign[7]={m==0,t==0,c&1,(c>>1)&1,c>>2,m==1,t==1};
        int author[7]={3,4,0,1,2,3,4};
        int now=0;
        for(int l=0;l<7;l++){
            int k=author[l];
            if(now>>k&1) continue;
            int row=l==6?lateM(c,m):now;
            // T's earlier view is always empty. M's is too.
            int q=(book[j]=="DFEMT"[k]?33:1)+(visible[row]-65);
            test[j][l]=sign[l]?q:-q;
            if(sign[l]) now|=1<<k;
        }
        for(int i=0;i<j;i++){
            bool clash=false;
            for(int l=0;l<7;l++)
                clash|=test[j][l]&&test[i][l]==-test[j][l];
            if(!clash) return false;
        }
    }
    return true;
}
struct Prize{
    int top=-1;
    vector<pair<string,string>> winners;
    void keep(int n,const Book& b,const string& s){
        if(n>top){top=n;winners.clear();}
        winners.emplace_back(describe(b),s);
    }
    void report(){
        set<string> shapes;
        for(auto& [b,s]:winners){
            assert(passes(b,s));
            shapes.insert(s);
            cout<<b<<" ";
            for(int v:s)cout<<"0123456789abcdefghijklmnopqrstuv"[v-65];
            cout<<"\n";
        }
        cout<<"Best "<<top<<", books "<<winners.size()<<", patterns "<<shapes.size()<<"\n";
    }
};
Prize orderOnly,sheet,monotone;
int weight[35];
void weigh(){
    for(int c=0;c<8;c++) for(int m=0;m<3;m++) for(int t=0;t<3;t++){
        weight[0]++; weight[(m==0)*8]++;
        int first=8*(m==0)+16*(t==0);
        for(int k=0;k<3;k++) weight[first+(c% (1<<k))]++;
        if(m) weight[c+16*(t==0)]++;
        if(t) weight[lateM(c,m)]++;
    }
}
void check(const Book& b){
    Classes g;
    g.bind(0,8);
    for(int m=0;m<3;m++) for(int t=0;t<3;t++){
        auto& s=b[m][t];
        int first=8*(m==0)+16*(t==0);
        // First decisions by D,F,E.
        for(int k=0;k<3;k++) for(int i=0;i<5;i++){
            int mark=1<<i;
            if(i<3&&i>=k) continue;
            if(first&mark) continue;
            unsigned seen=switches(s[i],k);
            while(seen){
                int c=countr_zero(seen);
                int u=first+c%(1<<k);
                g.bind(u,u|mark);
                seen&=seen-1;
            }
        }
        if(m==1) for(int i=0;i<5;i++) if(i<3||(i==4&&t==2)){
            unsigned seen=s[i]^b[2][t][i];
            if(i<3)seen&=low[i];
            while(seen){
                int c=countr_zero(seen);
                int u=c+16*(t==0);
                g.bind(u,u|(1<<i));
                seen&=seen-1;
            }
        }
        if(t==1) for(int i=0;i<3;i++){
            unsigned seen=(s[i]^b[m][2][i])&low[i];
            while(seen){
                int c=countr_zero(seen);
                g.bind(lateM(c,m),lateM(c|(1<<i),m));
                seen&=seen-1;
            }
        }
        if(t==1&&m==2){
            unsigned seen=s[3]^b[m][2][3];
            while(seen){
                int c=countr_zero(seen);
                g.bind(c,c+8);g.bind(c,lateM(c,1));
                seen&=seen-1;
            }
        }
    }
    auto score=[&](Prize& p){
        int n=0;
        for(int s=0;s<35;s++) n+=weight[s]*popcount(unsigned(g.common[g.root(s)]));
        if(n>=p.top){
            string text;
            for(int s=0;s<35;s++) text+=char(65+g.common[g.root(s)]);
            p.keep(n,b,text);
        }
    };
    score(orderOnly);
    for(int s=28;s<35;s++)g.bind(s,ink(s));
    score(sheet);
    bool change;
    do{
        change=false;
        for(int s=27;s>0;s--) for(int v=1;v<32;v*=2) if((s|v)<28&&!(s&v)){
            int& a=g.common[g.root(s)];
            int u=a&g.common[g.root(s|v)];
            if(a!=u){a=u;change=true;}
        }
    }while(change);
    score(monotone);
}
int main(){
    weigh();
    books(check);
    orderOnly.report();sheet.report();monotone.report();
}
~~~

</details>

·

A small thing about your blind. I can tell you exactly how much paste I’ve saved. I still can’t tell who’s going to get up and put the kettle on.

[Counting Cups](counting-cups.md)

Little pip
