# Funkcje C++
**Opracowanie funkcji w C++**

## §1 Ogólnie o funkcjach
Funkcja to blok kodu, który działa tylko wtedy, gdy jest wywołany. 

Do funkcji można przekazać dane, zwane parametrami.

Funkcje służą do wykonywania określonych czynności i są ważne przy ponownym użyciu kodu: Zdefiniuj kod raz i używaj go wiele razy.

### §1.1 Tworzenie funkcji
C++ udostępnia kilka predefiniowanych funkcji, takich jak `main()`, które służą do wykonywania kodu. Ale można także tworzyć własne funkcje, aby wykonywać określone czynności.

Aby utworzyć (zadeklarować) funkcję, należy podać nazwę funkcji, a następnie nawiasy `()`.
```cpp
void myFunction() 
{
  // kod, który ma się wykonać
}
```

**Wyjaśnienie przykładu**
- `myFunction()` to nazwa funkcji
- `void` oznacza, że ​​funkcja nie zwraca wartości
- wewnątrz funkcji, jest kod, który definiuje, co funkcja powinna zrobić

### §1.2 Wywołanie funkcji
Zadeklarowane funkcje nie są wykonywane natychmiast. Są "zachowywane do późniejszego użycia" i zostaną wykonane później, gdy zostaną wywołane.

Aby wywołać funkcję, napisz nazwę funkcji, a następnie dwa nawiasy `()` i średnik `;`

W poniższym przykładzie `myFunction()` służy do drukowania tekstu (akcji), gdy jest wywoływana:
```cpp
// tworzenie funkcji
void myFunction() 
{
  cout << "Zostałem wykonany!";
}

int main() 
{
  myFunction(); // wywołanie funkcji
  return 0;
}
```
**Wyświetli się:**
```cmd
Zostałem wykonany!
```
Funkcję można wywoływać wielokrotnie:
```cpp
void myFunction() 
{
  cout << "Zostałem wykonany!\n";
}

int main() {
  myFunction();
  myFunction();
  myFunction();
  return 0;
}
```
**Wyświetli się:**
```cmd
Zostałem wykonany!
Zostałem wykonany!
Zostałem wykonany!
```

### §1.3 Deklaracja i definicja funkcji
Funkcja C++ składa się z dwóch części:

- **Deklaracja**: typ zwracany, nazwa funkcji i parametry (jeśli występują)
- **Definicja**: treść funkcji (kod do wykonania)
```cpp
void myFunction() // deklaracja
{
  // ciało funkcji (definicja)
}
```
**Uwaga:** Jeśli funkcja zdefiniowana przez użytkownika, taka jak `myFunction()` jest zadeklarowana po funkcji `main()`, wystąpi **błąd**:
```cpp
int main() 
{
  myFunction();
  return 0;
}

void myFunction() 
{
  cout << "Zostałem wykonany!";
}
```
Istnieje jednak możliwość rozdzielenia deklaracji i definicji funkcji – w celu optymalizacji kodu.

Często zobaczysz programy w języku C++, które powyżej mają deklarację funkcji `main()`, a poniżej definicję funkcji `main()`. Dzięki temu kod będzie lepiej zorganizowany i łatwiejszy do odczytania:
```cpp
// deklaracja funkcji
void myFunction();

// funkcja główna – main()
int main() 
{
  myFunction();  // wywołanie funkcji
  return 0;
}

// definicja funkcji
void myFunction() 
{
  cout << "Zostałem wykonany!";
}
```

## §2 Parametry funkcji
### §2.1 Parametry i argumenty
Informacje mogą być przekazywane do funkcji jako parametr. Parametry działają jako zmienne wewnątrz funkcji.

