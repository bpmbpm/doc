## 1
https://chat.deepseek.com/a/chat/s/7b1243ad-6817-4eaa-b33e-57a117e911b6  
DS: Составь онтологию IDEF0

Ниже — компактная **OWL-онтология метамодели IDEF0**. Это практическая модель, а не официальный стандарт; она покрывает основные сущности IDEF0: модель, диаграммы, функции/активности, стрелки ICOM, декомпозицию, туннельные и вызовные стрелки.

## 1. Классы

```text
Model
Diagram
  ContextDiagram
  ChildDiagram
Activity            # функция / блок IDEF0
Arrow               # стрелка ICOM
  BoundaryArrow     # граничная стрелка
  TunnelArrow       # туннельная стрелка
  CallArrow         # стрелка вызова
ICOMConnection      # реификация связи Activity–Arrow–Role
ICOMRole
  InputRole
  ControlRole
  OutputRole
  MechanismRole
Node
  Activity
  Boundary
```

## 2. Основные свойства

**Объектные свойства:**

- `hasDiagram`: `Model → Diagram`
- `hasActivity`: `Diagram → Activity`
- `hasArrow`: `Diagram → Arrow`
- `hasDecomposition`: `Activity → Diagram`
- `decomposesActivity`: `Diagram → Activity` — обратное к `hasDecomposition`
- `hasParentActivity` / `hasChildActivity`: `Activity → Activity`
- `hasParentDiagram` / `hasChildDiagram`: `Diagram → Diagram`
- `hasICOMConnection`: `Activity → ICOMConnection`
- `connectionArrow`: `ICOMConnection → Arrow`
- `connectionRole`: `ICOMConnection → ICOMRole`
- `hasInput`, `hasControl`, `hasOutput`, `hasMechanism`: `Activity → Arrow`
- `inputOf`, `controlOf`, `outputOf`, `mechanismOf`: обратные свойства
- `arrowSource`, `arrowTarget`: `Arrow → Node`

**Свойства данных:**

- `activityNodeNumber`, `diagramNodeNumber`
- `arrowLabel`
- `icomCode`
- `purpose`, `viewpoint`, `status`, `author`, `date`

Важно: **ICOM-роль контекстна**. Одна и та же стрелка может быть `Output` для одной активности и `Input` для другой, поэтому связь «активность–стрелка–роль» лучше реифицировать через `ICOMConnection`.

## 3. Ключевые аксиомы

- `Model ⊑ ∃hasDiagram.Diagram`
- `Diagram ⊑ ∃hasActivity.Activity`
- `Activity ⊑ ∃hasICOMConnection.ICOMConnection`
- `ChildDiagram ⊑ ∃decomposesActivity.Activity`
- `ICOMConnection ⊑ ∃connectionArrow.Arrow ⊓ ∃connectionRole.ICOMRole`
- `ContextDiagram ⊑ Diagram`
- `BoundaryArrow, TunnelArrow, CallArrow ⊑ Arrow`

## 4. Turtle-скелет OWL-онтологии

```turtle
@prefix : <http://example.org/idef0#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:IDEF0Ontology a owl:Ontology ;
    rdfs:label "IDEF0 Ontology"@en ;
    rdfs:comment "Практическая OWL-онтология метамодели IDEF0"@ru .

# Классы
:Model a owl:Class .
:Diagram a owl:Class .
:ContextDiagram a owl:Class ; rdfs:subClassOf :Diagram .
:ChildDiagram a owl:Class ; rdfs:subClassOf :Diagram .
:Activity a owl:Class .
:Arrow a owl:Class .
:BoundaryArrow a owl:Class ; rdfs:subClassOf :Arrow .
:TunnelArrow a owl:Class ; rdfs:subClassOf :Arrow .
:CallArrow a owl:Class ; rdfs:subClassOf :Arrow .
:ICOMConnection a owl:Class .
:ICOMRole a owl:Class .
:InputRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:ControlRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:OutputRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:MechanismRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:Node a owl:Class .
:Boundary a owl:Class .
:Activity rdfs:subClassOf :Node .
:Boundary rdfs:subClassOf :Node .

# Объектные свойства
:hasDiagram a owl:ObjectProperty ;
    rdfs:domain :Model ; rdfs:range :Diagram .

:hasActivity a owl:ObjectProperty ;
    rdfs:domain :Diagram ; rdfs:range :Activity .

:hasArrow a owl:ObjectProperty ;
    rdfs:domain :Diagram ; rdfs:range :Arrow .

:hasDecomposition a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Diagram .

:decomposesActivity a owl:ObjectProperty ;
    owl:inverseOf :hasDecomposition .

:hasParentActivity a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Activity .

:hasChildActivity a owl:ObjectProperty ;
    owl:inverseOf :hasParentActivity .

:hasParentDiagram a owl:ObjectProperty ;
    rdfs:domain :Diagram ; rdfs:range :Diagram .

:hasChildDiagram a owl:ObjectProperty ;
    owl:inverseOf :hasParentDiagram .

:hasICOMConnection a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :ICOMConnection .

:connectionArrow a owl:ObjectProperty ;
    rdfs:domain :ICOMConnection ; rdfs:range :Arrow .

:connectionRole a owl:ObjectProperty ;
    rdfs:domain :ICOMConnection ; rdfs:range :ICOMRole .

:hasInput a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :inputOf .
:inputOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:hasControl a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :controlOf .
:controlOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:hasOutput a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :outputOf .
:outputOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:hasMechanism a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :mechanismOf .
:mechanismOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:arrowSource a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Node .

:arrowTarget a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Node .

# Свойства данных
:activityNodeNumber a owl:DatatypeProperty ;
    rdfs:domain :Activity ; rdfs:range xsd:string .

:diagramNodeNumber a owl:DatatypeProperty ;
    rdfs:domain :Diagram ; rdfs:range xsd:string .

:arrowLabel a owl:DatatypeProperty ;
    rdfs:domain :Arrow ; rdfs:range xsd:string .

:icomCode a owl:DatatypeProperty ;
    rdfs:domain :Arrow ; rdfs:range xsd:string .

:purpose a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:viewpoint a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:status a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:author a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:date a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

# Аксиомы
:Model rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasDiagram ;
    owl:someValuesFrom :Diagram
] .

:Diagram rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasActivity ;
    owl:someValuesFrom :Activity
] .

:Activity rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasICOMConnection ;
    owl:someValuesFrom :ICOMConnection
] .

:ChildDiagram rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :decomposesActivity ;
    owl:someValuesFrom :Activity
] .

:ICOMConnection rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :connectionArrow ;
    owl:someValuesFrom :Arrow
] ;
rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :connectionRole ;
    owl:someValuesFrom :ICOMRole
] .
```

