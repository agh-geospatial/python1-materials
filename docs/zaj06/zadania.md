## Przygotowanie

1. Zmerguj ewentualny PR ze starterem (jeśli jeszcze nie).
2. Zaktualizuj `main` i załóż gałąź roboczą:
   ```bash
   git checkout main
   git pull
   git checkout -b zaj06
   ```

Pracujesz nadal w **`python1course/zaj05`** oraz **`main_oop.py`**.

Założenie: z zaj05 masz działające `Employee` / `Driver` (odkomentowany fragment w `main_oop.py` nie wywala programu).

---

## Przykład - to, co już jest w starterze

Przeczytaj i uruchom:

```bash
python -m python1course.zaj05.fleet.ambulance
python -m python1course.zaj05.operations.incident_queue
```

Zwróć uwagę na:

- `@staticmethod validate_id` oraz `@classmethod get_instances_count` w `Ambulance`,
- zakomentowane `__slots__` (musi zawierać `_status`, nie `status`),
- atrybuty `_status`, `__instances_count`, `__queue` (patrz materiały o prywatności),
- fakt, że `Incident` na start przyjmuje **`(id, description)`** - w zadaniach poniżej część API zmienisz świadomie.

---

## 📝 Zadania

### 1. Automatyczne ID (`@classmethod`)

Zmodyfikuj **`Incident`** oraz **`Ambulance`**, żeby miały atrybut klasy `__max_id` (albo równoważny licznik) i metody:

- `get_next_id(cls)` - zwraca kolejny ID i zwiększa licznik,
- `reset_id_counter(cls)` - ustawia licznik z powrotem na start.

Konstruktory **nie przyjmują już `id` z zewnątrz** - nadają go same.

**Skutek dla reszty kodu:** zaktualizuj `main_oop.py` oraz dema w `if __name__ == "__main__"`, np.:

```python
# było: Incident(1, "Power outage in sector 4")
incident1 = Incident("Power outage in sector 4")

# było: Ambulance(1, "Type A", "available", (...), [...])
ambulance1 = Ambulance("Type A", "available", (50.095340, 18.920282), ["Defibrillator", "Oxygen tank"])
```

`get_instances_count` może zostać - to osobny licznik utworzonych karetek, nie myl go z `__max_id`.

### 2. `__slots__` na `Ambulance`

1. Odkomentuj `__slots__` w `Ambulance` (z `_status`).
2. Upewnij się, że tworzenie karetek i zmiana `status` nadal działają.
3. Sprawdź, że `ambulance.whatever = "x"` kończy się `AttributeError`.

### 3. Rozbudowa `Incident` (sloty + property)

Rozszerz `Incident` o:

- `priority` - jeden z: `"low"`, `"medium"`, `"high"`, `"critical"`,
- `reported_at` - domyślnie `datetime.now()` (zaimportuj `datetime`),
- `status` - property z dozwolonymi: `"reported"`, `"assigned"`, `"in_progress"`, `"resolved"` (domyślnie `"reported"`); zły status → `ValueError` (wzoruj się na `Ambulance.status`),
- opcjonalnie `reporter_name`, `reporter_phone`.

Wymagania:

- użyj `__slots__` (pamiętaj o polu na `_status`, jeśli status idzie przez property),
- `@staticmethod validate_priority(priority)` - zwraca `bool` albo rzuca wyjątek (wybierz jedną konwencję i trzymaj się jej),
- metoda `get_age_in_minutes()`,
- metoda `update_status(new_status)` korzystająca z settera,
- zaktualizuj `__str__` / `__repr__`,
- zaktualizuj miejsca tworzenia `Incident(...)` w `main_oop.py` i demach.

### 4. (Dla chętnych) `Station` + ABC

W `python1course/zaj05/fleet/` dodaj `BaseStation` (`ABC`) z abstrakcyjnymi `is_ambulance_available()` oraz `get_station_info()`, oraz konkretną `Station` (lokalizacja, karetka, kierowca, pracownik). Szczegóły jak w starszych materiałach kursu - nie jest to wymagane do zaliczenia tematu zajęć.

---

### Uwagi zgodności ze starterem

- Pakiet zostaje `zaj05` w ścieżce importów.
- `IncidentQueue` na tych zajęciach **tylko używasz** (`+=`, `print`, `len`) - głębokie operatory i poprawka iteratora są na zaj07.
- `Employee` / `Driver` nie muszą dostawać auto-ID, chyba że chcesz ujednolicić API we własnym zakresie.
