Introspekcja to badanie obiektów w czasie działania programu: sprawdzanie ich klasy, atrybutów i relacji między klasami oraz odczytywanie i ustawianie atrybutów po nazwie podanej jako string.

## `__class__` i `__name__`

`obiekt.__class__` to ta sama klasa, którą zwraca `type(obiekt)`. Nazwę klasy jako string daje atrybut `__name__`.

```python
class Zwierze:
    pass

class Pies(Zwierze):
    pass

reksio = Pies()
print(reksio.__class__)           # <class '__main__.Pies'>
print(reksio.__class__.__name__)  # Pies
```

## `issubclass()`

[`isinstance()`](../zaj05/dziedziczenie.md) sprawdza relację obiekt - klasa, a `issubclass(klasa_pochodna, klasa_bazowa)` relację między dwiema klasami. Obie funkcje przyjmują jako drugi argument także krotkę klas.

```python
print(issubclass(Pies, Zwierze))           # True
print(issubclass(Zwierze, Pies))           # False
print(issubclass(Pies, (str, Zwierze)))    # True - wystarczy jedna klasa z krotki
print(isinstance(reksio, (str, Zwierze)))  # True
```

## `__mro__`

*Method Resolution Order* - krotka klas, w których Python kolejno szuka atrybutu lub metody. Zaczyna od klasy obiektu, kończy na `object`.

```python
print(Pies.__mro__)
# (<class '__main__.Pies'>, <class '__main__.Zwierze'>, <class 'object'>)
```

## `__dict__` i `vars()`

`__dict__` to słownik atrybutów instancji. `vars(obiekt)` zwraca ten sam słownik.

```python
class Samochod:
    liczba_kol = 4  # atrybut klasy - nie ma go w __dict__ instancji

    def __init__(self, marka, model, rok):
        self.marka = marka
        self.model = model
        self.rok = rok

auto = Samochod("Toyota", "Corolla", 2020)
print(auto.__dict__)  # {'marka': 'Toyota', 'model': 'Corolla', 'rok': 2020}
print(vars(auto))     # {'marka': 'Toyota', 'model': 'Corolla', 'rok': 2020}
```

### Obiekty ze `__slots__`

Instancje klasy z [`__slots__`](../zaj06/sloty.md) nie mają `__dict__`, więc `vars()` zgłasza `TypeError`. Listę pól odczytuje się z atrybutu klasy `__slots__`.

```python
class Punkt:
    __slots__ = ["x", "y"]

    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Punkt(1, 2)
print(hasattr(p, "__dict__"))  # False
print(type(p).__slots__)       # ['x', 'y']
# vars(p)                      # TypeError
```

## `hasattr()`, `getattr()`, `setattr()`

Sprawdzają, odczytują i ustawiają atrybuty po nazwie podanej jako string.

```python
auto = Samochod("Toyota", "Corolla", 2020)

print(hasattr(auto, "marka"))          # True
print(hasattr(auto, "kolor"))          # False

print(getattr(auto, "marka"))          # Toyota
print(getattr(auto, "kolor", "brak"))  # brak - wartość domyślna
# getattr(auto, "kolor")               # AttributeError

setattr(auto, "kolor", "czerwony")
print(auto.kolor)                      # czerwony
```

Przydają się, gdy nazwa atrybutu jest znana dopiero w czasie działania programu, np. pochodzi z konfiguracji albo od użytkownika:

```python
pole = "rok"
auta = [Samochod("Fiat", "126p", 1985), Samochod("Toyota", "Corolla", 2020)]
print([a.marka for a in sorted(auta, key=lambda a: getattr(a, pole))])  # ['Fiat', 'Toyota']
```

`getattr()` i `setattr()` przechodzą przez `@property`, więc setter z walidacją nadal działa.

## `dir()` i `callable()`

`dir(obiekt)` zwraca też odziedziczone atrybuty i metody specjalne, więc wynik zwykle się filtruje. `callable(x)` sprawdza, czy `x` da się wywołać (funkcja, metoda, klasa, obiekt z `__call__`).

```python
class Pies:
    def __init__(self, imie):
        self.imie = imie

    def szczekaj(self):
        return "Hau!"

reksio = Pies("Reksio")
publiczne = [n for n in dir(reksio) if not n.startswith("_")]
print(publiczne)                    # ['imie', 'szczekaj']
print(callable(reksio.szczekaj))    # True
print(callable(reksio.imie))        # False
```
