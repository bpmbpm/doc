## 1
- https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1
- https://docs.aris.com/latest/yaa-method-guide-en-us.pdf#1
  
- https://www.mann-ivanov-ferber.ru/assets/files/bookparts/the-process-approach-to-management/glava_2.pdf


Mermaid-схема:
- удалён блок «Семантическая оговорка» и пунктирные связи к нему;
- из подписей predicates убраны номера и API-имена;
- все predicates, **кроме** `is input for / has as input`, выделены толстыми стрелками `==>`;
- `is input for / has as input` оставлен обычной стрелкой `-->`;
- добавлены `Organizational unit` и `Cluster/Data model` со связями `provides` и `is used by`;
- объекты показаны без номеров типов и API-имён.

```mermaid
flowchart LR
    subgraph INPUTS["Входы функции (Source → Function)"]
        C_in["Class"]
        CL_in["Cluster/Data model"]
        PK_in["Package"]
        TT_in["Technical term"]
        PS_in["Product/Service"]
    end

    F["Function"]

    subgraph OUTPUTS["Выходы функции (Function → Target)"]
        C_out["Class"]
        CL_out["Cluster/Data model"]
        PK_out["Package"]
        TT_out["Technical term"]
        PS_out["Product/Service"]
    end

    subgraph ORG["Organizational unit ↔ Cluster/Data model"]
        OU["Organizational unit"]
        CL_ORG["Cluster/Data model"]
    end

    C_in -->|is input for / has as input| F
    CL_in -->|is input for / has as input| F
    PK_in -->|is input for / has as input| F
    TT_in -->|is input for / has as input| F
    PS_in -->|is input for / has as input| F

    PS_in ==>|is used by / uses| F
    PS_in ==>|is consumed by / consumes| F

    F ==>|has as output / is output of| C_out
    F ==>|has as output / is output of| CL_out
    F ==>|has as output / is output of| PK_out
    F ==>|has as output / is output of| TT_out
    F ==>|has as output / is output of| PS_out
    F ==>|produces / is produced by| PS_out

    OU ==>|provides / is provided by| CL_ORG
    CL_ORG ==>|is used by / uses| OU
```

**Пояснение:**  
Толстые стрелки `==>` показывают predicates, которые нужно выделить: `is used by`, `is consumed by`, `has as output`, `produces`, `provides`, `is used by`. Обычные стрелки `-->` оставлены только для `is input for / has as input`. Все номера и API-имена predicates из подписей удалены.

## 1.1
Схема исправлена по замечаниям:

- `has as output / is output of` теперь **обычные стрелки** `-->`, не выделяются;
- `is used by / uses` и `provides / is provided by` **не вынесены в отдельный subgraph** — показаны отдельными рёбрами между `Organizational unit` и `Cluster/Data model`;
- выделены толстыми стрелками `==>` только: `is used by / uses`, `is consumed by / consumes`, `produces / is produced by`, `provides / is provided by`;
- номера и API-имена предикатов убраны;
- блок «Семантическая оговорка» удалён.

Схема построена по таблице 3.2.128 из [ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf).

```mermaid
flowchart LR
    subgraph INPUTS["Входы функции (Source → Function)"]
        C_in["Class"]
        CL_in["Cluster/Data model"]
        PK_in["Package"]
        TT_in["Technical term"]
        PS_in["Product/Service"]
    end

    F["Function"]

    subgraph OUTPUTS["Выходы функции (Function → Target)"]
        C_out["Class"]
        CL_out["Cluster/Data model"]
        PK_out["Package"]
        TT_out["Technical term"]
        PS_out["Product/Service"]
    end

    OU["Organizational unit"]
    CL_ORG["Cluster/Data model"]

    C_in -->|is input for / has as input| F
    CL_in -->|is input for / has as input| F
    PK_in -->|is input for / has as input| F
    TT_in -->|is input for / has as input| F
    PS_in -->|is input for / has as input| F

    PS_in ==>|is used by / uses| F
    PS_in ==>|is consumed by / consumes| F

    F -->|has as output / is output of| C_out
    F -->|has as output / is output of| CL_out
    F -->|has as output / is output of| PK_out
    F -->|has as output / is output of| TT_out
    F -->|has as output / is output of| PS_out

    F ==>|produces / is produced by| PS_out

    OU ==>|provides / is provided by| CL_ORG
    CL_ORG ==>|is used by / uses| OU
```

