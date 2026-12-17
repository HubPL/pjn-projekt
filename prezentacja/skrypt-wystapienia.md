# Skrypt wystąpienia — Milestone 01 (Cel projektu)

**Struktura:** dokładnie **6 slajdów** — po **2 slajdy na osobę** (~5–6 minut łącznie, ~1,5–2 minuty na osobę).  
**Plik prezentacji:** [milestone01-cel-projektu.html](./milestone01-cel-projektu.html) (otwierany bezpośrednio w przeglądarce; nawigacja strzałkami `←` / `→`, spacją lub przyciskami, `F` = pełny ekran). Na samych slajdach nie ma oznaczeń, kto mówi — podział poniżej jest wyłącznie dla zespołu.

---

## Podział ról (po 2 slajdy na osobę)

| Osoba | Slajdy | Czas | Zakres |
| :--- | :--- | :--- | :--- |
| **Hubert** | 1, 2 | ~2 min | Tytuł, problem w aplikacji Stash, problem NLP (*data-to-text*) i rzeczywisty schemat wejścia (`wardrobeItems`) |
| **Mikołaj** | 3, 4 | ~1,5–2 min | Ilustracyjny przykład wejście→wyjście (JSON → ogłoszenie) oraz granice MVP (w tym widełki cenowe jako rozszerzenie) |
| **Kacper** | 5, 6 | ~2 min | Hybrydowa strategia danych (Stash + LLM w treningu + otwarte zbiory), ryzyka, legalność / pytanie o C2C i kroki na Etap 02 |

---

## Przebieg slajd po slajdzie

### Slajd 1 — Tytuł, problem i kontekst Stasha (Hubert · ~1 min)
> Cześć! Jesteśmy zespołem w składzie Hubert, Mikołaj i Kacper. Przedstawimy dziś cel naszego projektu końcowego z PJN: generowanie polskich opisów ogłoszeń sprzedaży odzieży na podstawie danych strukturalnych przedmiotu.
>
> Temat wynika wprost z aplikacji mobilnej **Stash**, którą rozwijamy w ramach pracy inżynierskiej. Stash służy do katalogowania własnej garderoby — po dodaniu ubrania aplikacja przechowuje już szereg jego parametrów, takich jak marka, kategoria, rozmiar, kolory, materiał czy styl. Problem pojawia się przy sprzedaży na Vinted lub OLX: Stash nie ma zakładki ani pola z opisem ogłoszenia, więc użytkownik musi dziś ręcznie przepisywać wszystkie dane w spójny tekst.
>
> Od strony NLP to problem *data-to-text* po polsku, w którym absolutnie kluczowa jest **wierność danym wejściowym** — zmyślony rozmiar, błędny skład materiału czy zawyżony stan w ogłoszeniu mają realne konsekwencje dla kupującego.

### Slajd 2 — Rzeczywisty schemat wejścia (`wardrobeItems`) i wyjście (Hubert · ~1 min)
> Nie zgadywaliśmy schematu wejściowego — oparliśmy go bezpośrednio na realnej tabeli `wardrobeItems` z kodu Stasha.
>
> Z bazy Stasha mamy już pola podstawowe (`name`, 8 kategorii jak `tops`, `outerwear`, `shoes`, szczegółową `subcategory`), identyfikację i metkę (`brand`, `model`, `colors`, `size`, `material`), bogaty obiekt `traits` (krój, ciepłotę, styl, wzór, długość, rękawy, pory roku i okazje) oraz `estimatedValue` w PLN.
>
> Ponieważ katalog szafy nie trzyma informacji sprzedażowych, aplikacja przy wystawianiu dopytuje użytkownika tylko o 3 pola: `stan`, opcjonalne `wady` oraz `cena` wystawienia. Na wyjściu model zwraca krótki tytuł i kilkuzdaniowy, naturalny opis po polsku. Oddaję głos Mikołajowi.

### Slajd 3 — Przykład działania: JSON → ogłoszenie (Mikołaj · ~1 min)
> Dzięki Hubert! Tak wygląda ilustracyjny przykład pojedynczej pary wejście–wyjście.
>
> Po lewej mamy rekord JSON w rzeczywistym schemacie Stasha — białe skórzane sneakersy Nike Air Force 1 '07 w rozmiarze 43, ze stylem streetwear, jednolitym wzorem, na wiosnę i jesień, uzupełnione przy wystawianiu o stan bardzo dobry, lekkie zagniecenia na czubkach i cenę 250 zł.
>
> Po prawej widzimy oczekiwany wynik: konkretny tytuł i krótki, naturalny opis po polsku. Zwróćcie uwagę na dwie rzeczy: słownikowe etykiety ze Stasha są przekładane na naturalną polszczyznę, a opis w 100% wynika z JSON-a — model nie dopowiada niczego od siebie (np. pudełka czy paragonu).

### Slajd 4 — Granice projektu: MVP vs poza zakresem (Mikołaj · ~1 min)
> Żeby projekt był wykonalny w semestrze, postawiliśmy jasne granice MVP.
>
> W zakresie projektu mamy generowanie tytułu i opisu wyłącznie po polsku, dla kategorii obsługiwanych przez Stash, porównanie co najmniej dwóch podejść NLP (w tym fine-tuningu) oraz ocenę jakości tekstu ze szczególnym uwzględnieniem zgodności z danymi wejściowymi.
>
> Poza zakresem MVP zostawiamy analizę zdjęć (tę część robi już sama aplikacja Stash), publikację ogłoszeń i integracje z Vinted/OLX, wdrożenie produkcyjne w aplikacji oraz weryfikację oryginalności. Dodatkowo chcielibyśmy docelowo, żeby model pomagał estymować widełki cenowe wystawianej rzeczy — Stash już zbiera `estimatedValue` — ale zostawiamy to jako potencjalne rozszerzenie po MVP. Oddaję głos Kacprowi.

