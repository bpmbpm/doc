## 1
Начало см. https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/ver1/ai_resume1.md

Prompt: Изучи новую редакцию, укажи какие вопросы не закрыты. По оставшейся проблеме сделай подробное пояснение, например,  
- "1. Терминология Process vs Function" - у меня указана ссылка на Method_Reference и приведена подтверждающая цитата, если у тебя иное мнение, то также нужна цитата и ссылка.
- "2. Нет разделения has as output и produces" - укажи их трактовки (вкл. обратные предикаты), отличия, приведи примеры. 

Дай предложения по развитию VAD онтологии. 
Укажи варианты, как онтологией учитывать состояния объектов (документ: создан, согласован, утвержден), как это учитывать в TBOX и ABOX (в экземплярах).

---

Проанализировал новую редакцию `readme.md`. Она существенно дополнена: появились разделы о кратности связей (5.2), критериях различия Input и M&I-resource (5.3), механизме заимствования own-vs-adopt (5.4), а также явные ссылки на ARIS Method Reference. Это закрывает большую часть ранее высказанных замечаний.

Ниже — разбор того, что осталось незакрытым, с подробными пояснениями, а также предложения по развитию и варианты учёта состояний объектов.

---

### 1. Терминология Process vs Function: замечание снимается

В README теперь есть явное обоснование выбора термина `Process`:

> «в ARIS: Process = Function ( = операция, действие и т.п.), что есть "правильно"…»

Автор указывает, что в ARIS VAD центральным объектом является `Function (OT_FUNC)`, но сознательно использует `Process` как имя класса, поскольку в BPM-контексте «процесс» и «функция» часто рассматриваются как синонимы. Это не ошибка, а принятое решение, подкреплённое ссылкой на ARIS Method Reference. Замечание снимается.

---

### 2. Нет разделения `has as output` и `produces`: замечание остаётся

В README этот вопрос не упоминается. В ARIS это **две разные связи** между `Function` и `Product/Service`, и их смешение — реальное упрощение, которое стоит либо зафиксировать как ограничение, либо реализовать в онтологии.

**Трактовки и отличия:**

*   **`has as output` (CT_HAS_OUT) / `is output of`** — **общая** связь «функция имеет на выходе объект». В ARIS она может вести не только к `Product/Service`, но и к другим типам объектов, например, к `ERM attribute` (атрибут ERM), `Cluster/Data model`, `Package`, `Technical term`. В контексте симуляции эта связь может использоваться для присвоения значений атрибутам (операторы `:=`, `+`, `-`, `*`).
*   **`produces` (CT_PROCUCES) / `is produced by`** — **специализированная** связь именно для `Product/Service` (и в некоторых контекстах — для `Capacity resource`). В симуляции она используется, например, для увеличения ёмкости ресурса: если функция связана с capacity resource через `produces`, ёмкость увеличивается при выполнении функции.

**Примеры:**

*   `Функция «Обработать заказ»` **`has as output`** `ERM attribute «Статус заказа»` (общая связь, ведёт к атрибуту).
*   `Функция «Обработать заказ»` **`produces`** `Product/Service «Обработанный заказ»` (специализированная связь, ведёт к продукту/услуге).
*   `Функция «Обработать заказ»` **`has as output`** `Product/Service «Обработанный заказ»` (также допустимо, но менее точно).

В VADO v0.1 используется одна связь `имеетВыход` / `являетсяВыходом`, что покрывает оба случая, но теряет различие между «общим выходом» и «производством продукта/услуги». Рекомендуется либо явно оговорить это упрощение в разделе «MetaModel limitations», либо ввести два предиката: `hasOutput` (общий) и `produces` (для `Product/Service`).

---

### 3. Семантика Adopt: замечание снимается

В README появился раздел `5.4 own-vs-adopt`, где чётко объясняется различие:

> «SuperProcess vs externalSuperProcess: кто родитель процесса (он один, super-процесс – как родительский) и в состав каких externalSuperProcess (внешних процессов, adopt) входит конкретный процесс…»

> «SubProcess vs externalSubProcess: какие дочерние подпроцессы (subProcess, их может быть несколько) имеет процесс и какие подпроцессы заимствует (указаны в схеме процесса), т.е. "не родные", чужие \ сторонние \ внешние – externalSubProcess (adopt)»

Это полностью закрывает ранее возникший вопрос о семантике `Adopt` и границах строгой иерархии.

---

### 4. `supports` / `is responsible for` для Tool: замечание остаётся частично

