Generator to iterator tworzony funkcją z `yield` (albo wyrażeniem generatora). Python sam implementuje `__iter__()` i `__next__()` oraz zapamiętuje stan między kolejnymi wartościami.

Generatory działają leniwie (*lazy evaluation*): kolejna wartość jest liczona dopiero wtedy, gdy jest potrzebna. Nie trzeba trzymać w pamięci całej serii wyników.

## Funkcje generatorów

Zamiast `return` używamy `yield`. `yield` oddaje wartość i **zawiesza** funkcję razem z jej zmiennymi lokalnymi. Kolejne `next()` wznawia ją od miejsca zatrzymania. Gdy funkcja się kończy, generator zgłasza `StopIteration`.

```python
def licz_do(n):
    count = 1
    while count <= n:
        yield count
        count += 1

gen = licz_do(5)
print(type(gen))  # <class 'generator'>
print(next(gen))  # 1
print(next(gen))  # 2

for number in gen:
    print(number)  # 3, 4, 5
```

Wywołanie `licz_do(5)` nie wykonuje jeszcze ciała funkcji - tylko tworzy obiekt generatora. Kod rusza przy pierwszym `next()`.

!!! warning "Generatory są jednorazowe"
    Wyczerpanego generatora nie da się przewinąć. Żeby przejść wartości ponownie, trzeba utworzyć nowy generator.

    ```python
    gen = licz_do(3)
    print(list(gen))  # [1, 2, 3]
    print(list(gen))  # []
    ```

## Wyrażenia generatorów

Zapis jak w listach składanych, ale w nawiasach okrągłych. Lista składana od razu tworzy całą listę, wyrażenie generatora liczy wartości na żądanie.

```python
kwadraty_lista = [x**2 for x in range(1_000_000)]  # cała lista w pamięci
kwadraty_gen = (x**2 for x in range(1_000_000))    # wartości na żądanie

print(sum(x**2 for x in range(10)))  # 285 - nawiasy funkcji wystarczą
```

## Nieskończone sekwencje

Generator nie przechowuje wartości, więc może produkować je bez końca:

```python
def kolejne_liczby(start=0):
    n = start
    while True:
        yield n
        n += 1

gen = kolejne_liczby(10)
print(next(gen))  # 10
print(next(gen))  # 11
```

## `yield from`

Przekazuje wszystkie wartości z innego iterable:

```python
def wszystkie(a, b):
    yield from a
    yield from b

print(list(wszystkie([1, 2], (3, 4))))  # [1, 2, 3, 4]
```

## Generator jako `__iter__`

Metoda `__iter__` może być generatorem. Każde wywołanie `iter(obiekt)` tworzy wtedy nowy, niezależny generator - bez osobnej klasy iteratora:

```python
class Zakres:
    def __init__(self, n):
        self.n = n

    def __iter__(self):
        i = 0
        while i < self.n:
            yield i
            i += 1
```

## Iterator klasowy vs generator

| | Klasa z `__iter__` / `__next__` | Generator |
|---|---|---|
| Stan | jawne atrybuty obiektu | zmienne lokalne funkcji |
| Ilość kodu | więcej | mniej |
| Dodatkowe metody i atrybuty | możliwe | nie |
| Zastosowanie | złożona logika, iterator z własnym interfejsem | typowy strumień wartości |
