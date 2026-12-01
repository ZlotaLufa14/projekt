# projekt

Rozbudowany quiz z bazą pytań i tablicą najlepszych wyników.

- Baza co najmniej 20 pytań zapisana w tablicy obiektów JavaScript (treść, 4 odpowiedzi, indeks
poprawnej). Pytania i odpowiedzi wyświetlane dynamicznie, nie wpisane w HTML.
- Każda gra losuje 10 różnych pytań (bez powtórzeń), a kolejność odpowiedzi jest tasowana.
- Na każde pytanie 15 sekund ( setInterval ) z paskiem czasu kurczącym się w CSS. Brak odpowiedzi w
czasie liczy się jako błędna.
- Punktacja zależna od szybkości: 10 pkt bazowo + 1 pkt za każdą pozostałą sekundę.
- Po odpowiedzi podświetlenie poprawnej i błędnej odpowiedzi oraz automatyczne przejście dalej po 2
sekundach ( setTimeout ).
- Ekran końcowy: wynik, liczba poprawnych odpowiedzi oraz lista pytań, na które odpowiedziano
błędnie, z poprawnymi odpowiedziami.
- Przed grą pole na imię (walidacja). Ranking 5 najlepszych wyników zapisywany w localStorage i
wyświetlany na ekranie startowym.
- Przycisk "Zagraj Ponownie" restartujący quiz (wylosowane pytania również).