Эту онтологию можно расширить SHACL-правилами: например, требовать у `Activity` хотя бы один `OutputRole`, запрещать `InputRole` и `OutputRole` для одной и той же пары «активность–стрелка» без явной реификации и т.п.

## term
IBM Rational System Architect: ICOM (Input, Control, Output, Mechanism — «вход, контроль, выход, механизм») — это стандартный тип стрелок на диаграммах.  
https://public.dhe.ibm.com/software/rationalsdp/documentation/product_doc/System_Architect/ReleaseNotes11311/WhatsNew.pdf

## 1.1

## 1. Общее описание

Предыдущий ответ задаёт **OWL-онтологию метамодели IDEF0**: не конкретный бизнес-процесс, а словарь для описания IDEF0-моделей. Онтология отвечает на вопросы: что такое модель, диаграмма, функциональный блок/активность, стрелка ICOM, роль стрелки, декомпозиция, граничная/туннельная/вызовная стрелка и как эти сущности связаны.

Ключевое решение — **реификация ICOM-связи** через класс `ICOMConnection`. Это нужно потому, что одна и та же стрелка может быть `Output` для одной активности и `Input` для другой; роль стрелки контекстна и зависит от пары «активность–стрелка». Поэтому в онтологии есть не только `Arrow`, но и связь `Activity → ICOMConnection → {Arrow, ICOMRole}`.

Онтология — это **TBox**: классы, свойства, аксиомы. Конкретные IDEF0-диаграммы были бы ABox-индивидами. OWL работает в открытом мире: ограничения `someValuesFrom` означают «существует хотя бы один», а не «ровно один»; для кардинальностей и валидации лучше добавлять SHACL.

## 2. Иллюстрация

```mermaid
classDiagram
    class Model
    class Diagram
    class ContextDiagram
    class ChildDiagram
    class Activity
    class Arrow
    class BoundaryArrow
    class TunnelArrow
    class CallArrow
    class ICOMConnection
    class ICOMRole
    class InputRole
    class ControlRole
    class OutputRole
    class MechanismRole
    class Node
    class Boundary

    Model "1" --> "*" Diagram : hasDiagram
    Diagram "1" --> "*" Activity : hasActivity
    Diagram "1" --> "*" Arrow : hasArrow
    Activity "1" --> "*" ICOMConnection : hasICOMConnection
    ICOMConnection --> Arrow : connectionArrow
    ICOMConnection --> ICOMRole : connectionRole
    Activity --> Diagram : hasDecomposition
    Diagram --> Activity : decomposesActivity
    Activity --> Activity : hasParentActivity / hasChildActivity
    Diagram --> Diagram : hasParentDiagram / hasChildDiagram
    Arrow --> Node : arrowSource
    Arrow --> Node : arrowTarget

    ContextDiagram --|> Diagram
    ChildDiagram --|> Diagram
    BoundaryArrow --|> Arrow
    TunnelArrow --|> Arrow
    CallArrow --|> Arrow
    InputRole --|> ICOMRole
    ControlRole --|> ICOMRole
    OutputRole --|> ICOMRole
    MechanismRole --|> ICOMRole
    Activity --|> Node
    Boundary --|> Node
```

Мини-иллюстрация ICOM-роли:

```text
Control  ───────► ┌──────────────┐ ───────► Output
Input    ───────► │   Activity   │
Mechanism ──────► └──────────────┘
```

## 3. Построчный комментарий к предыдущему ответу

Пустые строки, закрывающие скобки Turtle и чисто декоративные разделители отдельно не комментирую; все смысловые строки покрыты ниже.

### 3.1. Вводные строки

| Строка предыдущего ответа | Пояснение |
|---|---|
| «Ниже — компактная OWL-онтология метамодели IDEF0» | Задаётся жанр: не стандарт, а компактная OWL-модель метамодели. |
| «Это практическая модель, а не официальный стандарт» | Снимается претензия на нормативность; это инженерная онтология. |
| «она покрывает основные сущности IDEF0…» | Перечисляется охват: модель, диаграммы, активности, стрелки ICOM, декомпозиция, туннельные и вызовные стрелки. |

### 3.2. Классы

