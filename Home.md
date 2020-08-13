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
Zerknij na przykładowe pliki json w katalogu definitions. Każdy json zawiera szerokość karty w pikselach (wysokość jest ustalana automatycznie) oraz definicja osobno dla frontu i tyłu karty:

```
{
	"width": 408,
	"front": {
...tutaj jest sekcja z definicją...
	},
	"back": {
...tutaj jest sekcja z definicją...
	}
}
```

- width: szerokość karty w pikselach
- front: definicja frontu karty
- back: definicja tyłu karty

Alternatywnie można zamiast ```front``` i ```back``` użyć ```multi```, które jest dowolnej długości listą definicji (na wypadek, gdyby front i back to było z jakiegoś powodu za mało)

```
{
	"width": 408,
	"multi": [{
...to jest definicja, dajmy na, to frontu karty
	},{
...to jest definicja, dajmy na, to tyłu karty
	},{
...a to, czemu nie, innego frontu, bo na przykład chcemy rozbić csv na kilka plików
	},{
...i tych definicji może tu być dowolnie dużo, a z każdej powstanie osobny atlas
	}]
}
```

Przykładowa definicja frontu karty może wyglądać następująco:

```
    "front": {
        "CSV": "attack.front.csv",
        "template": "templates\\customTemplate.svg",
        "countColumn": "count",
        "outputDir": "generated\\attack\\front",
        "atlasPath": "generated\\attack\\attack.atlas",
        "replace": [{
                "search": "#ffeebb",
                "value": "#c0c0ff"
            }, {
                "search": "%type%",
                "value": "attack"
            }, {
                "search": "%name%",
                "column": "name"
            }, {
                "search": "%text%",
                "column": "text"
            }
        ]
    }
```

- CSV : ścieżka do pliku z CSV (może być null, co oznacza brak pliku CSV - przydatne np do tyłu karty)
- template : ścieżka do pliku SVG z szablonem
- countColumn : nazwa kolumny CSV w której jest zapisana liczba kart (może być null, co oznacza 1 dla każdego wpisu w CSV)
- outputDir : ścieżka do katalogu wynikowego
- atlasPath : ścieżka w której zostanie zapisany atlas, czyli plik png ze wszystkimi kartami (może być null, wtedy atlas nie powstanie)
- replace : lista zmian, które zostaną przeprowadzone na szablonie dla każdego wpisu w CSV

lista elementów replace daje różne możliwości:
- search: to, czego szukamy w pliku svg
- column: kolumna w CSV
- value: stała wartość - niektóre rzeczy są wspólne dla całej definicji i zamiast robić kolumnę w CSV, która będzie miała zawsze taką samą wartość, lepiej użyć value
- dictionary: słownik, który zostanie użyty (możliwość użycia słownika opisze poniżej)

Oczywiście nie możemy użyć jednocześnie ```column``` i ```value```: albo bierzemy wartość z CSV, albo nie.

Tutaj warto dodać, że ```search``` może być tablicą, jeżeli chcemy zmienić wiele wartości w pliku svg na raz na podstawie jednej wartości w CSV (wtedy dictionary także powinien być tablicą), ale do tego także wrócimy.

Wróćmy do naszego przykładu. W pliku CSV znajdują się 3 kolumny: count, name i text. A w szablonie SVG znajduje się tekst %name% i %text%. Wygląda on tak:

![](https://i.imgur.com/Bd1X6N7.png)

W definicji mamy więc takie dwa elementy replace:

```
{
  "search": "%name%",
  "column": "name"
}, {
  "search": "%text%",
  "column": "text"
}
```

Oznacza to: zamień w SVG wszystkie wystąpienia %name% na zawartość kolumny _name_ w CSV, oraz wszystkie wystąpienia %text% na zawartość kolumny _text_ w nazwie.
W SVG mamy także tekst %type%, który chcemy zawsze zamienić na _attack_. Ponieważ wartość zawsze taka sama, nie potrzebujemy kolumny w CSV. Zamiast ```column``` użyjemy zatem ```value```:

```
{
  "search": "%type%",
  "value": "attack"
}
```

Nie jesteśmy ograniczeni do zmiany tekstu w pliku SVG z szablonem. Jest to plik tekstowy i możemy zmienić w praktyce wszystko co nam przyjdzie do głowy. Np. podmienić jakiś kolor:

```
{
  "search": "#ffeebb",
  "value": "#c0c0ff"
}
```

Przykładowy efekt będzie następujący:

![](https://i.imgur.com/Gz4xVqL.png)

A cały atlas będzie wyglądał np tak: [https://i.imgur.com/5FrTbej.png](https://i.imgur.com/5FrTbej.png)

Zobaczmy inny przykład. Definicja tyłu karty ma dokładnie taki sam format. Nie chcemy zapewne mieć pliku CSV, ponieważ tył zawsze będzie taki sam. Nie chcemy także tworzyć atlasu. Dlatego wartości CSV, columnCount i atlasPath ustawimy na null. Nie używamy także ```column``` w sekcji replace: jedynie ```value```:

```
    "back": {
        "CSV": null,
        "template": "templates\\customBack.svg",
        "countColumn": null,
        "outputDir": "generated\\attack",
        "atlasPath": null,
        "replace": [{
                "search": "sodipodi:sides=\"5\"",
                "value": "sodipodi:sides=\"3\""
            }, {
                "search": "%type%",
                "value": "attack"
            }, {
                "search": "#ffeebb",
                "value": "#c0c0ff"
            }
        ]
    }
```

Przykład zawiera także bardziej ciekawą zmianę w szablonie: poza kolorem zmieniamy także gwiazdę 5 ramienną na 3 ramienną.
W efekcie z takiego szablonu:
![](https://i.imgur.com/RSpuhMa.png)

uzyskamy takie tło karty:

![](https://i.imgur.com/ssBqoDD.png)

Złączmy to teraz w calość. Cały plik json wygląda tak:

```
{
    "width": 408,
    "front": {
        "CSV": "attack.front.csv",
        "template": "templates\\customTemplate.svg",
        "countColumn": "count",
        "outputDir": "generated\\attack\\front",
        "atlasPath": "generated\\attack\\attack.atlas",
        "replace": [{
                "search": "#ffeebb",
                "value": "#c0c0ff"
            }, {
                "search": "%type%",
                "value": "attack"
            }, {
                "search": "%name%",
                "column": "name"
            }, {
                "search": "%text%",
                "column": "text"
            }
        ]
    },
    "back": {
        "CSV": null,
        "template": "templates\\customBack.svg",
        "countColumn": null,
        "outputDir": "generated\\attack",
        "atlasPath": null,
        "replace": [{
                "search": "sodipodi:sides=\"5\"",
                "value": "sodipodi:sides=\"3\""
            }, {
                "search": "%type%",
                "value": "attack"
            }, {
                "search": "#ffeebb",
                "value": "#c0c0ff"
            }
        ]
    }
}
```

# TODO
- opisać słowniki
- opisać użycie list w elemencie search 
- opisać w jaki sposób zaimportować atlasy do Tabletop Simulator
- opisać jak robić tokeny, a nie karty
- poprawić przykłady: dodać przykładowe użycie słownika
- w samym kodzie przyśpieszyć eksport Inkscape (teraz odpalany jest osobny proces dla każdego pliku z osobna, a można to zrobić osobno) ... albo zrobić z tego gotowy produkt z GUI i uniezależnić to od Inkscape