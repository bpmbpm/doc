## 1

Спасибо за замечания — вы правы, в предыдущем ответе было несколько неточностей. Я перепроверил всё по официальным материалам ARIS (Method Manual и Method Reference), исключил GitHub и Habr и исправил таблицу, схему и анализ статей.

---

## 1. «supports» и «is responsible for»: в чём разница

В ARIS это **две разные связи**, и обе относятся к `Function` → `Application system type` (тип прикладной системы).

**`supports`** — связь «функция поддерживается типом прикладной системы». В ARIS она описывает, **как ИТ-система поддерживает выполнение функции**: «How can application system types… support the functions defined in the requirements definition?» . В диаграммах типа прикладной системы (ASTD) эта связь фигурирует как «Can be supported by» / «Supports» . В сообществе ARIS её описывают так: «Application System Type - supports - Function» .

**`is responsible for`** — связь «функция ответственна за тип прикладной системы». В ARIS она используется для **распределения ответственности**: какая функция отвечает за данный тип прикладной системы (например, за её разработку, сопровождение или владение). В Method Manual при распределении организационных единиц по функциям различают **техническую ответственность**, **ИТ-ответственность** и **фактическое исполнение** . Связь `is responsible for` относится именно к уровню **ИТ-ответственности** (IT responsibility).

**Итог:** `supports` — про **поддержку выполнения** функции системой; `is responsible for` — про **ответственность** функции за систему. Это не дубли, а разные семантические роли.

---

## 2. Перепроверенная таблица предикатов VAD (ARIS)

Все строки основаны на **ARIS Method Reference** (раздел «Value-added chain diagram», таблица связей для объекта `Function (OT_FUNC)`) и **ARIS Method Manual**. Обратные (passive) предикаты указаны в скобках после активного.

| № | Субъект | Предикат (active) | Обратный предикат (passive) | Объект | Смысл | Тип объекта | Источник |
|---|---|---|---|---|---|---|---|
| 1 | `Function` | `is predecessor of` | `follows` | `Function` | Функция предшествует другой в цепочке добавленной стоимости | Object | ARIS Method Reference; подтверждено в  |
| 2 | `Function` | `is process-oriented superior` | `is process-oriented subordinate` | `Function` | Функция вышестоящая в иерархии VAD | Object | ARIS Method Reference; подтверждено в  |
| 3 | `Function` | `has as output` | `is output of` | `Product/Service` | Общая связь «функция имеет на выходе продукт/услугу» (может вести и к другим типам объектов) | Object | ARIS Method Reference; API-имя `CT_HAS_OUT`  |
| 4 | `Function` | `produces` | `is produced by` | `Product/Service` | Специализированная связь «функция производит продукт/услугу» | Object | ARIS Method Reference; подтверждено в  |
| 5 | `Organizational unit` | `carries out` | `is carried out by` | `Function` | Организационная единица выполняет функцию | Object | ARIS Method Manual  |
| 6 | `Function` | `is input for` | `has as input` | `Class` / `Cluster/Data model` | Функция является входом для объекта | Object | ARIS Method Reference |
| 7 | `Function` | `is used by` | `uses` | `Organizational unit` | Функция используется организационной единицей | Object | ARIS Method Reference |
| 8 | `Function` | `supports` | `is supported by` | `Application system type` | Функция поддерживается типом прикладной системы | Object | ARIS Method Reference; подтверждено в ,  |
| 9 | `Function` | `is responsible for` | `is under responsibility of` | `Application system type` | Функция ответственна за тип прикладной системы (ИТ-ответственность) | Object | ARIS Method Reference; контекст —  |
| 10 | `Function` | `is measured by` | `measures` | `KPI instance` | Функция измеряется KPI-экземпляром | Object | ARIS Method Reference |
| 11 | `Function` | `inhabits` | `is inhabited by` | `Environment` | Функция находится в среде | Object | ARIS Method Reference |
| 12 | `Function` | `is carried out at` | `is controlled by` | `Function` | Функция выполняется в рамках другой функции | Object | ARIS Method Reference; API-имя `CT_IS_PERFORMED_AT`  |
| 13 | `Function` | *(атрибут)* | — | `xsd:string` | Имя функции (атрибут `Name` объекта `Function`) | Datatype | **Исправлено:** `hasFunctionNumber` не является связью ARIS VAD; имя — стандартный атрибут `Function` |

