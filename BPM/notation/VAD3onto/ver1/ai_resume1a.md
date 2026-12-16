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