### Итоговый блок ссылок

```markdown
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS 10 Method Manual (PDF)](https://docs.aris.com/latest/yaa-method-guide/en/Method-Manual.pdf)
```
## 2

Ниже — нумерация связей по парам «вход/выход» для объектов, показанных на последней схеме, и подробный разбор. Все предикаты и типы приведены по таблице 3.2.128 из [ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf) и [ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1). Нумерация парная: `1in/1out`, `2in/2out` и т. д.; для `Product/Service` несколько входных и выходных предикатов, поэтому они пронумерованы как `5in1…5in3` и `5out1…5out2`.

---

## 1. Нумерованный реестр связей

| № | Пара / объект | Направление | Активный предикат | Пассивный предикат | Перевод | Особенности |
|---|---|---|---|---|---|---|
| **1in** | `Class(90) (OT_CLS)` → `Function(22) (OT_FUNC)` | вход | `is input for` | `has as input(49) (CT_IS_INP_FOR)` | является входом для / имеет на входе | Минимальная симметричная связь; `Class` — классификатор/класс данных, не физический материал |
| **1out** | `Function(22) (OT_FUNC)` → `Class(90) (OT_CLS)` | выход | `has as output` | `is output of(50) (CT_HAS_OUT)` | имеет на выходе / является выходом для | Симметрично `1in`; `Class` может быть и входом, и выходом функции |
| **2in** | `Cluster/Data model(14) (OT_CLST)` → `Function(22) (OT_FUNC)` | вход | `is input for` | `has as input(49) (CT_IS_INP_FOR)` | является входом для / имеет на входе | `Cluster` — логический набор данных, не физический материал |
| **2out** | `Function(22) (OT_FUNC)` → `Cluster/Data model(14) (OT_CLST)` | выход | `has as output` | `is output of(50) (CT_HAS_OUT)` | имеет на выходе / является выходом для | Симметрично `2in`; `Cluster` может быть и входом, и выходом функции |
| **3in** | `Package(187) (OT_PACK)` → `Function(22) (OT_FUNC)` | вход | `is input for` | `has as input(49) (CT_IS_INP_FOR)` | является входом для / имеет на входе | `Package` — контейнер группировки; дополнительно имеет `contains / is contained by(421) (CT_CONTAINS)` с функцией |
| **3out** | `Function(22) (OT_FUNC)` → `Package(187) (OT_PACK)` | выход | `has as output` | `is output of(50) (CT_HAS_OUT)` | имеет на выходе / является выходом для | Симметрично `3in`; `Package` не материал и не документ |
| **4in** | `Technical term(58) (OT_TECH_TRM)` → `Function(22) (OT_FUNC)` | вход | `is input for` | `has as input(49) (CT_IS_INP_FOR)` | является входом для / имеет на входе | Формально допустимо по таблице 3.2.128; семантически `Technical term` — термин, а не объект потока |
| **4out** | `Function(22) (OT_FUNC)` → `Technical term(58) (OT_TECH_TRM)` | выход | `has as output` | `is output of(50) (CT_HAS_OUT)` | имеет на выходе / является выходом для | Формально допустимо; семантически использование как входа/выхода — условное соглашение |
| **5in1** | `Product/Service(153) (OT_PERF)` → `Function(22) (OT_FUNC)` | вход | `is input for` | `has as input(49) (CT_IS_INP_FOR)` | является входом для / имеет на входе | Общий вход без детализации потребления/использования |
| **5in2** | `Product/Service(153) (OT_PERF)` → `Function(22) (OT_FUNC)` | вход | `is used by` | `uses(441) (CT_IS_USED_BY)` | используется / использует | Ресурс требуется функцией, но его ёмкость не уменьшается; не путать с `CT_IS_USED_OF(400)` |
| **5in3** | `Product/Service(153) (OT_PERF)` → `Function(22) (OT_FUNC)` | вход | `is consumed by` | `consumes(443) (CT_IS_USED_BY_1)` | потребляется / потребляет | Ресурс расходуется, доступная ёмкость уменьшается; семантически отличается от `is used by` |
| **5out1** | `Function(22) (OT_FUNC)` → `Product/Service(153) (OT_PERF)` | выход | `has as output` | `is output of(50) (CT_HAS_OUT)` | имеет на выходе / является выходом для | Общий выход функции |
| **5out2** | `Function(22) (OT_FUNC)` → `Product/Service(153) (OT_PERF)` | выход | `produces` | `is produced by(442) (CT_PROCUCES)` | производит / производится | Альтернативный выходной предикат; подчёркивает производство |
| **6prov** | `Organizational unit(43) (OT_ORG_UNIT)` → `Cluster/Data model(14) (OT_CLST)` | организационная связь | `provides` | `is provided by(399) (CT_PROVIDES)` | предоставляет / предоставляется | Прямая связь «организация — данные»; не вход/выход функции |
| **6used** | `Cluster/Data model(14) (OT_CLST)` → `Organizational unit(43) (OT_ORG_UNIT)` | организационная связь | `is used by` | `uses(400) (CT_IS_USED_OF)` | используется / использует | Прямая связь «данные — организация»; API `CT_IS_USED_OF`, а не `CT_IS_USED_BY` |