| Строка | Пояснение |
|---|---|
| `Model` | Корневой контейнер IDEF0-модели; содержит диаграммы. |
| `Diagram` | Страница/диаграмма IDEF0; содержит активности и стрелки. |
| `ContextDiagram` | Контекстная диаграмма, обычно A-0; подкласс `Diagram`. |
| `ChildDiagram` | Дочерняя диаграмма декомпозиции; подкласс `Diagram`. |
| `Activity` | Функциональный блок/активность IDEF0; основной узел диаграммы. |
| `Arrow` | Стрелка ICOM; общий класс для всех стрелок. |
| `BoundaryArrow` | Граничная стрелка, выходящая за границу диаграммы. |
| `TunnelArrow` | Туннельная стрелка, скрывающая/продолжающая связь за пределами диаграммы. |
| `CallArrow` | Стрелка вызова другой модели/диаграммы. |
| `ICOMConnection` | Реифицированная связь «активность–стрелка–роль»; ключевой элемент контекстной роли. |
| `ICOMRole` | Общий класс ролей ICOM. |
| `InputRole` | Роль «вход». |
| `ControlRole` | Роль «управление». |
| `OutputRole` | Роль «выход». |
| `MechanismRole` | Роль «механизм». |
| `Node` | Абстрактный узел-конец стрелки; нужен для `arrowSource`/`arrowTarget`. |
| `Activity` | Повторно объявляется как подкласс `Node`: активность может быть концом стрелки. |
| `Boundary` | Граница диаграммы как возможный конец стрелки; подкласс `Node`. |

### 3.3. Основные свойства

| Строка | Пояснение |
|---|---|
| `hasDiagram: Model → Diagram` | Модель содержит диаграммы. |
| `hasActivity: Diagram → Activity` | Диаграмма содержит активности. |
| `hasArrow: Diagram → Arrow` | Диаграмма содержит стрелки. |
| `hasDecomposition: Activity → Diagram` | Активность декомпозируется в дочернюю диаграмму. |
| `decomposesActivity: Diagram → Activity` | Обратное свойство: диаграмма декомпозирует активность. |
| `hasParentActivity / hasChildActivity` | Иерархия активностей по декомпозиции. |
| `hasParentDiagram / hasChildDiagram` | Иерархия диаграмм. |
| `hasICOMConnection: Activity → ICOMConnection` | Активность имеет ICOM-связи. |
| `connectionArrow: ICOMConnection → Arrow` | ICOM-связь ссылается на стрелку. |
| `connectionRole: ICOMConnection → ICOMRole` | ICOM-связь задаёт роль стрелки для данной активности. |
| `hasInput, hasControl, hasOutput, hasMechanism: Activity → Arrow` | Удобные сокращённые свойства для прямого доступа к стрелкам по ролям. |
| `inputOf, controlOf, outputOf, mechanismOf: Arrow → Activity` | Обратные свойства для навигации от стрелки к активности. |
| `arrowSource, arrowTarget: Arrow → Node` | Начало и конец стрелки; концами могут быть активности или границы. |
| `activityNodeNumber`, `diagramNodeNumber` | Номера узлов/диаграмм, например A1, A2, N1. |
| `arrowLabel` | Текстовая метка стрелки. |
| `icomCode` | Код ICOM, если он используется. |
| `purpose`, `viewpoint`, `status`, `author`, `date` | Метаданные модели: цель, точка зрения, статус, автор, дата. |
| «Важно: ICOM-роль контекстна…» | Обоснование реификации: роль нельзя повесить на `Arrow` глобально, она принадлежит паре «активность–стрелка». |
| «…лучше реифицировать через `ICOMConnection`» | Архитектурный вывод: связь становится объектом первого класса. |

### 3.4. Аксиомы

| Строка | Пояснение |
|---|---|
| `Model ⊑ ∃hasDiagram.Diagram` | У каждой модели есть хотя бы одна диаграмма. |
| `Diagram ⊑ ∃hasActivity.Activity` | У каждой диаграммы есть хотя бы одна активность. |
| `Activity ⊑ ∃hasICOMConnection.ICOMConnection` | У каждой активности есть хотя бы одна ICOM-связь. |
| `ChildDiagram ⊑ ∃decomposesActivity.Activity` | Дочерняя диаграмма декомпозирует хотя бы одну активность. |
| `ICOMConnection ⊑ ∃connectionArrow.Arrow ⊓ ∃connectionRole.ICOMRole` | ICOM-связь обязательно имеет стрелку и роль. |
| `ContextDiagram ⊑ Diagram` | Контекстная диаграмма — вид диаграммы. |
| `BoundaryArrow, TunnelArrow, CallArrow ⊑ Arrow` | Все специальные стрелки — виды стрелок. |

### 3.5. Turtle-скелет