Parametry są podane po nazwie funkcji, w nawiasach. Możesz dodać tyle parametrów, ile chcesz, po prostu oddziel je przecinkiem:
```cpp
void functionName(parametr1, parametr2, parametr3) 
{
  // kod, który ma się wykonać
}
```
Poniższy przykład ma funkcję, która jako parametr przyjmuje `string` jako wywoływaną nazwę `fname`. Gdy funkcja jest wywoływana, przekazujemy imię, które jest używane wewnątrz funkcji do wypisania pełnego imienia i nazwiska:
```cpp
void myFunction(string fname) 
{
  cout << fname << " Kowalski\n";
}

int main() {
  myFunction("Marek");
  myFunction("Adam");
  myFunction("Jan");
  return 0;
}
```
**Wyświetli się:**
```cmd
Marek Kowalski
Adam Kowalski
Jan Kowalski
```
Gdy **parametr** jest przekazywany do funkcji, nazywa się go **argumentem**. Tak więc z powyższego przykładu: `fname` jest parametrem, a `Marek`, `Adam` i `Jan` są argumentami.

### §2.2 Domyślny parametr
Możesz także użyć domyślnej wartości parametru, używając znaku równości (`=`).

Jeśli wywołamy funkcję bez argumentu, użyje ona wartości domyślnej ("Norwegia"):
```cpp
void myFunction(string country = "Norwegia") 
{
  cout << country << "\n";
}

int main() 
{
  myFunction("Szwecja");
  myFunction("Indie");
  myFunction();
  myFunction("Stany Zjednoczone");
  return 0;
}
```
**Wyświetli się:**
```cmd
Szwecja
Indie
Norwegia
Stany Zjednoczone
```
Parametr o wartości domyślnej jest często nazywany "parametrem opcjonalnym". Z powyższego przykładu `country` jest parametrem opcjonalnym i `Norwegia` jest wartością domyślną.

### §2.3 Wiele parametrów
Wewnątrz funkcji możesz dodać tyle parametrów, ile chcesz:
```cpp
void myFunction(string fname, int age) 
{
  cout << fname << " Kowalski, " << age << " lat. \n";
}

int main() {
  myFunction("Marek", 5);
  myFunction("Adam", 17);
  myFunction("Jan", 42);
  return 0;
}
```
**Wyświetli się:**
```cmd
Marek Kowalski, 5 lat.
Adam Kowalski, 17 lat.
Jan Kowalski, 40 lat.
```
Należy zauważyć, że podczas pracy z wieloma parametrami wywołanie funkcji musi mieć taką samą liczbę argumentów, jak w przypadku parametrów, a argumenty muszą być przekazywane w tej samej kolejności.

### §2.4 Zwracane wartości
`void` użyte w poprzednich przykładach wskazuje, że funkcja nie powinna zwracać wartości. Jeśli chcesz, aby funkcja zwracała wartość, możesz użyć typu danych (takiego jak `int`, `string` itp.) zamiast `void`, i użyć `return` wewnątrz funkcji:
```cpp
int myFunction(int x) 
{
  return 5 + x;
}

int main() 
{
  cout << myFunction(3);
  return 0;
}
```
**Wyświetli się:**
```cmd
8
```
Ten przykład zwraca sumę funkcji z **dwoma parametrami**:
```cpp
int myFunction(int x, int y) 
{
  return x + y;
}

int main() 
{
  cout << myFunction(5, 3);
  return 0;
}
```
**Wyświetli się:**
```cmd
8
```
Możesz także przechowywać wynik w zmiennej:
```cpp
int myFunction(int x, int y) 
{
  return x + y;
}

int main() 
{
  int z = myFunction(5, 3);
  cout << z;
  return 0;
}
```
**Wyświetli się:**
```cmd
8
```

### §2.5 Przekazywanie przez odniesienie
W przykładach z poprzedniej strony użyliśmy normalnych zmiennych podczas przekazywania parametrów do funkcji. Możesz również przekazać odwołanie do funkcji. Może to być przydatne, gdy musisz zmienić wartość argumentów:
```cpp
void swapNums(int &x, int &y) 
{
  int z = x;
  x = y;
  y = z;
}

int main() 
{
  int firstNum = 10;
  int secondNum = 20;

  cout << "Przed zmianą: " << "\n";
  cout << firstNum << secondNum << "\n";

  // wywyłaj funckję, które zmieni wartości firstNum (pierwszej liczby) oraz secondNum (drugiej liczby)
  swapNums(firstNum, secondNum);

  cout << "Po zmianie: " << "\n";
  cout << firstNum << secondNum << "\n";

  return 0;
}
```