---

## 2. Подробное пояснение по каждой паре

### Пара 1. `Class` — вход и выход функции

- **1in:** `Class(90) (OT_CLS) --is input for--> Function(22)`. Пассивный предикат — `has as input(49) (CT_IS_INP_FOR)`. Означает, что класс/классификатор используется функцией как входные данные или тип объектов.
- **1out:** `Function(22) --has as output--> Class(90)`. Пассивный — `is output of(50) (CT_HAS_OUT)`. Означает, что функция порождает или изменяет объекты данного класса.
- **Особенность:** `Class` — это **класс/классификатор**, а не физический материал. Он может быть и входом, и выходом, но набор предикатов минимален и симметричен: только `is input for` и `has as output`. Это отличает `Class` от `Product/Service`, у которого входных и выходных предикатов больше.

### Пара 2. `Cluster/Data model` — вход и выход функции

- **2in:** `Cluster/Data model(14) (OT_CLST) --is input for--> Function(22)`. Пассивный — `has as input(49) (CT_IS_INP_FOR)`.
- **2out:** `Function(22) --has as output--> Cluster/Data model(14)`. Пассивный — `is output of(50) (CT_HAS_OUT)`.
- **Особенность:** `Cluster/Data model` — это **логическое представление набора данных** (множества типов сущностей и отношений), а не физический материал. Он может быть и входом, и выходом функции. При этом `Cluster` имеет **прямые связи с `Organizational unit`** (`provides` / `is used by`), чего `Product/Service` в VAD не имеет. Поэтому «Список сотрудников» или «Табель» как набор данных можно напрямую связать с организацией, а «Доску» как материальный `Product/Service` — только через функцию. Это различие уровней метамодели, а не различия «документ vs доска».

### Пара 3. `Package` — вход и выход функции

- **3in:** `Package(187) (OT_PACK) --is input for--> Function(22)`. Пассивный — `has as input(49) (CT_IS_INP_FOR)`.
- **3out:** `Function(22) --has as output--> Package(187)`. Пассивный — `is output of(50) (CT_HAS_OUT)`.
- **Особенность:** `Package` — это **контейнер для группировки объектов модели** (функций, данных и т. п.), а не материал и не документ. В таблице 3.2.128 у него есть также связь `contains / is contained by(421) (CT_CONTAINS)` с функцией, но она не является парой «вход/выход» и на схеме не выделялась. Для «Доски» или «Накладной» `Package` семантически не подходит.

