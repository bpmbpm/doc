## 1
SUO-KIF

Задача. В нотации SUO-KIF (диалект KIF для SUMO) запиши:  
Если функция isInputFor для j равна isOuputFor для j-1 (т.е. вход текущей функции равен выходу предыдущей), то Supplier j-того шага = carriesOut(Role j-1 шага), т.е. Supplier j-того шага есть исполнитель j-1 шага.  
Предложи другие формализмы

---

Ниже — формула на SUO-KIF, а затем более «читаемые» для начинающего инженера по знаниям формализмы. Считаем, что введены вспомогательные отношения:

- `nextStep(?prev, ?cur)` — шаг `?cur` непосредственно следует за `?prev`;
- `isInputFor(?x, ?step)` — `?x` является входом шага `?step`;
- `isOutputFor(?x, ?step)` — `?x` является выходом шага `?step`;
- `roleOf(?role, ?step)` — `?role` — роль шага `?step`;
- `carriesOut(?role, ?agent)` — `?agent` исполняет роль `?role`;
- `supplierOf(?step, ?agent)` — `?agent` является Supplier шага `?step`.

## 1. SUO-KIF: реляционный вариант

```lisp
; nextStep(?prev, ?cur) — ?cur непосредственно следует за ?prev
; isInputFor(?x, ?step) — ?x является входом шага ?step
; isOutputFor(?x, ?step) — ?x является выходом шага ?step
; roleOf(?r, ?step) — ?r является ролью шага ?step
; carriesOut(?r, ?a) — ?a исполняет роль ?r
; supplierOf(?step, ?a) — ?a является Supplier шага ?step

(forall (?prev ?cur ?x ?r ?a)
  (=> (and (nextStep ?prev ?cur)
           (isInputFor ?x ?cur)
           (isOutputFor ?x ?prev)
           (roleOf ?r ?prev)
           (carriesOut ?r ?a))
      (supplierOf ?cur ?a)))
```

Смысл: если вход текущего шага `?cur` совпадает с выходом предыдущего шага `?prev` и существует роль `?r` предыдущего шага, которую исполняет `?a`, то `?a` становится Supplier текущего шага.

## 2. SUO-KIF: функциональный вариант

Если `Supplier`, `Role` и `carriesOut` в вашей модели — функции, а не отношения, формула компактнее:

```lisp
(forall (?prev ?cur)
  (=> (and (nextStep ?prev ?cur)
           (equal (InputFn ?cur) (OutputFn ?prev)))
      (equal (SupplierFn ?cur)
             (CarriesOutFn (RoleFn ?prev)))))
```

Здесь `(RoleFn ?prev)` возвращает роль предыдущего шага, `(CarriesOutFn ...)` — её исполнителя, а `(SupplierFn ?cur)` — Supplier текущего шага.

## 3. Более понятные начинающему формализмы

### 3.1. Продукционные правила

Самый близкий к естественному языку вариант:

```text
ЕСЛИ nextStep(j-1, j)
     И Input(j) = Output(j-1)
ТО Supplier(j) := carriesOut(Role(j-1))
```

Или в явном виде:

```text
ЕСЛИ шаг j следует за шагом j-1
     И вход шага j равен выходу шага j-1
ТО Supplier шага j := исполнитель роли шага j-1
```

### 3.2. Datalog / Prolog

Декларативные правила, которые новичку обычно проще читать, чем SUO-KIF:

```prolog
supplier(J, A) :-
    next_step(P, J),
    input_for(X, J),
    output_for(X, P),
    role_of(R, P),
    carries_out(R, A).
```

### 3.3. Таблица решений DMN

Формализм, знакомый инженерам по бизнес-правилам:

| nextStep(P, J) | Input(J) = Output(P) | roleOf(R, P) | carriesOut(R, A) | Supplier(J, A) |
|---|---|---|---|---|
| true | true | true | true | A |

Это не RDF/OWL и хорошо воспринимается визуально.

### 3.4. Контролируемый естественный язык

Например, Attempto Controlled English:

> Every step J that immediately follows a step P and whose input is the output of P has as supplier the agent A that carries out the role R of P.

Такой текст автоматически переводится в логику первого порядка и при этом остаётся понятным человеку.

### 3.5. Фреймовая структура

Представление в виде фреймов:

```text
Шаг J
  previousStep: P
  supplier: A

Шаг P
  output: X
  role: R

Роль R
  carriesOut: A
```

### 3.6. BPMN / граф процесса

Для инженера по знаниям, работающего с бизнес-процессами, правило можно показать на BPMN-диаграмме:

```text
Task P --(data object X)--> Task J
Lane(Task P) = A
Правило: Lane(Task J) := Lane(Task P)
```

То есть исполнитель предыдущей задачи становится исполнителем следующей, если выход предыдущей задачи является входом следующей.

Если нужно остаться именно в SUMO-словаре, вместо самодельного `carriesOut` часто используют `agent`/`performs`, но в учебной записи приведённые выше варианты ближе к вашей исходной формулировке.
