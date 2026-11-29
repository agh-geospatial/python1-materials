## Metody klasy (`@classmethod`)

Pierwszy argument to `cls` - **klasa**, nie instancja. Służą do operacji wspólnych dla całej klasy: liczniki, fabryki / alternatywne konstruktory, reset stanu klasy.

```python
class Pracownik:
    liczba = 0

    def __init__(self, imie):
        self.imie = imie
        Pracownik.liczba += 1

    @classmethod
    def ile(cls):
        return cls.liczba

    @classmethod
    def z_nazwiska(cls, nazwisko):
        return cls(nazwisko)  # alternatywny konstruktor
```

Wywołujesz je zwykle przez klasę: `Pracownik.ile()`, `Pracownik.z_nazwiska("Nowak")`.

!!! tip "Zastosowanie"
    Stan współdzielony, generowanie kolejnych ID, konstruktory pomocnicze.

## Metody statyczne (`@staticmethod`)

Bez `self` i bez `cls`. To zwykła funkcja „przypięta” do klasy tematycznie - nie czyta stanu instancji ani klasy.

```python
class Kalkulator:
    @staticmethod
    def dodaj(a, b):
        return a + b

print(Kalkulator.dodaj(2, 3))  # 5
```

!!! tip "Zastosowanie"
    Walidatory, przeliczenia, helpery związane z domeną klasy.

## W starterze karetek

W `python1course.zaj05.fleet.ambulance` masz już oba rodzaje:

```python
@staticmethod
def validate_id(ambulance_id):
    return isinstance(ambulance_id, int) and ambulance_id > 0

@classmethod
def get_instances_count(cls):
    return f"Number of working ambulances: {cls.__instances_count}"
```

- `validate_id` nie potrzebuje karetki ani klasy - tylko sprawdza argument.
- `get_instances_count` czyta atrybut klasy `__instances_count` przez `cls`.

Uruchom przykład na dole pliku `ambulance.py` (`python -m python1course.zaj05.fleet.ambulance`) i zobacz oba wywołania w akcji.
