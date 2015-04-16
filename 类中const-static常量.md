class中的专属常量：为了将常量的作用域(const)限制于class内，必须让它成为class的一个成员(member)；而为了确保此常量至多只有一份实体，必须让它成为一个static成员：

    `class GamePlayer
    {
    private:
        static const int NumTurns = 5;       //常量声明式
        int scores[NumTurns];                //使用该常量
    };`

然而此处是NumTurns的声明式，而非定义式。通常c++要求你对你所使用的任何东西提供一个定义式，但如果它是个class专属常量又是static，则需特殊处理。在类的实现文件中，提供定义式如下：

`const int GamePlayer::NumTurns;          //NumTurns的定义，由于class常量已在声明中获得初值，因此此处定义时不可以再设初值`

问题一：旧式编译器也许不支持上述语法，它们不允许static成员在声明式上获得初值。如果编译器不支持上述语法，可将初值放在定义式：

`class GamePlayer`
`{`
`private:`
    `static const int NumTurns;       //static class常量声明式`
    `......`
`};`
`const int GamePlayer::NumTurns = 1;  //static class常量定义位于实现文件内`

问题二：class编译期间需要一个class常量值，例如在上述的GamePlayer::scores的数组声明式中，编译器必须坚持在编译期间知道数组的大小。这个时候，不允许static class常量在class内部初值设定，可改用所谓的"the enum hack"补偿做法，其理论基础是：一个属于枚举类型的数值可以权充ints被使用。于是GamePlayer可定义如下：

`class GamePlayer`
`{`
`private:`
    `enum { NumTurns = 5 };       //the enum hack,令NumTurns成为5的一个记号名称`
    
    `int scores[NumTurns];        //这就没问题了`
`};`

`class test
{
private:
    int a;
}`