Testy automatyczne sprawdzają, czy kod działa zgodnie z oczekiwaniami, i pozwalają wykryć, że nowa zmiana zepsuła coś, co wcześniej działało. W Pythonie standardem jest biblioteka **pytest**: czytelne asercje, parametryzacja, fixtures i duży ekosystem wtyczek.

## Instalacja i uruchamianie

```bash
conda install -y pytest pytest-cov
```

```bash
pytest                          # wszystkie testy
pytest tests/unit/              # tylko wybrany katalog
pytest tests/unit/test_konto.py # tylko wybrany plik
pytest -v                       # nazwa i wynik każdego testu
pytest -x                       # zatrzymaj po pierwszym niepowodzeniu
pytest -k "wyplata"             # tylko testy z "wyplata" w nazwie
```

## Organizacja testów

Testy trzyma się w osobnym katalogu `tests/` w katalogu głównym repozytorium, obok pakietu z kodem:

```
<repo>/
├── sklep/
│   ├── __init__.py
│   └── konto.py
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   └── test_konto.py
│   └── e2e/
│       └── test_przelewy.py
└── pytest.ini
```

pytest sam znajduje testy: pliki `test_*.py` i w nich funkcje `test_*` (oraz metody `test_*` w klasach `Test*`).

Konfiguracja w pliku `pytest.ini`:

```ini
[pytest]
testpaths = tests
pythonpath = .
addopts = -v
```

- `testpaths` - gdzie szukać testów, gdy uruchamiasz samo `pytest`,
- `pythonpath = .` - dodaje katalog główny repozytorium do ścieżki importów. Bez tego `import sklep` w testach z katalogu `tests/` kończy się `ModuleNotFoundError`,
- `addopts` - opcje dodawane do każdego uruchomienia.

## Pierwszy test

Kod, który będziemy testować:

```python
# sklep/konto.py
class Konto:
    def __init__(self, wlasciciel, saldo=0):
        self.wlasciciel = wlasciciel
        self.saldo = saldo

    def wplata(self, kwota):
        if kwota <= 0:
            raise ValueError("Kwota musi być dodatnia")
        self.saldo += kwota

    def wyplata(self, kwota):
        if kwota > self.saldo:
            raise ValueError("Brak środków")
        self.saldo -= kwota
```

Test to zwykła funkcja z instrukcją `assert`:

```python
# tests/unit/test_konto.py
from sklep.konto import Konto


def test_wplata_zwieksza_saldo():
    konto = Konto("Jan", saldo=100)
    konto.wplata(50)
    assert konto.saldo == 150
```

Gdy asercja nie jest spełniona, pytest pokazuje obie porównywane wartości:

```
>       assert konto.saldo == 150
E       assert 140 == 150
E        +  where 140 = <sklep.konto.Konto object at 0x...>.saldo
```

## Asercje

```python
def test_asercje():
    assert wynik == oczekiwany
    assert wynik != inny
    assert warunek
    assert not warunek
    assert element in kolekcja
    assert "fragment" in tekst
    assert isinstance(obiekt, Konto)
    assert 0 <= wartosc <= 100
    assert 0.1 + 0.2 == pytest.approx(0.3)  # porównanie liczb zmiennoprzecinkowych
```

`0.1 + 0.2 == 0.3` daje w Pythonie `False` przez błędy zaokrągleń, dlatego liczby `float` porównuje się przez `pytest.approx`.

## Testowanie wyjątków

`pytest.raises` to [menedżer kontekstu](../zaj08/menedzery_kontekstu.md): test przechodzi tylko wtedy, gdy w bloku `with` wystąpi podany wyjątek.

```python
import pytest
from sklep.konto import Konto


def test_wyplata_ponad_saldo_zglasza_blad():
    konto = Konto("Jan", saldo=100)
    with pytest.raises(ValueError):
        konto.wyplata(500)


def test_wyplata_ponad_saldo_komunikat():
    konto = Konto("Jan", saldo=100)
    with pytest.raises(ValueError, match="Brak środków"):
        konto.wyplata(500)


def test_wyplata_ponad_saldo_nie_zmienia_salda():
    konto = Konto("Jan", saldo=100)
    with pytest.raises(ValueError) as exc_info:
        konto.wyplata(500)
    assert "środków" in str(exc_info.value)
    assert konto.saldo == 100
```

`match` to wyrażenie regularne szukane w komunikacie wyjątku.

## Parametryzacja

Zamiast kopiować ten sam test dla różnych danych, używa się `@pytest.mark.parametrize`. pytest uruchomi test osobno dla każdego zestawu argumentów.

```python
import pytest
from sklep.konto import Konto


@pytest.mark.parametrize("kwota, oczekiwane_saldo", [
    (1, 101),
    (50, 150),
    (0.5, 100.5),
])
def test_wplata(kwota, oczekiwane_saldo):
    konto = Konto("Jan", saldo=100)
    konto.wplata(kwota)
    assert konto.saldo == pytest.approx(oczekiwane_saldo)


@pytest.mark.parametrize("kwota", [0, -1, -100], ids=["zero", "minus_jeden", "minus_sto"])
def test_wplata_niedodatnia_zglasza_blad(kwota):
    with pytest.raises(ValueError):
        Konto("Jan").wplata(kwota)
```

