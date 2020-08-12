# Why not English?

I don't think anybody will find it useful, but ask me, and I will translate this page.

# Motywacja

Uważam, że gry planszowe powinno się testować na komputerze, a że nie znalazłem do tego odpowiednich narzędzi, wspomogłem się skryptami powershellowymi. Ostrzegam: są surowe i nie pisałem ich z myślą o udostępnianiu innym. Dlatego nie nazwałbym tego gotowym produktem i nie testowałem tego jak bym testował gotowy produkt. Oznacza to, że nie jestem pewien, czy nie ma tu jakiś błędów, które mogą wyrządzić szkody. Nie biorę odpowiedzialności: u mnie działa, ale to nie znaczy, że zadziała u Ciebie.

# Co to w zasadzie robi?

Należy przygotować szablon kart w formacie svg. Skrypty na podstawie tego szablonu, konfiguracji w pliku json i definicji w pliku csv, generują karty w formacie png, a potem łączą je w atlas 10x7, czyli po 70 kart w jednym png. Taki atlas bardzo łatwo wrzucić do Tabletop Simulator.

# Co będzie potrzebne

- Powershell (masz Windowsa, to prawie na pewno masz Powershella, wyszukaj w Start Menu)
- Inkscape, czyli program do grafiki wektorowej (ściągnij stąd: https://inkscape.org/)
- Jakiś edytor, który obsługuje pliki CSV, czyli od biedy nawet notatnik.
- Jakiś edytor do plików json, czyli notatnik.

# Przygotowanie

Po pierwsze, ściągnij skrypty z repo https://github.com/un1q/PSCardTemplates. Poza skryptami znajduje się tam przykładowy template w odpowiednich wymiarach i trzy przykładowe pliki json z konfiguracją, oraz przykładowe pliki CSV.

Skrypty są napisane w powershellu. Jeżeli nigdy nie korzystałeś, to musisz wiedzieć, że domyślnie Powershell nie pozwala na uruchamianie skryptów. Osobiście proponuję ustawić uprawnienia na RemoteSigned. Oznacza to możliwość uruchamiania skryptów lokalnych i podpisanych cyfrowo skryptów z internetu. A robi się to tak: uruchamia się Powershella z uprawnieniami administratora ("Uruchom jako administrator" z menu kontekstowego), a następnie wpisuje się polecenie:

```Set-ExecutionPolicy RemoteSigned```

(Można przeczytać o tym np. tutaj: https://spece.it/uruchomic-skrypt-powershell-ustawic-execution-policy/)

Ponieważ jestem leniwy i robiłem te skrypty dla siebie, ustawiłem w nich na sztywno ścieżkę do Inkscape. Jeżeli więc przez przypadek Inkscape nie jest u ciebie zainstalowany w 'C:\Program Files\Inkscape\bin\inkscape.com', to musisz zmienić pierwszą linijkę pliku decker.ps1.

# Jak to działa

Cały kod jest w jednym pliku: decker.ps1. Należy go uruchomić z poziomu Powershella. Kod sam z siebie niczego nie zrobi, poza zdefiniowaniem kilku funkcji, które trzeba będzie uruchomić. Najważniejszą funkcją jest Create-Deck, która to funkcja robi wszystko, co jest skonfigurowane w pliku json (ścieżkę do pliku trzeba podać w parametrze). A więc tak:

```
# Odpalamy Powershell, przechodzimy do katalogu w którym jest skrypt:
cd c:\...\PSCardTemplates

# Potem go uruchamiamy (uwaga: ta kropka z przodu to nie jest błąd)
. .\decker.ps1

# Od tej pory możemy uruchamiać funkcję Create-Deck podając parametr JsonPath
# Skrypt zawiera trzy przykładowe definicje, więc możesz od razu spróbować:
Create-Deck -JsonPath .\definitions\fights.json
```

Co robi skrypt

1. Wczytuje sobie konfigurację z podanego pliku json.
2. W tej konfiguracji jest link do csv, link do szablonu (svg), katalog do którego będzie wrzucony wynik, itp.
3. Skrypt kasuje zawartość katalogu wyjściowego (na wypadek, gdybyś coś usunął z pliku CSV - nie chcemy starych rzeczy). Skrypt powinien zapytać cię o zgodę przed skasowaniem.
4. Dla każdej linijki z CSV skrypt tworzy sobie tymczasowy plik svg na podstawie szablonu, podmienia w nim niektóre wartości.
5. Używa Inkscape do zamiany tego pliku z svg na png. Każda nazwa pliku zaczyna się od liczby oznaczającej liczność danej karty w deku.
6. Łączy wszystkie png w jeden (lub więcej, jeżeli kart jest ponad 70) obrazek png.

# Jak przygotować szablon

Zobacz przykładowe pliki svg w katalogu templates. Używam szablonów o rozmiarze 408x585, bo takie są w domyślne w Tabletop.
Bardzo możliwe, że te przykładowe szablony, które tam umieściłem, wystarczą Ci na początek.

Pliki svg otwierasz w Inkscape, ale jak je otworzysz w Notepad++, albo innym notatniku, to zobaczysz, że to tak naprawdę XML. Oznacza to, że bardzo łatwo jest podmienić w ich niektóre wartości. Właśnie w taki sposób działa skrypt.

# Jak przygotować CSV

CSV to plik tesktowy w którym kolumny rozdzielane są tabulatorami, albo średnikami. Ja wybrałem tabulatory, ponieważ być może będziesz chciał użyć średników w wartościach. Pierwszy wiersz to nagłówek. Nazwy kolumn są dowolne. Nie zapomnij o kolumnie w której będziesz trzymał liczbę kart (pewnie niektórych kart chcesz mieć w decku po kilka). Jeżeli w jakimś opisie chcesz wstawić łamanie linii, to zamiast tego użyj znaku |. Obejrzyj sobie przykładowe pliki CSV w katalogu definitions.

# Jak przygotować plik JSON

Tutaj może być troszkę więcej roboty, bo skrypty są mało odporne na błędy. Po pierwsze: to musi być poprawny JSON, czyli wszystkie przecinki muszą być tam, gdzie muszą być, wszystkie nawiasy muszą być takie jakie muszą być, itp.
Zerknij na przykładowe pliki json w katalogu definitions. Budowa pliku jest następująca :

```
{
	"width": 408, <- szerokość karty
	"front": { <- to jest definicja frontu karty
...to opiszę niżej...
	},
	"back": { <- to jest definicja tyłu karty
...to opiszę niżej...
	}
}
```

Alternatywnie można też zrobić tak:

```
{
	"width": 408, <- szerokość karty
	"multi": [{
...to jest definicja, dajmy na, to frontu karty
	},{
...to jest definicja, dajmy na, to tyłu karty
	},{
...a to, czemu nie, innego frontu, bo na przykład chcemy zdefiniować wiele decków w jednym jsonie
	},{
...i tych definicji może tu być dowolnie dużo
	}]
}
```

cdn