### Slajd 5 — Hybrydowa strategia danych (Kacper · ~1 min)
> Sprawdziliśmy realnie dostępne zbiory i okazuje się, że nie ma gotowego, publicznego polskiego datasetu łączącego pełne atrybuty odzieży wraz ze stanem i wadami z opisami ogłoszeń prywatnych. Dlatego stawiamy na podejście hybrydowe:
>
> 1. **Korpus własny ze Stasha (~60 par):** każdy z nas doda ok. 20 ubrań ze swojej szafy i ręcznie napisze wzorcowy polski opis. To nasz w 100% ludzki, wierny schematowi Stasha złoty zbiór testowy.
> 2. **Dane syntetyczne z LLM (wyłącznie trening):** połączymy nasze realne rekordy ze Stasha (oraz rozszerzone warianty stanu i wad) z opisami wygenerowanymi przez duży model językowy do fine-tuningu mniejszego modelu docelowego — test zawsze pozostaje w 100% ludzki.
> 3. **Otwarte datasety publiczne:** jako uzupełnienie treningu i eksperymenty pomocnicze mamy otwarty korpus **Web Data Commons** (`schema.org/Product` dla polskich domen `.pl`), **`allegro/ConECT`** (dział Moda — sprawdziliśmy realistyczne polskie tytuły ofert, choć opisy to pojedyncze zdania), a zapasowo **`microsoft/hnm-search-data`** (105 tys., EN) i **`zalandoresearch/feidegger`** (MIT, 8,7 tys. sukienek × 5 opisów, DE). Wszystkie zbiory sklepowe mają jedną wspólną lukę: opisują rzeczy nowe, bez stanu i wad — dlatego tak dobrze uzupełniają się z naszymi rekordami ze Stasha i kontrolowaną generacją treningową.

### Slajd 6 — Ryzyka, legalność i kolejne kroki (Kacper · ~1 min)
> Na koniec ryzyka, legalność i plan na Etap 02.
>
> Po pierwsze, przy danych syntetycznych pilnujemy ryzyka biasu i halucynacji — wprowadzimy weryfikację zgodności wygenerowanych par treningowych z JSON-em, test będzie w 100% ludzki, a udział i wpływ danych syntetycznych opiszemy w raporcie. Jeśli filtracja Web Data Commons `.pl` okaże się zbyt zaszumiona, zawęzimy zakres do 1–2 kategorii i oprzemy się na `allegro/ConECT`, H&M oraz połączeniu Stasha z danymi syntetycznymi.
>
> Po drugie, legalność: wiemy, że `vinted.pl/robots.txt` i regulaminy wprost zakazują scrapingu pod trenowanie modeli, więc główny pipeline budujemy w 100% na legalnych źródłach i usuwamy wszelkie dane osobowe. Chcielibyśmy jedynie dopytać Pana Prowadzącego, czy w ramach zajęć dopuszcza Pan wyłącznie akademicki, niekomercyjny eksperyment porównawczy na niewielkiej próbce C2C (bez publikacji danych w repo i bez użycia w Stashu), czy rekomenduje Pan pozostanie wyłącznie przy otwartych źródłach i korpusie własnym.
>
> W Etapie 02 zbieramy 60 własnych par, budujemy zbiór treningowy oraz dobieramy podejścia i metryki. Pełny opis znajduje się w `README.md`. Dziękujemy za uwagę — chętnie odpowiemy na pytania!

---

## Ściąga na pytania prowadzącego (Q&A)

1. **„Jak kontrolujecie jakość i bias danych syntetycznych z LLM?”**
   - Dane syntetyczne trafiają wyłącznie do **treningu** (nigdy do testu — zbiór testowy to w 100% ręczne opisy zespołu). Każda wygenerowana para może być weryfikowana pod kątem obecności atrybutów z JSON-a i braku sprzecznych faktów, a w raporcie pokażemy udział danych syntetycznych i ich wpływ na wyniki (np. porównanie modeli z/bez danych syntetycznych).
2. **„Czy 60 par własnych wystarczy na zbiór testowy?”**
   - Tak — 60 zróżnicowanych, ręcznie opisanych par ze Stasha pozwala zarówno policzyć metryki automatyczne (ROUGE, BERTScore, pokrycie atrybutów z JSON-a), jak i przeprowadzić dokładną analizę błędów (*error analysis*) na realnych przykładach.
3. **„Dlaczego nie użyjecie samego Zalando FEIDEGGER albo H&M?”**
   - H&M (`microsoft/hnm-search-data`) jest po angielsku, dotyczy jednej marki i opisuje cechy spoza kolumn wejściowych. Zalando FEIDEGGER (MIT) ma opisy po niemiecku, dotyczy wyłącznie sukienek i paruje obraz z opisem bez strukturalnych atrybutów (`marka`, `rozmiar`, `stan`, `wady`, `cena`). Oba nie mają też informacji o stanie używanej rzeczy ani wadach.
4. **„Jak zmierzycie brak halucynacji?”**
   - Szczegóły dobierzemy w Etapie 02, ale planujemy zestawić metryki tekstowe z metrykami wierności faktom: sprawdzaniem pokrycia kluczowych atrybutów (rozmiar, cena, marka, kolor, stan, wady) oraz wykrywaniem dopowiedzianych informacji spoza JSON-a (reguły/ekstrakcja + ręczny audyt próbki).