В README раздел `4.2.2` исключает `Organizational unit` из смежных сущностей VAD-вида, но **ничего не говорит о `Tool` (аналоге `Application system type`)**. В ARIS для связи `Function` с `Application system type` существуют две разные семантики:

*   **`supports` / `is supported by`** — «функция поддерживается типом прикладной системы». Описывает, как ИТ-система поддерживает выполнение функции.
*   **`is responsible for` / `is under responsibility of`** — «функция ответственна за тип прикладной системы» (ИТ-ответственность: владение, разработка, сопровождение).

В VADO v0.1 используется только `используетИнструмент` / `являетсяИнструментом`, что сливает обе семантики в одну. Это допустимое упрощение, но его стоит явно зафиксировать в разделе ограничений, либо ввести отдельные предикаты для `supports` и `responsibility`.

---

### 5. Новые замечания

Помимо перечисленного, в README есть несколько мест, которые могут стать источником новых вопросов:

*   **Время и события как «входы» (раздел 5.3.1).** Вводится понятие «факультативных входов»: время и события. Время действительно присутствует в любом процессе, но его формализация как `Input` может конфликтовать с классическим определением IDEF0/ARIS, где `Input` — это преобразуемый объект. Стоит уточнить, является ли время объектом (`ObjectT`) или отдельной сущностью (`TimeT`).
*   **Кардинальности для `previousProcess` / `nextProcess`.** В разделе 5.2 приведён пример только для `superProcess` (кратность 1). Для `previousProcess` и `nextProcess` кардинальность не указана. В VAD цепочка может ветвиться, поэтому вопрос о кратности (1:1, 1:N, M:N) остаётся открытым.
*   **Связь `Process` с `ProcessTree`.** В README упоминается «строгая родословная» и дерево процессов, но не формализовано, как именно `Process` включается в `ProcessTree` (через `hasParent`? через отдельное свойство `isInTree`?).

---

### 6. Предложения по развитию онтологии VAD

1.  **Ввести разделение `hasOutput` и `produces`.** Добавить два предиката: `hasOutput` (общий выход) и `produces` (специализированный для `Product/Service`), с соответствующими обратными.
2.  **Добавить `supports` и `isResponsibleFor` для `Tool` / `Application system type`.** Это позволит различать поддержку выполнения функции и ответственность за систему.
3.  **Формализовать кардинальности для всех предикатов.** Указать в таблице семантических утверждений кратность для `previousProcess`, `nextProcess`, `Input`, `Output`, `Role`, `Tool`, `M&I-resource` и т.д.
4.  **Ввести отдельный класс `TimeT`** для времени, чтобы не смешивать его с `ObjectT`.
5.  **Добавить SHACL-правила** для валидации: например, требовать, чтобы у `Process` был ровно один `superProcess` (если не внешний), и чтобы `previousProcess` / `nextProcess` образовывали связную цепочку без циклов.
6.  **Формализовать связь с `ProcessTree`** через отдельное свойство `isInTree` или через иерархию `hasParent`.
7.  **Добавить аксиомы несовместимости (disjointness)**: `Input` и `Output` не могут быть одним и тем же индивидом в рамках одного процесса (если не введены состояния), `M&I-resource` и `Tool` могут пересекаться, но это стоит оговорить.

---

### 7. Варианты учёта состояний объектов (документ: создан, согласован, утверждён) в TBOX и ABOX

Состояния документа — это классический случай, когда один и тот же объект (`Document`) в разные моменты времени находится в разных состояниях. В OWL это можно формализовать несколькими способами.

#### Вариант 1: Классы состояний + свойство `hasState` (простой, но статичный)

**TBOX:**
```turtle
:DocumentState a owl:Class .
:CreatedState a owl:Class ; rdfs:subClassOf :DocumentState .
:ApprovedState a owl:Class ; rdfs:subClassOf :DocumentState .
:SignedState a owl:Class ; rdfs:subClassOf :DocumentState .

:hasState a owl:ObjectProperty ;
    rdfs:domain :Document ;
    rdfs:range :DocumentState .
```

**ABOX:**
```turtle
:doc_001 a :Document ;
    :hasState :state_approved .

:state_approved a :ApprovedState .
```

**Плюсы:** просто, легко запрашивать.
**Минусы:** не учитывает время и переходы; нельзя одновременно иметь несколько состояний (если не использовать OWL-ограничения).

#### Вариант 2: Реификация состояния как «ситуации» (situation) с временным интервалом

