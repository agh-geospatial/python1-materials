Pracujesz w **`python1course/zaj05`** oraz **`main_oop.py`**.

---

## Przykład

Przeczytaj i uruchom:

```bash
python -m python1course.zaj05.operations.incident_queue
python main_oop.py
```

Porównaj tabelę metod specjalnych z [Przeciążania operatorów](przeciazanie_operatory.md) z kodem `IncidentQueue`.

---

## 📝 Zadania

### 1. Osobny iterator dla `IncidentQueue`

1. W pliku `incident_queue.py` stwórz klasę `IncidentQueueIterator`:
    - `__init__(self, incidents)` - przyjmuje listę incydentów,
    - `__iter__()` - zwraca `self`,
    - `__next__()` - zwraca kolejny incydent albo zgłasza `StopIteration`.
2. Zmień `IncidentQueue.__iter__()` tak, żeby za każdym razem zwracała nową instancję `IncidentQueueIterator`.
3. Usuń z `IncidentQueue` metodę `__next__()` oraz atrybut `_index`.
4. Sprawdź w `main_oop.py`, że zagnieżdżone pętle przechodzą wszystkie pary:
    ```python
    for outer in queue:
        for inner in queue:
            print(outer.id, inner.id)
    ```
    Dla `n` incydentów w kolejce powinno wypisać się `n * n` par.

Pozostałe metody specjalne `IncidentQueue` zostają bez zmian.

### 2. Operatory kolejki w `main_oop.py`

Dopisz na końcu `run_application()` kod, który na kolejce z incydentami pokazuje:

- `len(queue)` oraz `if queue:`,
- `incident in queue`,
- `queue[0]`,
- `queue(id)` dla istniejącego id oraz obsługę `ValueError` (`try` / `except`) dla nieistniejącego,
- różnicę między `queue + incident` (nowa kolejka, oryginał bez zmian) a `queue += incident` (zmiana w miejscu) - wypisz `len()` obu kolejek.

### 3. Generatory

W `IncidentQueue` dodaj:

1. Metodę-generator `by_status(status)`, która zwraca (`yield`) kolejne incydenty o podanym statusie.
2. Metodę-generator `by_priority(priority)`, która zwraca kolejne incydenty o podanym priorytecie.

W `main_oop.py`:

3. Zmień status części incydentów (`update_status`) i wypisz incydenty `"reported"` przy użyciu `by_status`.
4. Za pomocą wyrażenia generatora policz, ile incydentów w kolejce ma priorytet `"critical"` (`sum(...)`).
5. Wypisz opisy (`description`) incydentów o priorytecie `"high"` - raz listą składaną, raz przez `by_priority`. Wyniki powinny być takie same.

### 4. (Dla chętnych)

1. Dodaj do `Incident` metodę `__eq__` porównującą incydenty po `id` (wzoruj się na `Ambulance.__eq__`: `isinstance` + `NotImplemented`). Sprawdź, że `in` zwraca teraz `True` także dla innej instancji o tym samym `id`.
2. Zastąp `IncidentQueueIterator` metodą `__iter__` napisaną jako generator. Sprawdź, że zagnieżdżone pętle z zadania 1 nadal działają.
