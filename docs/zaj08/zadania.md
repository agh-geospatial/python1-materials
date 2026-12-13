Nowy kod umieść w pakiecie **`python1course/zaj08`** (utwórz go razem z plikiem `__init__.py`). Klasy z projektu karetek importuj z `python1course.zaj05`:

```python
from python1course.zaj05.fleet import Ambulance
from python1course.zaj05.operations import Incident, IncidentQueue
from python1course.zaj05.personnel import Driver, Employee
```

Przykłady użycia umieszczaj w blokach `if __name__ == "__main__"` i uruchamiaj moduły z katalogu głównego repozytorium, np.:

```bash
python -m python1course.zaj08.file_lock
```

---

## 📝 Zadania

### 1. `FileLock` - blokada pliku

W module `python1course/zaj08/file_lock.py` stwórz menedżer kontekstu `FileLock`, który zapobiega równoczesnemu dostępowi do pliku przez różne procesy. Blokada polega na utworzeniu pliku `{nazwa_pliku}.lock`, którego istnienie oznacza, że plik jest w użyciu.

1. Konstruktor przyjmuje:
    - `filepath` - ścieżka do pliku, który ma być zablokowany,
    - `timeout` (domyślnie `10`) - maksymalny czas oczekiwania na zwolnienie blokady w sekundach.
2. `__enter__()`:
    - jeśli plik lock istnieje, czeka na jego usunięcie, sprawdzając co `0.1` s,
    - jeśli po `timeout` sekundach plik lock nadal istnieje, zgłasza `TimeoutError` z komunikatem `"Nie można uzyskać blokady pliku {filepath} - timeout"`,
    - w przeciwnym razie tworzy plik lock i zwraca `self`.
3. `__exit__()` usuwa plik lock - zarówno po normalnym zakończeniu bloku, jak i po wyjątku. Wyjątek z bloku `with` ma być propagowany dalej.

Do pracy z plikami użyj `pathlib.Path` (`exists()`, `touch()`, `unlink()`), do odmierzania czasu modułu `time`.

```python
from pathlib import Path

lock_path = Path("data.txt.lock")

with FileLock("data.txt"):
    print(lock_path.exists())  # True
    with open("data.txt", "a", encoding="utf-8") as f:
        f.write("Dane\n")
print(lock_path.exists())      # False

# blokada trzymana przez "inny proces"
lock_path.touch()
try:
    with FileLock("data.txt", timeout=2):
        pass
except TimeoutError as e:
    print(e)  # Nie można uzyskać blokady pliku data.txt - timeout
finally:
    lock_path.unlink()
```

Sprawdź też, że po wyjątku zgłoszonym wewnątrz bloku `with FileLock(...)` plik lock zostaje usunięty.

### 2. `temporary_status` - `@contextmanager`

W module `python1course/zaj08/fleet_tools.py` napisz funkcję `temporary_status(ambulance, status)` z dekoratorem `@contextmanager`, która na czas bloku `with` zmienia status karetki, a po wyjściu przywraca poprzedni.

```python
with temporary_status(ambulance, "servicing"):
    print(ambulance.status)  # servicing
print(ambulance.status)      # available
```

- Poprzedni status ma zostać przywrócony także po wyjątku w bloku `with`.
- Niepoprawny status (np. `"broken"`) kończy się `ValueError` z settera `status`, a status karetki się nie zmienia.

### 3. Introspekcja

W module `python1course/zaj08/introspekcja.py`:

1. Napisz funkcję `describe(obj)`, która zwraca słownik `{nazwa_atrybutu: wartość}` z atrybutami instancji. Funkcja ma działać zarówno dla obiektów z `__dict__` (`Driver`), jak i dla obiektów ze `__slots__` (`Ambulance`, `Incident`).
2. Wypisz wynik `describe()` dla karetki, incydentu i kierowcy.
3. Wypisz `Driver.__mro__` oraz wyniki `isinstance(driver, Employee)` i `issubclass(Driver, Employee)`.
4. Napisz funkcję `sort_by(queue, field)`, która zwraca listę incydentów z kolejki posortowaną według atrybutu o nazwie `field` (np. `"id"`, `"description"`, `"reported_at"`). Jeśli incydenty nie mają takiego atrybutu, funkcja zgłasza `ValueError`.

### 4. (Dla chętnych) Kolejka przez dziedziczenie

W module `python1course/zaj08/incident_list.py`:

1. Napisz klasę `IncidentList(list)` z metodą `__call__(id)` działającą jak w `IncidentQueue` oraz nadpisaną metodą `append`, która dla obiektu innego niż `Incident` zgłasza `TypeError`.
2. Sprawdź, czy obiekt, który nie jest `Incident`, da się dodać przez `extend`, `insert` i `+=`.
3. Dla dwóch niepustych obiektów `IncidentList` sprawdź typ wyniku `a + b` oraz wycinka `a[:1]` i czy da się na nich wywołać `(id)` dla istniejącego id.
4. Napisz tę samą klasę na bazie `collections.UserList` i powtórz punkty 2 i 3.

Wyniki opisz w komentarzach i porównaj z `IncidentQueue`.