**TBOX:**
```turtle
:DocumentSituation a owl:Class ;
    rdfs:subClassOf :Situation .

:hasSituation a owl:ObjectProperty ;
    rdfs:domain :Document ;
    rdfs:range :DocumentSituation .

:situationState a owl:ObjectProperty ;
    rdfs:domain :DocumentSituation ;
    rdfs:range :DocumentState .

:hasTimeInterval a owl:ObjectProperty ;
    rdfs:domain :DocumentSituation ;
    rdfs:range :TimeInterval .
```

**ABOX:**
```turtle
:doc_001 a :Document ;
    :hasSituation :sit_001, :sit_002 .

:sit_001 a :DocumentSituation ;
    :situationState :CreatedState ;
    :hasTimeInterval :interval_2024_01_01 .

:sit_002 a :DocumentSituation ;
    :situationState :ApprovedState ;
    :hasTimeInterval :interval_2024_01_10 .
```

**Плюсы:** учитывает время, позволяет хранить историю состояний.
**Минусы:** более сложная модель; требуется онтология времени (например, OWL-Time).

#### Вариант 3: События как переходы между состояниями (event-based)

**TBOX:**
```turtle
:DocumentEvent a owl:Class .
:DocumentCreated a owl:Class ; rdfs:subClassOf :DocumentEvent .
:DocumentApproved a owl:Class ; rdfs:subClassOf :DocumentEvent .
:DocumentSigned a owl:Class ; rdfs:subClassOf :DocumentEvent .

:hasEvent a owl:ObjectProperty ;
    rdfs:domain :Document ;
    rdfs:range :DocumentEvent .

:eventResultState a owl:ObjectProperty ;
    rdfs:domain :DocumentEvent ;
    rdfs:range :DocumentState .
```

**ABOX:**
```turtle
:doc_001 a :Document ;
    :hasEvent :evt_001, :evt_002 .

:evt_001 a :DocumentCreated ;
    :eventResultState :CreatedState .

:evt_002 a :DocumentApproved ;
    :eventResultState :ApprovedState .
```

**Плюсы:** явно моделирует переходы, хорошо сочетается с процессными нотациями (EPC, BPMN).
**Минусы:** состояния не хранятся напрямую, их нужно выводить через события.

#### Вариант 4: Использование OWL-ограничений и SHACL для валидации

Независимо от выбранного варианта, можно добавить SHACL-правила:
*   У каждого `Document` в каждый момент времени должно быть ровно одно состояние (если используется вариант 1).
*   Переходы состояний должны быть допустимыми (например, `Created → Approved → Signed`).

**Пример SHACL для варианта 1:**
```turtle
:DocumentShape a sh:NodeShape ;
    sh:targetClass :Document ;
    sh:property [
        sh:path :hasState ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
    ] .
```

---

### Итог

| Вопрос | Статус после новой редакции |
|---|---|
| Process vs Function | **Снято** (есть обоснование и ссылка) |
| `has as output` vs `produces` | **Остаётся** (не упомянуто) |
| Семантика `Adopt` | **Снято** (раздел 5.4) |
| `supports` / `is responsible for` для `Tool` | **Остаётся частично** (не оговорено) |
| Время и события как «входы» | **Новое замечание** (требует уточнения) |
| Кардинальности для `previous`/`next` | **Новое замечание** (не указаны) |
| Связь с `ProcessTree` | **Новое замечание** (не формализована) |

Рекомендуется добавить в README явные оговорки по `has as output`/`produces` и по `Tool`/`Application system type`, а также формализовать кардинальности для всех предикатов и определить класс `TimeT`. Для учёта состояний документов наиболее гибким выглядит вариант 2 (ситуации с временными интервалами), который хорошо сочетается с процессной онтологией и позволяет хранить историю изменений.

## 1.1
Prompt: 1  Ввести разделение hasOutput и produces. Добавить два предиката: hasOutput (общий выход) и produces (специализированный для Product/Service), с соответствующими обратными.

Дай детальный анализ. В чем отличие? Ведь процесс имеет выход - он же результат и неважно что там, качественный продукт или брак. Все это выход \ результат (результат процесса). 
Функция «Обработать заказ» - что значит ERM attribute «Статус заказа»? В любом случае на выходе будет объект Заказ в каком-либо новом состоянии. Атрибут не может быть выходом процесса - выход всегда объект, а объект как раз имеет какой-либо атрибут. Если замечание остается - приведи больше и подробных примеров. 

---

Ниже — детальный разбор двух вопросов: (1) семантика `has as output` и `produces` в ARIS с цитатами и примерами; (2) моделирование состояний документов в OWL/Turtle с префиксами, комментариями, перечислениями и disjointness, а также ответы на вопросы о `:state_approved` и прямом `:hasState :CreatedState`.

