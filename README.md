# Python Patterns – szablony i przewodniki

Zbiór praktycznych szablonów do wizualizacji danych (Matplotlib, Seaborn) oraz podręcznik pracy z Git w środowisku Windows / PowerShell / VS Code.

## Zawartość repozytorium

### Git i workflow
- [`git_patterns.md`](git_patterns.md) – praktyczny przewodnik Git i VS Code (Windows 11, PowerShell, Python / Jupyter / ML).

### Pandas – przewodniki i szablony
- [`pandas/pandas_groupby_przewodnik.ipynb`](pandas/pandas_groupby_przewodnik.ipynb) – kompletny przewodnik `groupby()` (agregacje, MultiIndex, funkcje własne i tekst, udziały %, decyle, `transform`, `filter`, `apply`, okna czasowe, daty, rankingi i benchmarki wydajności).
- [`pandas/pandas_pivot_przewodnik.ipynb`](pandas/pandas_pivot_przewodnik.ipynb) – kompletny przewodnik pivotowania i przekształceń `wide ↔ long` (`pivot`, `pivot_table`, `margins`, `crosstab`, `melt`, `stack`/`unstack`, `wide_to_long`, `explode`, decyle, udziały % i benchmarki).
- [`pandas/pandas_merge_join_concat_przewodnik.ipynb`](pandas/pandas_merge_join_concat_przewodnik.ipynb) – kompletny przewodnik łączenia tabel (`merge`, `join`, `concat`, `merge_asof`, `combine_first`, semi-join/anti-join, `validate`, `indicator`, pułapka `NaN == NaN`, szablon `safe_left_merge()` i benchmarki).
- [`pandas/pandas_assign_pipe_przewodnik.ipynb`](pandas/pandas_assign_pipe_przewodnik.ipynb) – kompletny przewodnik `assign()` i `pipe()` (method chaining, kolumny warunkowe i dynamiczne, debugowanie i bramki jakości danych w `pipe`, Copy-on-Write w Pandas 3.x i benchmarki).

### SQL Server (`mssql-python` + `pandas` / `polars`)
- [`sql/mssql_python_przewodnik.ipynb`](sql/mssql_python_przewodnik.ipynb) – praktyczny, uproszczony przewodnik pracy z SQL Server w notatnikach (`mssql_python`, Windows Auth bez hasła, klasyczny `try / except / finally`): odczyt do `pandas` i `polars` z `query` i plików `.sql`, tworzenie nowej tabeli (`CREATE` + `bulkcopy_arrow`), `TRUNCATE` + load (prosty i bezpieczny przez staging), wgrywanie chunkami dużych tabel, dogrywanie tylko nowych wierszy (`~isin` / `WHERE NOT EXISTS`) oraz warunkowy `UPDATE` (`execute`, `executemany`, `UPDATE JOIN`).
- [`.env.example`](.env.example) – szablon zmiennych środowiskowych połączenia z SQL Server.

### Statystyka i eksperymenty A/B
- [`statistics/statistics_ab_testing_przewodnik.ipynb`](statistics/statistics_ab_testing_przewodnik.ipynb) – kompletny przewodnik statystyki praktycznej dla analityka, Data Science i ML (miary odporne, prawdopodobieństwo warunkowe, twierdzenie Bayesa, paradoks Simpsona, CTG, Wilson/Bootstrap CI, testy proporcji i ciągłe, ANOVA/Kruskal + korekty Holm/FDR, MDE/moc, SRM, CUPED, Bayes Beta–Binomial, Data Drift KS/PSI, Peeking Problem i szablon `analyze_ab_test()`).

### Wizualizacje (Matplotlib i Seaborn)
- [`visualisations/matplotlib_seaborn_przewodnik.ipynb`](visualisations/matplotlib_seaborn_przewodnik.ipynb) – kompletny przewodnik referencyjny Matplotlib + Seaborn (15 działów, od podstaw po dashboardy i wydajność).
- [`visualisations/matplotlib_distribution_summary_chart.ipynb`](visualisations/matplotlib_distribution_summary_chart.ipynb) – szablon wykresu podsumowania rozkładu zmiennej według kategorii (Min–Max, P25–P75, mediana, średnia) z funkcją `plot_distribution_summary()`.
- [`visualisations/seaborn_correlation_matrix.ipynb`](visualisations/seaborn_correlation_matrix.ipynb) – szablon dolnego trójkąta macierzy korelacji z funkcją `plot_correlation_matrix()`.

## Instalacja środowiska

### Z użyciem `uv` (zalecane)

```powershell
uv sync
```

### Z użyciem `pip`

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
```

## Uwagi o notebookach

Notebooki w tym repozytorium celowo zawierają zapisane wyniki (outputy) po pełnym wykonaniu od zera (*Restart & Run All*), aby można było od razu podejrzeć wygląd każdego wykresu. Po każdej edycji warto uruchomić notebook od początku do końca, aby zachować spójne numery wykonania i brak ostrzeżeń.