| Строка Turtle | Пояснение |
|---|---|
| `@prefix : <http://example.org/idef0#> .` | Задаёт базовый namespace онтологии. |
| `@prefix owl: ...` | Подключает словарь OWL. |
| `@prefix rdfs: ...` | Подключает RDFS для `label`, `comment`, `subClassOf`. |
| `@prefix xsd: ...` | Подключает XSD-типы для данных. |
| `:IDEF0Ontology a owl:Ontology ;` | Объявляет ресурс онтологией. |
| `rdfs:label "IDEF0 Ontology"@en ;` | Человекочитаемое имя. |
| `rdfs:comment "Практическая OWL-онтология метамодели IDEF0"@ru .` | Описание назначения. |
| `:Model a owl:Class .` | `Model` — класс. |
| `:Diagram a owl:Class .` | `Diagram` — класс. |
| `:ContextDiagram a owl:Class ; rdfs:subClassOf :Diagram .` | Контекстная диаграмма — подкласс диаграммы. |
| `:ChildDiagram a owl:Class ; rdfs:subClassOf :Diagram .` | Дочерняя диаграмма — подкласс диаграммы. |
| `:Activity a owl:Class .` | `Activity` — класс. |
| `:Arrow a owl:Class .` | `Arrow` — класс. |
| `:BoundaryArrow a owl:Class ; rdfs:subClassOf :Arrow .` | Граничная стрелка — подкласс стрелки. |
| `:TunnelArrow a owl:Class ; rdfs:subClassOf :Arrow .` | Туннельная стрелка — подкласс стрелки. |
| `:CallArrow a owl:Class ; rdfs:subClassOf :Arrow .` | Вызовная стрелка — подкласс стрелки. |
| `:ICOMConnection a owl:Class .` | Класс реифицированной ICOM-связи. |
| `:ICOMRole a owl:Class .` | Класс ролей ICOM. |
| `:InputRole a owl:Class ; rdfs:subClassOf :ICOMRole .` | Вход — роль ICOM. |
| `:ControlRole a owl:Class ; rdfs:subClassOf :ICOMRole .` | Управление — роль ICOM. |
| `:OutputRole a owl:Class ; rdfs:subClassOf :ICOMRole .` | Выход — роль ICOM. |
| `:MechanismRole a owl:Class ; rdfs:subClassOf :ICOMRole .` | Механизм — роль ICOM. |
| `:Node a owl:Class .` | Абстрактный конец стрелки. |
| `:Boundary a owl:Class .` | Граница диаграммы. |
| `:Activity rdfs:subClassOf :Node .` | Активность может быть концом стрелки. |
| `:Boundary rdfs:subClassOf :Node .` | Граница может быть концом стрелки. |
| `:hasDiagram a owl:ObjectProperty ;` | Объявляет объектное свойство. |
| `rdfs:domain :Model ; rdfs:range :Diagram .` | Домен — модель, диапазон — диаграмма. |
| `:hasActivity a owl:ObjectProperty ;` | Объектное свойство «диаграмма содержит активность». |
| `rdfs:domain :Diagram ; rdfs:range :Activity .` | Домен/диапазон. |
| `:hasArrow a owl:ObjectProperty ;` | Объектное свойство «диаграмма содержит стрелку». |
| `rdfs:domain :Diagram ; rdfs:range :Arrow .` | Домен/диапазон. |
| `:hasDecomposition a owl:ObjectProperty ;` | Свойство декомпозиции активности в диаграмму. |
| `rdfs:domain :Activity ; rdfs:range :Diagram .` | Домен/диапазон. |
| `:decomposesActivity a owl:ObjectProperty ;` | Обратное свойство к `hasDecomposition`. |
| `owl:inverseOf :hasDecomposition .` | Явно задаёт обратность. |
| `:hasParentActivity a owl:ObjectProperty ;` | Родительская активность. |
| `rdfs:domain :Activity ; rdfs:range :Activity .` | Домен/диапазон. |
| `:hasChildActivity a owl:ObjectProperty ;` | Дочерняя активность. |
| `owl:inverseOf :hasParentActivity .` | Обратное к родительской. |
| `:hasParentDiagram a owl:ObjectProperty ;` | Родительская диаграмма. |
| `rdfs:domain :Diagram ; rdfs:range :Diagram .` | Домен/диапазон. |
| `:hasChildDiagram a owl:ObjectProperty ;` | Дочерняя диаграмма. |
| `owl:inverseOf :hasParentDiagram .` | Обратное к родительской диаграмме. |
| `:hasICOMConnection a owl:ObjectProperty ;` | Активность имеет ICOM-связи. |
| `rdfs:domain :Activity ; rdfs:range :ICOMConnection .` | Домен/диапазон. |
| `:connectionArrow a owl:ObjectProperty ;` | ICOM-связь ссылается на стрелку. |
| `rdfs:domain :ICOMConnection ; rdfs:range :Arrow .` | Домен/диапазон. |
| `:connectionRole a owl:ObjectProperty ;` | ICOM-связь задаёт роль. |
| `rdfs:domain :ICOMConnection ; rdfs:range :ICOMRole .` | Домен/диапазон. |
| `:hasInput a owl:ObjectProperty ;` | Сокращённое свойство «активность имеет вход». |
| `rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :inputOf .` | Домен/диапазон и обратное свойство. |
| `:inputOf a owl:ObjectProperty ;` | Обратное: стрелка является входом активности. |
| `rdfs:domain :Arrow ; rdfs:range :Activity .` | Домен/диапазон. |
| `:hasControl ...` | Аналогично для управления. |
| `:controlOf ...` | Обратное для управления. |
| `:hasOutput ...` | Аналогично для выхода. |
| `:outputOf ...` | Обратное для выхода. |
| `:hasMechanism ...` | Аналогично для механизма. |
| `:mechanismOf ...` | Обратное для механизма. |
| `:arrowSource a owl:ObjectProperty ;` | Начало стрелки. |
| `rdfs:domain :Arrow ; rdfs:range :Node .` | Домен/диапазон. |
| `:arrowTarget a owl:ObjectProperty ;` | Конец стрелки. |
| `rdfs:domain :Arrow ; rdfs:range :Node .` | Домен/диапазон. |
| `:activityNodeNumber ... xsd:string .` | Номер узла активности как строка. |
| `:diagramNodeNumber ... xsd:string .` | Номер диаграммы как строка. |
| `:arrowLabel ... xsd:string .` | Метка стрелки. |
| `:icomCode ... xsd:string .` | ICOM-код. |
| `:purpose ... xsd:string .` | Цель модели. |
| `:viewpoint ... xsd:string .` | Точка зрения. |
| `:status ... xsd:string .` | Статус. |
| `:author ... xsd:string .` | Автор. |
| `:date ... xsd:string .` | Дата. |
| `:Model rdfs:subClassOf [ a owl:Restriction ;` | Начало ограничения для `Model`. |
| `owl:onProperty :hasDiagram ;` | Ограничение на свойство `hasDiagram`. |
| `owl:someValuesFrom :Diagram` | Существует хотя бы одна диаграмма. |
| `] .` | Закрытие ограничения. |
| `:Diagram rdfs:subClassOf [ ... hasActivity ... Activity ] .` | У диаграммы есть хотя бы одна активность. |
| `:Activity rdfs:subClassOf [ ... hasICOMConnection ... ICOMConnection ] .` | У активности есть хотя бы одна ICOM-связь. |
| `:ChildDiagram rdfs:subClassOf [ ... decomposesActivity ... Activity ] .` | Дочерняя диаграмма декомпозирует активность. |
| `:ICOMConnection rdfs:subClassOf [ ... connectionArrow ... Arrow ] ;` | У ICOM-связи есть стрелка. |
| `rdfs:subClassOf [ ... connectionRole ... ICOMRole ] .` | У ICOM-связи есть роль. |

