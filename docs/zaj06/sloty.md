`__slots__` ogranicza zestaw atrybutów instancji. Zamiast `__dict__` Python trzyma tylko wymienione pola - mniej pamięci przy wielu obiektach, brak możliwości dopisania `obj.cos_nowego = ...`.

```python
class Osoba:
    __slots__ = ["imie", "wiek"]

    def __init__(self, imie, wiek):
        self.imie = imie
        self.wiek = wiek

osoba = Osoba("Jan", 30)
# osoba.adres = "Kraków"  # AttributeError
```

## Kiedy nie używać

- potrzebujesz dynamicznie dokładać atrybuty,
- skomplikowane wielokrotne dziedziczenie / mixiny,
- mało instancji - zysk pamięciowy jest pomijalny.

!!! tip
    Zaczynaj bez `__slots__`. Włączaj je świadomie, gdy naprawdę tworzysz dużo obiektów.

## W starterze karetek

W `Ambulance` sloty są **zakomentowane**:

```python
# __slots__ = ['id', 'vehicle_type', '_status', 'location', 'medical_equipment']
```

Uwaga: w slots musi być **`_status`**, nie `status`. Właściwość `status` to metody getter/setter; w instancji trzymany jest atrybut `_status` ustawiany przez setter.

Po odkomentowaniu `__slots__` próba `ambulance1.whatever = "123"` powinna skończyć się `AttributeError` (jest to też w zakomentowanym przykładzie na dole `ambulance.py`).
