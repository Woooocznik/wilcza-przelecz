# Wilcza Przełęcz

**Turowa gra taktyczna dark fantasy na Windows i macOS.** Masz 28 dni, by przeprowadzić kompanię przez przełęcz. Kogo wyślesz na polowanie, jeśli najlepszy łucznik jeszcze leczy rany, a złota wystarczy tylko na lekarstwa albo naprawę zbroi?

[**Pobierz najnowszą wersję**](https://github.com/Woooocznik/wilcza-przelecz/releases/latest) · [Historia zmian](CHANGELOG.md) · [Zgłoś błąd](https://github.com/Woooocznik/wilcza-przelecz/issues/new)

## 0.8.14 — Kto utrzyma bród?

Drwal może ściągnąć twojego człowieka z brzegu prosto między wrogów. Na zwiadzie kliknij drwala, a potem wskaż pole, na którym chcesz stanąć. Czerwona strzałka pokaże, dokąd przyciągnie cię Hak.

- **Przed walką** sprawdź, kto ruszy pierwszy. Przeciągnij ludzi na inne pola startowe.
- **Podczas walki** naciśnij **U** przed pierwszą akcją, żeby zamienić kolejność dwóch swoich ludzi w kolejce. Muszą mieć tury jedna po drugiej. Taki rozkaz możesz wydać raz na rundę. Klawisz **L** pozwala się przyczaić za 2 PA.
- **Po porażce** sprawdź, kto jest gotowy do walki i ilu przeciwników zostało. Czasem lepiej ocalić rezerwę na jutro.
- **Po zwycięskiej wyprawie** wybierz w Kronice, kto wypróbuje ostatnie trofeum. Możesz zmienić skład i powtórzyć walkę bez ryzyka dla zapisu.

Windows x64 • instalator **70,4 MB** lub ZIP **79,5 MB**. Mac • ZIP **108,2 MB**. [Jak przenieść starsze zapisy](#zapisy)

## Rzemiosło wojny

Łucznik oznaczył twojego najemnika. Za chwilę ruszy kusznik. Zdążysz schować się za drzewami? Jeśli przerwiesz linię strzału, przeciwnik poszuka innego celu.

Na zwiadzie wskaż wroga. Jeśli może oddać broń przy kapitulacji, zobaczysz to przy jej nazwie. Odebrana broń ma 60% trwałości. Im więcej pancerza rozbijesz w walce, tym gorszy może być stan zdobytej zbroi. Na tablicy zleceń rzadziej wracają te same zadania.

## W zwarciu

Dwóch najemników stoi obok bandyty. Pierwszy odchodzi, a bandyta chybia. Drugi może już minąć go bez ciosu. Bandyta zużył swoją reakcję na tę rundę. Tak samo reagują twoi ludzie, gdy odchodzi wróg.

Wskaż pole, żeby sprawdzić, kto może uderzyć po drodze i jaką ma szansę trafić. Zobaczysz też, ile PA zostanie po ruchu i które techniki będą dostępne.

- **O** przełącza na bezpieczniejszą trasę, jeśli taka droga jest w zasięgu. Kliknięcie zatwierdza ruch. Usunęliśmy Ostrożny ruch pod **F**.
- **Z** otwiera wybór sąsiada dla najemnika z talentem **Zmiana warty**. Zamiana kosztuje 3 PA raz na turę. Partner zachowuje swoje PA i miejsce w kolejce.
- **Rany** wpływają na celność, unik albo pierwszy krok. Pełne leczenie usuwa uraz.
- **Śmierć dowódcy** może wywołać panikę wśród pobliskich wrogów. Wskaż przywódcę na planszy, by sprawdzić, ilu ludzi jest w zasięgu.

## Jak czytać kolejkę

Wilk rusza się przed twoim włócznikiem. Zostały 2 PA. Możesz postawić **Osłonę** i przetrwać cios albo wybrać **Przyczaj się**. Najemnik skończy turę, straci niewydane PA i zyska Zryw. Sprawdź w prognozie, czy w następnej rundzie zdąży przygotować włócznię.

Kolejka po prawej obejmuje obie strony. **Enter** kończy tylko turę aktywnej osoby. Wskaż wiersz, aby znaleźć ją na planszy. **1–4** i **Tab** służą do oglądania. Kliknij ostatnią akcję u dołu ekranu, aby sprawdzić rzuty, blok i obrażenia. Dziennik ostatniego starcia otworzysz też z raportu.

## Szyk i rynsztunek

Na małej mapie przed bitwą przeciągnij numer najemnika na drugą osobę, żeby zamienić ich miejscami. Możesz też wybrać wolne podświetlone pole. **Esc** anuluje ruch. Kliknij wyposażenie albo wciśnij **K**, aby otworzyć Kompanię. Ze zwiadu wrócisz do tego samego podglądu.

Przy porównaniu przedmiotów ze skrzyni po lewej zobaczysz używany sprzęt, po prawej ten pod kursorem. Skróty **1–6** wybierają żywych najemników w kolejności widocznej na liście.

## Jak zacząć

W sekcji **Assets** na stronie wydania wybierz jeden plik.

| System | Plik | Jak uruchomić |
| --- | --- | --- |
| Windows 10 lub 11 x64 | `*-Windows-Setup.exe` | Uruchom instalator. Wybierz skróty i otwórz grę z menu Start. |
| Windows x64, bez instalacji | `*-Windows-Portable.zip` | Wyodrębnij cały folder i uruchom `WilczaPrzelecz.exe`. Zostaw plik `.pck` obok programu. |
| macOS, Apple Silicon i Intel | `*-macOS.zip` | Rozpakuj archiwum. Przenieś aplikację do własnego folderu z prawem zapisu i otwórz ją. |

Gra jest po polsku. Działa offline i zawiera silnik Godot. Do grania nie potrzebujesz konta GitHub. Archiwa oznaczone przez GitHub jako „Source code” zawierają dokumentację repozytorium. Kod gry pozostaje prywatny.

Wydania testowe mogą wywołać ostrzeżenie systemu. Instalator Windows nie ma podpisu Authenticode, a aplikacja na Maca ma podpis lokalny bez notaryzacji Apple. Pobieraj pliki z tego repozytorium. Sumy kontrolne znajdziesz w `SHA256SUMS.txt`.

## Pierwsza wyprawa

1. Załóż sztandar. Podczas napadu kliknij Mistrza Ostrza na złotym polu lub naciśnij **1**. Wskazówki znajdziesz pod portretami po prawej.
2. Dobierz ludzi i wybierz kapitana. Przy bramie wybierz zlecenie. Ustaw szyk na mapie lub strzałkami. Czerwone liczby pokazują, kto zaczyna najbliżej wroga. **C** otwiera Kodeks, **I** pokazuje stan postaci, a **Enter** kończy turę aktywnego najemnika.
3. Na lewej krawędzi **B** ewakuuje wybraną osobę za 0 PA do końca dnia.
4. Po walce sprawdź zasługi i koszty, a następnie zajrzyj do Wilczego Grodu. U cyrulika opatrz rannych, u płatnerza napraw sprzęt, w karczmie poszukaj zastępstwa. Przed kolejnym dniem sprawdź zapas jedzenia.
5. Po polowaniu wybierz jedno z trzech trofeów. Po ostatnim polowaniu kończy się werbunek. W Kronice zwycięskiej wyprawy możesz ponownie stawić czoła ostatniemu bossowi z wybranym trofeum, bez zmiany wyniku.

Po zakończeniu wyprawy od dnia 15 możesz wpisać do Księgi Legend jedną zasłużoną osobę, także poległą. Porzucenie kampanii wyklucza wpis.

## Aktualizacje

Od **0.8.4** gra przy starcie sprawdza na GitHubie dostępność nowego wydania dla Twojego systemu. Zobaczysz numer, krótki opis i rozmiar. Dopiero **Zaktualizuj i uruchom** pobiera grę. Możesz wybrać **Później**, sprawdzić wydania ręcznie lub wyłączyć sprawdzanie w menu **Aktualizacje**.

Gra weryfikuje podpis opisu wydania i sumę kontrolną pliku. Na Macu instaluje nową aplikację obok obecnej i aktualizuje skrót „Zagraj w Wilczą Przełęcz”. Na Windows uruchamia instalator na koncie gracza i dodaje nowy skrót w menu Start. Dotyczy to także aktualizacji z ZIP. Aby pozostać przy wersji przenośnej, pobierz kolejny ZIP i rozpakuj go osobno.

## Zapisy

W 0.8.14 wczytasz wyprawy z 0.8.12 i 0.8.13. Te wersje korzystają z tych samych plików. Zakończ poprzednią grę przed aktualizacją. Po zapisaniu postępów w 0.8.14 kontynuuj w nowej wersji. Na dysku pozostaje kopia awaryjna ostatniego zapisu.

**Wyprawy z 0.8.3–0.8.11** otwórz najpierw w [wersji 0.8.12](https://github.com/Woooocznik/wilcza-przelecz/releases/tag/v0.8.12). Odłóż proponowaną aktualizację, wczytaj każdą wyprawę, którą chcesz zachować, i wykonaj akcję zapisującą postęp. Sprawdź, czy po ponownym uruchomieniu 0.8.12 gra pokazuje ostatnią akcję. Teraz możesz przejść na 0.8.14. Starsze pliki pozostaną na dysku.

Przy konflikcie dwóch okien tej samej wersji wybierz **Wczytaj zapis z dysku**. W niezapisanym oknie stracisz ostatnią akcję.

## Zgłoszenie błędu

Podaj numer wersji, system, dzień kampanii oraz kroki prowadzące do problemu. Dopisz, czego się spodziewałeś i co stało się w grze. Usuń dane prywatne ze zrzutów ekranu. Zgłoszenia są publiczne.
