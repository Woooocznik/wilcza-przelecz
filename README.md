# Wilcza Przełęcz

**Turowa gra taktyczna dark fantasy na Windows i macOS.** Masz 28 dni, by przeprowadzić kompanię przez przełęcz. Kogo wyślesz na polowanie, jeśli najlepszy łucznik jeszcze leczy rany, a złota wystarczy tylko na lekarstwa albo naprawę zbroi?

[**Pobierz najnowszą wersję**](https://github.com/Woooocznik/wilcza-przelecz/releases/latest) · [Historia zmian](CHANGELOG.md) · [Zgłoś błąd](https://github.com/Woooocznik/wilcza-przelecz/issues/new)

## 0.8.5 — Ludzie, których pamiętamy

Wybierz człowieka, którego zapamięta następna kompania. Jeśli wyprawa dotrwa do 15. dnia, po jej zakończeniu możesz wpisać do Księgi jedną osobę, także poległą. O nominacji decydują czyny. Sprawdź je na karcie kandydata. Możesz też pominąć wpis. Porzucenie wyprawy zamyka tę możliwość.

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
2. Dobierz ludzi i wybierz kapitana. Przy bramie wybierz zlecenie. Strzałkami zmień kolejność w szyku. Czerwone liczby pokazują, kto zaczyna najbliżej wroga. **C** otwiera Kodeks, **I** pokazuje stan postaci, a **Enter** kończy turę.
3. **F** włącza ostrożny ruch. Na lewej krawędzi **B** ewakuuje wybraną osobę za 0 PA do końca dnia.
4. Po walce sprawdź zasługi i koszty, a następnie zajrzyj do Wilczego Grodu. U cyrulika opatrz rannych, u płatnerza napraw sprzęt, w karczmie poszukaj zastępstwa. Przed kolejnym dniem sprawdź zapas jedzenia.
5. Po polowaniu wybierz jedno z trzech trofeów. Po ostatnim polowaniu kończy się werbunek. W Kronice zwycięskiej wyprawy możesz ponownie stawić czoła ostatniemu bossowi z wybranym trofeum, bez zmiany wyniku.

## Aktualizacje

Od **0.8.4** gra przy starcie sprawdza na GitHubie dostępność nowego wydania dla Twojego systemu. Zobaczysz numer, krótki opis i rozmiar. Dopiero **Zaktualizuj i uruchom** pobiera grę. Możesz wybrać **Później**, sprawdzić wydania ręcznie lub wyłączyć sprawdzanie w menu **Aktualizacje**.

Gra weryfikuje podpis opisu wydania i sumę kontrolną pliku. Na Macu instaluje nową aplikację obok obecnej i aktualizuje skrót „Zagraj w Wilczą Przełęcz”. Na Windows uruchamia instalator na koncie gracza i dodaje nowy skrót w menu Start. Dotyczy to także aktualizacji z ZIP. Aby pozostać przy wersji przenośnej, pobierz kolejny ZIP i rozpakuj go osobno.

**Masz 0.8.4?** Uruchom grę i zatwierdź aktualizację. Jeśli masz 0.8.3 lub starsze wydanie, pobierz aktualną wersję ręcznie.

Gra wczytuje zapisy z 0.8.3 i 0.8.4, w tym zapisane legendy. Przed pierwszym zapisem zachowuje kopię poprzedniego pliku w podfolderze `archiwum`. Starsze kampanie dokończ w ich własnym wydaniu. Jeśli otworzysz jedną wyprawę w dwóch oknach, w razie konfliktu wybierz **Wczytaj zapis z dysku**. W niezapisanym oknie stracisz ostatnią akcję.

## Zgłoszenie błędu

Podaj numer wersji, system, dzień kampanii oraz kroki prowadzące do problemu. Dopisz, czego się spodziewałeś i co stało się w grze. Usuń dane prywatne ze zrzutów ekranu. Zgłoszenia są publiczne.
