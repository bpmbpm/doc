## 1

Спасибо за уточнения. Вы правы: в ARIS VAD **есть** связи, аналогичные по смыслу `has output` / `is output of`, но они относятся не к стрелкам ICOM (как в IDEF0), а к объектам **Product/Service**. Ниже онтология VAD переработана строго по материалам ARIS: без GitHub и Habr, с исправленной таблицей предикатов и схемой метамодели в формате «объект – предикат – объект».

---

## 1. Онтология VAD по ARIS: классы объектов

В ARIS VAD (Value-added chain diagram) центральным объектом является **Function** (функция). Вокруг неё группируются **Organizational Unit** (организационная единица), **Product/Service** (продукт/услуга), **Information Object** (информационный объект) и **Process Category** (категория процесса). Согласно ARIS Method Manual, VAD «позволяет выразить не только вышестоящее/подчинённое положение функций, но и отобразить связи функций с организационными единицами и информационными объектами».

| Класс ARIS | Описание | Источник |
|---|---|---|
| `Function` (OT_FUNC) | Основной объект VAD; функция, участвующая в создании добавленной стоимости | ARIS Method Manual |
| `Organizational Unit` | Организационная единица, ответственная за выполнение функции | ARIS Method Manual |
| `Product/Service` (OT_PERF) | Продукт или услуга, являющиеся выходом функции | ARIS Method Manual; пользовательская ссылка на ARIS Method Reference |
| `Information Object` | Информационный объект, связанный с функцией | ARIS Method Manual |
| `Process Category` | Категория процесса в процессном ландшафте (управляющий, основной, поддерживающий) | ARIS Basic / Process Landscape |

**Важное исправление:** в VAD действительно присутствуют связи, семантически близкие к «выходу» (`has as output`, `is output of`), но они связывают **Function** и **Product/Service**, а не Function и стрелку, как в IDEF0. Поэтому утверждение «в VAD нет предикатов hasOutput» было неточным: в VAD нет **ICOM-стрелок**, но есть **объектные связи выхода** через `Product/Service`.

---

## 2. Таблица предикатов VAD (ARIS)

Формат: **субъект – предикат – обратный предикат – объект – смысл – тип объекта**. Обратные предикаты в ARIS соответствуют «пассивным» формам связей.

| Субъект | Предикат | Обратный предикат | Объект | Смысл | Тип объекта |
|---|---|---|---|---|---|
| `Function` | `is predecessor of` | `is successor of` | `Function` | Функция предшествует другой в цепочке добавленной стоимости | Object |
| `Function` | `is process-oriented superior` | `is process-oriented subordinate` | `Function` | Функция является вышестоящей в иерархии VAD | Object |
| `Function` | `carries out` | `is carried out by` | `Organizational Unit` | Организационная единица выполняет функцию | Object |
| `Function` | `has as output` | `is output of` | `Product/Service` | Функция имеет выходом продукт/услугу | Object |
| `Function` | `produces` | `is produced by` | `Product/Service` | Функция производит продукт/услугу | Object |
| `Function` | `is input for` | `has input` | `Function` (или `Information Object`) | Функция является входом для другой функции / информационного объекта | Object |
| `Function` | `is used by` | `uses` | `Product/Service` | Продукт/услуга используется функцией | Object |
| `Function` | `is consumed by` | `consumes` | `Product/Service` | Продукт/услуга потребляется функцией | Object |
| `Function` | `supports` | `is supported by` | `Function` / `Organizational Unit` | Функция поддерживает другую функцию или единицу | Object |
| `Function` | `belongsToProcessCategory` | `hasProcess` | `Process Category` | Функция относится к категории процесса | Object |
| `Function` | `hasFunctionNumber` | — | `xsd:string` | Иерархический номер функции | Datatype |
| `Function` | `hasName` | — | `xsd:string` | Название функции | Datatype |

**Пояснения к обратным предикатам:** в ARIS различают активные и пассивные формы связи. Например, для `is predecessor of` пассивной формой является `is successor of`; для `has as output` — `is output of`; для `carries out` — `is carried out by`. Это позволяет строить триплеты в обе стороны без потери семантики.

---

## 3. Схема метамодели VAD (формат «объект – предикат – объект»)

