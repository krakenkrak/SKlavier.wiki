SKlavier to wirtualny instrument, który jako interfejs wykorzystuje klawiaturę fortepianu. Dźwięk, który słyszy użytkownik pod wpływem naciskania klawiszy jest w 100% syntetyczny. Generowany jest za pomocą funkcji matematycznych, opisujących częstotliwość i amplitudę funkcji sinusoidalnych, składających się na szeregi alikwotowe poszczególnych dźwięków oraz pętli odpowiadających za tłumienie po ich zwolnieniu.

Użytkownik może wybrać urządzenie MIDI, które podłączy do komputera, aby sterować zaprogramowaną klawiaturą wirtualną.

Nie jest to jeszcze wirtualny fortepian, ale jest to początek alternatywnego podejścia do osiągnięcia złożonego brzmienia instrumentu akustycznego, za pomocą syntezy dźwięku na podstawie modeli matematycznych. Trzeba się liczyć z niedoskonałością na samym początku, jeśli rezygnuje się z jakichkolwiek sampli.

W trakcie rozwijania programu napotkałem na wiele sposobów rozwiązania problemu fizycznego modelowania instrumentów, które opierają się na algorytmach Karplusa-Stronga oraz syntezy tablicowej, zaproponowanej przez Juliusa O. Smith'a. Są to złożone zagadnienia, które aktualnie zgłębiam, by w przyszłości wykorzystać je w tym programie.

Program oparty jest o framework JUCE, który posiada bardzo wiele ciekawych funkcjonalności, które ułatwiły stworzenie podstawowego layoutu programu.

W przyszłości, do samej syntezy dźwięku zamierzam użyć środowiska MaxMSP, które odkryłem podczas poszukiwań najlepszych rozwiązań tego zagadnienia. Sprawia ono wrażenie dużo prostszego w obsłudze, w momencie, kiedy chce się programować bardzo złożone zależności pomiędzy dźwiękami wydobywającymi się z instrumentu, a jest to niezbędne, by osiągnąć wiernie odwzorowane brzmienie fortepianu akustycznego.

