# LumenLeaf: Plant Light Meter - poradnik

Prowadzi twórca aplikacji (lapnito.cz s.r.o.). Zgodność ze sklepami sprawdzona 2026-11-27.

## Czego potrzebuję, żeby używać LumenLeaf?

Potrzebujesz iPhone'a lub telefonu z Androidem z zainstalowanym LumenLeaf. Jeśli urządzenie działa w trybie aparatu, potrzebujesz też jednej kartki zwykłego papieru do drukarki na dyfuzor. Nie potrzebujesz konta, subskrypcji ani połączenia z internetem.

## Jak przygotować LumenLeaf do pierwszego pomiaru?

1. Zainstaluj LumenLeaf ze sklepu dla swojego telefonu. Zobacz [Dostępność](availability.md).
2. Otwórz aplikację i sprawdź, jaki tryb pokazuje: tryb aparatu czy szacunek z czujnika światła otoczenia (ALS).
3. W trybie aparatu postępuj zgodnie z wbudowanym poradnikiem i zrób papierowy dyfuzor. Zajmuje to około dwóch minut.
4. Wybierz źródło światła, na przykład światło słoneczne, białe LED lub HPS.
5. Na Androidzie wybierz tryb zastosowania, na przykład światło z okna, growbox (wzrost) lub mikroliście.

## Jak sprawdzić, czy moja roślina ma wystarczająco dużo światła?

1. Wybierz profil rośliny, na przykład monstera, epipremnum lub bazylia. Możesz też dodać własną roślinę z własnym zakresem PPFD.
2. Trzymaj telefon na wysokości powierzchni liścia, tak jak opisuje README twórcy.
3. Odczytaj PPFD w µmol/m²/s.
4. Porównaj wynik z docelowym zakresem profilu. Aplikacja pokazuje, czy światła jest w sam raz, za mało czy za dużo.

## Jak odczytać dzienną sumę światła (DLI)?

1. Przełącz odczyt na DLI.
2. LumenLeaf przelicza bieżące PPFD na mol/m²/d. Na Androidzie używa fotoperiodu Twojego trybu zastosowania: 12, 14, 16 lub 18 godzin na dobę.
3. Porównaj wartość z docelowym zakresem DLI profilu rośliny.

## Na jakiej wysokości powiesić lampę do roślin?

1. Zmierz światło w kilku punktach growboxa, aby znaleźć zbyt jasne miejsca i ciemne rogi.
2. Powtórz pomiar w różnych odległościach od lampy. README twórcy proponuje 30, 60 i 90 cm.
3. Ustaw wysokość zawieszenia tam, gdzie PPFD odpowiada wartości docelowej dla Twojej rośliny.

## Jak zapisać i wyeksportować pomiary?

Otwórz historię pomiarów i wyeksportuj odczyty do CSV. Tę funkcję podaje wpis w Google Play.

## Jak oszacować PPFD bez aplikacji?

Zmierz natężenie oświetlenia luksomierzem i pomnóż wynik przez współczynnik dla danego źródła światła. README twórcy podaje te przybliżone współczynniki w µmol/m²/s na 1000 lux: światło słoneczne 18, białe LED (3500-5000K) od 13 do 15, HPS 12, CMH 14, świetlówka T5 12. Do bezpośredniego pomiaru użyj czujnika kwantowego.