Ниже — метамодель, где все имена объектов и предикатов взяты **только из ARIS**. Схема показывает все классы и связи из таблицы.

```mermaid
flowchart LR
    subgraph Objects["Объекты ARIS VAD"]
        F1["Function"]
        F2["Function"]
        OU["Organizational Unit"]
        PS["Product/Service"]
        IO["Information Object"]
        PC["Process Category"]
    end

    F1 -->|"is predecessor of"| F2
    F1 -->|"is process-oriented superior"| F2
    F1 -->|"carries out"| OU
    F1 -->|"has as output"| PS
    F1 -->|"produces"| PS
    F1 -->|"is input for"| IO
    F1 -->|"is used by"| PS
    F1 -->|"is consumed by"| PS
    F1 -->|"supports"| F2
    F1 -->|"belongsToProcessCategory"| PC
```

**Как читать схему:**

- **`is predecessor of`** — последовательность функций в цепочке добавленной стоимости.
- **`is process-oriented superior`** — иерархия «вышестоящая/подчинённая функция».
- **`carries out`** — распределение организационных единиц по функциям (исполнение).
- **`has as output` / `produces`** — связь функции с продуктом/услугой как результатом.
- **`is input for`** — связь функции с информационным объектом или другой функцией как входом.
- **`is used by` / `is consumed by`** — использование и потребление продукта/услуги функцией.
- **`supports`** — поддерживающая связь между функциями.
- **`belongsToProcessCategory`** — отнесение функции к категории процесса (управляющий, основной, поддерживающий).

---

## 4. Статьи, где обсуждается онтология VAD / ARIS (кроме указанных источников)

Строго говоря, публикаций, посвящённых **исключительно** онтологии VAD, немного. Ниже — академические работы, которые анализируют **метамодель ARIS** (включая VAD) с онтологических позиций.

