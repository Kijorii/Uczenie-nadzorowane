## Uczenie maszynowe: dane i drzewo decyzyjne (Zadanie Z4)

### Słownik danych (`ml/dane.csv`)
Zbiór danych został wygenerowany z własnego silnika regułowego (`ml/generator.py`) jako pełny iloczyn kartezjański dziedzin wejściowych (`71 × 3 × 3 × 2 = 1278` kombinacji), co eliminuje duplikaty i gwarantuje co najmniej 12 niezależnych przypadków dla każdej z 15 klas.

| Kolumna | Rola | Trafia do X? | Opis / Dziedzina |
| :--- | :--- | :---: | :--- |
| `sample_id` | Identyfikator techniczny | Nie | Unikalny numer kombinacji (`0–1277`) |
| `klimat` | Cecha wejściowa (`X`) | Tak | `fantasy`, `horror`, `sci-fi` |
| `sredni_wiek` | Cecha wejściowa (`X`) | Tak | Liczba całkowita z zakresu `[10, 80]` |
| `mechanika` | Cecha wejściowa (`X`) | Tak | `niska`, `srednia`, `wysoka` |
| `walka` | Cecha wejściowa (`X`) | Tak | `tak`, `nie` |
| `system` | Etykieta (`y`) | Nie | Decyzja końcowa silnika (15 klas) |
| `label_source` | Metadane | Nie | Źródło etykiety (`rule_engine`) |

* **Luki (`ml/luki.json`):** wykryto 16 kombinacji bez decyzji (wszystkie dla `sredni_wiek` równego 10 lub 11 lat, gdzie reguły wymagają wniosku pośredniego `kategoria_wiekowa`).
* **Podział (`ml/podzial.json`):** `StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)` — **1009** przypadków treningowych i **253** testowe (zamknięte do zadania Z6). Wszystkie 15 klas jest reprezentowanych w obu częściach.

### Porównanie drzewa decyzyjnego (`max_depth=4`) z regułami eksperta
1. **Zgodność progu liczbowego:** drzewo CART samodzielnie wyznaczyło próg podziału `sredni_wiek <= 17.50`, który dokładnie odpowiada granicy `sredni_wiek >= 18` z reguł `R1` (`dorosli`) i `R2` (`mlodziez`).
2. **Odtworzenie ukrytego konfliktu reguł (`R11` vs `R13`):** dla `klimat == 'horror'` i `mechanika == 'wysoka'` drzewo podzieliło gałąź według `sredni_wiek <= 17.50` na `Monster_of_the_Week` (młodzież) oraz `Zew_Cthulhu` (dorośli), odtwarzając tym samym priorytet kolejności reguł w silniku.
3. **Zbyt płytkie drzewo (`max_depth=4`):** przy ograniczeniu głębokości do 4 drzewo ma 12 liści dla 15 klas (zgodność na treningu `86,62%`), przez co łączy część systemów w jeden liść (np. `Mork_Borg` z `FATE_Accelerated`, `DnD_5e` z `Warhammer_FRP_4e`, `Hunter_The_Reckoning_5e` z `Vampire_The_Masquerade_5e`). Zwiększenie głębokości do `max_depth=6` pozwala uzyskać 19 liści i `100%` zgodności na treningu.

### Ograniczenia
* Etykiety pochodzą z własnego silnika regułowego (`rule_engine`), więc wynik drzewa mierzy **wyłącznie zdolność odtwarzania zapisanych reguł**, a nie merytoryczną trafność rekomendacji RPG (ta wymagałaby walidacji na niezależnych danych od ekspertów).
* Zbiór treningowy nie zawiera wniosków pośrednich (`kategoria_wiekowa`, `profil_trudnosci`) w cechach `X`, aby uniknąć przecieku danych.

### Uruchomienie modułu ML
```bashPlik tekstowy.txt
python ml/generator.py
python ml/trening.py