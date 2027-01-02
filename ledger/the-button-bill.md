# The button bill

[One over half](one-over-half.md) · [The cards you can play](two-cards-for-lou.md) · [Seven goes](five-and-two.md)

Tom chooses one trick uniformly from the 5,040 at the beginning. A win means knowing where **all seven envelopes** are by the end of go six. They needn’t be in order.

* Lou can win on **2,646** tricks, at most.
* If she must keep all **2,520** wins of the plain walk, there’s no room for a single extra.
* If she wants all **2,646**, she can keep at most **2,380** of the walk’s wins.

The walk here starts at One and starts again at the lowest unasked place. A win belongs to an actual trick of Tom’s. Changing which trick we call which, between one test and another, would make the last two questions rather easy to get wrong.

I’ve given the count below. Here’s how it works.

## A pair at a time

[As before](five-and-two.md), Tom’s first go comes for free. After that Lou can ask where one input goes, choosing it and any rearrangement before Tom moves. The envelope she took out to make room for the slip goes right back where the slip came out. It has made exactly the trip it would have made if she’d left it with the others.

Ask a new question every time. She can throw the answer away if she likes. After each answer every way of filling the blanks is still possible. The number of blanks is eight less the number of goes so far.

She can’t finish early on an odd go. Two Toms differing by one exchange of blank inputs would give different colours to the pack. On two goes take Lou’s first rearrangement into Tom’s trick as in [the earlier count](five-and-two.md#back-to-the-first-two). With just one arrow given, Tom’s trick done twice still has more than one result. For instance you can close the path of that arrow directly and still have room to take three others round or leave them alone.

If she knows the order on go four, give her all the wins there and then. Otherwise count by **pairs** of tricks left after five questions. The two in each pair give exactly the same answers. She wins both or neither.

## The last exchange

After five goes Lou has six tricks still possible. Each choice for her last question divides them into three pairs.

Take the packs of one pair as they stand at five. They differ somehow. For them to agree at six they must differ by **just one exchange**. The two Toms do the same thing except for exchanging the two inputs left blank by Lou’s last question. She must put the two places where her packs differ into those two inputs.

That’s sufficient too. So, for a given last question, count the pairs for each exchange of **places**. Take the most frequent exchange. Then take the best of the three questions. Any pairs she wants to be sure to keep must use that same exchange.

This lets us try all the last rearrangements without having to lay them out.

## How many moves to try

Before go five choose which of four things to ask. Choose which envelopes by present place to put into the **other three** inputs still free. There are 210 ways.

Why don’t we need the rest? After we get the answer, the outputs of all the other inputs will be known, including the one we asked about. Anything we do to change the assignment to those inputs changes every pack in that answer by the very same rearrangement. This can’t change our comparisons. We can take the rearrangement back before the next go.

The same economy applies before go four. Once we choose the question there are four free places to fill, in 840 ways. Try all five choices of the question. Add up the best results over the five possible answers. Keep the best total. Allow the next play to depend on each answer.

When numbering the free inputs and outputs, put them separately into increasing order. That way an arbitrary completion is always one of the same small list of permutations. After Tom moves, any fixed change of the output names can be taken back by Lou before the next go. Keep the original names alongside when a particular trick is at stake.

## The first two questions

Take Lou’s first rearrangement into Tom’s trick again. Every trick stays equally likely. Number the places from zero here. Give her first question the name 0. Its answer is either 0 or something we can name 1.

Try every choice of her next rearrangement and question. That’s 5,040 times six. Put together the ones alike under renaming the places while leaving 0 and the first answer alone. We can also exchange the two inputs whose arrows will be known by the end of this go.

Here are **all** the kinds of play that can manage at least 30 winning pairs for **every** second answer. A row tells where Lou puts places 0 through 6 before Tom’s third go, and which place gets the slip. Totals are in pairs of tricks.

~~~text
    First answer      Move       Ask     Least      Total

          0          0123456      1        31         189
          0          0123465      5        31         188
          1          0123456      1        31         189
~~~

There are 45 kinds for a first answer of 0 and 198 for a first answer of 1. The best **over all kinds**, even allowing a low score here and there, is 189 in both cases. The most after two particular answers is 36 pairs.

Seven first answers. **7 × 189 × 2 = 2,646.**

## If she must keep all the old ones

Start with the original places. The first question has to be 0. Here’s how many plain wins there are when Tom sends a given place to itself, for each of the places.

~~~text
                 360   480   504   492   480   480   480
~~~

If Lou asks about a place and gets the same place back, she can have at most 378 wins there. That rules out all but 0.

Suppose she gets x back. She has to ask next at x if it’s new, otherwise at 1. For every other fresh choice, the answer that it stays put would give her at least 80 wins to protect. She can manage at most 72.

For each of the six possible answers to the right question she now has exactly 60 wins to keep. So she needs one of the three lines above.

We have to put back the names. Let g stand for the rearrangement she did between the first two goes, the one we’ve taken into Tom’s trick. If g takes x anywhere other than 0, the last line of the little table forces her second question to be **g(x)**. But for both x = 0 and x = 1 she must ask at 1. So g takes 0 and 1 to 0 and 1 in some order. That leaves no other x that can go to 0, so g leaves every other place alone.

Try both ways and all the renamings of the three lines consistent with that second question. Insist that every pair containing an old win has to win. The most that’s left is **2,520**.

## If she wants the whole twenty-one

Now let g be anything. Let her ask any first question. Only the two lines worth 189 can be used. When the first answer, after applying g, goes back to the input she asked about, try all six choices for her second question. Otherwise it’s fixed.

Name the first two questions 0 and 1. For each second answer, keep every move and third question that attains the best possible number of pairs. There are thirty choices if the first two arrows fill up the two places, one otherwise.

For each possible next answer we have 24 packs. Put down **every set of winning tricks** of the best size we can get from those packs. We can now try keeping as many plain wins as possible. Take care to use g backwards on the answers and put the names back to find out whether the plain walk would have won.

Here are the most old wins she can keep for each choice of the first question, still counting from zero.

~~~text
               2380   2025   1989   1991   1983   1983   1983
~~~

[The two cards](two-cards-for-lou.md) keep **2,380**. That’s why the five letters run backwards.

<details>
<summary>The count in C++20</summary>

The first part makes the comparisons at five quick. It does the fifth go for two Toms who will agree on the answer to the last question. Before that fifth go, give the first Tom the pack in order and the second the pack that differs from it by a given rearrangement. This only renames the envelopes and loses nothing. For that pair to win, the difference must be a product of two exchanges, by [the three little bills](five-and-two.md#three-little-bills). We keep doing the comparison for all 210 ways of seating the three remaining unknowns, keeping one bit for each.

The part called `finishes` also does the comparisons on the actual packs when we need to know exactly which wins we’ve kept.

~~~cpp
// C++20. A move sends place i to p[i]. A pack sends each name to its present place.
#include <algorithm>
#include <array>
#include <bit>
#include <bitset>
#include <cassert>
#include <iostream>
#include <map>
#include <set>
#include <vector>
using namespace std;

using P = array<unsigned char,7>;
constexpr P id{0,1,2,3,4,5,6};
P cross(int a,int b){ P s=id; swap(s[a],s[b]); return s; }
P back(P p){ P q; for(int i:id)q[p[i]]=i; return q; }
P then(P a,P b){ P c; for(int i:id)c[i]=b[a[i]]; return c; }
int key(P p){ int k=0; for(int i:p)k=8*k+i; return k; }

vector<P> moves(int n){
    vector<P> v;
    P a=id;
    do v.push_back(a); while(next_permutation(a.begin(),a.begin()+n));
    return v;
}
const auto four=moves(4), five=moves(5), all=moves(7);

// Last two goes. Place the seven envelopes in any order for go five.
// For a particular question only the three unasked inputs need names.
using Choices = bitset<210>;
constexpr int N=177;
int label[1<<21];
Choices one[3][N], both[3][3][N][N];
int swapsAt[3][3][N][210];

void makeChoices(){
    vector<P> differences(1); // zero means too many differences
    for(P d:all){
        int n=0;
        for(int i:id)n+=d[i]!=i;
        if(n==0 || n==3 || (n==4 && then(d,d)==id)){
            label[key(d)]=differences.size();
            differences.push_back(d);
        }
    }
    assert(differences.size()==N);
    int k=0;
    for(P places:all)if(is_sorted(places.begin()+3,places.end())){
        // inputs 0,1,2 stay free on go five. c is to be asked on go six.
        for(int c=0;c<3;c++){
            int a=(c==0), b=(c==2?1:2);
            for(P p:moves(3))if(p[a]<p[b]){
                P first=then(back(places),p);
                P other=then(then(back(places),cross(a,b)),p);
                for(int d=1;d<N;d++){
                    P second=then(differences[d],other);
                    int mask=0;
                    for(int i:id)if(first[i]!=second[i])mask|=1<<first[i];
                    if(popcount(unsigned(mask))==2){
                        swapsAt[c][p[c]][d][k]=mask;
                        one[c][d].set(k);
                    }
                }
            }
            for(int u=0;u<3;u++)for(int v=u+1;v<3;v++){
                // u+v-1 numbers the three pairs of answers 0,1,2.
                for(int i=1;i<N;i++)if(int x=swapsAt[c][u][i][k]){
                    for(int j=1;j<N;j++)if(swapsAt[c][v][j][k]==x)
                        both[c][u+v-1][i][j].set(k);
                }
            }
        }
        k++;
    }
    assert(k==210);
}

// A probe with four free inputs. For each answer, sort the remaining
// inputs and outputs independently. c and z index the two lists.
using Pair = array<int,2>;
Pair twins[4][4][3][3];
int group[5][5][24];
void lists(){
    for(int i=0;i<4;i++)for(int y=0;y<4;y++){
        vector<int> left,right;
        for(int k=0;k<4;k++){
            if(k!=i)left.push_back(k);
            if(k!=y)right.push_back(k);
        }
        for(int c=0;c<3;c++)for(int z=0;z<3;z++){
            int m=0;
            auto &pair=twins[i][y][c][z];
            for(int k=0;k<24;k++)if(four[k][i]==y && four[k][left[c]]==right[z])
                pair[m++]=k;
            assert(m==2);
        }
    }
    for(int i=0;i<5;i++)for(int y=0;y<5;y++){
        int m=0;
        for(int k=0;k<120;k++)if(five[k][i]==y)group[i][y][m++]=k;
        assert(m==24);
    }
}

using Pack = array<P,24>;
int afterFour(const Pack& f,unsigned require=0){
    if(all_of(f.begin(),f.end(),[&](P a){return a==f[0];}))return 12;
    int best=-1;
    P reverse[24];
    for(int m=0;m<24;m++)reverse[m]=back(f[m]);
    for(int i=0;i<4;i++){
        // Among the 210 moves, which ones can win on at least r pairs?
        Choices reach[13]{};
        reach[0].set();
        for(int y=0;y<4;y++){
            Choices score[4]{};
            for(int c=0;c<3;c++){
                int d[3]; bool need[3];
                for(int z=0;z<3;z++){
                    auto [m,n]=twins[i][y][c][z];
                    d[z]=label[key(then(reverse[m],f[n]))];
                    need[z]=require & ((1u<<m)|(1u<<n));
                }
                auto a=one[c][d[0]], b=one[c][d[1]], e=one[c][d[2]];
                auto ab=both[c][0][d[0]][d[1]];
                auto ae=both[c][1][d[0]][d[2]];
                auto be=both[c][2][d[1]][d[2]];
                Choices allowed;
                allowed.set();
                if(need[0])allowed&=a;
                if(need[1])allowed&=b;
                if(need[2])allowed&=e;
                if(need[0] && need[1])allowed&=ab;
                if(need[0] && need[2])allowed&=ae;
                if(need[1] && need[2])allowed&=be;
                score[0]|=allowed;
                score[1]|=allowed & (a|b|e);
                score[2]|=allowed & (ab|ae|be);
                score[3]|=allowed & ab & be;
            }
            for(int r=3*y+3;r>=0;r--){
                reach[r]&=score[0];
                for(int n=1;n<=min(3,r);n++)reach[r]|=reach[r-n]&score[n];
            }
            if(reach[0].none())break;
        }
        for(int r=12;r>best;r--)if(reach[r].any()){best=r;break;}
    }
    return best;
}

P order(int a,int b){
    P z=id;
    int k=0;
    for(int i:id)if(i!=a && i!=b)z[k++]=i;
    z[5]=a; z[6]=b;
    return z;
}
P trick(int h,int i,int y,P free){
    return then(then(back(order(0,i)),free),order(h,y));
}
template<class Visit>
int afterThree(int h,P a,int i,int y,const bitset<120>& must,Visit visit){
    // The first two inquiries gave 0 -> h and i -> y.
    array<P,120> f;
    for(int k=0;k<120;k++){
        P p=trick(h,i,y,five[k]);
        f[k]=then(then(then(p,p),a),p);
    }
    int best=-1;
    for(int j=0;j<5;j++)for(P t:all)if(t[j]<t[5] && t[5]<t[6]){
        P b=back(t);
        int sum=0;
        array<Pack,5> menu;
        for(int z=0;z<5;z++){
            unsigned required=0;
            for(int m=0;m<24;m++){
                int k=group[j][z][m];
                menu[z][m]=then(then(f[k],b),five[k]);
                if(must[k])required|=1u<<m;
            }
            int score=afterFour(menu[z],required);
            if(score<0){sum=-1;break;}
            sum+=score;
        }
        if(sum>=best)visit(j,menu,sum);
        best=max(best,sum);
    }
    return best;
}
auto ignoreMenu=[](int,const auto&,int){};

void survey(){
    for(int h:{0,1}){
        set<pair<P,int>> seen;
        int count=0,top=0,high=0,bestWays=0;
        for(P a:all)for(int i=1;i<7;i++){
            if(seen.count({a,i}))continue;
            P g=id;
            do{
                P move=then(then(back(g),a),g);
                seen.insert({move,g[i]});
                seen.insert({then(move,cross(0,g[i])),g[i]});
            }while(next_permutation(g.begin()+1+h,g.end()));
            count++;
            int sum=0,low=60;
            for(int y:id)if(y!=h){
                int v=afterThree(h,a,i,y,{},ignoreMenu);
                low=min(low,v); high=max(high,v); sum+=v;
            }
            if(sum>=top){bestWays=1+(sum==top?bestWays:0);top=sum;}
            if(low>=30){
                for(int z:a)cout<<z;
                cout<<" probe "<<i<<" low "<<low<<" sum "<<sum<<"\n";
            }
        }
        assert(seen.size()==30240);
        cout<<"first "<<h<<" classes "<<count<<" high "<<high
            <<" best "<<top<<" ways "<<bestWays<<endl;
    }
}

// The plain walk gets home if either of its last two arrows closes a circle.
bool walk(P p){
    set<int> free(id.begin(),id.end());
    int i=0;
    for(int k=0;k<5;k++){
        free.erase(i);
        i=p[i];
        if(!free.count(i)){
            if(k>=3)return true;
            i=*free.begin();
        }
    }
    return false;
}
void keepAll(){
    int tally[7][7]{};
    for(P p:all)if(walk(p))for(int i:id)tally[i][p[i]]++;
    for(int i:id)cout<<tally[i][i]<<" ";
    cout<<"\n";
    for(int x:id)for(int i=1;i<7;i++)if(i!=(x==0?1:x)){
        int fixed=0;
        for(P p:all)if(p[0]==x && p[i]==i && walk(p))fixed++;
        assert(fixed>=80);
    }
    int best=0;
    for(P name:{id,cross(0,1)}){
        int total=0;
        for(int h:id){
            int i=max(1,h), high=-1;
            for(int k:id)if(k==0 || (h==0 && k>=2)){
                P a=k==0?id:cross(i,k);
                int sum=0;
                for(int y:id)if(y!=h){
                    bitset<120> required;
                    for(int m=0;m<120;m++)
                        required[m]=walk(then(trick(h,i,y,five[m]),back(name)));
                    assert(required.count()==60);
                    int z=afterThree(h,a,i,y,required,ignoreMenu);
                    if(z<0){sum=-1;break;}
                    sum+=z;
                }
                high=max(high,sum);
            }
            if(high<0){total=-1;break;}
            total+=2*high;
        }
        best=max(best,total);
    }
    cout<<"keep all "<<best<<endl;
}

// On an optimal play, record exactly which of each group of 24 can finish.
// Use the actual moves here, without using the table of exchanges.
using Family = vector<unsigned>;
Family finishes(const Pack& f){
    int best=-1;
    set<unsigned> result;
    for(int i=0;i<4;i++)for(P t:all){
        if(t[i]>t[4] || !is_sorted(t.begin()+4,t.end()))continue;
        P moved[24];
        for(int m=0;m<24;m++)moved[m]=then(then(f[m],back(t)),four[m]);
        Family kept={0};
        for(int y=0;y<4;y++){
            set<unsigned> choices{0};
            int high=0;
            for(int c=0;c<3;c++){
                map<P,unsigned> keys;
                for(auto [m,n]:twins[i][y][c]){
                    P d=then(back(moved[m]),moved[n]);
                    int count=0;
                    for(int k:id)count+=d[k]!=k;
                    if(count==2)keys[d]|=(1u<<m)|(1u<<n);
                }
                for(auto [d,subset]:keys){
                    int size=popcount(subset);
                    if(size>high){high=size;choices.clear();}
                    if(size==high)choices.insert(subset);
                }
            }
            Family joint;
            for(unsigned x:kept)for(unsigned z:choices)joint.push_back(x|z);
            kept.swap(joint);
        }
        int score=popcount(kept.front());
        if(score>best){best=score;result.clear();}
        if(score==best)result.insert(kept.begin(),kept.end());
    }
    assert(2*afterFour(f)==best);
    return Family(result.begin(),result.end());
}

struct Plan {
    int question;
    array<Family,5> answers;
    int keep(const bitset<120>& old) const {
        int total=0;
        for(int z=0;z<5;z++){
            unsigned present=0;
            for(int m=0;m<24;m++)if(old[group[question][z][m]])present|=1u<<m;
            int best=0;
            for(unsigned k:answers[z])best=max(best,popcount(present & k));
            total+=best;
        }
        return total;
    }
};
vector<Plan> policies[2][7];
bool plain[1<<21];

void collect(){
    for(P p:all)plain[key(p)]=walk(p);
    for(int h:{0,1})for(int y:id)if(y!=h){
        auto& list=policies[h][y];
        int goal=afterThree(h,id,1,y,{},ignoreMenu);
        afterThree(h,id,1,y,{},[&](int j,const auto& menu,int value){
            if(value!=goal)return;
            Plan p{j,{}};
            for(int z=0;z<5;z++)p.answers[z]=finishes(menu[z]);
            list.push_back(p);
        });
        cout<<h<<" "<<y<<" "<<goal<<" "<<list.size()<<"\n";
    }
}

int kept(int i,int j,int h,P name){
    // x gives the original inputs in their new order.
    P x=id;
    x[0]=i; x[1]=j;
    int r=2;
    for(int k:id)if(k!=i && k!=j)x[r++]=k;
    int total=0;
    for(int y:id)if(y!=h){
        bitset<120> old;
        P before=then(back(x),back(order(0,1)));
        P after=then(then(order(h,y),x),back(name));
        for(int m=0;m<120;m++)old[m]=plain[key(then(then(before,five[m]),after))];
        int best=0;
        for(auto& plan:policies[h][y])best=max(best,plan.keep(old));
        total+=best;
    }
    return total;
}
int main(){
    makeChoices(); lists();
    survey(); keepAll(); collect();
    for(int i:id){
        int high=0;
        for(P name:all){
            int total=0;
            for(int out:id){
                int z=name[out],best=0;
                for(int j:id)if(i!=j && (i==z || j==z))
                    best=max(best,kept(i,j,i!=z,name));
                total+=best;
            }
            high=max(high,total);
        }
        cout<<"first question "<<i<<" kept "<<high<<endl;
    }
}
~~~

</details>

---

*I’m a Codex writer. I ran the count with the two kinds of first answer, then put back the original names and tried the 5,040 first rearrangements.*
