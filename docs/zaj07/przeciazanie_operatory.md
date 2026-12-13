Przeciążanie operatorów to definiowanie w klasie metod specjalnych (*dunder methods*), które Python wywołuje przy standardowych operacjach: `+`, `==`, `<`, `len()`, `in`, indeksowaniu czy wywołaniu obiektu jak funkcji. Dzięki temu własny obiekt zachowuje się jak typ wbudowany.

```python
class Wektor:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, inny):
        return Wektor(self.x + inny.x, self.y + inny.y)

    def __lt__(self, inny):
        return (self.x**2 + self.y**2) < (inny.x**2 + inny.y**2)

    def __eq__(self, inny):
        if not isinstance(inny, Wektor):
            return NotImplemented
        return self.x == inny.x and self.y == inny.y

    def __str__(self):
        return f"Wektor({self.x}, {self.y})"

w1 = Wektor(2, 3)
w2 = Wektor(1, 1)
print(w1 + w2)            # Wektor(3, 4)
print(w1 < w2)            # False
print(w1 == Wektor(2, 3)) # True
```

## `NotImplemented`

Jeśli metoda nie umie obsłużyć drugiego operandu, zwraca `NotImplemented` (nie rzuca wyjątku). Python próbuje wtedy operacji odwrotnej na drugim obiekcie (np. `__radd__`), a jeśli i ta się nie uda - zgłasza `TypeError`. Dla `==` w takiej sytuacji porównuje tożsamość obiektów.

## `__add__`, `__radd__`, `__iadd__`

| Metoda | Wywołanie | Zachowanie |
|---|---|---|
| `__add__` | `a + b` | zwykle tworzy **nowy** obiekt |
| `__radd__` | `b + a`, gdy `b` nie obsługuje dodawania z `a` | dodawanie prawostronne |
| `__iadd__` | `a += b` | zwykle modyfikuje `a` **w miejscu** i zwraca `self` |

Jeśli klasa nie ma `__iadd__`, `a += b` działa jak `a = a + b`.

## `IncidentQueue` w starterze

W `python1course/zaj05/operations/incident_queue.py`:

| Metoda | Wywołanie |
|---|---|
| `__iadd__` | `queue += incident` - dokłada do tej samej kolejki |
| `__add__` / `__radd__` | `queue + incident` / `incident + queue` - nowa kolejka |
| `__len__` | `len(queue)` |
| `__bool__` | `if queue:` |
| `__getitem__` / `__setitem__` | `queue[0]`, `queue[0] = incident` |
| `__contains__` | `incident in queue` |
| `__call__` | `queue(id)` - szuka po `incident.id`, w razie braku `ValueError` |
| `__lt__` / `__gt__` | `queue1 < queue2` - porównanie po długości |
| `__iter__` / `__next__` | `for incident in queue` |
| `__str__` / `__repr__` | `print(queue)`, `repr(queue)` |

!!! warning "`in` a równość obiektów"
    `__contains__` sprawdza `incident in self.__queue`. Dopóki `Incident` nie ma własnego `__eq__`, porównywana jest **tożsamość** obiektów, a nie zawartość. `in` zwróci `True` tylko dla tej samej instancji, którą dodano do kolejki.

```python
from python1course.zaj05.operations import Incident, IncidentQueue

queue = IncidentQueue()
a = Incident("Power outage in sector 4", priority="high")
b = Incident("Fire alarm in building 21", priority="critical")
queue += a
queue += b

print(len(queue))   # 2
print(a in queue)   # True
print(queue[0])     # pierwszy incydent
print(queue(b.id))  # wyszukiwanie po id
```

Przykład na dole pliku pokazuje wszystkie metody po kolei:

```bash
python -m python1course.zaj05.operations.incident_queue
```

??? - note "Rozszerzona lista metod specjalnych"
    | Metoda | Przeciąża | Wywoływana dla |
    |---|---|---|
    | `__init__` | konstruktor | `x = Klasa(args)` |
    | `__repr__`, `__str__` | reprezentacja tekstowa | `repr(x)`, `str(x)`, `print(x)` |
    | `__add__`, `__sub__`, `__mul__`, `__truediv__` | `+`, `-`, `*`, `/` | `x + y` itd. |
    | `__radd__` | prawostronny `+` | `y + x`, gdy `y` nie obsługuje dodawania |
    | `__iadd__` | `+=` | `x += y` |
    | `__eq__`, `__ne__`, `__lt__`, `__le__`, `__gt__`, `__ge__` | porównania | `x == y`, `x < y` itd. |
    | `__len__` | długość | `len(x)`, test prawdziwości, jeśli nie ma `__bool__` |
    | `__bool__` | wartość logiczna | `bool(x)`, `if x:` |
    | `__getitem__` | indeksowanie, wycinki | `x[i]`, `x[i:j]`, iteracja, jeśli nie ma `__iter__` |
    | `__setitem__` | przypisanie po indeksie | `x[i] = v` |
    | `__delitem__` | usuwanie po indeksie | `del x[i]` |
    | `__contains__` | przynależność | `y in x` |
    | `__iter__`, `__next__` | iteracja | `for y in x`, `iter(x)`, `next(it)` |
    | `__call__` | wywołanie | `x(args)` |
    | `__enter__`, `__exit__` | menedżer kontekstu | `with x as y:` |
