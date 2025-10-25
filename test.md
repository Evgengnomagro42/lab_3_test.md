# 3.1 Что выводят программы, если есть ошибки исправьте их:
## a)
### с ошибками
cpp
```
//имя функции надо писать слитно 
int return 5(){
//надо ; в конце строки
 return 5
}
int return8(){
// надо указать возвращаемое значение
 return;
}
// надо ) после (
int main( {
// надо '\n' в конце строки
 std::cout << return5() + return8() << ;
 return 0
}
```
### исправленный
cpp
```
int return5(){
 return 5;
}
int return8(){
 return 8;
}
int main() {
 std::cout << return5() + return8() << '\n';//13
 return 0;
}
```
## b)
### с ошибками
cpp
```
//нельзя ключевое слово в имени функции, параметра и тд, надо ещё что-то дописать
int return() {
 return 5;
// нужна } после блока стейтмена
//нельзя ключевое слово в имени функции,параметра и тд, надо ещё что-то дописать
 int return()
 {
 int k ;
 //компилятор в таком случае принимает только копирующую инициализацию
 k{3};
 return k;
 }
//вторая скобка лишняя 
}
int main(){
//в обеих строчках надо дописать имя функции согласно тому, как были исправлены ранее
// в обеих строчках надо '\n'; в конце строки
 std::cout << return() << 
 std::cout << return() << 
}
```
### исправленный
cpp
```
int return5() {
 return 5;
 }
 int returnk()
 {
 int k ;
 //компилятор в таком случае принимает только копирующую инициализацию
 k=3;
 return k;
 }
int main(){
 std::cout << return5() << '\n';//5
 std::cout << returnk() << '\n';//3
}
```

## c)
### с ошибками
cpp
```
void prints
//допустимо, но нежелательно писать в разных строках имя функции и скобки
()
{
//надо '\n' в конце строки
 std::cout << 'O_o' << ;
}
int main ()
{
//надо '\n'; в конце строкию. std::cout << это лишнее
 std::cout << prints() <<
 return 0;
}
```
### исправленный
cpp
```
void prints()
{
 std::cout << "O_o" << '\n';//O_o
}
int main ()
{
 prints();
 return 0;
}

## d)
### с ошибками
cpp
```
int getNumbers()
{
 return 6;
//это лишнее
 return;
}
int main()
{
// надо )<<'\n(или t)'; чтобы правильно вызвать функцию и разделить в консоли 
// это выведенное значение от следующего, это для всех 3-х строк 
 std::cout << getNumbers(
 std::cout << getNumbers)
 std::cout << getNumbers
 return 0;
}
```
### исправленный
cpp
```
int getNumbers()
{
 return 6;
}
int main()
{
 std::cout << getNumbers();//6
 std::cout << getNumbers();//6
 std::cout << getNumbers();//6
 return 0;
}
```

## e)
### с ошибками
cpp
```
//не обьявлена функция multiply
int main()
{
//в конце строки надо ;
 std::cout << multiply(7, 8)
//надо написать cout<<'\n'; чтобы отделить следующие результаты при необходимости
 return 0;
}
//надо int вместо void, потому что есть return
void multiply(int a)
{
 return a * b
}
//нельзя второй раз писать int main() {}
int main() {
 int x;
 std::cin >> x;
 //можно только const, это константа runtime
 constexpr y(x);
 std::cout << y << std::endl;
return 0;
}
```
### исправленный
cpp
```
int multiply(int, int);
int main()
{
 std::cout << multiply(7, 8);//56
 cout<<'\n';
 int x;
 std::cin >> x;
 const int y(x);
 std::cout << y << std::endl;//ввод пользователя
 return 0;
}
int multiply(int a, int b)
{
 return a * b;
}
```

## f)
### с ошибками
cpp
```
//надо инициализировать VALUE значением
#define VALUE
int main() {
#if (VALUE == 0)
 std::cout << VALUE <<"\n";
#elif (VALUE == 1)
 std::cout << VALUE <<"\n";
//# должна быть на одной строке с директивой
#
elif
 std::cout << VALUE <<"\n";
// надо #endif для закрытия блока директив
}
```
### исправленный
cpp
```
#define VALUE 5
int main() {
#if (VALUE == 0)
 std::cout << VALUE <<"\n";
#elif (VALUE == 1)
 std::cout << VALUE <<"\n";
#else
 std::cout << VALUE <<"\n";//5
#endif 
}
```
## g
### с ошибками
cpp
```
namespace Mix {
enum class Fruits {
 LEMON,
 APPLE
//надо ; после }
}
enum class Colors {
 RED,
 BLACK
//надо ; после }
}
// не надо ; после }
};
int main() {
надо доступ к namespace Mix
 Fruits fruit = Fruits::LEMON;
//с enum class вывод надо преобразовать к типу явно
 std::cout << "MIX\n";
//надо 0 вместо 1
 return 1;
}
```
### исправленный
cpp
```
namespace Mix {
enum class Fruits {
 LEMON,
 APPLE
};
enum class Colors {
 RED,
 BLACK
};
}
int main() {
 Mix::Fruits fruit = Mix::Fruits::LEMON;
//0 или то целочисленное значение,
//какое пользователь даст для LEMON
 std::cout << static_cast<int>(fruit);
 return 0;
}
```
## h)
### с ошибками
cpp
```
namespace DoMath
{
 int subtract(int x, int y)
 {
//нужен знак арифметического действия или побитовой операции
 return x , y;
 }
namespace DoMath
{
 int add(int x, int y)
 {
 return x | y;
 }
}
}
// надо дописать ->int
auto main()
{
// надо дописать DoMath:: перед именем функции
std::cout << DoMath::add(5, 4) << '\n';
// надо дописать DoMath перед именем функции
 std::cout << ::subtract(5, 4) << '\n';
 return 0;
}
```
### исправленный
cpp
```
namespace DoMath
{
 int subtract(int x, int y)
 {
 return x + y;
 }
namespace DoMath
{
 int add(int x, int y)
 {
 return x | y;
 }
}
}
auto main()->int
{
 std::cout << DoMath::DoMath::add(5, 4) << '\n';//5
 std::cout << DoMath::subtract(5, 4) << '\n';//9
 return 0;
}

# 3.2 Чтобы программа cкомпилировалась нужно что-то добавить, нельзя удалять или
комментировать программный код:
int tmp 1;
int main() {
tmp 3;
 std::cout << "Чтобы программа скомпилилась нужно что-то добавить а нельзя удалять
здесь пустые строки или
комментировать
<< std::endl;
 return;
int getNumbers( {
 int tmp = 1;
 return;
}

int tmp = 1;
int getNumbers() {
 return tmp;
}
int main() {
 int tmp = 3;
 cout<<"Глобальная переменная tmp: "<<getNumbers()<<'\n';
 cout<<"Локальная переменная tmp: "<<tmp<<'\n';
 cout<<"zzz \":)\" Чтобы программа скомпилилась нужно что-то добавить а нельзя удалять\n"
       " здесь пустые строки или \n"
"комментировать\n"<<endl;
              return 0;
}
