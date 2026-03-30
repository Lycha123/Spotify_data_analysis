## Opis Projektu
Projekt to eksploracyjna analiza danych najpopularniejszych utworów w serwisie Spotify w latach 2010-2023. Celem analizy jest zrozumienie trendów na rynku muzycznym, zbadanie korelacji między cechami dźwiękowymi utworów (takimi jak taneczność, energia czy akustyczność) oraz zidentyfikowanie najpopularniejszych artystów minionej dekady.

## Zbadane Pytania Badawcze
1. **Popularność Artystów:** Kto zgromadził najwięcej odtworzeń?
2. **Korelacje Cech Audio:** Jakie cechy utworów idą ze sobą w parze (np. czy energia wyklucza akustyczność)?
3. **Trendy w Muzyce:** Jak ewoluowały parametry hitów na przestrzeni lat (wpływ pandemii)?
4. **Analiza Muzykalności:** Jakie klucze i tryby (Major/Minor) dominują w hitach?

## Główne Wnioski
* **Liderzy streamingu:** Bad Bunny, Taylor Swift oraz The Weeknd bezapelacyjnie dominują pod względem łącznej liczby odtworzeń.
* **Technikalia hitów:** Istnieje silna negatywna korelacja między energią a akustycznością utworu. Utwory "szczęśliwsze" (wysoka walencja) są zazwyczaj bardziej taneczne.
* **Wpływ czasu (i pandemii):** Po 2020 roku zauważalny jest lekki spadek energii na rzecz wyższej akustyczności. Taneczność pozostaje jednak na stabilnie wysokim poziomie.
* **Klucz do sukcesu:** Zdecydowana większość popowych hitów jest tworzona w trybie **Major**, a najpopularniejsze klucze to **C#** oraz **G**.

## Wykorzystane Technologie (R)
Do odtworzenia analizy wymagane jest środowisko R oraz następujące pakiety:
* `tidyverse` (przetwarzanie i wizualizacja danych)
* `ggthemes` (style wykresów)
* `corrplot` (macierz korelacji)
* `scales` (formatowanie osi)
* `janitor` (czyszczenie danych)
