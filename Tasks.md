	14:58 < jmi-home> 1. dobrej obsługi trampolin (funkcji isTrampoline w haskellu np)

	14:58 < jmi-home> 2. obsługi brody

	14:58 < jmi-home> 3. obsługi lambd wyższego rzędu

	14:59 < jmi-home> 4. znajdowania kamieni do przesuwania

	15:00 < jmi-home> 5. rozpoznawania blokad i niedostępnych części planszy

	15:02 < jmi-home> 6. systemu gromadzenia statystyk typu "spośród sprawdzonych dotychczas 100 strategii, na pierwszy 50 ruchach najlepiej działała ta"

	15:02 < jmi-home> 7. fajnie by było mieć funkcję calculate_cost w haskellu i móc podmieniać
	15:03 < jmi-home> w trakcie działania, znaczy
	15:03 < blax> tzn żeby dynamicznie zmieniała strategię?
	15:03 < jmi-home> no, np. w zależości od pozostałego życia robota, żeby go nie utopić, a czasem zamoczyć

	15:04 < jmi-home> 8. przydałoby się systematycze odrzucanie nic nie dająch ruchów w stylu pchanie ściany albo wail w sytuacji, gdy nic nie spada
	15:05 < jmi-home> wersia b: nic w zasięgu

	15:05 < blax> Przede wszystkim trzeba dopisać do (jednego, oficjalnego) walidatora holambd
	15:06 < blax> i może to zrobię po prostu
	15:06 < blax> żeby nie blokowało nas
	15:07 < blax> ad 6. to mogłoby się też tyczyć losowych ruchów (informacja że w jakimś konkretnym miejscu jeden krok w lewo podwyższa oczekiwany wynik o kilkadziesiąt procent jest też cenna)
	15:13 < blax> jak się odpala te unittesty?

	15:13 < jmi-home> 9. zrobić funkcę odpalającą kolejne testy z różnymi seedami i parametrami, najlepiej inteligentnie, tzn. niekoniecznie zaczynającą każdy test od zera

	15:13 < jmi-home> 10. pomyśleć nad wersją dijkstry, która nie idzie tylko do pierwszej lambdy, np. dającą koszt -10 za pole z lambdą ale nie kończąc na tym pracy

	15:13 < jmi-home> 11. przepisać dijkstrę tak, bo lepiej liczył koszty

	15:13 < jmi-home> 12. zrobić wykrywanie i eliminację cykli - obecnie często solver kręci się w kółko

	15:13 < jmi-home> 13.  zabronić wchodzenia pod kamień jak się nie ma gdzie uciec

	15:13 < jmi-home> 14. detekcja potencjalnych blokad

	15:13 < jmi-home> 15. walka z powodzią
