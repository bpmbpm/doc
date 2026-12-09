## 1
Найди определения бизнес-процесс в IDEF и ARIS. Найди наиболее им близкие в онтологиях

IDEF и ARIS определяют бизнес-процесс по-разному: **IDEF** описывает его через функции, действия и сценарии, не давая отдельного класса «бизнес-процесс», а **ARIS** даёт прямое определение через совокупность задач/действий, производящих продукт или услугу, и моделирует процесс как EPC-цепочку событий и функций. Ближе всего к ним **IOF Core `Business Process`** и **UFO `Business Process` / Complex Action Universal**. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)

## IDEF: определения

### IDEF0

**Оригинал:**

> “Function: An activity, process, or transformation (modeled by an IDEF0 box) identified by a verb or verb phrase that describes what must be accomplished.” [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Перевод:**

> `Function` — **функция**: деятельность, процесс или преобразование, моделируемое прямоугольником IDEF0 и обозначаемое глаголом или глагольной фразой, описывающей, что должно быть выполнено. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

IDEF0 — это метод функционального моделирования, а не онтология бизнес-процессов. Он моделирует **решения, действия и деятельности организации или системы**, но не вводит класс `BusinessProcess`. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Ключевые понятия IDEF0:**

- `Activity` — **деятельность**: то, что преобразует входы в выходы под управлением и с помощью механизмов.
- `Input` — **вход**: объект, преобразуемый функцией.
- `Control` — **управление**: условие или правило, ограничивающее функцию.
- `Output` — **выход**: результат функции.
- `Mechanism` — **механизм**: исполнитель или ресурс, с помощью которого функция выполняется. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

Строгого определения «бизнес-процесс» в IDEF0 нет; в IDEF0 говорят о **функции**, **деятельности** или **процессе** внутри функциональной модели. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

### IDEF3

**Оригинал:**

> “IDEF3 is a scenario-driven process flow description capture method intended to capture the knowledge about how a particular system works.” [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)

**Перевод:**

> `IDEF3` — **метод описания потоков процессов, управляемый сценариями**: предназначен для фиксации знаний о том, как работает конкретная система. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)

IDEF3 — это **process description capture method**, «метод фиксации описания процесса». Он описывает процесс как **упорядоченную последовательность событий и деятельностей** в рамках сценария. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)

**Ключевые понятия IDEF3:**

- `Scenario` — **сценарий**: повторяющаяся ситуация или класс ситуаций, задающий границы и фокус описания процесса.
- `Process Flow Description` — **описание потока процесса**: связи между действиями в рамках сценария.
- `Activity` — **деятельность**: действие или процесс, обозначаемое глаголом или глагольной фразой.
- `Object` — **объект**: участник или предмет процесса. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)

**Определение бизнес-процесса в IDEF3:** отдельного канонического определения нет. Бизнес-процесс здесь — это **описанный сценарием упорядоченный поток деятельностей и событий**, а не самостоятельный онтологический класс. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)

## ARIS: определения

### ARIS Business Process

**Оригинал:**

