Własną klasę zachowującą się jak typ wbudowany (`list`, `dict`, `str`) można zbudować na dwa sposoby: przez osadzenie (kompozycję) albo przez dziedziczenie.

## Osadzanie (kompozycja)

Klasa przechowuje instancję typu wbudowanego jako atrybut i deleguje do niej operacje. Na zewnątrz udostępnia tylko te metody, które sama zdefiniuje.

```python
class MojaLista:
    def __init__(self, elementy):
        self._lista = list(elementy)

    def dodaj(self, element):
        self._lista.append(element)

    def suma(self):
        return sum(self._lista)

    def __len__(self):
        return len(self._lista)

    def __str__(self):
        return str(self._lista)

moja_lista = MojaLista([1, 2, 3])
moja_lista.dodaj(4)
print(moja_lista)         # [1, 2, 3, 4]
print(moja_lista.suma())  # 10
print(len(moja_lista))    # 4
# moja_lista.sort()       # AttributeError - tej metody nie udostępniliśmy
```

## Dziedziczenie

Klasa pochodna przejmuje wszystkie metody typu wbudowanego i dokłada własne.

```python
class MojaLista(list):
    def suma(self):
        return sum(self)

moja_lista = MojaLista([1, 2, 3, 4])
moja_lista.append(5)
moja_lista.sort(reverse=True)
print(moja_lista)         # [5, 4, 3, 2, 1]
print(moja_lista.suma())  # 15
```

!!! warning "Metody typu wbudowanego zwracają typ wbudowany"
    Operacje odziedziczone po `list` tworzą zwykłą listę, a nie obiekt klasy pochodnej:

    ```python
    a = MojaLista([1, 2])
    b = MojaLista([3])
    print(type(a + b))   # <class 'list'>
    print(type(a[:1]))   # <class 'list'>
    # (a + b).suma()     # AttributeError
    ```

    Metody wbudowane nie wywołują też nadpisanych metod klasy pochodnej. Jeśli nadpiszesz `append` z walidacją, `extend`, `insert` i `+=` nadal pozwolą dodać dowolny element.

## Porównanie

**Osadzanie:**

- pełna kontrola nad tym, co klasa udostępnia, i łatwa walidacja w jednym miejscu,
- każdą potrzebną operację trzeba zaimplementować samodzielnie (metody specjalne, delegacja).

**Dziedziczenie:**

- mało kodu - wszystkie metody `list` od razu działają,
- klasa udostępnia też metody, których nie chcemy, a wyniki części operacji tracą typ klasy pochodnej.

!!! tip "`collections.UserList`, `UserDict`, `UserString`"
    Klasy z modułu `collections` przeznaczone do dziedziczenia. Przechowują dane w atrybucie `data`, a operacje takie jak `+` czy wycinki zwracają obiekt klasy pochodnej, a nie zwykłą listę.

## `IncidentQueue` - osadzanie

`IncidentQueue` w `python1course/zaj05/operations/incident_queue.py` nie dziedziczy po `list`, tylko osadza listę w pseudoprywatnym atrybucie:

```python
class IncidentQueue:
    def __init__(self):
        self.__queue = []
```

Zachowanie podobne do listy zapewniają metody specjalne z [Przeciążania operatorów](../zaj07/przeciazanie_operatory.md): `__getitem__`, `__len__`, `__contains__`, `__iter__`, `__iadd__` i inne. Dzięki temu `__iadd__` może przyjmować wyłącznie obiekty `Incident`, a kolejka nie ma metod `sort`, `pop` czy `clear`.