`ids` nadaje czytelne nazwy przypadkom w wyniku `pytest -v`, np. `test_wplata_niedodatnia_zglasza_blad[zero]`.

## Fixtures

Fixture to funkcja przygotowująca dane albo zasób dla testu. Test dostaje wynik fixture, gdy wpisze jej nazwę jako parametr.

```python
import pytest
from sklep.konto import Konto


@pytest.fixture
def konto():
    return Konto("Jan", saldo=100)


def test_wplata(konto):
    konto.wplata(50)
    assert konto.saldo == 150


def test_wyplata(konto):
    konto.wyplata(30)
    assert konto.saldo == 70  # nowe konto - zmiana z test_wplata nie ma wpływu
```

Fixture jest domyślnie tworzona od nowa dla każdego testu, więc testy nie wpływają na siebie nawzajem.

### Setup i teardown (`yield`)

Kod przed `yield` przygotowuje zasób, kod po `yield` sprząta po teście - także wtedy, gdy test się nie powiedzie.

```python
import sqlite3
import pytest


@pytest.fixture
def baza():
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE klienci (imie TEXT)")
    yield conn
    conn.close()


def test_zapis_klienta(baza):
    baza.execute("INSERT INTO klienci VALUES ('Jan')")
    assert baza.execute("SELECT imie FROM klienci").fetchone()[0] == "Jan"
```

### `scope` i `autouse`

```python
@pytest.fixture(scope="function")  # domyślnie - nowa wartość dla każdego testu
def konto():
    return Konto("Jan")

@pytest.fixture(scope="module")    # jedna wartość dla wszystkich testów w pliku
def konfiguracja():
    return wczytaj_konfiguracje()

@pytest.fixture(scope="session")   # jedna wartość dla całego uruchomienia pytest
def polaczenie():
    return utworz_polaczenie()
```

Fixture z `autouse=True` uruchamia się automatycznie przed każdym testem, bez wpisywania jej nazwy w parametrach. Przydaje się do resetowania stanu współdzielonego, np. atrybutów klasy:

```python
@pytest.fixture(autouse=True)
def reset_licznika():
    Konto.liczba_kont = 0
```

### `conftest.py`

Fixtures zdefiniowane w `tests/conftest.py` są dostępne we wszystkich testach w katalogu `tests/` i jego podkatalogach - bez importowania.

```python
# tests/conftest.py
import pytest
from sklep.konto import Konto


@pytest.fixture
def konto():
    return Konto("Jan", saldo=100)
```

```python
# tests/unit/test_konto.py
def test_saldo_poczatkowe(konto):
    assert konto.saldo == 100
```

### Wbudowane fixtures

| Fixture | Do czego |
|---|---|
| `tmp_path` | tymczasowy katalog (`pathlib.Path`), osobny dla każdego testu |
| `capsys` | przechwytuje to, co kod wypisał przez `print()` |
| `monkeypatch` | tymczasowo podmienia atrybuty, zmienne środowiskowe itp. - zmiany są cofane po teście |

```python
def test_zapis_do_pliku(tmp_path):
    plik = tmp_path / "raport.txt"
    plik.write_text("OK", encoding="utf-8")
    assert plik.read_text(encoding="utf-8") == "OK"


def powitaj(imie):
    print(f"Cześć, {imie}!")


def test_powitanie(capsys):
    powitaj("Ala")
    wypisane = capsys.readouterr()
    assert wypisane.out == "Cześć, Ala!\n"
```

## Rodzaje testów

- **Jednostkowe** (*unit*) - jedna funkcja albo klasa w izolacji. Szybkie, bez plików, sieci i baz danych.
- **Integracyjne** (*integration*) - współpraca kilku modułów albo kodu z zasobem zewnętrznym (plik, baza danych).
- **End-to-end** (*e2e*) - cały scenariusz z perspektywy użytkownika, od początku do końca.

```python
# tests/e2e/test_przelewy.py
import pytest
from sklep.konto import Konto


def test_przelew_miedzy_kontami():
    jan = Konto("Jan", saldo=100)
    ala = Konto("Ala")

    jan.wyplata(40)
    ala.wplata(40)

    with pytest.raises(ValueError):
        jan.wyplata(1000)

    assert jan.saldo == 60
    assert ala.saldo == 40
```

## Markery

```python
import sys
import pytest


@pytest.mark.skip(reason="Funkcjonalność w trakcie implementacji")
def test_nowa_funkcja():
    ...


@pytest.mark.skipif(sys.platform == "win32", reason="Nie działa na Windows")
def test_tylko_linux():
    ...


@pytest.mark.xfail(reason="Znany błąd zaokrągleń")
def test_znany_blad():
    ...


@pytest.mark.slow
def test_dlugie_obliczenia():
    ...
```