> “A business process is a set of related tasks or activities performed to produce a product or service.” [ariscommunity](https://ariscommunity.com/business-process)

**Перевод:**

> `Business Process` — **бизнес-процесс**: совокупность связанных задач или действий, выполняемых для производства продукта или услуги. [ariscommunity](https://ariscommunity.com/business-process)

Это наиболее прямое и близкое к BPM определение среди рассмотренных. Оно подчёркивает три признака:

- **Совокупность** задач/действий, а не единичное действие.
- **Связность** задач/действий.
- **Результат** — продукт или услуга. [ariscommunity](https://ariscommunity.com/business-process)

### ARIS EPC

**Оригинал:**

> “An Event-driven process chain (EPC) is an ordered graph of events and functions.” [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

**Перевод:**

> `EPC` — **цепочка процессов, управляемая событиями**: упорядоченный граф событий и функций. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

**Оригинал:**

> “An event describes a state that controls or influences the progression of the process. They trigger functions and are the results of functions.” [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0)

**Перевод:**

> `Event` — **событие**: состояние, которое управляет ходом процесса или влияет на него. События запускают функции и являются результатами функций. [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0)

**Оригинал:**

> “A function is a task or activity performed to deliver process outputs and support business objectives.” [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0)

**Перевод:**

> `Function` — **функция**: задача или деятельность, выполняемая для получения выходов процесса и поддержки бизнес-целей. [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0)

**Структура ARIS-процесса:**

```text
Событие — состояние, запускающее процесс
   ↓
Функция — задача/деятельность
   ↓
Событие — новое состояние
   ↓
Функция — следующая задача/деятельность
   ↓
…
```

В ARIS бизнес-процесс **всегда начинается и заканчивается событием**; события и функции соединяются логическими операторами XOR, AND, OR. [ariscommunity](https://ariscommunity.com/business-process)

### Разные трактовки в ARIS

В ARIS сосуществуют два уровня:

- **Бизнес-процесс как совокупность задач/действий**, производящих продукт или услугу. Это содержательное определение. [ariscommunity](https://ariscommunity.com/business-process)
- **Бизнес-процесс как EPC-модель**, то есть упорядоченный граф событий и функций с логическими связками. Это модельно-языковое представление. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

Кроме того, в ARIS различают:

- `Function` — **функцию**, активный элемент, преобразующий вход в выход.
- `Event` — **событие**, пассивный элемент, описывающий состояние до или после функции.
- `Rule` — **правило**, управляющее потоком.
- `Participant` / `Organizational Unit` — **участника** или **организационную единицу**, выполняющую функцию. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF0)

## Наиболее близкие онтологические классы

### Сводное ранжирование

| Ранг | Онтология | Класс | Близость к IDEF/ARIS | Почему |
|---:|---|---|---|---|
| 1 | **IOF Core** | `Business Process` | Максимальная | Прямое совпадение: запланированная деятельность с бизнес-целями и специализациями.  |
| 2 | **UFO** | `Business Process` / `Complex Action Universal` | Очень высокая | ARIS EPC формально анализируется через UFO; EPC-диаграмма интерпретируется как Complex Action Universal.  [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) |
| 3 | **SUMO** | `OrganizationalProcess` + `SocialInteraction` | Высокая | Организационный процесс, выполняемый организацией; социальное взаимодействие агентов.  |
| 4 | **BFO** | `Process` / `Planned Process` | Средне-высокая | IDEF0-функции напрямую отображаются на BFO `Process` и `Function`.  [en.wikipedia](https://en.wikipedia.org/wiki/Event-driven_process_chain) |
| 5 | **DOLCE** | `Accomplishment` / `Process` | Средняя | Процесс, достигающий результата; подходит для ARIS-функции, но не фиксирует бизнес-цель.  |
| 6 | **CCO** | `Act` / `Intentional Act` | Средняя | Активное действие агента; хорошо для ARIS-функции, но не для всего бизнес-процесса.  |

### IOF Core: Business Process

**Оригинал:**

> “business process — planned activity with business objectives; supports specializations such as buying, supplying, procuring, offering for sale, product production, and commercial service.” 

**Перевод:**

> `Business Process` — **бизнес-процесс**: запланированная деятельность с бизнес-целями; поддерживает специализации, такие как покупка, поставка, закупка, предложение к продаже, производство продукта и коммерческая услуга. 

**Сопоставление с ARIS:**

| ARIS | IOF Core | Комментарий |
|---|---|---|
| Business process — совокупность задач для продукта/услуги | `Business Process` — запланированная деятельность с бизнес-целями | Оба требуют цели и результата.  [ariscommunity](https://ariscommunity.com/business-process) |
| Function — задача/деятельность | `Planned Process` или его подкласс | Функция — составная часть бизнес-процесса.  [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0) |
| Event — состояние, запускающее функцию | `Process Boundary` или состояние до/после процесса | В IOF событие не является отдельным процессом, а границей/условием.  [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0) |
| Organizational unit — исполнитель | `Agent` / `Organization` | Организационная единица — агент, выполняющий процесс.  |

IOF — **наиболее близкая онтология к ARIS** по содержательному определению бизнес-процесса: обе модели требуют наличия цели и результата. [ariscommunity](https://ariscommunity.com/business-process)

### UFO: Business Process

**Оригинал:**

> “business process: This is a social interaction process that occurs in the context of a business system and serves a purpose of that system.” 

**Перевод:**

> `Business Process` — **бизнес-процесс**: процесс социального взаимодействия, происходящий в контексте бизнес-системы и служащий цели этой системы. 

**Сопоставление с ARIS EPC:**

В формальном онтологическом анализе ARIS EPC, выполненном Santos Jr., Almeida и Guizzardi, элементы EPC интерпретируются через **UFO**. Основные метаклассы ARIS — `Participant`, `Event`, `Rule`, `Function`; а EPC-диаграмма в целом может интерпретироваться как **Complex Action Universal** в UFO. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF0)

Это делает UFO **наиболее теоретически обоснованным мостом** между ARIS и онтологиями. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF0)

**Прямая ссылка:**  
[An Ontology-Based Semantic Foundation for ARIS EPCs](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/an_ontology_based_semantic_foundation_for_aris_epcs_2010.pdf) [en.wikipedia](https://en.wikipedia.org/wiki/IDEF0)

### SUMO: OrganizationalProcess и SocialInteraction

**Оригинал:**

```lisp
(subclass OrganizationalProcess IntentionalProcess)
(documentation OrganizationalProcess
  "An &%IntentionalProcess that is carried out within or by an &%Organization.")
```


**Перевод:**

> `OrganizationalProcess` — **организационный процесс**: намеренный процесс, выполняемый внутри организации или самой организацией. 

**Оригинал:**

```lisp
(subclass SocialInteraction IntentionalProcess)
(documentation SocialInteraction
  "The &%subclass of &%IntentionalProcess that involves interactions between &%CognitiveAgents.")
```


**Перевод:**

> `SocialInteraction` — **социальное взаимодействие**: подкласс намеренного процесса, включающий взаимодействия между когнитивными агентами. 

**Сопоставление с IDEF/ARIS:**

| IDEF/ARIS | SUMO | Комментарий |
|---|---|---|
| Бизнес-процесс организации | `OrganizationalProcess` | Процесс, выполняемый организацией.  |
| Взаимодействие участников | `SocialInteraction` | Взаимодействие когнитивных агентов.  |
| Функция | `IntentionalProcess` или `Process` | Действие, имеющее цель.  |
| Автоматизированная функция | `AutomatedProcess` | Процесс без обязательного когнитивного агента.  |

В SUMO нет канонического `BusinessProcess`; его следует моделировать как специализацию `OrganizationalProcess` и/или `SocialInteraction`. 

### BFO: Process и Function

**Оригинал BFO Process:**

> “process — An occurrent that has some temporal proper part and for some time t, has some material entity as participant.” 

**Перевод:**

> `Process` — **процесс**: оккуррент, имеющий собственную темпоральную часть и в некоторый момент времени *t* имеющий материальную сущность в качестве участника. 

**Сопоставление IDEF0 с BFO:**

В работе по интероперабельности PLM-данных IDEF0-функции отображаются на BFO следующим образом:

- `IDEF0_Function` → `BFO:0000034 Function` — «функция».
- `Process` → `BFO:0000015 Process` — «процесс». [en.wikipedia](https://en.wikipedia.org/wiki/Event-driven_process_chain)

Это подтверждает, что IDEF0-функция онтологически ближе к **BFO `Function`**, а выполняемый процесс — к **BFO `Process`**. [en.wikipedia](https://en.wikipedia.org/wiki/Event-driven_process_chain)

**Прямая ссылка:**  
[Semantic Model-Driven PLM Data Interoperability](https://inria.hal.science/hal-02419195/document) [en.wikipedia](https://en.wikipedia.org/wiki/Event-driven_process_chain)

### DOLCE: Accomplishment

**Оригинал / смысл:**

DOLCE различает пердшуранты, события и процессы; `Accomplishment` — «свершение», процесс, приводящий к результату или достигающий цели. 

**Перевод:**

> `Accomplishment` — **свершение / достигаемое действие**: процесс, связанный с достижением результата или цели. 

**Сопоставление с ARIS:**

ARIS-функция, выполняемая для достижения бизнес-цели, хорошо ложится на `Accomplishment`; весь бизнес-процесс — на `Process` или последовательность `Accomplishment`. Однако DOLCE не содержит готового класса `BusinessProcess`. 

### CCO: Act

**Оригинал:**

CCO вводит `Natural Process` как complementary class к `Act`; `Act` — «акт/действие», а `Intentional Act` — «намеренный акт». 

**Перевод:**

> `Act` — **акт / действие**: процесс, совершаемый агентом.  
> `Intentional Act` — **намеренный акт**: действие, совершаемое с намерением. 

**Сопоставление с ARIS:**

ARIS-функция ближе всего к `Act` или `Intentional Act`; весь бизнес-процесс — к совокупности актов, упорядоченных событиями. CCO не содержит `BusinessProcess`, но даёт строгую основу для функций. 

## Прямое сопоставление IDEF/ARIS и онтологий

| Понятие IDEF/ARIS | IOF Core | UFO | SUMO | BFO | DOLCE | CCO |
|---|---|---|---|---|---|---|
| Бизнес-процесс | `Business Process` | `Business Process` | `OrganizationalProcess` + `SocialInteraction` | `Process` | `Accomplishment` / `Process` | совокупность `Act` |
| Функция / деятельность | `Planned Process` | `Action` / `Complex Action` | `IntentionalProcess` | `Process` / `Function` | `Process` / `Accomplishment` | `Act` / `Intentional Act` |
| Событие | граница/состояние процесса | `Situation` / `Event` | `Process` или состояние | `ProcessBoundary` | `Event` / `State` | `Process` / состояние |
| Правило | `Plan Specification` | `Norm` / `Rule` | `Proposition` / `Procedure` | `Directive Information Entity` | `Norm` | `Directive` |
| Организационная единица | `Organization` / `Agent` | `Agent` / `Organization` | `Organization` | `Organization` | `Agent` / `Social Agent` | `Agent` / `Organization` |

## Вывод

- **IDEF0** не определяет бизнес-процесс напрямую: он определяет **функцию** как деятельность/преобразование, а процесс моделируется как иерархия функций с входами, выходами, управлениями и механизмами. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- **IDEF3** определяет процесс операционно: как **сценарий и упорядоченный поток деятельностей и событий**. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)
- **ARIS** даёт самое прямое определение: **бизнес-процесс — совокупность связанных задач/действий для производства продукта или услуги**, а EPC — упорядоченный граф событий и функций. [ariscommunity](https://ariscommunity.com/business-process)
- **Ближайшая онтология к ARIS** — **IOF Core `Business Process`**: запланированная деятельность с бизнес-целями. 
- **Ближайшая онтология к IDEF0** — **BFO `Process`/`Function`**, поскольку IDEF0-функции напрямую отображаются на BFO. [en.wikipedia](https://en.wikipedia.org/wiki/Event-driven_process_chain)
- **Наиболее формально проработанная связь с ARIS EPC** — через **UFO**: EPC-диаграмма интерпретируется как Complex Action Universal, а её элементы — через категории UFO. [en.wikipedia](https://en.wikipedia.org/wiki/IDEF0)

## Ссылки

- [IDEF0: Function Modeling](https://en.wikipedia.org/wiki/IDEF0) [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- [IDEF3: Process Description Capture](https://en.wikipedia.org/wiki/IDEF3) [en.wikipedia](https://en.wikipedia.org/wiki/IDEF3)
- [AllFusion Process Modeler Methods Guide (IDEF3)](https://ftpdocs.broadcom.com/cadocs/0/e000771e.pdf) [nemo.inf.ufes](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/an_ontology_based_semantic_foundation_for_aris_epcs_2010.pdf)
- [ARIS: Business Process](https://ariscommunity.com/business-process) [ariscommunity](https://ariscommunity.com/business-process)
- [ARIS: Event-Driven Process Chain](https://ariscommunity.com/event-driven-process-chain) [ariscommunity](https://ariscommunity.com/system/files/cs-aris-epc-en-24.pdf)
- [ARIS EPC Cheat Sheet](https://documentation.softwareag.com/aris/Architect/10-0sr18/yaa10-0sr18e/10-0sr18_EPC_Cheat_Sheet.pdf) [dl.acm](https://dl.acm.org/doi/10.1145/1774088.1774114)
- [EPC in ARIS](https://ariscommunity.com/system/files/cs-aris-epc-en-24.pdf) [heflo](https://www.heflo.com/es/guias/bpm-cbok/modelado-de-procesos/idef0)
- [An Ontology-Based Semantic Foundation for ARIS EPCs](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/an_ontology_based_semantic_foundation_for_aris_epcs_2010.pdf) [en.wikipedia](https://en.wikipedia.org/wiki/IDEF0)
- [IOF Core: business process](https://github.com/iofoundry/ontology/tree/master/core)   
- [UFO: business process](https://www.inf.ufes.br/~gguizzardi/book.pdf)   
- [SUMO: OrganizationalProcess и SocialInteraction](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)   
- [BFO/IDEF0 mapping](https://inria.hal.science/hal-02419195/document) [en.wikipedia](https://en.wikipedia.org/wiki/Event-driven_process_chain)
- [DOLCE: descriptive ontology](https://hal.science/hal-04383614/document)   
- [CCO: Natural Process и Act](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

## 2
Найди
- в ARIS и IDEF или определение бизнес-процесса или просто процесса
- явное указание что процесс = функция 
- определение функция 

Нашёл более сильные первоисточники. Главное: в **IDEF0** функция **прямо определяется как activity, process или transformation**, а в **ARIS** бизнес-процесс **прямо называется сложной функцией**, разложимой на подфункции. Это не случайная синонимия, а зафиксированная позиция стандартов и метода. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

## 1. Определения процесса в IDEF и ARIS

### IDEF0: процесса как отдельного термина нет, но он входит в определение функции

**Оригинал, FIPS PUB 183:**

> “Function: An activity, process, or transformation (modeled by an IDEF0 box) identified by a verb or verb phrase that describes what must be accomplished.” [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Перевод:**

> `Function` — **функция**: деятельность, процесс или преобразование, моделируемое блоком IDEF0 и обозначаемое глаголом или глагольной фразой, описывающей, что должно быть выполнено. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Оригинал:**

> “A function model is a structured representation of the functions, activities or processes within the modeled system or subject area.” [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Перевод:**

> Функциональная модель — структурированное представление функций, деятельностей или процессов внутри моделируемой системы или предметной области. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

Итак, в IDEF0 **процесс не определён отдельно**: он включён в объём термина `Function`. Это не онтологическое тождество, а **терминологическое отождествление в стандарте**: функция может быть деятельностью, процессом или преобразованием. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

### IDEF3: процесс как сценарий и поток деятельностей

**Оригинал:**

> “IDEF3 is a scenario-driven process flow description capture method intended to capture the knowledge about how a particular system works.” 

**Перевод:**

> `IDEF3` — **метод описания потоков процессов, управляемый сценариями**: предназначен для фиксации знаний о том, как работает конкретная система. 

**Оригинал:**

> “The IDEF3 Process Description Capture Method was created to capture descriptions of sequences of activities.” 

**Перевод:**

> Метод описания процессов IDEF3 создан для фиксации описаний последовательностей деятельностей. 

В IDEF3 процесс — это **описанная сценарием последовательность деятельностей и событий**, а не отдельный класс с формальным определением. 

### ARIS: бизнес-процесс как сложная функция

**Оригинал, ARIS Method Manual:**

> “A function is a technical task or activity performed for an object to support one or more business objectives.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> `Function` — **функция**: техническая задача или деятельность, выполняемая для объекта с целью поддержки одной или нескольких бизнес-целей. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Оригинал:**

> “Accumulations of functions in the form of business processes or process chains form the top level of aggregation.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> Совокупности функций в форме бизнес-процессов или цепочек процессов образуют верхний уровень агрегации. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Оригинал:**

> “A business process thus represents a complex function that can be broken down into subfunctions to reduce its complexity.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> Таким образом, бизнес-процесс представляет собой **сложную функцию**, которая может быть разложена на подфункции для снижения сложности. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

Это прямое указание: **бизнес-процесс = сложная функция**, а функции — её части. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

### ARIS: процесс и функция как синонимы

**Оригинал:**

> “The designations function, process and activity are used synonymously.” [docs.aris](https://docs.aris.com/10.0.28.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> Обозначения `function`, `process` и `activity` используются как синонимы. [docs.aris](https://docs.aris.com/10.0.28.0/yaa-method-guide/en/Method-Manual.pdf)

Это менее авторитетный источник, чем Method Manual, но он прямо фиксирует словоупотребление в ARIS-литературе. Более надёжное подтверждение — из Method Manual:

> “In ARIS, activities are modeled as functions by default.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> В ARIS деятельности по умолчанию моделируются как функции. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

И далее:

> “The function is provided with all attributes that BPMN defines for processes, subprocesses, and tasks.” [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Перевод:**

> Функция наделяется всеми атрибутами, которые BPMN определяет для процессов, подпроцессов и задач. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

Следовательно, в ARIS:

```text
Process = Function (на уровне моделирования)
Business Process = Complex Function
Subprocess = Subfunction
Activity = Function (по умолчанию)
```

Это не означает, что в ARIS вообще нет различий: **события** отличаются от функций, а **бизнес-процесс** — это агрегация функций. Но на уровне объекта моделирования функция и деятельность/процесс действительно сближены. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

## 2. Явное указание «процесс = функция»

### IDEF0

**Стандарт FIPS PUB 183:**

> “Function: An activity, process, or transformation…” [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Перевод:** «Функция: деятельность, процесс или преобразование…» [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Стандарт ISO/IEC/IEEE 31320-1:2012:**

> “activity: function.” [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)

**Перевод:** «деятельность: функция». [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)

> “function: A transformation of inputs to outputs, by means of some mechanisms, and subject to certain controls, that is identified by a function name and modeled by a box.” [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)

**Перевод:** «Функция: преобразование входов в выходы с помощью некоторых механизмов и при определённых управлениях, идентифицируемое именем функции и моделируемое блоком». [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)

**Вывод по IDEF0:** процесс не просто «связан» с функцией — в стандарте **процесс является одним из допустимых прочтений функции**. Формально:

```text
Function ≡ Activity ≡ Process ≡ Transformation
```

в смысле допустимых обозначений одного и того же блока IDEF0. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

### ARIS

**Method Manual:**

> “A business process thus represents a complex function…” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:** «Таким образом, бизнес-процесс представляет собой сложную функцию…» [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

> “Accumulations of functions in the form of business processes or process chains form the top level of aggregation.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:** «Совокупности функций в форме бизнес-процессов или цепочек процессов образуют верхний уровень агрегации». [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Вывод по ARIS:** бизнес-процесс — это **не отдельная сущность наравне с функцией**, а **агрегация функций**, то есть сложная функция. Это сильнее, чем просто синонимия: это отношение «целое — часть». [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

## 3. Определение функции: процесс, вход, выход, управление, механизм

### IDEF0: полное определение

**Оригинал, FIPS PUB 183:**

> “Function: An activity, process, or transformation (modeled by an IDEF0 box) identified by a verb or verb phrase that describes what must be accomplished.” [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Перевод:**

> `Function` — **функция**: деятельность, процесс или преобразование, моделируемое блоком IDEF0 и обозначаемое глаголом или глагольной фразой, описывающей, что должно быть выполнено. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

**Оригинал, ISO/IEC/IEEE 31320-1:**

> “function: A transformation of inputs to outputs, by means of some mechanisms, and subject to certain controls, that is identified by a function name and modeled by a box.” [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)

**Перевод:**

> `Function` — **функция**: преобразование входов в выходы с помощью некоторых механизмов и при определённых управлениях, идентифицируемое именем функции и моделируемое блоком. [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)

**Четыре компонента IDEF0:**

| Компонент | Оригинал | Перевод | Роль |
|---|---|---|---|
| `Input` | “the data or objects that are transformed by the function into output”  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | **Вход** — данные или объекты, преобразуемые функцией в выход | То, что преобразуется |
| `Control` | “a condition or set of conditions required for a function to produce correct outputs”  [scribd](https://www.scribd.com/document/96451868/Summary-ARIS) | **Управление** — условие или набор условий, необходимых функции для корректного выхода | То, что ограничивает |
| `Output` | “the data or objects produced by a function”  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | **Выход** — данные или объекты, произведённые функцией | Результат |
| `Mechanism` | “the means used to perform a function”  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | **Механизм** — средство выполнения функции | Исполнитель/ресурс |

**Графическая схема IDEF0:**

```text
        Control — управление
             ↓
Input → [ Function ] → Output
             ↑
        Mechanism — механизм
```

Это и есть определение функции «в смысле процесса»: функция — преобразование входов в выходы под управлением и с помощью механизмов. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)

### ARIS: функция как задача/деятельность

**Оригинал:**

> “A function is a technical task or activity performed for an object to support one or more business objectives.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> `Function` — **функция**: техническая задача или деятельность, выполняемая для объекта с поддержкой одной или нескольких бизнес-целей. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Оригинал:**

> “A function is a task or activity performed to deliver process outputs and support business objectives.” [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

**Перевод:**

> `Function` — **функция**: задача или деятельность, выполняемая для получения выходов процесса и поддержки бизнес-целей. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

**Оригинал:**

> “The transformation of input data into output data can be illustrated in so-called Function allocation diagrams.” [standards.iteh](https://standards.iteh.ai/catalog/standards/iso/6d9916bd-251a-472a-9b5a-d78e7a61a728/iso-iec-ieee-31320-1-2012)

**Перевод:**

> Преобразование входных данных в выходные может быть показано на так называемых диаграммах распределения функций. [standards.iteh](https://standards.iteh.ai/catalog/standards/iso/6d9916bd-251a-472a-9b5a-d78e7a61a728/iso-iec-ieee-31320-1-2012)

**Оригинал:**

> “Function — creates output to — data elements; Data element — provides input for — function.” [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Перевод:**

> Функция создаёт выход для элементов данных; элемент данных обеспечивает вход для функции. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Ключевое отличие ARIS от IDEF0:** в ARIS функция **обязательно имеет временную длительность**, тогда как событие — точечно во времени:

> “Unlike a function, which is a time-consuming task, an event relates to one point in time.” [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**Перевод:**

> В отличие от функции, которая является задачей, занимающей время, событие относится к одной точке во времени. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

## Сопоставление IDEF0 и ARIS

| Аспект | IDEF0 | ARIS |
|---|---|---|
| Базовый термин | `Function` — функция | `Function` — функция |
| Процесс | Входит в определение функции: activity, process, transformation  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | Бизнес-процесс = сложная функция  [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf) |
| Деятельность | `activity: function`  [scribd](https://www.scribd.com/document/96451868/Summary-ARIS) | Деятельность моделируется как функция по умолчанию  [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf) |
| Вход | `Input` — преобразуемые данные/объекты  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | Входные данные функции  [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf) |
| Выход | `Output` — произведённые данные/объекты  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | Выходные данные функции  [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf) |
| Управление | `Control` — условия корректного выхода  [scribd](https://www.scribd.com/document/96451868/Summary-ARIS) | Бизнес-цели и правила  [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf) |
| Механизм | `Mechanism` — средство выполнения  [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) | Организационная единица/роль, выполняющая функцию  |
| Время | Не фиксируется явно в определении функции | Функция длится во времени; событие — точка во времени  [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf) |
| Декомпозиция | Функция раскладывается на подфункции | Бизнес-процесс раскладывается на подфункции  [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf) |

## Онтологическая интерпретация

### Что такое «функция» в онтологиях

Наиболее точное соответствие IDEF0-функции — **BFO `Function`** и **BFO `Process`**:

- `IDEF0_Function` → `BFO:0000034 Function` — «функция».
- `Process` → `BFO:0000015 Process` — «процесс». 

Это важно: в BFO **функция и процесс — разные категории**. `Function` — это диспозиция/способность сущности, а `Process` — происходящее во времени осуществление этой способности. IDEF0 смешивает их в одном термине `Function`, потому что моделирует и «что должно быть выполнено», и «как это выполняется». 

### Что такое «бизнес-процесс» в онтологиях

| Онтология | Класс | Оригинал | Перевод |
|---|---|---|---|
| **IOF Core** | `Business Process` | “planned activity with business objectives”  | Запланированная деятельность с бизнес-целями |
| **UFO** | `Business Process` | “a social interaction process that occurs in the context of a business system and serves a purpose of that system”  | Процесс социального взаимодействия в бизнес-системе, служащий её цели |
| **SUMO** | `OrganizationalProcess` | “An IntentionalProcess that is carried out within or by an Organization”  | Намеренный процесс, выполняемый внутри организации или организацией |
| **BFO** | `Process` | “An occurrent that has some temporal proper part…”  | Оккуррент, имеющий темпоральную часть и участника |
| **DOLCE** | `Accomplishment` | процесс, достигающий результата  | Свершение / достигаемое действие |
| **CCO** | `Act` | процесс, совершаемый агентом  | Акт / действие |

### Кто ближе всего к ARIS

**IOF Core `Business Process`** — ближе всего по содержанию: запланированная деятельность с бизнес-целями. ARIS определяет бизнес-процесс как совокупность задач для продукта/услуги и как сложную функцию для бизнес-целей. Оба определения требуют **цели** и **результата**. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)

**UFO `Business Process`** — ближе всего по формальной семантике ARIS EPC: существует формальный онтологический анализ ARIS EPC через UFO, где EPC-диаграмма интерпретируется как **Complex Action Universal**, а функции и события — через категории UFO. 

### Кто ближе всего к IDEF0

**BFO `Process`/`Function`** — ближе всего, поскольку IDEF0-функции напрямую отображаются на BFO `Process` и `Function`. Однако нужно помнить: IDEF0-функция — это **модельный конструкт**, а не онтологическая категория; она одновременно обозначает и диспозицию, и её осуществление. 

## Итог

- **IDEF0** не даёт отдельного определения процесса; процесс входит в определение функции: `Function = activity, process, or transformation`. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)
- **IDEF0** прямо отождествляет деятельность и функцию: `activity: function`. [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)
- **IDEF0** определяет функцию как преобразование входов в выходы с помощью механизмов и под управлением. [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)
- **IDEF3** определяет процесс операционно: сценарий + упорядоченный поток деятельностей и событий. 
- **ARIS** даёт самое сильное отождествление: **бизнес-процесс — это сложная функция**, а функции — её подфункции. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)
- **ARIS** моделирует деятельности как функции по умолчанию. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)
- **ARIS** определяет функцию как техническую задачу/деятельность для поддержки бизнес-целей, с входами и выходами. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)
- **Ближайшая онтология к ARIS** — IOF Core `Business Process`; **к IDEF0** — BFO `Process`/`Function`. 

## Ссылки

- [FIPS PUB 183: Integration Definition for Function Modeling (IDEF0)](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf) — официальный стандарт IDEF0. [nvlpubs.nist](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)
- [ISO/IEC/IEEE 31320-1:2012: IDEF0 Syntax and Semantics](https://standards.iteh.ai/catalog/standards/iso/6d9916bd-251a-472a-9b5a-d78e7a61a728/iso-iec-ieee-31320-1-2012) — `activity: function`, определение функции через входы/выходы/механизмы/управления. [scribd](https://www.scribd.com/document/96451868/Summary-ARIS)
- [IDEF3: Process Description Capture](https://en.wikipedia.org/wiki/IDEF3)   
- [ARIS 10 Method Manual](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf) — функция, бизнес-процесс как сложная функция, события и функции. [docs.aris](https://docs.aris.com/10.2026.4.0/yaa-method-guide/en/Method-Manual.pdf)
- [ARIS Method Manual (1998)](https://documentation.softwareag.com/aris/aris98sr1e/ARIS_Method.pdf) — функция, вход/выход, бизнес-процесс как complex function. [standards.iteh](https://standards.iteh.ai/catalog/standards/iso/6d9916bd-251a-472a-9b5a-d78e7a61a728/iso-iec-ieee-31320-1-2012)
- [ARIS EPC Cheat Sheet](https://documentation.softwareag.com/aris/Architect/10-0sr18/yaa10-0sr18e/10-0sr18_EPC_Cheat_Sheet.pdf) — функция как задача/деятельность для выходов процесса. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)
- [IOF Core: Business Process](https://github.com/iofoundry/ontology/tree/master/core)   
- [UFO: Business Process](https://www.inf.ufes.br/~gguizzardi/book.pdf)   
- [SUMO: OrganizationalProcess](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)   
- [BFO/IDEF0 mapping](https://inria.hal.science/hal-02419195/document)   
- [ARIS EPC через UFO](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/an_ontology_based_semantic_foundation_for_aris_epcs_2010.pdf)