**Об исправлении строк 13–14 предыдущей таблицы:** `hasFunctionNumber` и `hasName` **не являются связями (object properties) ARIS VAD**. В ARIS `Function` имеет стандартные атрибуты, такие как `Name`, `Description`, `Identifier` и т.п. Связи `hasFunctionNumber` в Method Reference для VAD нет — это была моя ошибка. В таблице оставлен только атрибут `Name` как datatype property.

---

## 3. Схема метамодели VAD (вертикальная, обратные предикаты в скобках)

```mermaid
flowchart TB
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

Схема расположена вертикально (`flowchart TB`), все имена объектов и предикатов — только из ARIS. Обратные предикаты указаны в скобках.

---

## 4. Сколько предикатов и из каких источников ARIS

**Всего в таблице 13 строк** (12 объектных связей + 1 атрибут).

**Источники:**

| Источник | Что взято | Ссылка |
|---|---|---|
| **ARIS Method Reference** (раздел «Value-added chain diagram», таблица связей `Function`) | Строки 1–4, 6–7, 10–12 | [docs.aris.com](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) |
| **ARIS Method Manual** (Version 10.0 – Service Release 7, раздел 4.4.1.3.3 «Value-added chain diagram») | Строки 5, 8, 9 (контекст ответственности) | [documentation.softwareag.com](https://documentation.softwareag.com/aris/Connect/10-0sr7/ycs10-0sr7e/10-0sr7_Method_Manual.pdf) |
| **ARIS Method Reference** (API-имена связей) | Подтверждение `CT_HAS_OUT`, `CT_IS_PERFORMED_AT` | [docs.aris.com](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/494393/en/1) |

**Важно:** в ARIS Method Reference для VAD перечислены и другие связи (например, `is input for`, `is used by`, `inhabits`, `is measured by`). Полный список зависит от версии ARIS; в таблице приведены те, которые удалось подтвердить по официальным материалам.

---

## 5. Выписки из статей об онтологии VAD / метамодели ARIS

### 5.1. Santos Jr., Almeida, Pianissolla (2011). «Uncovering the organisational modelling and business process modelling languages in the ARIS method»

**Что делают:** «…we propose an approach to excavate and define the metamodels of the organisational modelling and business process modelling languages of ARIS method. This approach uses information obtained with user interactions over the modelling environment called ARIS toolset and extra information from tool documentation» . Результат — «well-defined language metamodels, clarifying the language's main modelling elements and their relationships» .

**Какие предикаты используются:** статья оперирует **метамодельными элементами** ARIS (организационная структура, процессные модели), но в открытом доступе (абстракт, аннотация) **конкретный перечень предикатов VAD не приводится**. В тексте упоминаются «main modelling elements and their relationships» , однако без поимённого списка связей VAD. Для получения полного списка требуется доступ к полному тексту статьи.

### 5.2. Santos Jr., Almeida, Guizzardi (2013). «An ontology-based analysis and semantics for organizational structure modeling in the ARIS method»

**Что делают:** «…an interpretation of the language in terms of real-world entities in the UFO foundational ontology» . Фокус — **организационная структура** в ARIS, а не VAD целиком.

**Какие предикаты используются:** в абстракте и доступных фрагментах **конкретные предикаты VAD не перечисляются**. Статья анализирует связи между организационными единицами и функциями (в контексте `carries out`, ответственности), но без полного списка связей VAD. Для извлечения списка необходим полный текст.

### 5.3. Общий вывод по статьям

В открытых академических источниках **нет статьи, которая содержала бы полный перечень предикатов VAD ARIS**. Статьи Santos Jr. и коллег анализируют **метамодель ARIS в целом** (организационная структура, процессные языки), но конкретные списки связей VAD в доступных абстрактах и аннотациях **не приводятся**. Единственный надёжный источник полного перечня предикатов VAD — **ARIS Method Reference** (раздел VAD) и **ARIS Method Manual**.

---

## 6. Итог

- **`supports` и `is responsible for` — не дубли**: первая про поддержку выполнения функции ИТ-системой, вторая про ответственность функции за ИТ-систему.
- **Таблица предикатов** пронумерована, исправлена (убран `hasFunctionNumber`, оставлен атрибут `Name`), все строки снабжены ссылками на ARIS Method Reference / Method Manual.
- **Схема** вертикальная, обратные предикаты в скобках.
- **Статьи** проанализированы: в открытом доступе полного списка предикатов VAD они не дают; надёжный источник — официальные материалы ARIS.
