# Generowanie opisów ogłoszeń sprzedaży odzieży z danych strukturalnych przedmiotu

Projekt końcowy z przedmiotu Przetwarzanie Języka Naturalnego (PJATK, semestr zimowy 2026/27).

## Zespół

- Hubert (@HubPL)
- Mikołaj (@noyex)
- Kacper (@Ayato2)

Prowadzący: pczapiewski@pjwstk.edu.pl

## Opis projektu

### Zastosowanie

Stash to aplikacja mobilna do katalogowania garderoby, którą rozwijamy w ramach pracy inżynierskiej (obecnie na etapie tworzenia). Po dodaniu ubrania do szafy aplikacja przechowuje ustrukturyzowane dane przedmiotu (m.in. kategorię, podkategorię, markę, model, kolory, rozmiar, materiał, krój, styl, pory roku oraz szacowaną wartość w PLN), ale **nie posiada zakładki ani pola z opisem ogłoszenia**.

- **Odbiorca:** użytkownik Stasha, który chce sprzedać rzecz ze swojej garderoby na Vinted lub OLX.
- **Sytuacja użycia:** użytkownik wybiera rzecz ze swojej szafy w aplikacji, dopisuje brakujące informacje potrzebne przy wystawieniu (stan, ewentualne wady i cenę sprzedaży), a następnie generuje gotowe ogłoszenie.
- **Ułatwiana czynność:** napisanie tytułu i opisu ogłoszenia. Dziś użytkownik musi przepisywać wszystkie parametry ręcznie, mimo że aplikacja już je przechowuje.

**Problem NLP:** generowanie tekstu w języku polskim na podstawie danych strukturalnych (*data-to-text*). Kluczowym wymaganiem jest **wierność danym wejściowym** — model nie może dopowiadać informacji nieobecnych na wejściu (np. zmyślonego rozmiaru, składu materiału czy zawyżonego stanu), ponieważ nieprawdziwe dane w ogłoszeniu mają realne konsekwencje dla kupującego i sprzedającego.

### Wejście

Rekord JSON oparty na rzeczywistym schemacie tabeli `wardrobeItems` w Stashu:

- **pola z katalogu szafy w Stashu:** `name` (nazwa), `category` (`tops`, `bottoms`, `outerwear`, `dresses`, `shoes`, `bags`, `accessories`, `other`), `subcategory` (np. `sneakers`, `hoodie`, `jeans`, `trench`), `brand` (marka), `model`, `colors` (lista kolorów), `size` (rozmiar), `material` (materiał), opcjonalne cechy `traits` (`fit`, `warmth`, `style`, `pattern`, `length`, `sleeves`, `seasons`, `occasions`) oraz `estimatedValue` (PLN);
- **pola dopytywane od użytkownika przy wystawianiu ogłoszenia:** `stan`, opcjonalne `wady` oraz `cena` (użytkownik może przyjąć lub skorygować szacowaną wartość ze Stasha).

Język danych: wartości słownikowe mapowane na język polski, nazwy marek i modeli w oryginalnym brzmieniu.

### Wyjście

Tytuł ogłoszenia oraz opis w języku polskim (kilka zdań), oparty wyłącznie na danych wejściowych.

### Przykład (ilustracyjny, nie pochodzi z danych)

Wejście:

```json
{
  "name": "Nike Air Force 1 '07",
  "category": "shoes",
  "subcategory": "sneakers",
  "brand": "Nike",
  "model": "Air Force 1 '07",
  "colors": ["biały"],
  "size": "43",
  "material": "skóra",
  "traits": {
    "style": "streetwear",
    "pattern": "solid",
    "seasons": ["spring", "autumn"],
    "occasions": ["everyday"]
  },
  "estimatedValue": 280,
  "stan": "bardzo dobry",
  "wady": "lekkie zagniecenia na czubkach",
  "cena": 250
}
```

Oczekiwany wynik:

> **Tytuł:** Nike Air Force 1 '07 białe, rozmiar 43
>
> **Opis:** Sprzedam białe sneakersy Nike Air Force 1 '07 w rozmiarze 43, w stylu streetwear — idealne na co dzień na wiosnę i jesień. Wykonane ze skóry, gładkie. Buty są w bardzo dobrym stanie, widoczne są jedynie lekkie zagniecenia na czubkach. Cena: 250 zł.

### Granice projektu

W zakresie (MVP):

- generowanie tytułu i opisu ogłoszenia z danych strukturalnych przedmiotu;
- wyłącznie język polski;
- kategorie odzieży, obuwia i akcesoriów obsługiwane przez Stash;
- porównanie podejść do generowania tekstu (w tym fine-tuning modelu) i ocena jakości opisów, ze szczególnym uwzględnieniem ich zgodności z danymi wejściowymi (brak halucynacji).

Poza zakresem MVP:

