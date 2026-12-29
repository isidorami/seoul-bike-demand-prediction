# Predviđanje satne potražnje bicikala u Seulu

Projekat iz mašinskog učenja posvećen regresiji - predviđanju broja iznajmljenih bicikala po satu (`Rented Bike Count`) u gradu Seulu na osnovu vremenskih i kalendarskih uslova.

## Izvor podataka

- **Skup podataka:** [Seoul Bike Sharing Demand](https://www.kaggle.com/datasets/saurabhshahane/seoul-bike-sharing-demand-prediction) (Kaggle, autor Saurabh Shahane, licenca CC0 Public Domain)
- **Datoteka:** `SeoulBikeData.csv` (8.760 redova, 14 kolona; period 01.12.2017 – 30.11.2018)
- Nakon izbacivanja 295 sati kada sistem nije radio (`Functioning Day = No`), ostaje 8.465 validnih sati.

## Struktura projekta

Sve analize, modeli, grafici i diskusija nalaze se u `Projekat-1.ipynb`:
1. **Definisanje problema** - opis skupa, ciljne promenljive i potencijalnih izvora curenja podataka.
2. **Podela podataka** - hronološka podela 90% / 10% (trening: 7.625 sati, 01.12.2017 – 23.10.2018; test: 840 sati, 24.10.2018 – 30.11.2018) i `TimeSeriesSplit(n_splits=5)` za validaciju.
3. **Eksplorativna analiza i priprema podataka** - analiza isključivo na trening skupu, uklanjanje `Dew point temperature` (r = 0,92 sa temperaturom), dodavanje `Weekend`, priprema `ColumnTransformer` preprocesora (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`).
4. **Izbor modela i glavne metrike** - glavna metrika je MAE; poređenje 14 modela + `Stacking (HGB + RF)` nad istim vremenskim podelama.
5. **Podešavanje hiperparametara** - `GridSearchCV` (i poređenje sa `RandomizedSearchCV`) za izabrane modele (`DecisionTree`, `KNN`, `HistGradientBoosting`, `RandomForest`, `Stacking`).
6. **Redukcija dimenzionalnosti** - PCA (`n_components=0.95`, 13 → 9 komponenti) unutar `Pipeline`-a za `HistGradientBoosting` i `KNN`.
7. **Završna evaluacija i statistička značajnost** - testiranje dva najbolja modela na test skupu i 95% bootstrap interval poverenja (klasični i blok-bootstrap po danima).
8. **Interpretacija, analiza grešaka i diskusija** - permutaciona važnost atributa, analiza reziduala i najvećih grešaka

## Glavni rezultati

| Model | MAE validacija (SD) | MAE test | RMSE test | R² test |
| --- | :---: | :---: | :---: | :---: |
| Baseline (medijana) | 606,7 (238,4) | — | — | — |
| `Stacking (HGB + RF)` | 217,15 (69,11) | 131,36 | 187,31 | 0,846 |
| **`HistGradientBoosting`** | **218,51 (68,18)** | **126,32** | **175,39** | **0,865** |

Razlika MAE na test skupu (`HGB - Stacking`) iznosi **−5,04 bicikla** i statistički je značajna i prema klasičnom uparenom bootstrap-u (95% CI: `[-7,70, -2,44]`) i prema blok-bootstrap-u po danima (95% CI: `[-9,26, -0,80]`). Dodatna složenost `Stacking` ansambla nije opravdana.

## Uputstvo za pokretanje

### Potrebno okruženje
- Python 3.11+
- Biblioteke:
  ```bash
  pip install pandas numpy scipy matplotlib seaborn scikit-learn jupyter
