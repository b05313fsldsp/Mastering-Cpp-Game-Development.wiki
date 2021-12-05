Welcome to the Mastering-Cpp-Game-Development wiki! -C++




```
$ pointer

#include <iostream>
using namespace std;

int main()
{
    int x, *p;
    int *ptr = new int(3); // You should only ever delete memory that has been allocated with new.

    p = &x;
    cin>>x;
    cout<<"x is 0x"<<hex<<&x<<endl;
    cin.ignore();
    cout<<"the pointer to x address is ox"<<hex<<p<<endl;
    cout<<"*p=x="<<*p<<endl;
    cout<<"*ptr"<<*ptr<<endl;
    cin.get();

    delete ptr; // Segmentation fault (core dumped)
    
    return 0;
}



```
$ call back 

#include <iostream>
using namespace std;


typedef void (*CALLBACK) (char*);

typedef struct _tagObject
{
    CALLBACK cb;
}obj;

void FunA (char*);
void FunB (char*);

void FunA(char *pParam)
{
    char *str = (char*)pParam;
    // printf("Here is Func 'A' \n");
    cout << "Here is Func 'A' " << endl;
}
void FunB(char *pParam)
{
    char *str = (char*)pParam;
    // printf("Here is Func 'B' \n");
    cout << "Here is Func 'B' " << endl;

}
void RegisterCallBackFunction (obj *pObj , CALLBACK cb)
{
    pObj->cb = cb ;
    // printf ("pObj->cb:0x%x \n" , pObj->cb);
    cout << "pObj->cb:0x"<< hex << pObj->cb << endl;

}

void ObjectCall(obj*pObj)
{
    pObj->cb("hello");
    // cout << "Eric Callback Function Test " << endl;
}

int main()
{
    //1.首先，我們有兩個人 (A先生 , B先生)
    obj objA, objB ; 
    
    //2.我們註冊電話號碼
    RegisterCallBackFunction(&objA,FunA);
    RegisterCallBackFunction(&objB,FunB);

    //3.我們選擇要撥號給誰
    int sel;
    do 
    {
        printf("Please Enter an integer to Call your friend (1-2) \n");
        cin>> sel;        //看要找誰
        switch (sel)
        {
        case 1:
            ObjectCall(&objA) ;            //4.我們要找A先生
            break;
        case 2:
            ObjectCall(&objB) ;            //4.我們要找B先生
            break;
        default:
            printf("查無此人\n");
            break;
        }
    } while (sel<3);
    printf("Bye\n");
}


```
$ call back - multy parameters

#include <iostream>
using namespace std;

// (*FuncPtr)()
static int (*FunPtr)(int, int);

// function 1
int Add(int a, int b){
    return (a+b);
}

// function 2
int Mul(int a, int b){
    return (a*b);
}


// FuncPtr funs [] = { Add,  Mul};
// int funs [] = { Add,  Mul };

int main() {
    int x = 3,y = 5;
    FunPtr =Add;
    cout << FunPtr(x, y)<<endl;
    FunPtr =Mul;
    cout << FunPtr(x, y)<<endl;
    
    return 0;
}

```

$ version 2 - call back

#include <iostream>
using namespace std;

// (*FuncPtr)()
typedef void (*FuncPtr)();

// function 2
void showEnglish(){
    cout << "Welcome to English class." <<endl;
}

// function 1
void showChinese(){
    cout << "Welcome to Chinese class." <<endl;
}

// error - function 3
void errShowMessage(){
    cout << "No class provided." << endl;
    // return 2;
}

FuncPtr funs [] = { showChinese,  showEnglish, errShowMessage };


int gsel;
void delFunPtr(int sel){
   FuncPtr funPtr;
   funPtr = funs[sel-1];

   delete &funPtr;
}

void TestFunPtr(){
    FuncPtr funPtr;
    cout <<"1)Chinese  2)English 3)Other"<< endl;

    while(1){
     scanf("%d",&gsel);
     // try here 1205-2021
     if(gsel>2){
        gsel=3;
        // break; 
       
     }
     funPtr = funs[gsel-1];

     break;
   }
   
   funPtr();
  

   // delete &funPtr;
}

int main() {
    cout << "Hello World6!" << endl;
    TestFunPtr();
    return 0;
}


$ call back 
// (*FuncPtr)()
typedef void (*FuncPtr)();

// function 1
void showEnglish(){
    cout << “Welcome to English class.” <<endl;
}

// function 2
void showChinese(){
    cout << “Welcome to Chinese class.” <<endl;
}

FuncPtr funs [] = { showChinese,  showEnglish};

void TestFunPtr(){
    int sel;
   FuncPtr funPtr;
   cout <<”1)Chinese  2)English “<< endl;
   if (sel>2) break;
    funPtr = funs[sel-1];
   funPtr();
}

int main(){
    TestFunPtr():
retur 0;
}

```
$ top-down (main followed by the functions calls)

// void Binky(int num);
void Binky(int num){
    for(int I = 0; I < num ; i++)
    cout << “Hello!” << endl;
}

// Winky()
int  Winky(){
   cout << “Enter your favorite number: “;
   return GetItntger();
}

//

intmain(){
  int val =  Winky();
   Binky(val);
   return 0;
}



```

val = double(num)

```
$ Template

#include <iostream>
using namespace std;

template <class T>
class XYZ
{
public:
    void putPri();
    static T ipub;
private:
    static T ipri;
};

template <class T>
void XYZ<T> :: putPri()
{
    cout <<ipri++ << endl;
}

template <class T> T XYZ<T>::ipub = 1;
template <class T> T XYZ<T>::ipri =1.2;


int main() {
    cout << "Hello World3!" << endl;
    XYZ<int> aaa;
    XYZ<float> bbb;

    aaa.putPri();
    cout <<aaa.ipub <<endl;
    bbb.putPri();
    return 0;
}

```


#include <iostream>

const int NumScores = 4;

double GetScoreAndAverage(int numScores);

int main(){
    cout << “This program averages “ <<  NumScores << “ scores.” << endl;
    double average =  GetScoreAndAverage( NumScores);
    cout << “The average is “ << average << “.”<<endl;
    reture 0;
}

double GetScoreAndAverage(int numScores){
     int sum = 0;
     for(int i= 0; i<   numScores;i++){
         cout << “Netx score? “;
         int nextScore = GetInteger();
         sum +=nextscore;
    }
    return double(sum) /  numScores;
}

```



