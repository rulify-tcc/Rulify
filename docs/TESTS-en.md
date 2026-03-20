# Tests

- [1. Verification Tests](#verification-tests)
- [2. User Tests](#user-tests)

## Verification Tests

- [1. Fully viable case](#1-fully-viable-case-no-inconsistencies-no-reductions-no-pruned)
- [2. Inconsistent branch (unsatisfiable)](#2-inconsistent-branch-unsatisfiable)
- [3. Reducible condition (redundant / simplifiable)](#3-reducible-condition-redundant--simplifiable)
- [4. Uncovered path (missing handling)](#4-uncovered-path-missing-handling)
- [5. Partially contradictory (unsat only in context)](#5-partially-contradictory-unsat-only-in-context)
- [6. Multiple reductions in compound AND](#6-multiple-reductions-in-compound-and)
- [7. Pruned in false-branch of IF](#7-pruned-in-false-branch-of-if)
- [8. Nested inconsistency + nested reducibility](#8-nested-inconsistency--nested-reducibility)

### 1. Fully viable case (no inconsistencies, no reductions, no pruned)

Description: Perfect and minimal decision tree. All conditions are necessary, all branches are reachable, there are no redundancies or dead paths. Represents the ideal case: complete and deterministic coverage.

Link: `verification_tests/1/`

Example:

```
VARIABLES
x: number
--------------------------
PROGRAM
IF x >= 0:
	END 'ok'
ELSE:
	END 'negative'
```

---

### 2. Inconsistent branch (unsatisfiable)

Description: Contains a logically impossible branch. The condition `x > 10` makes `x < 5` false within the same branch — the `END 'impossible'` node will never be reached (dead branch).

Link: `verification_tests/2/`

Example:

```
VARIABLES
x: number
--------------------------
PROGRAM
IF x > 10:
	IF x < 5:
		END 'impossible'
	ELSE:
		END 'valid'
ELSE:
	END 'other'
```

---

### 3. Reducible condition (redundant / simplifiable)

Description: Contextual redundancy: within the `age >= 18` branch, the condition `age >= 10` is always true and can be eliminated. The `END 'error'` branch is unreachable.

Link: `verification_tests/3/`

Example:

```
VARIABLES
age: number
--------------------------
PROGRAM
IF age >= 18:
	IF age >= 10:
		END 'adult'
	ELSE:
		END 'error'
ELSE:
	END 'minor'
```

---

### 4. Uncovered path (missing handling)

Description: Incomplete tree: the `ELSE` branch of the root IF is missing. There is no handling for some values (e.g., `x = 5`), representing an uncovered input space.

Link: `verification_tests/4/`

Example:

```
VARIABLES
x: number
--------------------------
PROGRAM
IF x > 10:
	IF x > 20:
		END 'greater_than_20'
	ELSE:
		END 'between_10_and_20'
```

---

### 5. Partially contradictory (unsat only in context)

Description: Contextual inconsistency: the condition `age < 0` inside the `age >= 18` branch can never be true. The `END 'bad'` node is unreachable, but the isolated condition is not globally contradictory.

Link: `verification_tests/5/`

Example:

```
VARIABLES
age: number
--------------------------
PROGRAM
IF age >= 18:
	IF age < 0:
		END 'bad'
	ELSE:
		END 'valid'
ELSE:
	END 'minor'
```

---

### 6. Multiple reductions in compound AND

Description: In `x > 10`, all conditions of the AND (`x > 5`, `x > 3`, `x > 0`) are subsumed by the parent condition; the expression can be reduced to `true` in the context. The `END 'B'` branch is unreachable.

Link: `verification_tests/6/`

Example:

```
VARIABLES
x: number
--------------------------
PROGRAM
IF x > 10:
	IF x > 5 and x > 3 and x > 0:
		END 'A'
	ELSE:
		END 'B'
ELSE:
	END 'C'
```

---

### 7. Pruned in false-branch of IF

Description: Pruning in false-branch: inside the `ELSE` (when `n >= 0`) the condition `n < 0` is always false — the `END 'again_neg'` branch is unreachable and can be removed.

Link: `verification_tests/7/`

Example:

```
VARIABLES
n: number
--------------------------
PROGRAM
IF n < 0:
	END 'neg'
ELSE:
	IF n < 0:
		END 'again_neg'
	ELSE:
		END 'non_neg'
```

---

### 8. Nested inconsistency + nested reducibility

Description: Advanced case with two nested failures:

- Internal impossible condition: `score >= 0 and score < -5` → global contradiction → `END 'bad'` unreachable.
- Redundant condition in ELSE: `score >= 0` is redundant considering the parent IF → `END 'error'` unreachable.

Link: `verification_tests/8/`

Example:

```
VARIABLES
score: number
--------------------------
PROGRAM
IF score >= 0:
	IF score >= 0 and score < -5:
		END 'bad'
	ELSE:
		IF score >= 0:
			END 'good'
		ELSE:
			END 'error'
ELSE:
	END 'invalid'
```

---

## User Tests

The analysis materials used in user tests are organized as follows:

- **Raw data:** `users_tests/raw_data/`
  - Available files: `indice-de-evolução-fluxo-vs-média-global.csv`, `razão-inconsistências-total-de-condições-fluxo-atual-vs-média-geral.csv`
- **Analysis notebooks and scripts:** `users_tests/`
  - `evolution_index.ipynb` — analysis of the evolution index and generation of comparative charts.
  - `inconsistencies_ratio.ipynb` — calculation and plotting of the ratio of inconsistencies.

How to use

- To open the notebooks, use Jupyter (or open in VS Code):

```powershell
cd docs/users_tests
jupyter notebook
```

- Generally, the CSVs are in tabular format (comma-separated values). If you encounter encoding issues, check for UTF-8 encoding when opening.

Observations

- The notebooks contain pre-processing cells that load CSVs from `users_tests/raw_data/` — edit the relative paths if running from another directory.