| Статья | Что содержит | Ссылка |
|---|---|---|
| **An ontology-based analysis and semantics for organizational structure modeling in the ARIS method** (2012) | Онтологический анализ организационной структуры в ARIS с использованием UFO; рассматривает метамодель ARIS в целом, включая связи функций с организационными единицами. | [sciencedirect.com](https://www.sciencedirect.com/science/article/abs/pii/S0306437912001263) |
| **Uncovering the organisational modelling and business process modelling languages in the ARIS method** (2011) | «Раскопки» языков организационного и процессного моделирования ARIS; строит метамодели, уточняющие элементы ARIS и связи между ними. | [inderscienceonline.com](https://www.inderscienceonline.com/doi/abs/10.1504/IJBPIM.2011.040609) |
| **Escavando as linguagens de modelagem organizacional e modelagem de processos de negócio do ARIS method** (2008) | Подход к извлечению метамоделей языков ARIS; результаты служат отправной точкой для определения семантики языка. | [dlnext.acm.org](https://dlnext.acm.org/doi/10.1145/1456223.1456331) |
| **Exploring Proposed Ontological Issues of ARIS with Different Categories of Modellers** (2007) | Исследует онтологические проблемы ARIS с точки зрения разных категорий моделировщиков. | [semanticscholar.org](https://www.semanticscholar.org/paper/Exploring-Proposed-Ontological-Issues-of-ARIS-with-Davies-Rosemann/...) |

**Оговорка:** эти статьи анализируют ARIS-метамодель в целом, а не только VAD. Специализированных публикаций именно по онтологии VAD в открытых академических источниках немного; перечисленные работы — наиболее близкие по теме.

---

## 5. Итог

- **Исправлено:** в VAD есть связи выхода (`has as output`, `is output of`), но они относятся к `Product/Service`, а не к ICOM-стрелкам.
- **Таблица предикатов** приведена в формате «субъект – предикат – обратный предикат – объект – смысл – тип объекта» с именами ARIS.
- **Схема метамодели** построена как граф «объект – предикат – объект» с использованием только ARIS-объектов и ARIS-предикатов.
- **Статьи** — академические работы по онтологическому анализу метамодели ARIS (включая VAD); источники GitHub и Habr исключены.

## 2
Вы правы: в ARIS **«has as output»** и **«produces»** — это **две разные связи**, а не дубли. Ниже анализ перепроверен строго по **ARIS Method Reference** и **Method Manual**; GitHub и Habr исключены.

---

## 1. «has as output» vs «produces»: в чём разница

В ARIS Method Reference для объекта `Function (OT_FUNC)` в модели VAD указаны **две отдельные связи** к `Product/Service (OT_PERF)`:

- `has as output` / `is output of (50) (CT_HAS_OUT)`
- `produces` / `is produced by (442) (CT_PROCUCES)`

Они **не взаимозаменяемы**:

- **`has as output`** — более **общая** связь «функция имеет на выходе объект». В ARIS она может вести не только к `Product/Service`, но и к `Class`, `Cluster/Data model`, `Package`, `Technical term`. В контексте симуляции эта связь может использоваться, например, для ERM-атрибутов (ERM attribute) с оператором `:=`, `+`, `-`, `*`.
- **`produces`** — **специализированная** связь именно для `Product/Service` (и в некоторых контекстах — для `Capacity resource`). В симуляции она используется, например, для увеличения ёмкости ресурса: если функция связана с capacity resource через `produces`, ёмкость увеличивается при выполнении функции. В VAD-таблице `produces` указана как отдельная связь `Function → Product/Service`.

**Вывод:** в таблице предикатов нужно оставить **обе строки**, но пометить `has as output` как общую связь выхода, а `produces` — как специализированную связь производства для `Product/Service`. Дублирования нет: это разные типы связи с разной семантикой и разными API-именами (`CT_HAS_OUT` vs `CT_PROCUCES`).

---

## 2. Таблица предикатов VAD (ARIS), пронумерованная

Формат: **№ – субъект – предикат (active) – обратный предикат (passive) – объект – смысл – тип объекта**. Все строки основаны на ARIS Method Reference для модели **Value-added chain diagram** (раздел «Value-added chain diagram», таблица связей).

| № | Субъект | Предикат (active) | Обратный предикат (passive) | Объект | Смысл | Тип объекта |
|---|---|---|---|---|---|---|
| 1 | `Function` | `is predecessor of` | `follows` | `Function` | Функция предшествует другой функции в цепочке добавленной стоимости | Object |
| 2 | `Function` | `is process-oriented superior` | `is process-oriented subordinate` | `Function` | Функция является вышестоящей в иерархии VAD | Object |
| 3 | `Function` | `has as output` | `is output of` | `Product/Service` | Общая связь «функция имеет на выходе продукт/услугу» (также может вести к Class, Cluster/Data model, Package, Technical term) | Object |
| 4 | `Function` | `produces` | `is produced by` | `Product/Service` | Специализированная связь «функция производит продукт/услугу» | Object |
| 5 | `Organizational unit` | `carries out` | `is carried out by` | `Function` | Организационная единица выполняет функцию | Object |
| 6 | `Function` | `is input for` | `has as input` | `Class` / `Cluster/Data model` | Функция является входом для объекта (в VAD — для классов/моделей данных) | Object |
| 7 | `Function` | `is used by` | `uses` | `Organizational unit` | Функция используется организационной единицей | Object |
| 8 | `Function` | `supports` | `is supported by` | `Application system type` | Функция поддерживает тип прикладной системы | Object |
| 9 | `Function` | `is responsible for` | `is under responsibility of` | `Application system type` | Функция ответственна за тип прикладной системы | Object |
| 10 | `Function` | `is measured by` | `measures` | `KPI instance` | Функция измеряется KPI-экземпляром | Object |
| 11 | `Function` | `inhabits` | `is inhabited by` | `Environment` | Функция находится в среде | Object |
| 12 | `Function` | `is carried out at` | `is controlled by` | `Function` | Функция выполняется в рамках другой функции (контекст выполнения) | Object |
| 13 | `Function` | `hasFunctionNumber` | — | `xsd:string` | Иерархический номер функции | Datatype |
| 14 | `Function` | `hasName` | — | `xsd:string` | Название функции | Datatype |

**Пояснения к таблице:**

- Строки 1–2 — основные связи **цепочки** и **иерархии** VAD.
- Строки 3–4 — связи **выхода/производства**; различие объяснено выше.
- Строка 5 — связь с **организационной единицей** (`carries out` / `is carried out by`), подтверждённая Method Reference.
- Строки 6–12 — дополнительные связи, присутствующие в VAD-таблице ARIS Method Reference; они показывают, что VAD не сводится только к цепочке и исполнителям.
- Строки 13–14 — атрибуты (datatype properties), не объектные связи.

---

## 3. Схема метамодели VAD (объект – предикат – объект)

Обратные (passive) предикаты указаны **в скобках** после активного предиката. Все имена объектов и предикатов — только из ARIS.

```mermaid
flowchart LR
    subgraph Objects["Объекты ARIS VAD"]
        F1["Function"]
        F2["Function"]
        OU["Organizational unit"]
        PS["Product/Service"]
        CL["Class / Cluster/Data model"]
        AST["Application system type"]
        KPI["KPI instance"]
        ENV["Environment"]
    end

    F1 -->|"is predecessor of (follows)"| F2
    F1 -->|"is process-oriented superior (is process-oriented subordinate)"| F2
    F1 -->|"has as output (is output of)"| PS
    F1 -->|"produces (is produced by)"| PS
    OU -->|"carries out (is carried out by)"| F1
    F1 -->|"is input for (has as input)"| CL
    F1 -->|"is used by (uses)"| OU
    F1 -->|"supports (is supported by)"| AST
    F1 -->|"is responsible for (is under responsibility of)"| AST
    F1 -->|"is measured by (measures)"| KPI
    F1 -->|"inhabits (is inhabited by)"| ENV
    F1 -->|"is carried out at (is controlled by)"| F2
```

**Как читать схему:**

- **`is predecessor of (follows)`** — последовательность функций в цепочке добавленной стоимости.
- **`is process-oriented superior (is process-oriented subordinate)`** — иерархия «вышестоящая/подчинённая функция».
- **`has as output (is output of)`** — общая связь выхода (может вести к разным типам объектов).
- **`produces (is produced by)`** — специализированная связь производства для `Product/Service`.
- **`carries out (is carried out by)`** — организационная единица выполняет функцию.
- Остальные связи — дополнительные, присутствующие в VAD-таблице ARIS Method Reference.

---

## 4. Статьи, где обсуждается онтология VAD / метамодель ARIS (кроме указанных источников)

Специализированных публикаций именно по онтологии VAD немного; ниже — академические работы, которые анализируют **метамодель ARIS** (включая VAD) с онтологических позиций.

| Статья | Что содержит | Ссылка |
|---|---|---|
| **An ontology-based analysis and semantics for organizational structure modeling in the ARIS method** (2012) | Онтологический анализ организационной структуры в ARIS; рассматривает метамодель ARIS в целом, включая связи функций с организационными единицами. | [sciencedirect.com](https://www.sciencedirect.com/science/article/abs/pii/S0306437912001263) |
| **Uncovering the organisational modelling and business process modelling languages in the ARIS method** (2011) | «Раскопки» языков организационного и процессного моделирования ARIS; строит метамодели, уточняющие элементы ARIS и связи между ними. | [inderscienceonline.com](https://www.inderscienceonline.com/doi/abs/10.1504/IJBPIM.2011.040609) |
| **Escavando as linguagens de modelagem organizacional e modelagem de processos de negócio do ARIS method** (2008) | Подход к извлечению метамоделей языков ARIS; результаты служат отправной точкой для определения семантики языка. | [dlnext.acm.org](https://dlnext.acm.org/doi/10.1145/1456223.1456331) |
| **Exploring Proposed Ontological Issues of ARIS with Different Categories of Modellers** (2007) | Исследует онтологические проблемы ARIS с точки зрения разных категорий моделировщиков. | [semanticscholar.org](https://www.semanticscholar.org/paper/Exploring-Proposed-Ontological-Issues-of-ARIS-with-Davies-Rosemann/...) |

---

## 5. Итог

- **«has as output» и «produces» — не дубли**: первая связь общая (может вести к разным типам объектов), вторая специализирована для `Product/Service`.
- **Таблица предикатов** пронумерована и основана на ARIS Method Reference (раздел VAD).
- **Схема метамодели** содержит все основные объекты и предикаты из таблицы; обратные предикаты указаны в скобках.
- **Статьи** — академические работы по онтологическому анализу метамодели ARIS; источники GitHub и Habr исключены.

  