---

## 1. `has as output` vs `produces`: в чём реальное отличие

Ваше исходное утверждение — «выход процесса всегда объект, атрибут не может быть выходом» — **верно для бизнес-семантики VAD**. Однако в ARIS связи `has as output` и `produces` имеют **техническую симуляционную семантику**, и именно в этом их различие.

### 1.1. `has as output` (CT_HAS_OUT) / `is output of`

Согласно ARIS Help, эта связь идёт **от `Function` к `ERM attribute`** и используется для **изменения значения атрибута** в ходе симуляции:

> «Name =has as output. From = "Function" to "ERM attribute". Control = Operator. Type= (:=, +, -, *)»

> «The initial value of such an ERM attribute by connecting it with a "has output of" connection to a function and using a ":=" operator»

То есть `has as output` — это **не «выход продукта»**, а **механизм присвоения/изменения значения атрибута** (ERM attribute), который в ARIS используется для управления маршрутизацией токена в симуляции. Пример из ARIS Help:

> «Use an ERM attribute to control the conditions that determine the paths that a control flow is to pass… Draw a connection of the `has as output` type from the function to the ERM attribute. Enter the operator and the operand»

**Пример:** функция «Проверить кредитную заявку» через `has as output` с оператором `:=` присваивает ERM-атрибуту `creditScore` значение, полученное из входных данных. Этот атрибут затем сравнивается в XOR-развилке и определяет, пойдёт ли токен по ветке «одобрено» или «отказ».

### 1.2. `produces` (CT_PRODUCES) / `is produced by`

Согласно ARIS Help, эта связь идёт **от `Function` к `Capacity resource`** и используется для **увеличения ёмкости ресурса** при выполнении функции:

> «The capacity of a capacity resource is increased if it is linked to a function via a `produces` connection and the function is carried out»

> «Name =produces. From "Function" to "Capacity resource". Control attributes =Quantity. Type = Integer (0 to + infinite)»

То есть `produces` — это **не «производство продукта»**, а **механизм увеличения ёмкости ресурса** в симуляции. Пример:

> «If the Quantity attribute has not been specified, the capacity of the resource is not increased when the function is carried out»

**Пример:** функция «Пополнить склад» через `produces` с `Quantity = 10` увеличивает ёмкость `Capacity resource` «Склад» на 10 единиц при каждом выполнении.

### 1.3. Сводная таблица

| Аспект | `has as output` | `produces` |
|---|---|---|
| **Направление** | `Function` → `ERM attribute` | `Function` → `Capacity resource` |
| **Семантика** | Присвоение/изменение значения атрибута (`:=`, `+`, `-`, `*`) | Увеличение ёмкости ресурса на заданное `Quantity` |
| **Обратный предикат** | `is output of` (CT_HAS_OUTPUT_OF) | `is produced by` (CT_IS_PRODUCED_BY) |
| **Роль в симуляции** | Управление маршрутом токена через условия | Управление доступной ёмкостью ресурса |
| **Пример** | `creditScore := 750` | `Склад +10 единиц` |

### 1.4. Вывод по замечанию

Замечание **остаётся**, но с уточнением: в **VAD-семантике** (бизнес-уровень) выход — это всегда объект (`Product/Service` или `ObjectT`), и ваша модель с одним предикатом `имеетВыход` здесь корректна. Однако в **ARIS-симуляции** существуют две технические связи с разной семантикой, и если VADO претендует на совместимость с ARIS Simulation, стоит либо:

- **явно оговорить** в разделе ограничений, что VADO v0.1 не моделирует симуляционные связи `has as output` (ERM attribute) и `produces` (Capacity resource), либо
- **ввести** отдельные предикаты `hasAsOutput` (для ERM attribute) и `produces` (для Capacity resource) с пометкой «только для симуляции».

---

## 2. Моделирование состояний документов в OWL/Turtle

### 2.1. Вариант 1 с префиксами и комментариями