## 4. В каких ещё нотациях можно формализовать онтологию

| Нотация | Что формализует | Формальная семантика | Подходит для IDEF0-онтологии | Сильные стороны | Ограничения |
|---|---|---|---|---|---|
| **OWL 2 / Turtle** | Классы, свойства, аксиомы, ограничения | DL-семантика, open-world | Да, основная | Ридеры, reasoner’ы, SPARQL, стандарт W3C | Многословно; кардинальности и closed-world требуют SHACL |
| **OWL 2 / RDF/XML** | То же, что OWL | DL-семантика | Да | Машинная сериализация, инструменты | Менее читаемо, чем Turtle |
| **Manchester OWL Syntax** | OWL-онтология в компактной форме | DL-семантика | Да, для авторства | Читаемо для логиков и инженеров | Не является форматом обмена по умолчанию |
| **Description Logic (SROIQ)** | Логическая теория классов и ролей | Формальная DL | Да, для верификации | Строгая семантика, доказательства | Не формат реализации; сложно для бизнеса |
| **RDFS** | Таксономия классов и свойств | RDFS-семантика | Частично | Просто, легко усваивается | Нет полноценных ограничений и reasoner-выразительности |
| **SHACL** | Валидационные ограничения над RDF | SHACL validation | Дополняет OWL | Кардинальности, обязательные поля, closed-world проверки | Не онтология и не классификатор; не заменяет OWL |
| **UML class diagram** | Классы, ассоциации, агрегации | Неформальная/OCL | Да, как концептуальная диаграмма | Понятна разработчикам и аналитикам | Нет стандартной OWL-семантики; нужна трансляция |
| **ER-диаграмма** | Сущности, атрибуты, связи | Реляционная/ER-семантика | Частично | Привычна для БД | Плохо выражает роли, реификацию и DL-аксиомы |
| **ORM / Object-Role Modeling** | Факты, роли, ограничения | Формальная ORM | Да, для концептуального моделирования | Очень точная ролевая семантика | Менее распространена; нужна трансляция |
| **JSON Schema** | Структура JSON-данных | Валидация JSON | Нет для онтологии; да для обмена | Удобно для API и валидации экземпляров | Нет классов, наследования и логического вывода |
| **XSD** | XML-схема | Валидация XML | Нет для онтологии | Стандарт XML-обмена | Не выражает OWL-аксиомы и роли |
| **Property Graph / LPG** | Узлы, рёбра, свойства | Нет единой формальной DL-семантики | Частично | Удобно для запросов и графовых БД | Слабая логика; ограничения задаются вручную |

## 5. Вывод

Предыдущий ответ — это **TBox-онтология IDEF0-метамодели** с реификацией ICOM-связей. Для практической работы её стоит дополнить SHACL-правилами: например, требовать у `Activity` хотя бы один `OutputRole`, запрещать одновременно `InputRole` и `OutputRole` для одной пары «активность–стрелка» без явной реификации, проверять уникальность `activityNodeNumber` в пределах диаграммы и т.п.

## 2
## 1. Что такое реификация ICOM-связей — простыми словами

**Реификация** (от лат. *res* — вещь, *facere* — делать) — это превращение **связи** (которая в RDF/OWL обычно является просто ребром между двумя объектами) в **полноценный объект/класс**, к которому можно привязать собственные свойства.

### Проблема без реификации

В IDEF0 стрелка — не «собственность» одной функции. Одна и та же стрелка «Заказ клиента» может быть:

- **Output** функции `A1 «Принять заказ»`;
- **Input** функции `A2 «Оформить заказ»`;
- **Control** функции `A3 «Проверить заказ»`.

Если пытаться выразить это прямыми свойствами `hasOutput(A1, Order)`, `hasInput(A2, Order)`, `hasControl(A3, Order)`, то роль стрелки «размазывается» по разным свойствам. При этом:

