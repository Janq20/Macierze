# 🧮 Macierze (matrix) — C++ (unique_ptr) — przykładowy projekt

Repozytorium zawiera prostą bibliotekę typu "macierz dynamiczna" napisaną w C++ z użyciem `std::unique_ptr` oraz program testowy `MatrixMacierze.cpp`, który demonstruje funkcjonalność klasy `matrix`.

Autor: (Twój projekt)  
Pliki: `matrix.h`, `matrix.cpp`, `MatrixMacierze.cpp`

---

## 🧾 Opis projektu

Projekt implementuje kwadratową macierz całkowitoliczbową zarządzaną przez inteligentny wskaźnik (`std::unique_ptr<int[]>`). Klasa `matrix` obsługuje:
- alokację z reużyciem bufora (zachowanie pojemności),
- operacje podstawowe (wstaw/pokaz),
- wypełnianie wzorców (szachownica, przekątna, itp.),
- operacje arytmetyczne i macierzowe,
- przyjazną obsługę wyjątków (walidacja zakresów i rozmiarów).

Program testowy `MatrixMacierze.cpp` pokazuje przykłady użycia oraz testy zachowania pojemności przy realokacji — jest zgodny z opisem w dokumentacji (PDF).

---

## 📁 Zawartość repozytorium

- `matrix.h` — deklaracja klasy `matrix` i jej API
- `matrix.cpp` — implementacja metod klasy `matrix`
- `MatrixMacierze.cpp` — program testowy / demo użycia
- (opcjonalnie) `README.md`, `LICENSE`, pliki projektu/solution dla Visual Studio

---

## 🔧 Kompilacja

Ważna uwaga (dotycząca LNK2005):
- Nie dołączaj `matrix.cpp` wewnątrz innych plików źródłowych przez `#include "matrix.cpp"` — powoduje to błędy linkera (wielokrotne definicje).
- Dodaj `matrix.cpp` jako oddzielny plik źródłowy do projektu/kompilacji.

Przykłady kompilacji:

Linux / g++:
```
g++ -std=c++17 -O2 -Wall MatrixMacierze.cpp matrix.cpp -o MatrixMacierze
```

g++ (zalecane z optymalizacją):
```
g++ -std=c++20 -O3 -march=native -pipe MatrixMacierze.cpp matrix.cpp -o MatrixMacierze
```

Windows / MSVC (przykład z linii poleceń / Developer Command Prompt):
```
cl /EHsc /O2 MatrixMacierze.cpp matrix.cpp
```

W projektach Visual Studio:
- Dodaj `matrix.h` do katalogu nagłówków.
- Dodaj oba pliki źródłowe (`matrix.cpp`, `MatrixMacierze.cpp`) do listy plików źródłowych w Solution Explorer.
- Zbuduj w konfiguracji Release dla lepszej wydajności.

---

## ▶️ Uruchamianie (program testowy)

Po kompilacji uruchom plik wykonywalny:
```
./MatrixMacierze    # Linux/macOS
MatrixMacierze.exe  # Windows
```

Program wykona serię testów (alokacja, operatory, wzorce, test dużej macierzy) i wypisze przykładowe wartości, co pozwala zweryfikować poprawność działania.

Przykładowe fragmenty wypisane na konsolę (skrót):
- Losowa macierz 3x3
- Realokacja do 4x4, następnie zmiana na 2x2 bez zwalniania pamięci
- Operatory arytmetyczne i macierzowe (A + 10, 10 - A, A * B)
- Wzorce (diagonalna, szachownica)
- Test dla macierzy 30x30

---

## 📜 Interfejs klasy `matrix` (skrót z `matrix.h`)

Główne metody i operacje:

- Konstruktorzy / Destruktor:
  - `matrix()` — konstruktor domyślny
  - `matrix(int n)` — tworzy macierz n x n
  - `matrix(int n, int* t)` — inicjalizacja z tablicy
  - `matrix(const matrix& m)` — konstruktor kopiujący
  - `~matrix()` — destruktor (unique_ptr zwalnia pamięć)

- Zarządzanie pamięcią:
  - `matrix& alokuj(int n)` — alokuje/zmienia rozmiar; jeśli potrzeba więcej pamięci, realokuje; jeśli wystarcza istniejąca pojemność, nie zwalnia pamięci (tylko zmienia `n`).

- Dostęp/modifikacja:
  - `matrix& wstaw(int x, int y, int wartosc)`
  - `int pokaz(int x, int y) const`
  - `int size() const` — aktualny rozmiar n
  - `int capacity() const` — całkowita zaalokowana pojemność (liczba elementów)

- Wypełnianie / wzorce:
  - `losuj()`, `losuj(int x)`
  - `szachownica()`, `przekatna()`, `nad_przekatna()`, `pod_przekatna()`
  - `diagonalna(int* t)`, `diagonalna_k(int k, int* t)`
  - `kolumna(int x, int* t)`, `wiersz(int y, int* t)`
  - `dowroc()` — transpozycja (zwraca referencję)

- Operatory:
  - Skalarne: `operator+(int)`, `operator-(int)`, `operator*(int)` oraz `+=`, `-=`, `*=`
  - Macierzowe: `operator+(const matrix&)`, `operator*(const matrix&)`
  - Inkrementacja / dekrementacja (`operator++(int)`, `operator--(int)`)
  - Funkcyjny: `operator()(double a)` — dodaje część całkowitą `a` do wszystkich elementów
  - Porównania: `operator==`, `operator>`, `operator<` (w wersji sprawdzającej, czy KAŻDY element spełnia warunek)
  - Funkcje zaprzyjaźnione: `operator+(int, const matrix&)`, `operator-(int, const matrix&)`, `operator*(int, const matrix&)`
  - Wypisywanie: `friend std::ostream& operator<<(std::ostream&, const matrix&)`

---

## 🛠️ Uwagi implementacyjne i dobre praktyki

- `std::unique_ptr<int[]> dane` — prosty i bezpieczny mechanizm RAII do zarządzania tablicą dynamiczną.
- Metoda `alokuj(int n)` zachowuje pojemność: jeśli nowy rozmiar wymaga mniej elementów niż aktualna pojemność, nie zwalnia pamięci — jest to zgodne z wymaganiami ćwiczenia (poprawne dla testów wydajności / uniknięcia kosztownych realokacji).
- Walidacja zakresów w `indeks()` gwarantuje rzucenie `std::out_of_range` przy nieprawidłowym dostępie.
- Operatory arytmetyczne modyfikują bieżący obiekt i zwracają referencję (zwróć uwagę, że semantyka może być inna niż dla typów niemutowalnych — dokumentacja metody w nagłówku powinna to jasno opisać).
- Przy mnożeniu macierzy alokowana jest tymczasowa tablica wynikowa (unikamy nadpisywania danych wejściowych podczas obliczeń).

---

## ✅ Testy i walidacja

- Program `MatrixMacierze.cpp` pełni rolę przykładowego zestawu testów integracyjnych.

