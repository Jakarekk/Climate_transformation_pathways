# FAZA 1: Przygotowanie – 2 tygodnie
- Sformułowanie pytań badawczych i hipotez
- Wybór i uzasadnienie zbiorów danych (WDI, Eurostat), krajów, wskaźników
- Przygotowanie struktury projektu (repo, środowisko)
- Rozdział 1 – wstęp (draft)
- Start przeglądu literatury (kontynuowany równolegle w kolejnych fazach)
 
# FAZA 2: Feature engineering i przygotowanie szeregów – 3 tygodnie
- Czyszczenie i łączenie źródeł danych
- Imputacja braków
- Normalizacja/standaryzacja i wyrównanie długości szeregów
- EDA
- Podrozdział z udokumentowana metodologia
 
# FAZA 3: Klasteryzacja szeregów czasowych – 3 tygodnie
- multivariate DTW (pełne)
- Dobór liczby klastrów (Elbow method, Silhoutte) i walidacja stabilności (Bootstrap + ARI)
- Opis (nazwy opisowe na podstawie tożsamości Kaya) i wizualizacja klastrów
- Podrozdział z metodyka i wynikami klasteryzacji
 
# FAZA 4: Modele – 4 tygodnie
- Podział train – test (1990-2012, 2013-2021) oraz horyzontu prognozy – 2030 (z punktami wcześniejszymi – 2022, 2025, 2027)
- Ustalenie dwóch strategii prognoz:
   (a) prognoza szeregu uśrednionego dla klastra 
   (b) średnia z osobnych prognoz per państwo w obrębie klastra
- Naive Baseline – dla obu strategii (a) i (b)
- ARIMA per klaster – dla obu strategii (a) i (b)
- Metoda Holta z tłumionym trendem – dla obu strategii (a) i (b)
- Porównanie modeli oraz porównanie strategii (a) vs (b) na podstawie metryk  (MASE, RMSE)
- Podrozdział z metodyką i wynikami predykcji
# FAZA 5: Synteza wyników – 2 tygodnie
- Tabela syntetyczna:
klaster → charakterystyka (profil wskaźników Kaya)
→ jakość prognozy per strategia (a/ b) 
→ lepsza strategia dla danego klastra i możliwe wyjaśnienie dlaczego
- Ekstrapolacja do 2030 (z punktami pośrednimi 2022/2025/2027) jako prognoza ilustracyjna, bez metryk błędu
- Test wrażliwości wyników (inny dobór lat / wskaźników)
- Wnioski
- Wizualizacja
 
# FAZA 6: Finalizacja pracy – 2 tygodnie
- Dopracowanie wstępu i części ze źródłami literaturowymi
- Ujednolicenie terminologii i formatowania
- Weryfikacja odtwarzalności kodu
- Bibliografia
- Przygotowanie prezentacji
 
(Jeżeli chodzi o model XGBoost to bardzo chciałabym zawrzeć go w pracy, ale na chwilę obecną uznaję to za dodatek na który pozwolę jeżeli wystarczy czasu) 