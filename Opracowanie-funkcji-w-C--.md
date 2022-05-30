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

#### Wyjaśnienie przykładu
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
***
*Będzie kontynuacja.*