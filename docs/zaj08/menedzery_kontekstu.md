Menedżer kontekstu zarządza zasobem, który trzeba przygotować przed użyciem i posprzątać po nim: plikiem, połączeniem z bazą danych, blokadą, tymczasową zmianą ustawień. Sprzątanie wykona się zawsze - także wtedy, gdy w trakcie wystąpi wyjątek.

## Instrukcja `with`

Najczęściej spotykany menedżer kontekstu to plik otwarty przez [`with open(...)`](../zaj02/praca_z_plikami.md). Zapis:

```python
with open("plik.txt", "w", encoding="utf-8") as plik:
    plik.write("Witaj, świecie!")
```

działa w przybliżeniu jak [`try` / `finally`](../zaj03/wyjatki.md):

```python
plik = open("plik.txt", "w", encoding="utf-8")
try:
    plik.write("Witaj, świecie!")
finally:
    plik.close()
```

W jednym `with` można użyć kilku menedżerów:

```python
with open("wejscie.txt", encoding="utf-8") as src, open("wyjscie.txt", "w", encoding="utf-8") as dst:
    dst.write(src.read())
```

## Własny menedżer kontekstu (klasa)

Menedżer kontekstu to obiekt z dwiema metodami:

- `__enter__(self)` - wywoływana na początku bloku `with`. To, co zwróci, trafia do zmiennej po `as`.
- `__exit__(self, exc_type, exc_value, traceback)` - wywoływana na końcu bloku `with`, zawsze, także po wyjątku.

```python
class PolaczenieBazaDanych:
    def __init__(self, adres):
        self.adres = adres
        self.polaczenie = None

    def __enter__(self):
        print(f"Łączenie z {self.adres}...")
        self.polaczenie = "Połączenie aktywne"
        return self.polaczenie

    def __exit__(self, exc_type, exc_value, traceback):
        print("Zamykanie połączenia...")
        self.polaczenie = None

with PolaczenieBazaDanych("db.local") as polaczenie:
    print(polaczenie)
# Łączenie z db.local...
# Połączenie aktywne
# Zamykanie połączenia...
```

Często `__enter__` zwraca `self`, żeby w bloku `with` korzystać z metod menedżera.

### Wyjątki w `__exit__`

Jeśli w bloku `with` wystąpi wyjątek, `__exit__` dostaje jego typ, wartość i traceback. Bez wyjątku wszystkie trzy argumenty to `None`.

Wartość zwrócona z `__exit__` decyduje, co dalej z wyjątkiem:

- `None` / `False` - wyjątek jest propagowany dalej (domyślne zachowanie),
- `True` - wyjątek zostaje wyciszony, program działa dalej za blokiem `with`.

```python
class PolaczenieBazaDanych:
    def __enter__(self):
        print("Łączenie...")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        if exc_type is not None:
            print(f"Wystąpił wyjątek: {exc_value}")
        print("Zamykanie połączenia...")
        return False

try:
    with PolaczenieBazaDanych():
        raise ValueError("Symulowany błąd!")
except ValueError:
    print("Obsłużono wyjątek!")
# Łączenie...
# Wystąpił wyjątek: Symulowany błąd!
# Zamykanie połączenia...
# Obsłużono wyjątek!
```

!!! warning
    Zwracaj `True` z `__exit__` tylko wtedy, gdy celowo chcesz wyciszyć konkretny wyjątek. Wyciszanie wszystkich wyjątków ukrywa błędy.

## `@contextmanager`

Moduł `contextlib` pozwala napisać menedżer kontekstu jako funkcję-[generator](../zaj07/generatory.md) z [dekoratorem](../zaj04/dekoratory.md) `@contextmanager`:

- kod przed `yield` działa jak `__enter__`,
- wartość z `yield` trafia do zmiennej po `as`,
- kod po `yield` działa jak `__exit__`.

```python
import time
from contextlib import contextmanager

@contextmanager
def stoper(nazwa):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{nazwa}: {time.perf_counter() - start:.3f} s")

with stoper("sumowanie"):
    sum(range(1_000_000))
# sumowanie: 0.020 s
```

!!! warning "`try` / `finally` wokół `yield`"
    Wyjątek z bloku `with` pojawia się w generatorze w miejscu `yield`. Bez `try` / `finally` kod po `yield` się nie wykona i zasób nie zostanie posprzątany.