- нельзя повесить на связь «эта стрелка на этой диаграмме туннельная / граничная»;
- нельзя задать ICOM-код, специфичный для пары «активность–стрелка»;
- нельзя одним свойством спросить «в каких ролях стрелка `Order` участвует?»;
- если у одной стрелки на разных диаграммах разные роли, приходится дублировать индивид стрелки, ломая его идентичность.

### Решение: сделать связь объектом

Вводим класс `ICOMConnection`. Его индивид = **факт «стрелка X играет роль R у активности Y»**. Стрелка `Order` остаётся **одним** индивидом, а связей с ней может быть много:

```text
Order (Arrow) ◄──conn1── A1 (Activity)   [conn1.role = OutputRole]
Order (Arrow) ◄──conn2── A2 (Activity)   [conn2.role = InputRole]
Order (Arrow) ◄──conn3── A3 (Activity)   [conn3.role = ControlRole]
```

Теперь у `conn1`, `conn2`, `conn3` могут быть свои свойства: `icomCode`, `arrowLabel` (метка именно в этой роли), признак туннельности и т.п. И один запрос `?conn connectionRole OutputRole; connectionArrow Order` находит все места, где `Order` — выход.

**Короткая формула:** реификация ICOM-связи = «роль стрелки принадлежит не стрелке и не активности, а паре (активность, стрелка) — поэтому пара становится объектом `ICOMConnection`».

### Иллюстрация реификации

```mermaid
graph LR
    A1[Activity A1] -->|hasICOMConnection| C1[ICOMConnection conn1]
    A2[Activity A2] -->|hasICOMConnection| C2[ICOMConnection conn2]
    A3[Activity A3] -->|hasICOMConnection| C3[ICOMConnection conn3]

    C1 -->|connectionArrow| O((Arrow Order))
    C1 -->|connectionRole| R1[OutputRole]

    C2 -->|connectionArrow| O
    C2 -->|connectionRole| R2[InputRole]

    C3 -->|connectionArrow| O
    C3 -->|connectionRole| R3[ControlRole]
```

Стрелка `Order` — **один** индивид. Роли — **три** разных `ICOMConnection`, каждая со своей ролью и своими метаданными.

---

## 2. Основной элемент IDEF0 — функция (Activity / блок)

### Схема функционального блока IDEF0

```text
                      Control (C)
                          │
                          ▼
      Input (I) ────► ┌───────────┐ ────► Output (O)
                      │           │
                      │    A1     │
                      │ Функция   │
                      │ (Activity)│
                      └───────────┘
                          ▲
                          │
                     Mechanism (M)
```

Правила IDEF0, которые видны на схеме:

- стрелки входят/выходят **по сторонам** блока: I — слева, C — сверху, O — справа, M — снизу;
- у блока есть **номер узла** (`A1`, `A2`, …) и **имя функции**;
- блок может **декомпозироваться** в дочернюю диаграмму;
- стрелки могут быть **граничными**, **туннельными**, **вызовными**.

### Предикаты, относящиеся к Activity

| Предикат | Направление | Смысл | Тип |
|---|---|---|---|
| `hasICOMConnection` | Activity → ICOMConnection | У активности есть ICOM-связи | Object |
| `hasInput` | Activity → Arrow | Сокращённо: активность имеет вход | Object |
| `inputOf` | Arrow → Activity | Обратное: стрелка — вход активности | Object |
| `hasControl` | Activity → Arrow | Активность имеет управление | Object |
| `controlOf` | Arrow → Activity | Обратное | Object |
| `hasOutput` | Activity → Arrow | Активность имеет выход | Object |
| `outputOf` | Arrow → Activity | Обратное | Object |
| `hasMechanism` | Activity → Arrow | Активность имеет механизм | Object |
| `mechanismOf` | Arrow → Activity | Обратное | Object |
| `hasDecomposition` | Activity → Diagram | Активность декомпозируется в диаграмму | Object |
| `decomposesActivity` | Diagram → Activity | Обратное | Object |
| `hasParentActivity` | Activity → Activity | Родительская активность | Object |
| `hasChildActivity` | Activity → Activity | Дочерняя активность | Object |
| `activityNodeNumber` | Activity → xsd:string | Номер узла (`A1`, `A2`, …) | Datatype |

Плюс свойства, унаследованные от `Node` (потому что `Activity ⊑ Node`):

| Предикат | Направление | Смысл | Тип |
|---|---|---|---|
| `arrowSource` | Arrow → Node | Активность может быть началом стрелки | Object |
| `arrowTarget` | Arrow → Node | Активность может быть концом стрелки | Object |

И входящие свойства от диаграммы/модели:

| Предикат | Направление | Смысл | Тип |
|---|---|---|---|
| `hasActivity` | Diagram → Activity | Диаграмма содержит активность | Object |
| `hasDiagram` | Model → Diagram | (косвенно) модель содержит диаграмму с активностью | Object |

### Таблица «сторона блока → роль → предикат»

| Сторона блока | Роль ICOM | Прямой предикат | Обратный предикат | Класс роли |
|---|---|---|---|---|
| Слева | Input | `hasInput` | `inputOf` | `InputRole` |
| Сверху | Control | `hasControl` | `controlOf` | `ControlRole` |
| Справа | Output | `hasOutput` | `outputOf` | `OutputRole` |
| Снизу | Mechanism | `hasMechanism` | `mechanismOf` | `MechanismRole` |

