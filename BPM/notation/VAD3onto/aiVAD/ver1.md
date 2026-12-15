## 1
составь онтологию VAD (цепочка добавленного качества)  
таблица предикатов в формате «субъект – предикат – обратный предикат – объект – смысл – тип объекта», также укажи статьи с онтологией VAD.  
Покажи схемой метаМодель, т.е. все объекты Метамодели, связанные предикатами

Онтология VAD (Value-Added Chain Diagram) в нотации ARIS формализует **верхнеуровневые цепочки процессов**, в отличие от IDEF0, который детализирует отдельную функцию. Ключевые сущности VAD: `Process` (процесс), `VADProcessDia` (диаграмма процесса), `ExecutorGroup` / `Executor` (исполнители) и `ProcessTree` (дерево процессов). Ниже — онтология в стиле предыдущего ответа, таблица предикатов и схема метамодели.

---

## 1. Онтология VAD: классы и структура

| Класс | Описание | Подтипы / особенности |
|---|---|---|
| `Process` | Ключевая сущность — бизнес-процесс верхнего уровня | `Basic` (без дочерней диаграммы), `Detailed` (с дочерней диаграммой через `hasTrig`) |
| `VADProcessDia` | Диаграмма процесса (именованный граф TriG) | Может содержать процессы, исполнителей, заголовок |
| `ProcessTree` | Дерево процессов (единственный экземпляр `ptree`) | Технический контейнер иерархии |
| `ExecutorGroup` | Группа исполнителей процесса | Технический класс для группировки |
| `Executor` | Отдельный исполнитель (роль, должность, подразделение) | |
| `ProcessCategory` | Категория процесса (по ARIS) | `ManagementProcess` (управляющий), `SupportProcess` (поддерживающий), `CoreProcess` (основной) |

**Ключевое отличие от IDEF0:** в VAD нет стрелок ICOM (Input/Control/Output/Mechanism). Вместо этого — **цепочка процессов** (`hasNext`), **группы исполнителей** (`hasExecutor`) и **иерархия декомпозиции** (`hasTrig`, `hasParent`). VAD — это «упрощённый вариант — без указания систем и исполнителей процесса, входов и выходов, но с различными типами процессов».

---

## 2. Статьи и источники с онтологией VAD

| Источник | Что содержит | Ссылка |
|---|---|---|
| **Semantic BPM. Онтологическое моделирование верхнеуровневых процессов. VAD** (Habr, 2024) | Описание формализации VAD в RDF/OWL, базовые элементы онтологии: `Process`, `hasParent`, `isExt`, `hasNext`, `ProcessDia` | habr.com/ru/articles/828266 |
| **Basic VAD Ontology** (GitHub: `bpmbpm/rdf-grapher`) | Готовая OWL/Turtle-онтология: классы `Process`, `VADProcessDia`, `ProcessTree`, `ExecutorGroup`, `Executor`; свойства `hasTrig`, `hasNext`, `hasExecutor`, `processSubtype`, `hasParent`, `includes` | github.com/bpmbpm/rdf-grapher |
| **ARIS Alignment Proposals** (GitHub: `bpmbpm/rdf-grapher`) | Предложения по типизации процессов VAD в соответствии с ARIS: `ManagementProcess`, `SupportProcess`, `CoreProcess`; предикаты `hasProcessCategory`, `hasParentProcess`, `processNumber` | github.com/bpmbpm/rdf-grapher |
| **Навигатор онтологии `vad-basic-ontology_tech_Appendix.ttl`** | Технологическое приложение: предикаты `isSubprocessTrig`, `hasExecutor`, `processSubtype`, `hasNext` | raw.githubusercontent.com |

---

## 3. Таблица предикатов онтологии VAD

Формат: **субъект – предикат – обратный предикат – объект – смысл – тип объекта**.

| Субъект | Предикат | Обратный предикат | Объект | Смысл | Тип объекта |
|---|---|---|---|---|---|
| `Process` | `hasNext` | `hasPrevious` | `Process` | Процесс имеет следующий процесс в цепочке добавленной стоимости | Object |
| `Process` | `hasPrevious` | `hasNext` | `Process` | Обратное: процесс следует за указанным | Object |
| `Process` | `hasExecutor` | `isExecutorGroupOf` | `ExecutorGroup` | Процесс выполняется данной группой исполнителей | Object |
| `Process` | `hasTrig` | `isTriggeredBy` | `VADProcessDia` | Процесс детализируется дочерней VAD-диаграммой (признак `Detailed`) | Object |
| `Process` | `hasParent` | `hasChild` | `Process` | Родительский процесс в иерархии (границы процесса) | Object |
| `Process` | `hasChild` | `hasParent` | `Process` | Дочерний процесс (составная часть) | Object |
| `Process` | `hasProcessCategory` | `isCategoryOf` | `ProcessCategory` | Категория процесса по ARIS (управляющий, поддерживающий, основной) | Object |
| `Process` | `hasParentProcess` | `hasChildProcess` | `Process` | Родительский процесс в дереве функций (`ptree`) | Object |
| `Process` | `processSubtype` | — | `xsd:string` | Подтип процесса (`Basic`, `Detailed`, внешний/заимствованный) | Datatype |
| `Process` | `processNumber` | — | `xsd:string` | Иерархический номер процесса (например, `1.2.3`) | Datatype |
| `ExecutorGroup` | `includes` | `isIncludedIn` | `Executor` | Группа включает данного исполнителя | Object |
| `Executor` | `isIncludedIn` | `includes` | `ExecutorGroup` | Исполнитель входит в группу | Object |
| `ProcessTree` | `hasProcess` | `isInProcessTree` | `Process` | Дерево процессов содержит данный процесс | Object |
| `VADProcessDia` | `hasProcess` | `isOnDiagram` | `Process` | Диаграмма отображает данный процесс | Object |
| `Process` | `isSubprocessTrig` | — | `xsd:boolean` | Признак: процесс является подпроцессом (триггером) | Datatype |
| `Process` | `rdfs:label` | — | `xsd:string` | Название процесса | Datatype |
| `Process` | `dcterms:description` | — | `xsd:string` | Описание процесса | Datatype |

