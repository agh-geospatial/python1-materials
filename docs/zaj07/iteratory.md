Iterator to obiekt, który zwraca kolejne elementy **na żądanie**. Na iteratorach opiera się pętla `for`, a także `list(...)`, `sum(...)`, `any(...)` czy listy składane.

## Iterable vs iterator

- **Iterable** - obiekt, po którym można iterować (`list`, `tuple`, `str`, `dict`). Ma metodę `__iter__()`, która zwraca iterator.
- **Iterator** - obiekt, który pamięta aktualną pozycję. Ma `__next__()`, zwracającą kolejny element, oraz `__iter__()`, zwracającą `self`. Po wyczerpaniu elementów `__next__()` zgłasza `StopIteration`.

```python
liczby = [10, 20, 30]  # iterable
it = iter(liczby)      # iterator

print(next(it))  # 10
print(next(it))  # 20
print(next(it))  # 30
# next(it)       # StopIteration
```

Lista nie jest iteratorem - `next(liczby)` zgłosi `TypeError`. Każde `iter(liczby)` tworzy nowy, niezależny iterator.

## Jak działa pętla `for`

```python
for x in [1, 2, 3]:
    print(x)
```

jest równoważne:

```python
it = iter([1, 2, 3])
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)
```

## Własny iterator

```python
class Odliczanie:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current < 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value

for n in Odliczanie(3):
    print(n)  # 3, 2, 1, 0
```

Taki obiekt jest jednorazowy: po przejściu pętli `current` wynosi `-1` i kolejna pętla nie wypisze nic.

## Osobna klasa iteratora

Jeśli po kolekcji ma się dać iterować wielokrotnie (także w pętlach zagnieżdżonych), kolekcja i iterator powinny być **osobnymi obiektami**. `__iter__()` kolekcji tworzy za każdym razem nowy iterator z własnym stanem.

```python
class Zakres:
    def __init__(self, n):
        self.n = n

    def __iter__(self):
        return ZakresIterator(self.n)


class ZakresIterator:
    def __init__(self, n):
        self.n = n
        self.i = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.i >= self.n:
            raise StopIteration
        value = self.i
        self.i += 1
        return value


z = Zakres(2)
for a in z:
    for b in z:
        print(a, b)  # 0 0, 0 1, 1 0, 1 1
```

## `IncidentQueue` w starterze

```python
def __iter__(self):
    self._index = 0
    return self

def __next__(self):
    if self._index < len(self.__queue):
        result = self.__queue[self._index]
        self._index += 1
        return result
    else:
        raise StopIteration
```

Kolejka jest jednocześnie iterable i iteratorem - stan `_index` jest zapisany na samej kolejce. Pojedyncza pętla działa poprawnie, ale w pętlach zagnieżdżonych wewnętrzne `for` wywołuje `__iter__()`, które zeruje `_index` wspólny dla obu pętli:

```python
for outer in queue:
    for inner in queue:
        print(outer.id, inner.id)
# zewnętrzna pętla kończy się po pierwszym elemencie
```