### Пример индивида Activity в Turtle

```turtle
:A1 a :Activity ;
    :activityNodeNumber "A1" ;
    :hasDecomposition :D_A1 ;
    :hasICOMConnection :conn_order_out, :conn_client_in, :conn_rule_ctrl, :conn_operator_mech .

:conn_order_out a :ICOMConnection ;
    :connectionArrow :arrow_order ;
    :connectionRole :OutputRole ;
    :icomCode "O1" .

:conn_client_in a :ICOMConnection ;
    :connectionArrow :arrow_client ;
    :connectionRole :InputRole ;
    :icomCode "I1" .

:conn_rule_ctrl a :ICOMConnection ;
    :connectionArrow :arrow_rule ;
    :connectionRole :ControlRole ;
    :icomCode "C1" .

:conn_operator_mech a :ICOMConnection ;
    :connectionArrow :arrow_operator ;
    :connectionRole :MechanismRole ;
    :icomCode "M1" .
```

Здесь у `A1` четыре ICOM-связи; каждая — отдельный индивид `ICOMConnection` со своей стрелкой, ролью и ICOM-кодом. Это и есть практическое применение реификации: роль и метаданные стрелки хранятся на связи, а не на стрелке или активности.

## 3

## 1. Activity — это и есть функция / функциональный блок

Да, в IDEF0 **Activity (Activity Box)** — это и есть **функциональный блок**, то есть конкретная функция в рамках рассматриваемой системы. В разных источниках используются разные названия для одной и той же сущности:

- **Activity Box** — «функциональный блок»; графически изображается прямоугольником и «олицетворяет собой некоторую конкретную функцию в рамках рассматриваемой системы».
- **Activity** — «модифицирующая функция, моделируемая в IDEF0».
- В русскоязычной литературе часто пишут просто «функциональный блок (Activity Box)» или «работа (Activity)».

То есть **Activity = функция = функциональный блок** — это синонимы в контексте IDEF0. В OWL-онтологии из предыдущих ответов класс `Activity` как раз и представляет эту сущность.

---

## 2. Статьи, описывающие онтологию IDEF0

| Статья | Что именно описывает | Ссылка |
|---|---|---|
| 1 **Cisternino et al. (2008). Ontology-Based Knowledge Management Systems for the New Product Development Acceleration** | Методология IDEF0 используется как техника моделирования, онтология кодифицируется на OWL; описана архитектура KMS на основе этой онтологии. | IEEE Xplore / Infona |
| 2 **Jung et al. (2015). Using formal methods to scope performance challenges for Smart Manufacturing Systems** | Для IDEF0 разрабатывается онтология, облегчающая отображение между различными точками зрения моделей (SCOR и SIMA); OWL используется как язык представления знаний. | NIST |
| 3 **Ma et al. (2006). Research on OWL-based process model transformation for interoperability** | Строятся метамодельные онтологии нескольких языков моделирования на OWL; среди трансформируемых языков — IDEF3, UML activity diagrams и графический метод на основе IDEF0 и swimlane. | IEEE Xplore |
| 4 **Using Ontologies for Comparing Modeling Techniques: Experience Report (2019)** | Строится упрощённая онтология для IDEF0 с использованием UML class diagrams, затем устанавливается отображение между концептами двух онтологий; анализируется, насколько модель, построенная в одной технике, может быть представлена в другой. | ACM DL |
| 5 **Semantic Model-Driven PLM Data Interoperability (2019)** | Функциональная модель IDEF0 определяет Inputs, Outputs, Controls и Mechanisms (ICOM); каждый ICOM характеризует OWL-класс, наследующий имя ICOM в качестве метки. | Springer |
| 6 **An Ontology Applied to the Management of the Construction Process Representing an IDEF0 Metamodel (2007)** | Протокол, интегрирующий формализм SADT/IDEF0 в онтологическую модель Design Structure Matrix; результаты реализованы и протестированы в прототипной системе. | Semantic Scholar |

1. недоступна https://xplorestaging.ieee.org/document/4725870#1
2. https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=918901#1
3. недоступна https://ieeexplore.ieee.org/document/4752250/similar#similar#1
4. недоступна https://dl.acm.org/doi/10.1007/978-3-030-34146-6_16#1
5. DILECO https://rd.springer.com/chapter/10.1007/978-3-030-30000-5_38#1 ; ris: https://rd.springer.com/chapter/10.1007/978-3-030-30000-5_38/figures/2 ; https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/IDEF0/DILECO.md
6. https://www.semanticscholar.org/paper/AN-ONTOLOGY-APPLIED-TO-THE-MANAGEMENT-OF-THE-AN-0-A-Masera/82b1a17523d34a8938889a549baa514a6cb912b8#1

Дополнительно можно упомянуть **«Гибридная адаптивная технология проектирования бизнес-процессов»** (2007), где онтология объединяет функциональный подход (диаграммы IDEF0) и объектно-ориентированный (диаграммы классов UML) с использованием OWL.

---

## 3. Input vs Mechanism vs Control
Как отличить вход (Input) от ресурса (Mechanism) и управления (Control)

### 3.1. Базовые определения IDEF0

Согласно стандартным определениям:

- **Input** — «нечто, что модифицируется активностью»; материал или информация, которые используются или преобразуются работой для получения результата.
- **Mechanism** — «средства и инструменты, используемые для выполнения активности»; ресурсы, которые выполняют работу, но **не изменяют в процессе её выполнения своё состояние**.
- **Control** — «условие, необходимое для обеспечения правильного выхода»; управляющее воздействие, которое направляет, облегчает или ограничивает активность, но **не потребляется** ею.