```turtle
@prefix : <http://example.org/vad#> .          # Базовый префикс онтологии
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .  # RDF-синтаксис
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .       # RDFS (label, comment)
@prefix owl: <http://www.w3.org/2002/07/owl#> .               # OWL-конструкции
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .            # XSD-типы данных

# --- TBOX: классы состояний ---
:DocumentState a owl:Class .                   # Абстрактный класс состояний документа
:CreatedState a owl:Class ; rdfs:subClassOf :DocumentState .   # Состояние «создан»
:ApprovedState a owl:Class ; rdfs:subClassOf :DocumentState .  # Состояние «согласован»
:SignedState a owl:Class ; rdfs:subClassOf :DocumentState .    # Состояние «утверждён»

# --- TBOX: взаимоисключающие состояния ---
[] rdf:type owl:AllDisjointClasses ;           # Пустой узел: все классы-члены не пересекаются
   owl:members ( :CreatedState :ApprovedState :SignedState ) .  # Ни один индивид не может быть одновременно в двух состояниях

# --- TBOX: свойство hasState ---
:hasState a owl:ObjectProperty ;                # Объектное свойство «имеет состояние»
    rdfs:domain :Document ;                    # Домен — документ
    rdfs:range :DocumentState .                # Диапазон — состояние документа

# --- ABOX: документы и их состояния ---
:doc_001 a :Document ;                         # Документ №1
    :hasState :state_doc001_approved .         # Его состояние — «согласован» (индивид)

:doc_002 a :Document ;                         # Документ №2
    :hasState :state_doc002_created .          # Его состояние — «создан»

:state_doc001_approved a :ApprovedState .      # Индивид состояния для doc_001
:state_doc002_created a :CreatedState .        # Индивид состояния для doc_002
```

**Пояснения:**

- `owl:AllDisjointClasses` с `owl:members` — это стандартный способ в OWL 2 сказать, что классы `:CreatedState`, `:ApprovedState`, `:SignedState` **попарно не пересекаются**: ни один индивид не может принадлежать одновременно двум из них.
- `:state_doc001_approved` — это **именованный индивид** (экземпляр класса `:ApprovedState`). Он нужен, потому что в OWL объектное свойство `:hasState` должно указывать на **индивид**, а не на класс. Если написать `:doc_001 :hasState :CreatedState`, где `:CreatedState` — класс, это будет означать «документ имеет состояние, являющееся классом», что не соответствует семантике OWL.

### 2.2. Можно ли задать состояния перечислением и disjointness?

**Да.** Есть два подхода:

**Подход A: перечисление классов через `owl:oneOf` (состояния как индивиды, класс — их множество).**

```turtle
:DocumentState owl:equivalentClass [
    a owl:Class ;
    owl:oneOf ( :CreatedState :ApprovedState :SignedState )
] .
```

Здесь `:DocumentState` — это **класс, состоящий ровно из трёх индивидов**. Это не совсем «перечисление классов», а «перечисление индивидов». Для disjointness нужно отдельно указать, что эти индивиды различны (в OWL действует **Unique Name Assumption только при явном указании**; без этого два разных IRI могут обозначать один и тот же индивид):

```turtle
:CreatedState owl:differentFrom :ApprovedState .
:ApprovedState owl:differentFrom :SignedState .
:CreatedState owl:differentFrom :SignedState .
```

**Подход B: перечисление классов через `owl:oneOf` + `AllDisjointClasses` (если состояния — классы).**

```turtle
:DocumentState owl:equivalentClass [
    a owl:Class ;
    owl:oneOf ( :CreatedState :ApprovedState :SignedState )
] .
```

Но `owl:oneOf` в OWL 2 перечисляет **индивидов**, а не классы. Если `:CreatedState` и т.д. — классы, то `owl:oneOf` не подходит. Для классов нужно использовать `AllDisjointClasses` (как в примере выше), а «перечисление» классов в OWL явно не выражается — можно только сказать, что `DocumentState` **эквивалентен объединению** этих классов:

```turtle
:DocumentState owl:equivalentClass [
    a owl:Class ;
    owl:unionOf ( :CreatedState :ApprovedState :SignedState )
] .
```

**Вывод:** для вашей задачи (состояния как классы) правильный путь — `AllDisjointClasses` + `unionOf` для полноты, но не `oneOf`. Для состояний как индивидов — `oneOf` + `differentFrom`.

### 2.3. Почему `:state_approved` — это индивид, и что делать с несколькими документами

В OWL свойство `:hasState` имеет диапазон `:DocumentState`. Если `:DocumentState` — класс, то значение `:hasState` должно быть **индивидом** этого класса. Нельзя написать `:doc_001 :hasState :CreatedState`, потому что `:CreatedState` — это класс, а не индивид. OWL-семантика не позволяет объектному свойству указывать на класс (для этого есть `rdf:type` или аннотационные свойства).

Если у вас несколько документов (`doc_001`, `doc_002`, …), у каждого должен быть **свой индивид состояния**:

```turtle
:doc_001 a :Document ; :hasState :state_doc001_approved .
:doc_002 a :Document ; :hasState :state_doc002_created .
:doc_003 a :Document ; :hasState :state_doc003_signed .

:state_doc001_approved a :ApprovedState .
:state_doc002_created a :CreatedState .
:state_doc003_signed a :SignedState .
```

Это **не ошибка и не избыточность**: каждый индивид состояния может иметь свои метаданные (время перехода, ответственного, комментарий), что невозможно, если использовать один общий индивид `:ApprovedState` для всех документов.

**Почему нельзя просто `:doc_001 :hasState :CreatedState`?** Потому что это нарушит семантику OWL: `:hasState` — объектное свойство, его значение должно быть индивидом. `:CreatedState` — класс, и его использование в позиции значения объектного свойства приведёт к тому, что reasoner не сможет корректно классифицировать `:doc_001` (или вы получите неожиданные выводы). Если хотите **не создавать индивиды состояний**, можно использовать **свойства данных** (`hasStateCode "created"`) или **аннотационные свойства**, но это уже другой паттерн.

### 2.4. Пример с несколькими документами и разными состояниями

```turtle
@prefix : <http://example.org/vad#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# TBOX
:Document a owl:Class .
:DocumentState a owl:Class .
:CreatedState a owl:Class ; rdfs:subClassOf :DocumentState .
:ApprovedState a owl:Class ; rdfs:subClassOf :DocumentState .
:SignedState a owl:Class ; rdfs:subClassOf :DocumentState .

[] rdf:type owl:AllDisjointClasses ;
   owl:members ( :CreatedState :ApprovedState :SignedState ) .

:hasState a owl:ObjectProperty ;
    rdfs:domain :Document ;
    rdfs:range :DocumentState .

# ABOX: три документа в разных состояниях
:doc_001 a :Document ;
    rdfs:label "Заявление клиента №1" ;
    :hasState :state_doc001 .

:doc_002 a :Document ;
    rdfs:label "Договор №2" ;
    :hasState :state_doc002 .

:doc_003 a :Document ;
    rdfs:label "Приказ №3" ;
    :hasState :state_doc003 .

:state_doc001 a :CreatedState ;
    rdfs:label "Состояние doc_001: создан" .

:state_doc002 a :ApprovedState ;
    rdfs:label "Состояние doc_002: согласован" .

:state_doc003 a :SignedState ;
    rdfs:label "Состояние doc_003: утверждён" .
```

**Что даёт такой подход:**

- Каждый документ имеет **ровно одно** состояние (если добавить SHACL-ограничение `sh:maxCount 1`).
- Состояния **взаимоисключающие** (благодаря `AllDisjointClasses`).
- Можно добавить **временные метки** к каждому индивиду состояния (`:state_doc001 :atTime "2024-01-01"^^xsd:dateTime`), не смешивая историю разных документов.
- Reasoner сможет вывести, что `:doc_001` имеет тип `:Document` и связан с индивидом `:CreatedState`, а не с классом.

---

## 3. Новые замечания и предложения

**Новые замечания:**

- В README не указано, как VADO относится к **симуляционным связям ARIS** (`has as output` → ERM attribute, `produces` → Capacity resource). Если VADO позиционируется как онтология для **бизнес-моделирования**, а не симуляции, это стоит явно оговорить.
- Для состояний документов в VADO **нет предиката `hasState`** и классов состояний. Если документ — это `ObjectT` (Input/Output), то его состояние (создан/согласован/утверждён) не выражается в текущей метамодели. Это может быть ограничением VAD-вида, но его стоит зафиксировать.

**Предложения по развитию:**

- Ввести в VADO **опциональный модуль состояний** (`:hasState`, `:DocumentState`, `:CreatedState`, `:ApprovedState`, `:SignedState`) с `AllDisjointClasses`.
- Добавить **SHACL-правила**: у каждого `Document` ровно одно состояние; переходы состояний допустимы только в порядке `Created → Approved → Signed`.
- Если нужна **история состояний**, использовать реификацию ситуации (situation) с временным интервалом, как обсуждалось ранее.

---

## Итог

