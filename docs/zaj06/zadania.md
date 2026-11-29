Pracujesz w **`python1course/zaj05`** oraz **`main_oop.py`**.

---

## Przykład

Przeczytaj i uruchom:

```bash
python -m python1course.zaj05.fleet.ambulance
python -m python1course.zaj05.operations.incident_queue
```

Zwróć uwagę na:

- `@staticmethod validate_id` oraz `@classmethod get_instances_count` w `Ambulance`,
- zakomentowane `__slots__` (musi zawierać `_status`, nie `status`),
- atrybuty `_status`, `__instances_count`, `__queue`,
- konstruktor `Incident(id, description)` - w zadaniach poniżej zmienisz tę sygnaturę.

---

## 📝 Zadania

### 1. Automatyczne ID (`@classmethod`)

Zmodyfikuj **`Incident`** oraz **`Ambulance`**, żeby miały atrybut klasy `__max_id` i metody:

- `get_next_id(cls)` - zwraca kolejny dostępny ID i zwiększa `__max_id`,
- `reset_id_counter(cls)` - ustawia licznik z powrotem na start (np. `0`, tak żeby kolejne `get_next_id` znów zaczynało od `1`).

Konstruktory **nie przyjmują już `id` z zewnątrz** - nadają go same przez `get_next_id`.

Zaktualizuj `main_oop.py` oraz przykłady w blokach `if __name__ == "__main__"`, np.:

```python
# było: Incident(1, "Power outage in sector 4")
incident1 = Incident("Power outage in sector 4")

# było: Ambulance(1, "Type A", "available", (...), [...])
ambulance1 = Ambulance("Type A", "available", (50.095340, 18.920282), ["Defibrillator", "Oxygen tank"])
```

`get_instances_count` zostaje - to osobny licznik (`__instances_count`), nie myl go z `__max_id`.

### 2. `__slots__` na `Ambulance`

1. Odkomentuj `__slots__` w `Ambulance` (z `_status`).
2. Upewnij się, że tworzenie karetek i zmiana `status` nadal działają.
3. Sprawdź, że `ambulance.whatever = "x"` kończy się `AttributeError`.

`__max_id` to atrybut klasy - nie wkładaj go do `__slots__`.

### 3. Rozbudowa `Incident` (sloty + property)

Rozszerz `Incident` o:

- `priority` - jeden z: `"low"`, `"medium"`, `"high"`, `"critical"`,
- `reported_at` - domyślnie `datetime.now()`,
- `status` - property z dozwolonymi: `"reported"`, `"assigned"`, `"in_progress"`, `"resolved"` (domyślnie `"reported"`); zły status → `ValueError`,
- opcjonalnie `reporter_name`, `reporter_phone`.

Konstruktor (bez `id` w argumentach):

```python
def __init__(self, description, priority="medium", reporter_name=None, reporter_phone=None):
    ...
```

Wymagania:

- `__slots__`, np.:
  ```python
  __slots__ = [
      "id",
      "description",
      "priority",
      "reported_at",
      "_status",
      "reporter_name",
      "reporter_phone",
  ]
  ```
- `@staticmethod validate_priority(priority)` - przy niepoprawnej wartości rzuca `ValueError`,
- `get_age_in_minutes()`,
- `update_status(new_status)` korzystająca z settera `status`,
- zaktualizuj `__str__` / `__repr__`,
- zaktualizuj tworzenie `Incident(...)` w `main_oop.py` i w blokach `if __name__ == "__main__"`.

### 4. (Dla chętnych) `Station` + ABC

Teoria: [Klasy abstrakcyjne](abstrakcyjne.md).

W `python1course/zaj05/fleet/` dodaj:

1. **`BaseStation`** (`ABC`) z abstrakcyjnymi metodami:
   - `is_ambulance_available()`,
   - `get_station_info()`.
2. **`Station(BaseStation)`** z polami:
   - identyfikator (automatyczny, jak w zadaniu 1),
   - `location` - `(x, y)`,
   - `ambulance`, `driver`, `employee`.
3. `is_ambulance_at_station()` - `True`, gdy lokalizacja karetki == lokalizacja stacji.
4. `@staticmethod calculate_distance(loc1, loc2)`.
5. `is_ambulance_available()`: karetka na stacji i `status == "available"`.

```python
station = Station(
    location=(10, 20),
    ambulance=ambulance,
    driver=driver,
    employee=employee,
)
print(station.is_ambulance_at_station())
print(station.is_ambulance_available())
print(station.get_station_info())
```
