# 41343113 Homework 1 報告
## 1.解題說明
### 作業一：題目要求 (Homework 1)

* **Problem 1:** 實作遞迴與非遞迴的 Ackermann 函數。
* **Problem 2:** 實作遞迴生成集合的所有子集合。
### 解題策略 
#### (1) Ackermann 函數 — 遞迴
- **1.問題描述：**
  本題要求遞迴實現 Ackermann 函數
  |函數定義|條件|
  |:---:|:---:|
  | $A(m, n) = n + 1$|**$m=0$**|
  |$A(m,n)=A(m-1,1)$|**$n=0$**|
  |$A(m,n)=A(m-1,A(m,n-1))$|**$otherwise$**|
- **2.解題思路：**
  - 由於輸出的增長速度超級快 使用unsigned long long
  - 當m=0時返回n+1作為遞迴結束條件
  - 主程式呼叫遞迴函式，並輸出遞迴回傳數值
#### (2) Ackermann 函數 — 非遞迴
- **1.問題描述：**
  本題要求非遞迴方法實現 Ackermann 函數
  |函數定義|條件|
  |:---:|:---:|
  | $A(m, n) = n + 1$|**$m=0$**|
  |$A(m,n)=A(m-1,1)$|**$n=0$**|
  |$A(m,n)=A(m-1,A(m,n-1))$|**$otherwise$**|
- **2.解題思路：**
  - 由於輸出的增長速度超級快 使用unsigned long long
  - 已知Ackmann m 的規則
    - when m=0 Ackmann(m,n)= $n+1$ 
    - when m=1 Ackmann(m,n)= $n+2$
    - when m=2 Ackmann(m,n)= $2n+3$
    - when m=3 Ackmann(m,n)= $2^{n+3}-3$
    - when m=4 Ackmann(m,n)= $2↑↑(n+3)-3$ (超指數成長)
  - when (m>5) or (m=5 and n>0) or (m=4 and n>1) unsigned long long 必定溢位 [參考Ackmann wiki](https://en.wikipedia.org/wiki/Ackermann_function)
  - <img width="1518" height="760" alt="image" src="https://github.com/user-attachments/assets/98d7c9fb-8f8b-4a6e-b5d5-f3ee4499a685" />

#### (3) 子集合生成 — 遞迴
- **1.問題描述：**
  本題要求使用遞迴來生成一個集合的所有子集合
- **2.解題思路：**
  - 由於輸出的增長速度超級快 使用unsigned long long
  
---
## 2.程式實作
#### (1) Ackermann 函數 — 遞迴
``` c++
#include <iostream>
using namespace std;
unsigned long long Ack(unsigned long long m,unsigned long long n){
    if(m==0)
        return n+1; //遞迴結束條件
    if(n==0)
        return Ack(m-1,1);
    return Ack(m-1,Ack(m,n-1));
}
int main(){
    int m,n;
    while(cin>>m>>n)
        cout<<Ack(m,n)<<'\n';
}
```
#### (2) Ackermann 函數 — 非遞迴
``` c++
#include <iostream>
using namespace std;
unsigned long long ullpow(int b,int exp){ //由於pow return double 必須寫一個ullpow來用
    unsigned long long ans=1;
    unsigned long long B=(unsigned long long)b;
    unsigned long long EXP=(unsigned long long)exp;
    while(EXP){
        if (EXP&1) 
            ans*=B;
        B*=B;
        EXP>>=1;
    }
    return ans;
}
unsigned long long Ack(int m,int n){
    if(m==0) 
        return n+1;
    if(m==1) 
        return n+2;
    if(m==2) 
        return 2*n+3;
    if(m==3)  
        return ullpow(2,n+3)-3;
    if(m==4) {
        if(n== 0)
          return 13; //A(4,0)=13
        if(n==1)
          return 65533; //A(4,1)=2^16-3=65533
    }
    if (m==5 && n==0)
        return 65533; //A(5,0)=65533
    return 0; //超過範圍或溢位
}
int main(){
    int m,n;
    while(cin>>m>>n)
        cout<<Ack(m,n)<<'\n';
}
```
#### (3) 子集合生成 — 遞迴
---
## 3.效能分析
#### (1) Ackermann 函數 — 遞迴
- **1.時間複雜度**
- **2.空間複雜度**
#### (2) Ackermann 函數 — 非遞迴
- **1.時間複雜度**
- **2.空間複雜度**
#### (3) 子集合生成 — 遞迴
- **1.時間複雜度**
- **2.空間複雜度**
---
## 4.測試與驗證
#### (1) Ackermann 函數 — 遞迴
|測試案例|輸入參數 $m$|輸入參數 $n$|預期輸出|實際輸出|
|----------|--------------|----------|----------|----------|
|測試一|$m=0$|$n=1$|2|2|
|測試二|$m=1$|$n=1$|3|3|
|測試三|$m=2$|$n=1$|5|5|
|測試四|$m=3$|$n=1$|13|13|
|測試五|$m=3$|$n=12$|32765|32765|
|測試六|$m=3$|$n=13$|65533|異常拋出|
|測試七|$m=4$|$n=1$|65533|異常拋出|
|測試八|$m=-1$|$n=0$|異常拋出|異常拋出|
|測試九|$m=0$|$n=-1$|異常拋出|異常拋出|
#### (2) Ackermann 函數 — 非遞迴
|測試案例|輸入參數 $m$|輸入參數 $n$|預期輸出|實際輸出|
|----------|--------------|----------|----------|----------|
|測試一|$m=0$|$n=1$|2|2|
|測試二|$m=1$|$n=1$|3|3|
|測試三|$m=2$|$n=1$|5|5|
|測試四|$m=3$|$n=1$|13|13|
|測試五|$m=3$|$n=61$|18446744073709551613|18446744073709551613|
|測試六|$m=3$|$n=62$|36893488147419103229|18446744073709551613(溢位)|
|測試七|$m=4$|$n=1$|65533|65533|
|測試八|$m=4$|$n=2$|0(超過範圍)|0(超過範圍)|
|測試九|$m=5$|$n=0$|65533|65533|
|測試十|$m=5$|$n=1$|0(超過範圍)|0(超過範圍)|
|測試十一|$m=-1$|$n=0$|0(超過範圍)|0(超過範圍)|
|測試十二|$m=0$|$n=-1$|0(超過範圍)|0(超過範圍)|
#### (3) 子集合生成 — 遞迴

---
## 5.申論及開發報告
#### (1) Ackermann 函數 — 遞迴
#### (2) Ackermann 函數 — 非遞迴
#### (3) 子集合生成 — 遞迴
---
