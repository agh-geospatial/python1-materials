Testujesz kod z projektu karetek (`python1course/zaj05`) oraz z zaj08 (`python1course/zaj08`). Testy umieść w katalogu **`tests/`** w katalogu głównym repozytorium.

```
<repo>/
├── main_oop.py
├── pytest.ini
├── python1course/
└── tests/
    ├── conftest.py
    ├── unit/
    │   ├── test_incident.py
    │   ├── test_ambulance.py
    │   ├── test_incident_queue.py
    │   ├── test_personnel.py
    │   └── test_zaj08.py
    └── e2e/
        └── test_dispatch.py
```

!!! warning "Unikalne nazwy plików testów"
    Katalogi `tests/unit/` i `tests/e2e/` nie mają plików `__init__.py`, więc dwa pliki testów o tej samej nazwie w różnych katalogach spowodują błąd przy zbieraniu testów.

---

## 📝 Zadania

### 1. Konfiguracja

1. Zainstaluj w kontenerze `pytest` i `pytest-cov`.
2. Utwórz w katalogu głównym repozytorium plik `pytest.ini`:
    ```ini
    [pytest]
    testpaths = tests
    pythonpath = .
    ```
3. Utwórz `tests/conftest.py` z fixtures:
    - `reset_ids` z `autouse=True` - wywołuje `reset_id_counter()` dla `Incident` i `Ambulance`, żeby w każdym teście ID zaczynały się od `1`,
    - `ambulance` - karetka o statusie `"available"`,
    - `queue` - `IncidentQueue` z trzema incydentami o priorytetach `"low"`, `"high"` i `"critical"`.
4. Uruchom `pytest`. Na razie powinien zgłosić, że nie znalazł testów (`no tests ran`).

### 2. `Incident`

W `tests/unit/test_incident.py` przetestuj:

- automatyczne ID: dwa kolejno utworzone incydenty mają `id` równe `1` i `2`,
- wartości domyślne: `priority == "medium"`, `status == "reported"`, `reporter_name is None`,
- tworzenie incydentu z każdym poprawnym priorytetem (parametryzacja) oraz `ValueError` z konstruktora dla niepoprawnych, np. `Incident("A", priority="urgent")`, `""`, `None` (parametryzacja z `ids`). Konstruktor ma sprawdzać priorytet przez `validate_priority()`,
- `update_status()` dla każdego dozwolonego statusu oraz `ValueError` dla niedozwolonego,
- że po nieudanym `update_status()` status się nie zmienia,
- `get_age_in_minutes()` - ustaw `incident.reported_at` na `datetime.now() - timedelta(minutes=30)` i sprawdź wynik (`pytest.approx` z tolerancją `abs=1`).

### 3. `Ambulance`

W `tests/unit/test_ambulance.py` przetestuj:

- zmianę statusu przez property oraz `ValueError` dla niedozwolonego statusu,
- `update_location()`,
- `__eq__`: karetka jest równa sama sobie, dwie różne karetki nie są równe, a porównanie z obiektem innego typu (np. `"karetka"`) zwraca `False`,
- `validate_id()` dla kilku wartości (parametryzacja), np. `1`, `0`, `-5`, `"1"`,
- że przypisanie nowego atrybutu (`ambulance.whatever = "x"`) kończy się `AttributeError`,
- że `get_instances_count()` zmienia się po utworzeniu nowej karetki. Licznik nie jest resetowany między testami, więc porównuj wartość przed i po, a nie konkretną liczbę.

### 4. `IncidentQueue`

W `tests/unit/test_incident_queue.py` (korzystając z fixture `queue`) przetestuj:

- `len(queue)`, `bool(queue)` i `bool(IncidentQueue())`,
- że `queue += "tekst"` nie dodaje elementu,
- że `queue + incident` zwraca nową kolejkę, a oryginalna kolejka się nie zmienia,
- `incident in queue` dla dodanego i niedodanego incydentu,
- `queue(id)` dla istniejącego id oraz `ValueError` dla nieistniejącego (`match=`),
- że zagnieżdżone pętle po kolejce przechodzą `len(queue) ** 2` par,
- generatory `by_status()` i `by_priority()`.

### 5. Personel

W `tests/unit/test_personnel.py` przetestuj:

- `Employee.display_info()` i `Employee.update_salary()` - obie metody wypisują tekst, więc użyj fixture `capsys`,
- `Driver.display_info()` - zwraca napis w formacie z zaj05,
- że `Driver` jest instancją `Employee`.

### 6. Kod z zaj08

W `tests/unit/test_zaj08.py` przetestuj `FileLock` i `temporary_status`:

- `FileLock` w katalogu z fixture `tmp_path` (ścieżkę przekaż jako `str(tmp_path / "data.txt")`): plik `.lock` istnieje wewnątrz bloku `with` i nie istnieje po wyjściu z niego,
- plik `.lock` jest usuwany także po wyjątku w bloku `with`,
- `TimeoutError`, gdy plik `.lock` już istnieje (użyj małego `timeout`, np. `0.3`),
- `temporary_status` przywraca poprzedni status - po normalnym zakończeniu bloku i po wyjątku.

### 7. Scenariusz e2e

W `tests/e2e/test_dispatch.py` napisz test całego scenariusza obsługi zgłoszeń:

1. Do kolejki trafiają trzy zgłoszenia o różnych priorytetach.
2. Zgłoszenie `"critical"` (znalezione przez `by_priority`) dostaje status `"assigned"`, a karetka `"on_mission"`.
3. Po obsłużeniu zgłoszenie ma status `"resolved"`, a karetka wraca do `"available"`.
4. `by_status("reported")` zwraca dwa pozostałe zgłoszenia, a `by_status("resolved")` - jedno.

### 8. Pokrycie kodu

1. Uruchom:
    ```bash
    pytest --cov=python1course.zaj05 --cov-report=term-missing
    ```
2. Utwórz w katalogu głównym repozytorium plik `.coveragerc`, który wyklucza z raportu bloki `if __name__ == "__main__"`, i uruchom raport ponownie:
    ```ini
    [report]
    exclude_also =
        if __name__ == .__main__.:
    ```
3. Znajdź w raporcie niepokryte linie i dopisz testy, które je wykonają. Cel: co najmniej 90% pokrycia dla `python1course.zaj05`.

### 9. (Dla chętnych)

1. Przetestuj `get_age_in_minutes()` bez ręcznego ustawiania `reported_at`: podmień `datetime` w module `incident` za pomocą `patch` albo `monkeypatch`, tak żeby `datetime.now()` zwracało ustaloną datę.
2. Oznacz test `TimeoutError` z zadania 6 markerem `slow`, zarejestruj marker w `pytest.ini` i uruchom `pytest -m "not slow"`.
3. Wygeneruj raport HTML (`--cov-report=html`) i otwórz `htmlcov/index.html`.
