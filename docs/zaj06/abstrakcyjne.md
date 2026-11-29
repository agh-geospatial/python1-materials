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

Na tych zajęciach ABC pojawia się tylko w zadaniu dla chętnych (`BaseStation` / `Station`). Nie ma gotowej klasy stacji w starterze - dodajesz ją sam w `python1course/zaj05/fleet/`.
