Klasy abstrakcyjne (`ABC`) to szablony: same nie powinny być tworzone jako obiekty, a klasy pochodne **muszą** zaimplementować oznaczone metody.

```python
from abc import ABC, abstractmethod

class Pojazd(ABC):
    @abstractmethod
    def ruszaj(self):
        ...

class Rower(Pojazd):
    def ruszaj(self):
        print("pedałuję")

# Pojazd()  # TypeError
Rower().ruszaj()
```

Bez ABC często pisano `raise NotImplementedError` w metodzie bazowej - błąd wychodził dopiero przy wywołaniu. `@abstractmethod` blokuje już samo utworzenie niepełnej klasy pochodnej.

Na tych zajęciach ABC pojawia się w zadaniu dla chętnych: `BaseStation` / `Station` w `python1course/zaj05/fleet/` (pełna treść i przykład: [Zadania - punkt 4](zadania.md)). W starterze tych klas jeszcze nie ma - dopisujesz je sam.
