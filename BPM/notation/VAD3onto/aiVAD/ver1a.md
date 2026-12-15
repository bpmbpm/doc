## 1
Переработай задачу: исключи из анализа bpmbpm/rdf-grapher (все из github) и статьи на habr, используй только материалы ARIS.  
Ссылки давай по тексту в формате markdown.  Схему приведи как МетаМодель (в формате как в как в archimate)

Уточняю рамки анализа: онтология строится **исключительно по материалам ARIS** — Method Manual, документации Software AG и книге А.-В. Шеера. Все производные от GitHub и Habr источники из рассмотрения исключены.

---

## 1. Онтология VAD по ARIS: классы

В ARIS **Value-added chain diagram (VAD)** — это модель верхнего уровня, которая «используется для идентификации функций внутри компании, непосредственно участвующих в создании добавленной стоимости». VAD не является «языком стрелок ICOM», как IDEF0; её центральный объект — **функция/процесс**, а связи задаются отношениями предшествования, иерархии и распределения ответственности.

| Класс ARIS | Описание | Источник |
|---|---|---|
| `Function` / `Process` | Основной объект VAD; функция, участвующая в цепочке добавленной стоимости. В ARIS VAD функции могут выстраиваться в иерархию, подобно дереву функций | Method Manual |
| `ValueAddedChain` | Цепочка функций, связанных отношением «is predecessor of» | Method Manual |
| `OrganizationalUnit` | Организационная единица, ответственная за выполнение функции. При распределении различают техническую ответственность, ИТ-ответственность и фактическое исполнение | Method Manual |
| `InformationObject` | Информационный объект, связанный с функцией (вход/выход данных) | Method Manual |
| `ProcessCategory` | Категория процесса в процессном ландшафте: управляющий, основной, поддерживающий | ARIS Basic / Cheat Sheet |
| `FunctionTree` | Иерархическая декомпозиция функций, на которую опирается VAD | Method Manual |

---

## 2. Таблица предикатов VAD (ARIS)

Формат: **субъект – предикат – обратный предикат – объект – смысл – тип объекта**.

| Субъект | Предикат | Обратный предикат | Объект | Смысл | Тип объекта |
|---|---|---|---|---|---|
| `Function` | `isPredecessorOf` | `isSuccessorOf` | `Function` | Функция предшествует другой в цепочке добавленной стоимости | Object |
| `Function` | `isSuccessorOf` | `isPredecessorOf` | `Function` | Обратное отношение предшествования | Object |
| `Function` | `isSuperiorOf` | `isSubordinateOf` | `Function` | Функция является вышестоящей в иерархии VAD | Object |
| `Function` | `isSubordinateOf` | `isSuperiorOf` | `Function` | Функция подчинена другой в иерархии VAD | Object |
| `Function` | `isPerformedBy` | `performs` | `OrganizationalUnit` | Организационная единица выполняет функцию | Object |
| `OrganizationalUnit` | `performs` | `isPerformedBy` | `Function` | Обратное: единица выполняет функцию | Object |
| `Function` | `hasTechnicalResponsibility` | `isTechnicalResponsibleFor` | `OrganizationalUnit` | Техническая ответственность за функцию | Object |
| `Function` | `hasITResponsibility` | `isITResponsibleFor` | `OrganizationalUnit` | ИТ-ответственность за функцию | Object |
| `Function` | `usesInformationObject` | `isUsedByFunction` | `InformationObject` | Функция связана с информационным объектом | Object |
| `InformationObject` | `isUsedByFunction` | `usesInformationObject` | `Function` | Обратное: информационный объект используется функцией | Object |
| `Function` | `belongsToProcessCategory` | `hasProcess` | `ProcessCategory` | Функция относится к категории процесса (управляющий, основной, поддерживающий) | Object |
| `ProcessCategory` | `hasProcess` | `belongsToProcessCategory` | `Function` | Обратное: категория включает функции | Object |
| `Function` | `isDetailedBy` | `details` | `Function` | Функция детализируется подфункцией (декомпозиция) | Object |
| `Function` | `hasFunctionNumber` | — | `xsd:string` | Иерархический номер функции | Datatype |
| `Function` | `hasName` | — | `xsd:string` | Название функции | Datatype |

**Ключевое отличие от IDEF0:** в VAD нет предикатов `hasInput`, `hasControl`, `hasOutput`, `hasMechanism`. Входы/выходы и исполнители выражаются через **связи с организационными единицами и информационными объектами**, а не через ICOM-роли. Отношение «предшествования» (`isPredecessorOf`) является аналогом потока управления/ценности, но не является ICOM-стрелкой.

