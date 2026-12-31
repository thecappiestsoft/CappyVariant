# CappyVariant – różne wersje zadań z kluczem

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyVariant na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyvariant/)

**Aplikacja: https://app.cappysoft.pl/CappyVariant/**

Narzędzie dla nauczyciela. Wybierasz zadania, a każda grupa albo każda osoba dostaje inne liczby. Klucz z rozwiązaniami powstaje sam.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Zadania:** 43 gotowe szablony z matematyki, fizyki, chemii, geografii, informatyki i techniki.
- **Zestaw:** od 1 do 6 grup albo osobna wersja dla każdego ucznia z listy klasy. Wyniki w grupach są różne.
- **Wydruk:** kartki z miejscem na odpowiedź lub z odpowiedziami ABCD, a osobno klucz z rozwiązaniami.
- **Numer zestawu:** ten sam numer odtwarza te same liczby.
- **Edytor:** własna treść z polami `{a}`, wzór, warunki i typowe błędy do ABCD. Pięć przykładów widać od razu.
- **Tablice:** stałe fizyczne, przeliczniki i masy atomowe.

Zadania można wymieniać plikiem z innymi nauczycielami. Wzory liczy własny parser, więc wczytana paczka nie uruchomi żadnego kodu.

## Dane

Zadania i listy klas zostają w przeglądarce na tym komputerze. Nic nie jest wysyłane. Na inny komputer przenosi się je plikiem, który można zabezpieczyć hasłem.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyVariant/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