**Пояснения к таблице:**

- `hasNext` / `hasPrevious` — основная связь VAD, задающая **цепочку добавленной стоимости**. В отличие от IDEF0, где связи идут через ICOM-стрелки, здесь процессы соединяются напрямую отношением «предшествования».
- `hasTrig` — ключевой предикат **декомпозиции**: если процесс имеет дочернюю VAD-диаграмму, он получает подтип `Detailed`; если нет — `Basic`.
- `hasParent` / `hasChild` — задают **границы процесса**: какие процессы входят в его состав, а какие являются внешними (заимствованными). В статье на Habr это описано через `hasParent` и `isExt`.
- `hasProcessCategory` — типизация по ARIS: управляющий, поддерживающий, основной процесс.
- `ExecutorGroup` и `Executor` — в VAD исполнители вынесены в отдельную техническую структуру; процесс ссылается на **группу**, а группа — на конкретных исполнителей.

---

## 4. Схема метамодели VAD

```mermaid
classDiagram
    class Process {
        +string label
        +string description
        +string processSubtype
        +string processNumber
        +boolean isSubprocessTrig
    }

    class VADProcessDia
    class ProcessTree
    class ExecutorGroup
    class Executor
    class ProcessCategory

    class Basic
    class Detailed
    class ManagementProcess
    class SupportProcess
    class CoreProcess

    Process --> Process : hasNext / hasPrevious
    Process --> Process : hasParent / hasChild
    Process --> Process : hasParentProcess / hasChildProcess
    Process --> ExecutorGroup : hasExecutor
    ExecutorGroup --> Executor : includes / isIncludedIn
    Process --> VADProcessDia : hasTrig / isTriggeredBy
    Process --> ProcessCategory : hasProcessCategory
    ProcessTree --> Process : hasProcess
    VADProcessDia --> Process : hasProcess

    Process <|-- Basic
    Process <|-- Detailed
    ProcessCategory <|-- ManagementProcess
    ProcessCategory <|-- SupportProcess
    ProcessCategory <|-- CoreProcess
```

**Как читать схему:**

- **`Process`** — центральный класс. От него идут все основные отношения.
- **Цепочка** (`hasNext` / `hasPrevious`) — последовательность процессов, добавляющих стоимость.
- **Иерархия** (`hasParent` / `hasChild`, `hasParentProcess` / `hasChildProcess`) — вложенность процессов и дерево функций.
- **Декомпозиция** (`hasTrig`) — связь процесса с его детальной VAD-диаграммой.
- **Исполнители** (`hasExecutor` → `ExecutorGroup` → `includes` → `Executor`) — отдельная ветвь, не пересекающаяся с цепочкой процессов.
- **Типизация** (`hasProcessCategory`) — категории по ARIS.

---

## 5. Пример Turtle-фрагмента (по мотивам онтологии `bpmbpm/rdf-grapher`)

```turtle
@prefix vad: <http://example.org/vad#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# Процесс с декомпозицией
:p1 a vad:Process ;
    rdfs:label "Обработать заказ" ;
    vad:hasNext :p2 ;
    vad:hasExecutor :eg_p1 ;
    vad:hasTrig :dia_p1 ;
    vad:processSubtype "Detailed" ;
    vad:hasProcessCategory :CoreProcess .

# Следующий процесс в цепочке
:p2 a vad:Process ;
    rdfs:label "Отгрузить заказ" ;
    vad:hasPrevious :p1 ;
    vad:hasExecutor :eg_p2 .

# Группа исполнителей
:eg_p1 a vad:ExecutorGroup ;
    vad:includes :exec_manager, :exec_operator .

:eg_p2 a vad:ExecutorGroup ;
    vad:includes :exec_warehouse .

# Дочерняя диаграмма
:dia_p1 a vad:VADProcessDia ;
    vad:hasProcess :p1_sub1, :p1_sub2 .

# Категория процесса
:CoreProcess a vad:ProcessCategory ;
    rdfs:label "Основной процесс" .
```

Этот фрагмент показывает, как в VAD-онтологии процесс одновременно участвует в **цепочке** (`hasNext`), имеет **исполнителей** (`hasExecutor`), **декомпозицию** (`hasTrig`) и **категорию** (`hasProcessCategory`). В отличие от IDEF0, здесь нет ICOM-стрелок и реификации связей — роли процессов и исполнителей задаются прямыми предикатами.

## 1.1 link
- обзор предикатов в ARIS https://sveden.ncfu.ru/sveden/files/rif/40_Metod_Arhitek_predpriyatiya_38.03.05_2022.pdf#5 стр. 29 Рис. 17. Описание типов связи на VAD диаграмме, см. pic
- rdf-grapher/
  - https://github.com/bpmbpm/rdf-grapher/pull/114#1
  - https://github.com/bpmbpm/rdf-grapher/blob/main/ver9d/ontology/vad-basic-ontology_tech_Appendix_nav_v2.md