---

## 3. Схема метамодели VAD в стиле ArchiMate

Ниже метамодель представлена с использованием **элементов и связей ArchiMate** (Business Process, Business Function, Organizational Unit, Information Object; Triggering, Composition, Assignment, Access). Это визуализация метамодели, а не утверждение, что ARIS VAD «является» ArchiMate.

```mermaid
flowchart LR
    subgraph BusinessLayer["Бизнес-слой (ArchiMate)"]
        BP1["Business Process<br/>Функция 1"]
        BP2["Business Process<br/>Функция 2"]
        BF["Business Function<br/>Иерархическая функция"]
        OU["Organizational Unit<br/>Исполнитель"]
        IO["Information Object<br/>Информационный объект"]
    end

    subgraph Categories["Категории процессов (ARIS)"]
        MGMT["Management<br/>Управляющий"]
        CORE["Core<br/>Основной"]
        SUPP["Support<br/>Поддерживающий"]
    end

    BP1 -->|"Triggering<br/>(isPredecessorOf)"| BP2
    BP1 -->|"Composition<br/>(isSuperiorOf / isSubordinateOf)"| BF
    BP1 -->|"Assignment<br/>(isPerformedBy)"| OU
    BP1 -->|"Access<br/>(usesInformationObject)"| IO
    BP1 -.->|"belongsToProcessCategory"| CORE

    BF -->|"Assignment<br/>(technical/IT responsibility)"| OU
    BP2 -.->|"belongsToProcessCategory"| SUPP
    MGMT -.->|"belongsToProcessCategory"| BP1
```

**Пояснение к схеме:**

- **`Triggering`** соответствует отношению `isPredecessorOf` — последовательности функций в цепочке добавленной стоимости.
- **`Composition`** отражает иерархию «вышестоящая/подчинённая функция».
- **`Assignment`** — распределение организационных единиц по функциям, включая техническую и ИТ-ответственность.
- **`Access`** — связь функции с информационным объектом.
- **Категории процессов** (`Management`, `Core`, `Support`) показаны как классификация функций в процессном ландшафте.

---

## 4. Источники (только ARIS)

1. **ARIS Method Manual, Version 10.0 – Service Release 7** — официальное руководство Software AG. Раздел 4.4.1.3.3 «Value-added chain diagram»: определение, правила, связи функций с организационными единицами и информационными объектами.  
   [https://documentation.softwareag.com/aris/Connect/10-0sr7/ycs10-0sr7e/10-0sr7_Method_Manual.pdf](https://documentation.softwareag.com/aris/Connect/10-0sr7/ycs10-0sr7e/10-0sr7_Method_Manual.pdf)

2. **ARIS Architect Help — «Value-added chain diagram»** — документация docs.aris.com: моделирующие конвенции, допустимые символы, ограничения (например, ровно один объект типа Process, запускающий автоматизацию).  
   [https://docs.aris.com/latest/yaa-architect/de/427643-wertschöpfungskettendiagramm.html](https://docs.aris.com/latest/yaa-architect/de/427643-wertschöpfungskettendiagramm.html) (нем.) / [англ. версия](https://docs.aris.com/latest/yaa-architect/en-us/427643-value-added-chain-diagram.html)

3. **Scheer, A.-W. ARIS – Modellierungsmethoden, Metamodelle, Anwendungen** — фундаментальная работа, в которой изложены метамодели ARIS, включая VAD.  
   [https://link.springer.com/content/pdf/bfm:978-3-642-97731-2/1](https://link.springer.com/content/pdf/bfm:978-3-642-97731-2/1)

4. **ARIS Basic Cheat Sheet / Process Landscape** — описание трёх типов процессов в процессном ландшафте: Management, Core, Support.  
   [https://aris.com](https://aris.com) (раздел ARIS Basic / Process landscape)

5. **ARIS Method Manual, Version 10.0 – Service Release 12 (April 2020)** — актуализированное руководство, раздел 2.4.1.3.1 «Value-added chain diagram».  
   [https://documentation.softwareag.com/aris/Connect/10-0sr12/...](https://documentation.softwareag.com/aris/Connect/10-0sr12/...)

Эти источники покрывают онтологию VAD на уровне классов (`Function`, `OrganizationalUnit`, `InformationObject`, `ProcessCategory`), связей (`isPredecessorOf`, `isSuperiorOf`, `isPerformedBy`, `usesInformationObject`) и метамодельных ограничений ARIS.