Własne markery (jak `slow`) rejestruje się w `pytest.ini`:

```ini
[pytest]
markers =
    slow: testy, które długo trwają
```

Wybór testów po markerach: `pytest -m slow`, `pytest -m "not slow"`.

## Mockowanie

Mock to sztuczny obiekt podstawiany w miejsce prawdziwej zależności: zegara, sieci, bazy danych, losowości. Dzięki temu test jest szybki i daje zawsze ten sam wynik.

### `MagicMock`

```python
from unittest.mock import MagicMock

import pytest


def pobierz_kurs(klient_api, waluta):
    return klient_api.kurs(waluta) * 1.02


def test_pobierz_kurs():
    api = MagicMock()
    api.kurs.return_value = 4.0

    assert pobierz_kurs(api, "EUR") == pytest.approx(4.08)
    api.kurs.assert_called_once_with("EUR")
```

`MagicMock` przyjmie każde wywołanie metody. `return_value` ustala, co ma zwrócić, a `assert_called_once_with` sprawdza, jak go wywołano.

### `patch`

`patch` podmienia na czas testu obiekt **w module, który go używa**. Przykład: funkcja korzysta z aktualnej daty, więc bez mocka jej wynik zależy od dnia uruchomienia testu.

```python
# sklep/promocje.py
from datetime import datetime


def czy_weekend():
    return datetime.now().weekday() >= 5
```

```python
# tests/unit/test_promocje.py
from datetime import datetime
from unittest.mock import patch

from sklep.promocje import czy_weekend


def test_sobota_to_weekend():
    with patch("sklep.promocje.datetime") as mock_datetime:
        mock_datetime.now.return_value = datetime(2026, 1, 3)  # sobota
        assert czy_weekend() is True
```

!!! warning "Patchuj tam, gdzie nazwa jest używana"
    `sklep/promocje.py` robi `from datetime import datetime`, więc w module `sklep.promocje` istnieje własna nazwa `datetime`. Trzeba podmienić `"sklep.promocje.datetime"`, a nie `"datetime.datetime"`.

Tę samą podmianę można zrobić przez `monkeypatch.setattr("sklep.promocje.datetime", ...)`.

## Pokrycie kodu (coverage)

Wtyczka `pytest-cov` mierzy, które linie kodu zostały wykonane podczas testów:

```bash
pytest --cov=sklep                          # podsumowanie w terminalu
pytest --cov=sklep --cov-report=term-missing # numery niepokrytych linii
pytest --cov=sklep --cov-report=html        # raport HTML w katalogu htmlcov/
pytest --cov=sklep --cov-fail-under=80      # niepowodzenie, gdy pokrycie < 80%
```

```
Name               Stmts   Miss  Cover   Missing
------------------------------------------------
sklep/__init__.py      0      0   100%
sklep/konto.py        12      1    92%   14
------------------------------------------------
TOTAL                 12      1    92%
```

Fragmenty, których nie ma sensu testować, np. przykłady w blokach `if __name__ == "__main__"`, wyklucza się z raportu w pliku `.coveragerc` w katalogu głównym repozytorium:

```ini
[report]
exclude_also =
    if __name__ == .__main__.:
```

Każda linia pod `exclude_also` to wyrażenie regularne (`.` pasuje do dowolnego znaku, więc obejmuje oba rodzaje cudzysłowów). Linia pasująca do wzorca jest wykluczana razem z całym blokiem, który otwiera.

100% pokrycia nie oznacza braku błędów - mówi tylko, że każda linia wykonała się przynajmniej raz. Pokazuje za to, których fragmentów kodu nie sprawdza żaden test.

## Wzorzec AAA (Arrange - Act - Assert)

```python
def test_wyplata_zmniejsza_saldo():
    # Arrange - przygotowanie danych
    konto = Konto("Jan", saldo=100)

    # Act - wykonanie testowanej operacji
    konto.wyplata(30)

    # Assert - sprawdzenie wyniku
    assert konto.saldo == 70
```

## Dobre praktyki

**Nazwa mówi, co jest testowane i czego oczekujemy:**

```python
# ❌
def test_1(): ...
def test_konto(): ...

# ✅
def test_wplata_zwieksza_saldo(): ...
def test_wyplata_ponad_saldo_zglasza_blad(): ...
```

**Testy są niezależne od siebie i od kolejności uruchamiania:**

```python
# ❌ test_wyplata działa tylko po test_wplata
konto = Konto("Jan")

def test_wplata():
    konto.wplata(100)

def test_wyplata():
    konto.wyplata(100)

# ✅ każdy test przygotowuje własne dane (albo dostaje je z fixture)
def test_wyplata():
    konto = Konto("Jan", saldo=100)
    konto.wyplata(100)
    assert konto.saldo == 0
```

**Jeden test sprawdza jedno zachowanie.** Gdy test o nazwie `test_wplata_zwieksza_saldo` się nie powiedzie, od razu wiadomo, co nie działa.
