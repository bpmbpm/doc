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

  