- analiza zdjęć (rozpoznawanie rzeczy ze zdjęcia i metki realizuje już aplikacja Stash; zdjęcia nie są wejściem projektu);
- estymacja widełek cenowych przedmiotu — poza zakresem MVP (Stash zbiera już `estimatedValue`; rozszerzenie modelu o predykcję widełek cenowych traktujemy jako potencjalny kierunek rozwoju po zrealizowaniu głównego zadania NLP);
- publikowanie ogłoszeń i integracja z serwisami sprzedażowymi (Vinted/OLX);
- produkcyjne wdrożenie modelu w aplikacji mobilnej;
- ocena autentyczności przedmiotów.

## Dane

### Źródło i dostęp

Ze względu na brak gotowego, publicznego polskiego zbioru łączącego pełne atrybuty odzieży (wraz ze stanem i wadami) z opisami ogłoszeń prywatnych, planujemy podejście hybrydowe łączące dane własne, otwarte datasety oraz dane syntetyczne do treningu:

1. **Korpus własny ze Stasha (podstawa i złoty zbiór ewaluacyjny).** Każdy z trzech członków zespołu dodaje ok. 20 ubrań ze swojej szafy do schematu Stasha (~60 rekordów) i ręcznie pisze do nich wzorcowy polski tytuł oraz opis ogłoszenia (uzupełniając stan, ewentualne wady i cenę). Ponieważ Stash przechowuje wyłącznie dane wejściowe bez opisów, ręczne opisy stanowią w 100% ludzki, wierny schematowi aplikacji zbiór testowy/walidacyjny (oraz bazę realnych rekordów).
2. **Dane syntetyczne generowane przez LLM (uzupełnienie treningu).** Połączenie realnych rekordów ze Stasha (oraz rozszerzonych wariantów parametrów, stanu i wad) z opisami wygenerowanymi przez duży model językowy, wykorzystywane **wyłącznie w zbiorze treningowym** do fine-tuningu mniejszego modelu docelowego. Zbiór testowy pozostaje w 100% złożony z opisów napisanych przez ludzi, a udział danych syntetycznych i ich wpływ na jakość opiszemy w raporcie.
3. **Otwarte zbiory publiczne (do treningu / fine-tuningu i eksperymentów pomocniczych):**
   - **Web Data Commons — `schema.org/Product`** ([webdatacommons.org/structureddata](https://webdatacommons.org/structureddata/)) — otwarty korpus akademicki (Uniwersytet w Mannheim, Common Crawl) z ustrukturyzowanymi opisami produktów (JSON-LD/N-Quads). Po odfiltrowaniu domen `.pl` i kategorii odzieżowych dostarcza natywnie polskie pary atrybutów i opisów (`name`, `description`, `brand`, `color`, `material`, `price` w PLN) bez konieczności własnego scrapowania.
   - **`allegro/ConECT`** ([huggingface.co/datasets/allegro/ConECT](https://huggingface.co/datasets/allegro/ConECT), licencja `CC-BY-NC-4.0`) — 11 406 rekordów (PL/CS) z Allegro, w tym dział `Moda | Odzież, Obuwie, Dodatki`, zawierający polskie tytuły ofert (`offer_titles`) i frazy opisowe (`prod_desc`).
   - **Zbiory zapasowe / pomocnicze (zagraniczne):**
     - **`microsoft/hnm-search-data`** ([huggingface.co/datasets/microsoft/hnm-search-data](https://huggingface.co/datasets/microsoft/hnm-search-data)) — tabela `articles`: 105 542 artykuły z polami strukturalnymi (`prod_name`, `product_type_name`, `colour_group_name`, `graphical_appearance_name`) i opisem `detail_desc` (EN).
     - **`zalandoresearch/feidegger`** ([github.com/zalandoresearch/feidegger](https://github.com/zalandoresearch/feidegger), licencja `MIT`) — 8 732 sukienki z Zalando, po 5 ludzkich opisów na produkt (43 660 opisów, DE).
4. **Opcjonalny eksperyment porównawczy — próbka ogłoszeń C2C (do potwierdzenia z prowadzącym).** Regulamin Vinted oraz [vinted.pl/robots.txt](https://www.vinted.pl/robots.txt) wprost zabraniają wykorzystywania treści do tworzenia zbiorów danych i trenowania modeli (*„Use of any content for model training, fine-tuning, dataset creation, or embedding is strictly prohibited”*), a regulamin OLX zakazuje web scrapingu bez zgody. Dlatego główny pipeline projektu opieramy wyłącznie na legalnych, otwartych źródłach, korpusie własnym i danych syntetycznych. Rozważamy jedynie niekomercyjny eksperyment porównawczy na niewielkiej próbce ogłoszeń C2C (bez publikowania danych w repozytorium i bez wykorzystania wynikowego modelu w aplikacji Stash) — **wyłącznie po uzyskaniu zgody prowadzącego** co do dopuszczalności takiego eksperymentu w celach badawczych na zajęciach.

### Przydatność

- **Korpus własny (~60 par) + dane syntetyczne (LLM):** język polski, format JSON + tekst; w 100% zgodne ze schematem Stasha (łącznie z `traits`, `stan`, `wady`, `cena`). Ręcznie zebrane ~60 par (po ~20 ubrań na osobę) daje rzetelny, w 100% ludzki zbiór ewaluacyjny, a uzupełnienie części treningowej danymi syntetycznymi wygenerowanymi na bazie schematu Stasha pozwala uzyskać wystarczającą liczbę przykładów ze stanem i wadami do fine-tuningu.
- **Web Data Commons (`schema.org/Product`, domeny `.pl`):** natywny język polski, format JSON-LD/N-Quads, duży potencjalny rozmiar po filtracji pod odzież. Ograniczenia: wymaga odfiltrowania i czyszczenia HTML, a oferty pochodzą ze sklepów (rzeczy nowe — brak pól `stan` i `wady`, styl bardziej katalogowy niż ogłoszenia prywatne).
- **`allegro/ConECT` (sprawdzono próbki ze splitu `validation`):** w kategorii `Moda | Odzież, Obuwie, Dodatki | Obuwie | Męskie | Sportowe` występują realistyczne polskie tytuły, np. `Big Star buty sportowe męskie JJ174278 czarny 44` oraz `TOMMY HILFIGER BUTY MĘSKIE MIX RUNNER NAVY r. 44`, natomiast pole `prod_desc` zawiera pojedyncze, wyrwane zdania (np. *„Buty dla mężczyzn marki Puma do codziennego użytkowania.”*, *„Podeszwa: OMNI-GRIPTM”*, *„NOWA KOLEKCJA”*). Zbiór nadaje się pomocniczo (szczególnie pod tytuły i polskie słownictwo modowe), ale nie daje gotowych par `(pełny JSON → wielozdaniowy opis)`.
- **`microsoft/hnm-search-data` (sprawdzono rekordy z tabeli `articles`):** np. `Strap top` / `Vest top` / `Black` → *„Jersey top with narrow shoulder straps.”* oraz `Mr Harrington w/hood` / `Hoodie` / `Greenish Khaki` → *„Short, padded jacket with a jersey-lined hood and stand-up collar with a drawstring. Zip down the front, flap side pockets with a press-stud...”*. Ograniczenia: język angielski, jedna marka, identyczny opis dla różnych wariantów kolorystycznych, brak rozmiaru, stanu i wad, a także obecność szczegółów w opisie niewynikających z kolumn wejściowych (ryzyko uczenia halucynacji).
- **`zalandoresearch/feidegger` (sprawdzono strukturę zbioru):** licencja MIT, 8 732 sukienki × 5 opisów, ale język niemiecki, wyłącznie jedna kategoria (sukienki) i format `obraz → opis` bez pełnych atrybutów strukturalnych (`marka`, `rozmiar`, `stan`, `wady`, `cena`). Przydatny co najwyżej pomocniczo/porównawczo.

**Wspólne ograniczenie otwartych zbiorów:** żaden dostępny publicznie dataset nie pokrywa w 100% domeny aplikacji Stash — brakuje w nich przede wszystkim informacji o stanie zużycia i wadach rzeczy używanych.

### Ryzyko i plan awaryjny

- **Brak pól `stan` i `wady` w publicznych zbiorach sklepowych:** model uczony wyłącznie na opisach ze sklepów (WDC `.pl`, H&M, Zalando) nie nauczy się opisywać śladów użytkowania i stylu ogłoszeń prywatnych. *Plan awaryjny / mitigacja:* połączenie danych ze Stasha z kontrolowaną generacją treningową (LLM) obejmującą warianty stanu i wad oraz ewentualne rozszerzenie korpusu własnego o stare ogłoszenia członków zespołu i znajomych (za ich zgodą).
- **Jakość i bias danych syntetycznych:** model trenowany na tekstach z dużego modelu może przejmować jego powtarzalny styl lub halucynacje. *Plan awaryjny / mitigacja:* automatyczna weryfikacja zgodności wygenerowanych par treningowych z wejściowym JSON-em, zachowanie w 100% ludzkiego zbioru testowego oraz jawne opisanie udziału danych syntetycznych i ich wpływu na wyniki w raporcie.
- **Szum i nakład pracy przy filtracji Web Data Commons (`.pl`):** wyciągnięcie czystych par `(atrybuty → opis)` z dużych plików Common Crawl może okazać się trudniejsze niż zakładano. *Plan awaryjny:* zawężenie zakresu do 1–2 kategorii (np. obuwie sportowe lub okrycia wierzchnie) oraz oparcie treningu pomocniczego na `allegro/ConECT` + przetłumaczonym maszynowo podzbiorze `microsoft/hnm-search-data` i powiększonym korpusie własnym.
- **Ograniczenia prawne i dane osobowe:** w głównym pipeline nie wykorzystujemy nielegalnie scrapowanych danych; ewentualny eksperyment porównawczy z próbką C2C przeprowadzimy wyłącznie po akceptacji prowadzącego i bez zapisywania danych w repozytorium. Z korpusu własnego usuwamy wszelkie dane osobowe (nazwy użytkowników, lokalizacje, dane kontaktowe).

## Podejścia

## Ewaluacja

## Wyniki

## Struktura repozytorium

## Uruchomienie

## Raport i prezentacja

- Prezentacja celu projektu (Milestone 01): [prezentacja/milestone01-cel-projektu.html](prezentacja/milestone01-cel-projektu.html)
