W Pythonie nie ma prawdziwej prywatności. Są dwie konwencje:

| Zapis | Znaczenie |
|---|---|
| `_nazwa` | „szczegół implementacyjny” - czysta umowa, Python nic nie blokuje |
| `__nazwa` | *name mangling*: Python zmienia nazwę na `_Klasa__nazwa`, żeby utrudnić kolizje przy dziedziczeniu |

```python
class Przyklad:
    def __init__(self):
        self._ok = "konwencja"
        self.__ukryty = "mangling"

p = Przyklad()
print(p._ok)                      # działa, ale nie rób tak bez potrzeby
print(p._Przyklad__ukryty)        # dostęp mimo manglingu
# print(p.__ukryty)               # AttributeError
```

## W starterze karetek

- `Ambulance._status` / `Ambulance._VALID_STATUSES` - podkreślenie: wewnętrzne,
- `Ambulance.__instances_count` - mangling + licznik klasy (czytany przez `get_instances_count`),
- `IncidentQueue.__queue` - lista zgłoszeń ukryta za dunderami; z zewnątrz korzystasz z `+=`, `len`, indeksowania itd.

Nie obchodź `__queue` bezpośrednio w zadaniach - ćwicz publiczny interfejs kolejki.