### §2.5 Przekazywanie tablic do funkcji
Możesz także przekazać tablice do funkcji:
```cpp
void myFunction(int myNumbers[5]) 
{
  for (int i = 0; i < 5; i++) 
  {
    cout << myNumbers[i] << "\n";
  }
}

int main() 
{
  int myNumbers[5] = {10, 20, 30, 40, 50};
  myFunction(myNumbers);
  return 0;
}
```
**Wyjaśnienie przykłady:**
Funkcja (`myFunction`) przyjmuje tablicę jako parametr (`int myNumbers[5]`) i przechodzi przez elementy tablicy za pomocą pętli `for`.

Gdy funkcja jest wywoływana w środku `main()`, przekazujemy tablicę `myNumbers`, która wyprowadza elementy tablicy.

Zauważ, że kiedy wywołujesz funkcję, wystarczy użyć nazwy tablicy podczas przekazywania jej jako argumentu `myFunction(myNumbers)`. Jednak pełna deklaracja tablicy jest potrzebna w parametrze funkcji (`int myNumbers[5]`).

## §3 Przeciążenie funkcji
Dzięki przeciążaniu funkcji wiele funkcji może mieć tę samą nazwę z różnymi parametrami:
```cpp
int myFunction(int x)
float myFunction(float x)
double myFunction(double x, double y)
```

Rozważmy następujący przykład, który ma dwie funkcje, które dodają liczby różnego typu:
```cpp
int plusFuncInt(int x, int y) 
{
  return x + y;
}

double plusFuncDouble(double x, double y) 
{
  return x + y;
}

int main() 
{
  int myNum1 = plusFuncInt(8, 5);
  double myNum2 = plusFuncDouble(4.3, 6.26);
  cout << "Int: " << myNum1 << "\n";
  cout << "Double: " << myNum2;
  return 0;
}
```
Zamiast definiować dwie funkcje, które powinny robić to samo, lepiej przeciążyć jedną.

W poniższym przykładzie przeciążamy funkcję `plusFunc`, aby działała zarówno dla jak `int` i `double`:
```cpp
int plusFunc(int x, int y) 
{
  return x + y;
}

double plusFunc(double x, double y) 
{
  return x + y;
}

int main() 
{
  int myNum1 = plusFunc(8, 5);
  double myNum2 = plusFunc(4.3, 6.26);
  cout << "Int: " << myNum1 << "\n";
  cout << "Double: " << myNum2;
  return 0;
}
```
**Uwaga**: Wiele funkcji może mieć tę samą nazwę, o ile liczba i/lub typ parametrów są różne.

## §4 Rekurencja
Rekurencja to technika wykonywania samego wywołania funkcji. Ta technika umożliwia rozbicie skomplikowanych problemów na proste, które są łatwiejsze do rozwiązania.

Rekurencja może być nieco trudna do zrozumienia. Najlepszym sposobem, aby dowiedzieć się, jak to działa, jest eksperymentowanie z nią.

**Przykład rekurencji**
Pomnożenie dwóch liczb razem jest łatwe, ale pomnożenie zakresu liczb (np. obliczenie silni) jest bardziej skomplikowane. W poniższym przykładzie rekurencja służy do obliczenia silni:
```cpp
int factorial(int x)
{
  if (x > 0)
  {
    return x * factorial(x - 1);
  }
  else
  {
    return 1;
  }
}

int main() 
{
  int z = 5, x = 5, result = factorial(z);
  cout << result;
  return 0;
}
```
**Wyjaśnienie przykładu**
Gdy funkcja `factorial()` jest wywoływana, mnoży ona parametr `x` przez `x-1` `x` razy i zwraca wynik. Gdy `x` staje się 0, funkcja po prostu zwraca 0. Podczas działania program wykonuje następujące kroki:
```md
5 * factorial(4)
5 * (4 * factorial(3))
5 * (4 * (3 * factorial(2)))
5 * (4 * (3 * (2 * factorial(1))))
5 * (4 * (3 * (2 * (1 * factorial(0)))))
5 * 4 * 3 * 2 * 1
```

***
źródło: [W3schools - C++](https://www.w3schools.com/cpp)