Ключевой критерий различия — **что происходит с объектом в процессе**:

| Критерий | Input | Control | Mechanism |
|---|---|---|---|
| **Изменяется / потребляется?** | Да, преобразуется или расходуется | Нет, не потребляется | Нет, не преобразуется в выход |
| **Роль в процессе** | «Сырьё» для преобразования | Правило, условие, ограничение | Средство выполнения работы |
| **Пример** | Заявление клиента, сырьё, данные | Регламент, паспорт как условие идентификации | Столяр, стамеска, станок, программная система |

### 3.2. Пример 1: столяр и стамеска

В IDEF0 **и столяр, и стамеска относятся к Mechanism** (нижняя сторона блока). Различие между ними — не в типе стрелки, а в **роли ресурса**:

- **Столяр** — это **исполнитель**, человеческий ресурс, который выполняет работу. В IDEF0 он попадает на сторону **Mechanism**, потому что «персонал» — это типичный пример механизма.
- **Стамеска** — это **инструмент исполнителя**, тоже ресурс, который используется для выполнения работы и не изменяет своего состояния в процессе (если не рассматривать износ). Она также относится к **Mechanism**.

То есть на уровне IDEF0-диаграммы **и исполнитель, и инструмент — это Mechanism**. Разница проявляется на уровне **декомпозиции и атрибутов**:

- Для функции «Обработать деталь» **столяр** может быть Mechanism (исполнитель).
- Для подфункции «Срезать слой древесины» **стамеска** может быть Mechanism (инструмент).
- Если нужно явно разделить исполнителя и инструмент, это делается через **классификацию ресурсов** (человек / оборудование / ПО) или через **дополнительные атрибуты** в онтологии, но **тип стрелки ICOM остаётся M** в обоих случаях.

### 3.3. Пример 2: клиент с заявлением и паспортом

Здесь различие между Input и не-Input проявляется ярче:

- **Заявление клиента** — это **Input**, потому что оно **преобразуется** в процессе (регистрируется, обрабатывается, превращается в решение или заказ). Оно «потребляется» работой и меняет своё состояние.
- **Паспорт** — это **не Input**, потому что он **не преобразуется и не потребляется** в процессе. Он используется как **условие идентификации** (Control) или как **средство идентификации** (Mechanism), но не становится частью выхода.

В IDEF0-модели это можно выразить так:

- Для функции «Принять заявление»:
  - **Input**: заявление клиента;
  - **Control**: паспорт как условие идентификации (или регламент проверки);
  - **Mechanism**: сотрудник, принимающий заявление.

Если паспорт рассматривается как **инструмент** идентификации (например, сканер паспорта), он может быть отнесён к **Mechanism**. Но в любом случае он **не является Input**, потому что не преобразуется в результат.

### 3.4. Схема различий

```mermaid
graph LR
    subgraph Input["Input (I) — преобразуется"]
        Z[Заявление клиента]
    end

    subgraph Control["Control (C) — условие / правило"]
        P[Паспорт как условие идентификации]
        R[Регламент]
    end

    subgraph Mechanism["Mechanism (M) — средство выполнения"]
        S[Сотрудник]
        ST[Стамеска]
        STL[Столяр]
    end

    Z -->|вход| F((Функция))
    P -->|управление| F
    R -->|управление| F
    S -->|механизм| F
    ST -->|механизм| F
    STL -->|механизм| F
    F -->|выход| O[Результат]
```

### 3.5. Как это отражается в онтологии (предикаты)

В OWL-онтологии из предыдущих ответов различие задаётся через **роль ICOM** в реифицированной связи `ICOMConnection`:

```turtle
# Заявление — Input
:conn_zayavlenie a :ICOMConnection ;
    :connectionArrow :arrow_zayavlenie ;
    :connectionRole :InputRole .

# Паспорт — Control (условие идентификации)
:conn_pasport a :ICOMConnection ;
    :connectionArrow :arrow_pasport ;
    :connectionRole :ControlRole .

# Столяр — Mechanism (исполнитель)
:conn_stolyar a :ICOMConnection ;
    :connectionArrow :arrow_stolyar ;
    :connectionRole :MechanismRole .

# Стамеска — Mechanism (инструмент)
:conn_stameska a :ICOMConnection ;
    :connectionArrow :arrow_stameska ;
    :connectionRole :MechanismRole .
```

Таким образом, **Input** отличается от **Mechanism** и **Control** не по «материальности» объекта, а по **функции в процессе**: Input преобразуется, Control управляет, Mechanism выполняет работу.

---

## 4. Итоговая таблица различий

| Объект | Роль в IDEF0 | Почему |
|---|---|---|
| Заявление клиента | **Input** | Преобразуется в результате работы, потребляется |
| Паспорт (для идентификации) | **Control** (или Mechanism) | Не преобразуется; задаёт условие или служит средством идентификации |
| Столяр | **Mechanism** | Выполняет работу, человеческий ресурс |
| Стамеска | **Mechanism** | Инструмент, средство выполнения, не преобразуется в выход |
| Регламент | **Control** | Управляющее воздействие, ограничение |

**Главное правило:** если объект **меняет состояние или расходуется** в процессе — это **Input**; если он **задаёт правило или условие** — **Control**; если он **выполняет работу или является инструментом** — **Mechanism**.