### Пара 4. `Technical term` — вход и выход функции

- **4in:** `Technical term(58) (OT_TECH_TRM) --is input for--> Function(22)`. Пассивный — `has as input(49) (CT_IS_INP_FOR)`.
- **4out:** `Function(22) --has as output--> Technical term(58)`. Пассивный — `is output of(50) (CT_HAS_OUT)`.
- **Особенность:** формально таблица 3.2.128 разрешает обе связи. Однако семантически `Technical term` — это **термин предметной области**, а не физический или информационный объект процесса. Его использование как входа/выхода функции является **условным соглашением**, а не строгим отражением материального или информационного потока. Ранее это формулировалось как «не может быть входом/выходом»; корректнее: **метамодель разрешает связь, но семантически это спорно и требует оговорки**. См. обсуждение природы `Technical term` в [ARIS Community — technical terms or Document object](https://ariscommunity.com/users/innovation/2011-07-11-technical-terms-or-document-object#1).

### Пара 5. `Product/Service` — вход и выход функции

- **5in1:** `Product/Service(153) (OT_PERF) --is input for--> Function(22)`. Пассивный — `has as input(49) (CT_IS_INP_FOR)`. Общий вход без указания, расходуется ресурс или нет.
- **5in2:** `Product/Service --is used by--> Function`. Пассивный — `uses(441) (CT_IS_USED_BY)`. Ресурс **используется**, но его доступная ёмкость **не уменьшается**. Это важно для симуляции: см. [ARIS — Relevant connections for simulation](https://docs.aris.com/10.2026.10.0/yay-design-create/en-us/14431-relevant-connections-for-simulation.html#1).
- **5in3:** `Product/Service --is consumed by--> Function`. Пассивный — `consumes(443) (CT_IS_USED_BY_1)`. Ресурс **потребляется**, доступная ёмкость **уменьшается**.
- **5out1:** `Function --has as output--> Product/Service`. Пассивный — `is output of(50) (CT_HAS_OUT)`. Общий выход.
- **5out2:** `Function --produces--> Product/Service`. Пассивный — `is produced by(442) (CT_PROCUCES)`. Альтернативный выходной предикат, подчёркивающий производство.
- **Особенность:** `Product/Service` — единственный из рассмотренных объектов, который имеет **расширенный набор входных и выходных предикатов**. Название «Product» может создать впечатление, что это только выход, но в VAD он **одинаково может быть и входом, и выходом**. `Product/Service` включает **material types** (доски, материалы), а также услуги; см. [ARIS 10 Method Manual](https://docs.aris.com/latest/yaa-method-guide/en/Method-Manual.pdf). Для промежуточных состояний внутри `Product/Service` используется символ **Object state**, чтобы не путать промежуточный объект с конечным продуктом. При этом `Product/Service` **не имеет прямой связи с `Organizational unit`** в VAD: связь идёт через функцию (`Organizational unit --carries out--> Function --has as output / is used by--> Product/Service`).

### Пара 6. `Organizational unit` ↔ `Cluster/Data model`

- **6prov:** `Organizational unit(43) (OT_ORG_UNIT) --provides--> Cluster/Data model(14) (OT_CLST)`. Пассивный — `is provided by(399) (CT_PROVIDES)`. Организационная единица **предоставляет** набор данных.
- **6used:** `Cluster/Data model --is used by--> Organizational unit`. Пассивный — `uses(400) (CT_IS_USED_OF)`. Организационная единица **использует** набор данных.
- **Особенность:** это **не вход/выход функции**, а прямая связь «организация — данные». Она объясняет асимметрию: `Cluster/Data model` может быть напрямую связан с `Organizational unit`, а `Product/Service` — нет. Это следствие разделения информационного и продуктового уровней метамодели VAD, а не различия «документ vs доска». API `CT_IS_USED_OF(400)` отличается от `CT_IS_USED_BY(441)`, который используется для пары `Product/Service → Function`.

---

## 3. Список всех используемых объектов с деталями

| Объект | Полный тип | API-имя | Семантика и особенности |
|---|---|---|---|
| **Function** | `Function(22)` | `OT_FUNC` | Функция цепочки добавленной стоимости; в VAD отображается символом Value-added chain. Центральный объект, с которым связываются входы/выходы. |
| **Organizational unit** | `Organizational unit(43)` | `OT_ORG_UNIT` | Организационная единица (подразделение или внешний контрагент). В VAD может напрямую связываться с `Cluster/Data model` через `provides` / `is used by`; с функцией — через `carries out / is carried out by(65) (CT_EXEC_1)` (стандартная связь VAD, не входившая в пары вход/выход). |
| **Class** | `Class(90)` | `OT_CLS` | Класс/классификатор (класс данных, объектно-ориентированный класс). Может быть входом и выходом функции через `is input for` / `has as output`; не физический материал. |
| **Cluster/Data model** | `Cluster/Data model(14)` | `OT_CLST` | Логическое представление набора данных (множества типов сущностей и отношений). Может быть входом/выходом функции; может напрямую связываться с `Organizational unit` через `provides` / `is used by`. Не физический материал. |
| **Package** | `Package(187)` | `OT_PACK` | Контейнер для группировки объектов модели. Может быть входом/выходом функции; дополнительно имеет `contains / is contained by(421) (CT_CONTAINS)` с функцией. Не материал и не документ. |
| **Technical term** | `Technical term(58)` | `OT_TECH_TRM` | Термин предметной области. Формально может быть входом/выходом функции по таблице 3.2.128, но семантически это термин, а не объект потока; использование как входа/выхода — условное соглашение. |
| **Product/Service** | `Product/Service(153)` | `OT_PERF` | Товар или услуга, включая **material types** (доски, материалы). Может быть и входом, и выходом функции; имеет расширенный набор предикатов (`is used by`, `is consumed by`, `is input for`, `has as output`, `produces`). Поддерживает символ **Object state** для промежуточных состояний. Не имеет прямой связи с `Organizational unit` в VAD. |

---

## 4. Итоговые особенности, которые нужно помнить

1. **`Technical term` — формально да, семантически с оговоркой.** Таблица 3.2.128 разрешает `is input for` и `has as output` с `Function`, но термин — не физический и не информационный объект. Это не строгий поток, а соглашение.
2. **`Product/Service` — и вход, и выход.** Название «Product» не означает «только выход». Входные предикаты: `is input for`, `is used by`, `is consumed by`; выходные: `has as output`, `produces`.
3. **`is used by` и `is consumed by` — не одно и то же.** Первый требует ёмкость, но не уменьшает её; второй уменьшает доступную ёмкость. На уровне метамодели они не взаимоисключающие, но семантически обычно выбирается один.
4. **`Cluster/Data model` может напрямую связываться с `Organizational unit`, а `Product/Service` — нет.** Это различие информационного и продуктового уровней VAD, а не различия «документ vs доска».
5. **`Class`, `Cluster`, `Package`, `Technical term` имеют минимальный симметричный набор** `is input for` ↔ `has as output`; `Product/Service` — расширенный.
6. **API-имена различаются:** `CT_IS_USED_BY(441)` — для `Product/Service → Function`; `CT_IS_USED_OF(400)` — для `Cluster/Data model → Organizational unit`. Это разные типы соединений.

---

### Итоговый блок ссылок

```markdown
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS 10 Method Manual (PDF)](https://docs.aris.com/latest/yaa-method-guide/en/Method-Manual.pdf)
[ARIS — Relevant connections for simulation](https://docs.aris.com/10.2026.10.0/yay-design-create/en-us/14431-relevant-connections-for-simulation.html#1)
[ARIS Community — technical terms or Document object](https://ariscommunity.com/users/innovation/2011-07-11-technical-terms-or-document-object#1)
```