| Вопрос | Ответ |
|---|---|
| `has as output` vs `produces` | Разные технические связи ARIS: первая — изменение ERM-атрибута (`:=` и др.), вторая — увеличение ёмкости `Capacity resource`. В VAD-семантике выход — объект, но для совместимости с ARIS Simulation стоит оговорить или ввести отдельные предикаты. |
| Перечисление состояний | `owl:oneOf` — для индивидов; `owl:unionOf` + `AllDisjointClasses` — для классов. |
| `:state_approved` | Именованный индивид класса `:ApprovedState`, необходимый потому, что объектное свойство `:hasState` требует индивида, а не класс. |
| `:doc_001 :hasState :CreatedState` | Некорректно в OWL: `:CreatedState` — класс, а не индивид. Нужен индивид состояния для каждого документа. |
| Несколько документов | У каждого документа свой индивид состояния; это позволяет хранить метаданные и историю. |

link
- https://docs.aris.com/10.2026.10.0/yay-design-create/en-us/14431-relevant-connections-for-simulation.html#UUID-67780171-d2e1-b2cc-d6a9-5636fbc35a44
- https://ariscommunity.com/users/terry-bunes/2019-09-11-inputoutput-relationships#1
- https://km.bsu.by/courses/2015/bp/epc2.pdf
- etc

## 1.2

Согласен, отдельные индивиды вида `:state_doc001` — это громоздко. Ниже — четыре альтернативных способа задать состояние документа простым способом, с примерами на Turtle и анализом компромиссов.

---

## Вариант 1: Datatype Property с перечислением строк (самый простой)

Состояние задаётся как **строковый литерал** из фиксированного списка. Не нужно создавать ни классов состояний, ни индивидов.

```turtle
@prefix : <http://example.org/vad#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

# --- TBOX ---
:Document a owl:Class .

:hasState a owl:DatatypeProperty ;                # Свойство данных, а не объектное
    rdfs:domain :Document ;
    rdfs:range [
        a rdfs:Datatype ;
        owl:oneOf ( "created" "approved" "signed" )   # Допустимые значения — перечисление строк
    ] .

# --- ABOX ---
:doc_001 a :Document ;
    rdfs:label "Заявление клиента №1" ;
    :hasState "created" .                         # Просто литерал

:doc_002 a :Document ;
    rdfs:label "Договор №2" ;
    :hasState "approved" .

:doc_003 a :Document ;
    rdfs:label "Приказ №3" ;
    :hasState "signed" .
```

**Как это работает:** OWL 2 позволяет задать диапазон datatype property как перечисление литералов через `owl:oneOf` внутри `rdfs:Datatype`. Reasoner проверит, что значение `:hasState` у каждого документа входит в допустимый список.

**Плюсы:**
- Минимум сущностей: нет классов состояний, нет индивидов состояний.
- Запись максимально короткая: `:hasState "created"`.
- Строковые литералы автоматически различны: `"created"` и `"approved"` — разные значения, disjointness не нужна.

**Минусы:**
- Состояние — **строка**, а не объект. Нельзя добавить к состоянию метаданные (время перехода, ответственного, комментарий).
- Нельзя сослаться на состояние как на ресурс (например, в SPARQL-запросе «найти все документы в состоянии `:ApprovedState`» придётся фильтровать по строке).
- Нет возможности задать иерархию состояний (например, «согласован» — подтип «проверен»).

---

## Вариант 2: Punning — одно имя как класс и как индивид (OWL 2)

OWL 2 допускает **punning** — использование одного и того же IRI для класса и индивида (или свойства). Тогда `:CreatedState` объявляется и классом, и индивидом, и его можно использовать как значение объектного свойства.

```turtle
@prefix : <http://example.org/vad#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# --- TBOX ---
:Document a owl:Class .
:DocumentState a owl:Class .

:CreatedState a owl:Class, owl:NamedIndividual ;    # Punning: класс И индивид
    rdfs:subClassOf :DocumentState .
:ApprovedState a owl:Class, owl:NamedIndividual ;
    rdfs:subClassOf :DocumentState .
:SignedState a owl:Class, owl:NamedIndividual ;
    rdfs:subClassOf :DocumentState .

[] a owl:AllDisjointClasses ;
    owl:members ( :CreatedState :ApprovedState :SignedState ) .

:hasState a owl:ObjectProperty ;
    rdfs:domain :Document ;
    rdfs:range :DocumentState .

# --- ABOX ---
:doc_001 a :Document ;
    rdfs:label "Заявление клиента №1" ;
    :hasState :CreatedState .                      # Класс используется как индивид

:doc_002 a :Document ;
    rdfs:label "Договор №2" ;
    :hasState :ApprovedState .

:doc_003 a :Document ;
    rdfs:label "Приказ №3" ;
    :hasState :SignedState .
```

