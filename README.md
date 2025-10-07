# TRIMACT Challenge – README (PL / EN)

**Language / Język:** [POLSKI](#polski) · [ENGLISH](#english)

---

## POLSKI

### Cel
Zaimplementuj inteligentny plan misji dronów (`my_plan`), który **obsłuży ≥90% punktów** (średnio po scenariuszach) przy **minimalnym koszcie/score**. Pracuj w `TRIMACT_challenge.ipynb`.

### Struktura notatnika
- **Sekcje 1–8:** intro, generowanie środowiska, wizualizacje, baseline, ewaluacja.
- **Sekcja 9 (kluczowa):**
  ```python
  def my_plan(env: Dict) -> Dict:
      ...
      return plan
  ```
  To **jedyny** fragment, który modyfikujesz (poza ewentualnymi pomocniczymi funkcjami dla `my_plan`).  
- **„EWALUACJA KOŃCOWA”**: testy na kilku seedach i podsumowanie.

### Zasady oceny
1. **Próg pokrycia (Opcja A):** w ocenie końcowej obowiązuje **pokrycie ≥ 90%**. Mniej → **❌ NIEZALICZONE (pokrycie < 90%)**.
2. **Score / „Poprawa %”**: niższy `score` jest lepszy; raport porównuje wynik do baseline’u. Nie „oszukasz” bez obsługi punktów – pilnuje tego próg pokrycia.
3. **Czytelność i poprawność**: komentarze, uzasadnienia (dobór tras, doładowania).

### Wejście/wyjście `my_plan`
- **Wejście – `env: Dict`** (typowe klucze): `depot`, `sites`, `nfz`, `pop_centers`, `drones`, `truck`, `wind_base`.
- **Wyjście – `plan: Dict`**: format jak w baseline (zgodny z oczekiwaniami `evaluate_plan(...)`).

### Środowisko i uruchamianie
```bash
conda create -n trimact python=3.10 -y
conda activate trimact
pip install -U pip
jupyter notebook
```
Otwórz `TRIMACT_challenge.ipynb` i uruchamiaj sekcje do 9. W razie braków doinstaluj biblioteki użyte w notatniku.

### Podejście do rozwiązania
1. Heurystyka kolejności punktów (np. Nearest Neighbor + filtr wiatru / kary za NFZ).  
2. Trasowanie z omijaniem NFZ (punkty pośrednie lub graf pomocniczy).  
3. Energia i doładowania (wiatr → koszt kierunkowy; spotkania z truckiem ≤ 3.0).  
4. Podział zadań między drony (klasteryzacja przestrzenna / zasięg).  
5. Walidacja i naprawy (sprawdź wykonalność czasowo-energetyczną).

**Wskazówki:** dbaj o format planu, ciągłość trajektorii, testuj najpierw pojedynczy seed (`seed=7`), potem „EWALUACJA KOŃCOWA”.

### Uruchamianie i debug
Szybki test (sekcja 9):
```python
env = generate_environment(seed=7, n_sites=12)
my_solution = my_plan(env)
score, details = evaluate_plan(env, my_solution, verbose=True)
```
Pełna ewaluacja: uruchom „EWALUACJĘ KOŃCOWĄ” (multi-seed).  
Typowe błędy: inicjalizacja sumatorów przed pętlą, warunki przeciwdziałające dzieleniu przez zero.

### Kryteria zaliczenia
- **Pokrycie ≥ 90%** (warunek konieczny).  
- **Jakość planu (score)** – niżej niż baseline.  
- **Stabilność** na różnych seedach.  
- **Czytelność** kodu + krótki komentarz w `my_plan`.

**Skala (po spełnieniu pokrycia):**
- `avg_improvement_pct > 20` → 🏆 Wybitne  
- `> 10` → 🥇 Bardzo dobre  
- `> 0` → 🥈 Dobre  
- `≤ 0` → 🔄 Wymaga poprawy

### Co oddać?
1) Zaktualizowany `TRIMACT_challenge.ipynb` z `my_plan`, 2) (opcjonalnie) opis heurystyki, 3) (opcjonalnie) wynik „EWALUACJI KOŃCOWEJ”.

**FAQ:** Nie modyfikujemy `evaluate_plan` ani progów; można używać bibliotek, ale logika ma być Twoja.

---

## ENGLISH

### Goal
Implement an intelligent drone mission planner (`my_plan`) that **serves ≥90% of sites** (averaged across seeds) while **minimizing total score**. Work in `TRIMACT_challenge.ipynb`.

### Notebook layout
- **Sections 1–8:** intro, environment, plotting, baseline, evaluation.  
- **Section 9 (key):**
  ```python
  def my_plan(env: Dict) -> Dict:
      ...
      return plan
  ```
  This is the **only** required modification (plus optional helpers).  
- **“FINAL EVALUATION”**: multi-seed tests and summary.

### Grading rules
1. **Coverage threshold (Option A):** **coverage ≥ 90%** required. Otherwise → **❌ NOT PASSED (coverage < 90%)**.
2. **Score / “Improvement %”:** lower is better vs baseline. Coverage threshold prevents gaming with empty plans.
3. **Clarity & correctness:** comments and justifications (routing, recharging).

### I/O of `my_plan`
- **Input – `env: Dict`**: typical keys are `depot`, `sites`, `nfz`, `pop_centers`, `drones`, `truck`, `wind_base`.
- **Output – `plan: Dict`**: same structure as the baseline plan (as required by `evaluate_plan(...)`).

### Environment & run
```bash
conda create -n trimact python=3.10 -y
conda activate trimact
pip install -U pip
jupyter notebook
```
Open the notebook and run up to Section 9. Install any missing libs that the notebook uses.

### Suggested approach
1. Site ordering heuristic (e.g., Nearest Neighbor + wind filtering / NFZ penalties).  
2. Routing with NFZ avoidance (via waypoints or an auxiliary graph).  
3. Energy & recharging (wind-dependent cost; truck meetups ≤ 3.0).  
4. Cross-drone task allocation (spatial clustering / range-based).  
5. Validation & repair (time/energy feasibility).

**Tips:** match the output format, maintain trajectory continuity, first test a single seed, then run the Final Evaluation.

### Running & debugging
Quick test (Section 9):
```python
env = generate_environment(seed=7, n_sites=12)
my_solution = my_plan(env)
score, details = evaluate_plan(env, my_solution, verbose=True)
```
Full evaluation: run the “FINAL EVALUATION” cell (multi-seed).  
Common pitfalls: initialize accumulators before the loop, guard divisions.

### Passing criteria
- **Coverage ≥ 90%** (mandatory).  
- **Plan quality (score)** vs baseline.  
- **Stability** across seeds.  
- **Code readability** + a short comment in `my_plan`.

**Scale (after coverage is met):**
- `avg_improvement_pct > 20` → 🏆 Outstanding  
- `> 10` → 🥇 Very good  
- `> 0` → 🥈 Good  
- `≤ 0` → 🔄 Needs improvement

### Deliverables
1) Updated `TRIMACT_challenge.ipynb` with `my_plan`, 2) (optional) brief heuristic description, 3) (optional) Final Evaluation output.

**FAQ:** Do not modify `evaluate_plan` or thresholds; external libs are allowed but keep your logic transparent.