**Как это работает:** в OWL 2 DL `:CreatedState` существует одновременно как класс (для таксономии состояний) и как индивид (для использования в позиции значения объектного свойства). Семантика Direct Semantics обрабатывает эти две «роли» раздельно, но reasoner'ы OWL 2 DL это поддерживают.

**Плюсы:**
- Запись выглядит именно так, как вы хотели: `:hasState :CreatedState`.
- Сохраняется возможность рассуждать о состояниях как о классах (disjointness, иерархия).
- Не нужно создавать отдельные индивиды для каждого документа.

**Минусы:**
- Punning — это «метамоделирование», и не все инструменты/ризонеры его одинаково хорошо поддерживают.
- Логические следствия ограничены: из `:doc_001 :hasState :CreatedState` ризонер **не выведет** автоматически, что `:doc_001` принадлежит классу `:CreatedState` (это разные сущности в DL).
- Если позже понадобится добавить метаданные к состоянию конкретного документа (время, ответственный), punning не поможет — придётся возвращаться к индивидам.

---

## Вариант 3: Готовые онтологии со свойством `status`

Если не хочется изобретать своё свойство, можно переиспользовать существующие:

### 3.1. `schema:status` (schema.org)

```turtle
@prefix schema: <http://schema.org/> .

:doc_001 a :Document ;
    schema:status "created" .          # schema:status — datatype property, значение — текст
```

В schema.org `status` — это **текстовое свойство** (Expected Type: Text). Для состояний документа есть также `schema:CreativeWorkStatus` (перечисление: `Draft`, `Published`, `Archived` и т.п.).

**Плюсы:** широко распространено, просто.
**Минусы:** значения — строки, нет формальной disjointness.

### 3.2. `adms:status` (ADMS / DCAT-AP)

```turtle
@prefix adms: <http://www.w3.org/ns/adms#> .

:doc_001 a :Document ;
    adms:status <http://example.org/state/created> .
```

`adms:status` указывает на **ресурс из контролируемого словаря** (например, SKOS-концепт). Это компромисс: значение — не литерал, а URI, но не обязательно индивид OWL-класса.

**Плюсы:** соответствует европейским стандартам открытых данных, значения можно расширять метаданными.
**Минусы:** требует внешнего словаря состояний.

---

## Вариант 4: Annotation Property (без логического вывода)

Если состояние нужно только для **документирования** и не предполагается автоматический вывод, можно использовать аннотационное свойство:

```turtle
@prefix : <http://example.org/vad#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .

:state a owl:AnnotationProperty ;        # Аннотационное свойство, не участвует в рассуждениях
    rdfs:label "Состояние документа" .

:doc_001 a :Document ;
    :state "created" .
```

**Плюсы:** максимально просто, не нагружает ризонер.
**Минусы:** нет никакой формальной семантики, нельзя проверить допустимость значений, нельзя делать выводы.

---

## Сравнительная таблица

| Подход | Запись в ABOX | Значение — литерал? | Disjointness | Метаданные у состояния | Поддержка ризонерами |
|---|---|---|---|---|---|
| **1. Datatype + `owl:oneOf`** | `:hasState "created"` | Да | Автоматически (разные строки) | Нет | Полная |
| **2. Punning** | `:hasState :CreatedState` | Нет (индивид) | Через `AllDisjointClasses` | Ограниченно | OWL 2 DL, но не все инструменты |
| **3. Внешние (`schema:status`, `adms:status`)** | `schema:status "created"` или URI | Зависит | Зависит от словаря | Зависит | Зависит от онтологии |
| **4. Annotation** | `:state "created"` | Да | Нет | Нет | Не участвует в выводе |

---

## Рекомендация

- **Если нужна максимальная простота и не требуется метаданных у состояний** → **Вариант 1** (datatype property с `owl:oneOf`). Это самый чистый способ получить запись `:doc_001 :hasState "created"` без лишних сущностей.
- **Если хотите сохранить имена классов в позиции значения** (`:hasState :CreatedState`) и готовы принять ограничения punning → **Вариант 2**.
- **Если состояние — это ссылка на внешний контролируемый словарь** → **Вариант 3** (`adms:status`).
- **Если состояние — только комментарий** → **Вариант 4**.

Для вашей задачи (VAD-онтология с документами как `ObjectT`) я бы рекомендовал **Вариант 1** как основной, а при необходимости добавить метаданные к состояниям — переходить к реификации через ситуации (как обсуждалось ранее). Punning (Вариант 2) стоит использовать с осторожностью: он выглядит красиво, но логические следствия из него ограничены, и не все инструменты его корректно обрабатывают.


