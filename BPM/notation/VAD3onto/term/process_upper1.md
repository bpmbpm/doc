К термину "Бизнес - процесс" - Как он дается в онтологиях (онтология - это Спецификация концептов \ понятий).  

Также общие замечания к "Бизнес - процесс":  
а) Определения "Бизнес - процесс" из BPM-литературы в которых речь про обязательную полезность клиентам и т.п. - лишены смысла, например, какая полезность у бизнес-процессов колонии к своим "клиентам"?  
Точнее, "полезность" может быть отрицательной - тогда такие определения годятся - но они лишь говорят, что на выходе процесса есть результат - любой, в том числе и отрицательный.    

б) Наиболее точные (математические, академические) определения "процесс" (он же бизнес-процесс) см. в ARIS \ IDEF - это ранние и изначально академические подходы, который потом зачем-то стали "переиначивать". См. https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/IDEF_ARIS.md   
В этом случае (процесс - как математическая функция) мы имеем строгость и выразительность и можем далее выстраивать BPM на основе математики \ логики (описательной и иной логики).  

## digest
digest к термину "Бизнес - процесс" из `BusinessProcessMgmt` - Как он (близкие к нему понятия) дается в онтологиях: Upper / Foundational (BFO vs. DOLCE vs. SUMO ) & Domain / Application.  

Ниже разбор ИИ, но в digest показательно на примере SUMO (upper ontology) link: https://www.site.uottawa.ca/~tcl/factguru1/sumo/index.html

```text
SUMO
└── Entity — сущность
    └── Physical — физическая сущность
        └── Process — процесс
            ├── NaturalProcess — природный процесс
            │   └── GeologicalProcess — геологический процесс
            ├── IntentionalProcess — намеренный процесс
            │   ├── OrganizationalProcess — организационный процесс
            │   ├── SocialInteraction — социальное взаимодействие
            │   └── …
```
Другие основные ветки в онтологии SUMO (для общей картины): 
- Physical
  - Obejct например, табуретка, человек и т.п. - т.е. статическая сущность - как протовопоставление динамической сущности - процессу
- Entity
  - Abstract - абстрактные сущности, которые не существуют "сами по себе", например, цвет, число и т.п.  

**IntentionalProcess vs NaturalProcess:**
- `IntentionalProcess` — намеренный процесс. Намеренный в смысле намерения человека или животного и как противопоставление:
- `NaturalProcess` - природный процесс. Процесс, происходящий независимо от намерений людей и животных. Т.е. только "намерения пророды".

`IntentionalProcess` = “A Process that is deliberately set in motion by a CognitiveAgent.” - «процесс, который намеренно приведён в действие когнитивным агентом». Процесс намеренно запущен (исполняется) когнитивным агентом.  
`CognitiveAgent` — когнитивный агент, то есть существо, способное к познанию. Обычно это (существо) человек и животное.   
SUMO: `IntentionalProcess` в Sigma  — показывает `disjoint` (взаимоисключение) с `NaturalProcess`. https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess  

### ontoSila
Вообще "сила онтологического подхода" - это строгая таксономия (иерархия) классов, включая взаимоисключение, а также семантический триплет, правила логического вывода (reasoning) и т.п., что не оставляет места для домыслов и "размытых" понятий, в т.ч. исключение омонимов (одинаковые по написанию, но разные по смыслу), явное перечисление всех синонимов и т.п.    

Итого: Если отталкиваться от терминов (классов) из SUMO, то `BusinessProcess` можно приравнять `IntentionalProcess`  
Также можно искать в онтологиях (верхних и прикладных) термины типа `AutomatedProcess` - автоматизированный процесс, см. [блок 3](https://github.com/bpmbpm/doc/edit/main/BPM/notation/VAD3onto/term/process_upper1.md#3) с дальнейшей логикой через коэффициент автоматизации (К):
- 0<К<1 - автоматизированный процесс
- К=0 - ручной процесс
- К=1 - полностью автоматический процесс (в EPC - это "system function", функция со значком "sys", т.е. без участия человека)

Ниже три блока с диалогом с ИИ (perplexity тут меня разочаровал, т.е. он явно халтурил). Да, и `BPM ontology` (как формальная онтология для BPM) - еще "непаханое поле".

## problem 
см. https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md#important  

## process-classification
см. https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md#21-process-classification

--- 

## 1
Prompt: Рассмотри известные upper онтологии и прикладные (прикладные - наиболее релевантные к BPM - business process mgmt), где есть близкий термин "business process".  
Составить список и его ранжируй по наиболее близкому смыслу. К каждому классу указывай родительский (толкование термина + перевод) и все дочерние.  
Также покажи противопоставление в этих онтологиях к термину "природный процесс" (business process vs "природный процесс"), в том числе через взаимоисключение (Disjointness).    

---

Ниже — ранжированный обзор онтологий, где встречается близкий к BPM термин **business process** («бизнес-процесс»), с сопоставлением с **natural process** («природный процесс»). Наиболее близкую семантику дают **UFO** и **IOF**: бизнес-процесс трактуется как целенаправленная, организационно заданная совокупность действий; в верхнеуровневых онтологиях чаще используется более общий **Process**. [hal](https://hal.science/hal-02537970v1/document)

## Ранжирование по близости к BPM

| Ранг | Онтология / модель | Термин | Насколько близок к BPM | Основание |
|---:|---|---|---|---|
| 1 | **UFO** | `Business Process` | Максимально близок: явно социальный, целенаправленный процесс бизнес-системы |  [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf) |
| 2 | **IOF** | `Business Process` | Очень близок: деятельность ради организационной цели; связан с планом |  [hal](https://hal.science/hal-02537970v1/document) |
| 3 | **BPM-онтологии / BPMN-подходы** | `Business Process` | Прямо BPM-ориентирован: координируемые действия, входы и выходы |  [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) |
| 4 | **SUMO** | `BusinessProcess` / `Process` | Близок терминологически, но онтологическая спецификация в открытых источниках менее развёрнута |  [pmc.ncbi.nlm.nih](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/) |
| 5 | **DOLCE** | `Process` / `Accomplishment` | Средняя близость: даёт философскую основу для действий и событий, но не фиксирует бизнес-цель |  [hal](https://hal.science/hal-04383614/document) |
| 6 | **BFO** | `Process` | Низкая непосредственная близость: универсальная категория, из которой BPM-процессы специализируются |  [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) |
| 7 | **CCO** | `Natural Process` | Не бизнес-процесс, но наиболее явный термин для противопоставления |  [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) |

## 1. UFO: Business Process

**Оригинал определения:**  
> “**business process**: This is a social interaction process that occurs in the context of a business system and serves a purpose of that system.” [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Перевод:**  
> «Бизнес-процесс — это процесс социального взаимодействия, который происходит в контексте бизнес-системы и служит цели этой системы.» [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

- **Родительский класс:** `Social Interaction Process` — «процесс социального взаимодействия», то есть процесс, в котором участвуют социальные агенты и их взаимоотношения/действия.
- **Дочерние классы:** в приведённом источнике для `Business Process` отдельное дерево подклассов не раскрывается; UFO задаёт его как специализацию социального взаимодействия, а не как контейнер конкретных BPM-шагов. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- **Противопоставление природному процессу:** в UFO бизнес-процесс принципиально предполагает **социальных агентов**, контекст бизнес-системы и **цель**. Природный процесс может протекать без намерения, агента и организационной цели; поэтому они не совпадают по существенным условиям.

## 2. IOF: Business Process

**Оригинал определения:**  
> “A business process is a structured set of activities performed to achieve an organizational objective.” [hal](https://hal.science/hal-02537970v1/document)

**Перевод:**  
> «Бизнес-процесс — это структурированная совокупность деятельностей, выполняемых для достижения организационной цели.» [hal](https://hal.science/hal-02537970v1/document)

Также в IOF-материале даётся более онтологизированная формулировка:

> “A Business process is an Accomplishment that realizes a Business Process Plan.” [hal](https://hal.science/hal-02537970v1/document)

**Перевод:**  
> «Бизнес-процесс — это свершение (*accomplishment*), которое реализует план бизнес-процесса.» [hal](https://hal.science/hal-02537970v1/document)

- **Родительский класс:** `Accomplishment` — «свершение»: процесс, направленный на достижение результата или цели.
- **Связанный класс:** `Business Process Plan` — «план бизнес-процесса»: спецификация/проект, который бизнес-процесс реализует.
- **Дочерние классы:** в доступном источнике не приведены; IOF определяет бизнес-процесс через план и организационную цель, а не через фиксированный список подтипов. [hal](https://hal.science/hal-02537970v1/document)
- **Противопоставление природному процессу:** бизнес-процесс здесь **планово обусловлен** и целенаправлен; природный процесс не реализует бизнес-план и не имеет организационной цели. Это делает классы существенно различными, хотя оба могут быть частными случаями более общего `Process`.

## 3. BPM-онтологии: Business Process

В BPM-литературе используется определение, близкое к промышленной практике:

> “A process is thus a specific ordering of work activities across time and space, with a beginning and an end, and clearly defined inputs and outputs.” [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

**Перевод:**  
> «Процесс — это определённый порядок рабочих деятельностей во времени и пространстве, имеющий начало и конец, а также ясно определённые входы и выходы.» [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

И более современная формулировка:

> “A business process [is] a set of activities that are performed in coordination in an organizational and technical environment.” [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

**Перевод:**  
> «Бизнес-процесс — это совокупность деятельностей, выполняемых скоординированно в организационной и технической среде.» [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)

- **Родительский класс:** обычно `Process` — «процесс»: упорядоченная во времени совокупность деятельностей/событий.
- **Дочерние классы:** зависят от конкретной BPM-онтологии; типовые специализации — операционный процесс, поддерживающий процесс, процесс управления, автоматизированный процесс и т. п. В цитируемом обзоре такая иерархия не задаётся формально. [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)
- **Противопоставление природному процессу:** BPM-процесс имеет **начало и конец, входы, выходы, координацию и организационную среду**. Природный процесс может не иметь проектного входа/выхода и не быть координируемым набором работ.

## 4. SUMO: Process и BusinessProcess

SUMO относится к числу крупных верхнеуровневых онтологий наряду с BFO, DOLCE, UFO и GFO.  В SUMO базовым является `Process`; специализированные бизнес-процессы обычно моделируются как процессы, связанные с организацией, агентом, целью или транзакцией. [pmc.ncbi.nlm.nih](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/)

- **Родительский класс:** `Process` — «процесс»: происходящее во времени изменение или последовательность событий.
- **Дочерние классы:** SUMO содержит многочисленные специализации процессов, но точное дерево для `BusinessProcess` зависит от версии и модуля; в открытых источниках, доступных в этом обзоре, оно не раскрыто.
- **Противопоставление природному процессу:** в SUMO противопоставление обычно проводится не жёстким `disjointWith` между «бизнес» и «природа», а через тип участника, наличие намерения, агента и цели. Например, природное событие может быть процессом, но не быть бизнес-процессом, поскольку не является организационно целенаправленной деятельностью.

## 5. DOLCE: Process / Accomplishment

DOLCE — дескриптивная верхнеуровневая онтология, ориентированная на категории естественного языка, познания и социальных практик.  В DOLCE процессы и события относятся к **пердшурантам** (*perdurants*) — сущностям, разворачивающимся во времени. [hal](https://hal.science/hal-04383614/document)

- **Родительский класс:** `Perdurant` — «пердшурант»: сущность, существующая во времени через последовательные temporal parts, например событие, процесс или деятельность.
- **Дочерние классы:** `Event` — «событие», `Process` — «процесс», `Accomplishment` — «свершение/достижение».
- **Business process:** самостоятельного канонического класса `Business Process` в базовой DOLCE нет; бизнес-процесс обычно моделируют как `Accomplishment` или `Process` с дополнительными организационными ролями, агентами и целями. [arxiv](https://arxiv.org/html/2306.17514)
- **Противопоставление природному процессу:** DOLCE не вводит универсального бинарного деления «бизнес vs природа». Однако `Accomplishment` предполагает целенаправленность или достижение, тогда как природный процесс может быть спонтанным и нецеленаправленным.

## 6. BFO: Process

В BFO `Process` — очень общая категория оккуррента:

> “process — An occurrent that has some temporal proper part and for some time t, has some material entity as participant.” [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)

**Перевод:**  
> «Процесс — оккуррент, имеющий собственную темпоральную часть и в некоторый момент времени *t* имеющий материальную сущность в качестве участника.» [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)

- **Родительский класс:** `Occurrent` — «оккуррент»: сущность, которая происходит, разворачивается или имеет temporal parts; противопоставлена `Continuant` — «континуанту», сущности, сохраняющей идентичность во времени. [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)
- **Дочерние классы:** BFO сам по себе не содержит `Business Process`; в прикладных онтологиях над `Process` вводят, например, `Act`, `Intentional Act`, `Natural Process`, `Mechanical Process`. [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)
- **Противопоставление природному процессу:** в BFO `Business Process` и `Natural Process` не являются родными sibling-классами; они могут быть разными специализациями `Process`. Жёсткая дискjointness возможна только в конкретной прикладной онтологии, если она явно аксиоматизирует несовместимость условий, например «имеет организационную цель» и «не имеет агента/намерения».

## 7. CCO: Natural Process

CCO расширяет BFO и вводит `Natural Process` как complementary class к `Act`:

> “The intent behind this definition is to pick out those processes that are clearly always agential … (process and processkind value unintentional) sometimes called ‘natural process’, and (process and processkind value intentional) sometimes called act or intentional process.” [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

**Перевод:**  
> «Замысел этого определения — выделить процессы, которые заведомо являются агентными … процессы с неинтенциональным значением иногда называют “природным процессом”, а процессы с интенциональным значением — “актом” или “интенциональным процессом”.» [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

В обсуждении CCO также отмечено:

> “A Natural Process [is] a Process that take place in nature spontaneously.” [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)

**Перевод:**  
> «Природный процесс — это процесс, который происходит в природе спонтанно.» [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)

- **Родительский класс:** `Process` (BFO) — «процесс».
- **Дочерние классы / примеры:** в обсуждении CCO упоминаются `Birth` — «рождение», `Death` — «смерть», а также электрические, механические процессы и резонанс. [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)
- **Противопоставление бизнес-процессу:** CCO противопоставляет `Natural Process` не бизнес-процессу напрямую, а **`Act` / интенциональному процессу**. Бизнес-процесс попадает на сторону агента, намерения и организационной цели; природный процесс — на сторону спонтанности и отсутствия необходимой агентной интенции. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

## Disjointness: бизнес vs природа

Формальное взаимоисключение зависит от онтологии:

| Онтология | Есть ли явный `BusinessProcess disjointWith NaturalProcess`? | Как выражается противопоставление |
|---|---|---|
| **UFO** | Нет в приведённых источниках | Через сущностные условия: бизнес-процесс требует социального взаимодействия, бизнес-системы и цели.  [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf) |
| **IOF** | Нет в приведённом источнике | Через `Business Process Plan` и организационную цель; природный процесс не реализует такой план.  [hal](https://hal.science/hal-02537970v1/document) |
| **BPM-онтологии** | Обычно нет | Через входы, выходы, координацию, организационную/техническую среду.  [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) |
| **BFO** | Нет | `Business Process` и `Natural Process` могут быть независимыми специализациями `Process`; disjointness задаётся прикладной онтологией.  [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) |
| **CCO** | Косвенно | `Natural Process` противопоставлен `Act`/интенциональному процессу, а не бизнес-процессу как таковому.  [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) |

Практически корректная формализация в BFO-подобной среде могла бы быть такой:

```text
BusinessProcess ⊑ Process
NaturalProcess ⊑ Process
BusinessProcess ⊓ NaturalProcess ⊑ ⊥
```

Но это допущение требует осторожности: например, человек может **намеренно** запустить таяние льда, и CCO прямо отмечает, что такой процесс всё равно может считаться природным в предполагаемом смысле термина. Поэтому более точная аксиоматизация — не «бизнес-процесс не природный», а «бизнес-процесс является интенциональным, организационно целенаправленным процессом», а `NaturalProcess` определяется через отсутствие обязательной агентной интенции. [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)

## Источники

- [UFO и бизнес-моделирование — Guizzardi](https://www.inf.ufes.br/~gguizzardi/book.pdf) [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- [IOF: Characterizing IOF Terms with DOLCE and UFO](https://hal.science/hal-02537970v1/document) [hal](https://hal.science/hal-02537970v1/document)
- [Business process languages: an ontology-based perspective](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) [ceur-ws](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf)
- [CCO: Natural Process, discussion #398](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) [github](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398)
- [FOMI 2024: BFO-based definitions, process и natural processes](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf) [utwente](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/hurley-et-al-foundations-for-digital-twins.pdf)
- [DOLCE: descriptive ontology](https://hal.science/hal-04383614/document) [hal](https://hal.science/hal-04383614/document)
- [Behaviouristic approach to processes and DOLCE perdurants](https://arxiv.org/html/2306.17514) [arxiv](https://arxiv.org/html/2306.17514)
- [Обзор верхнеуровневых онтологий: SUMO, BFO, DOLCE, UFO, GFO](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/) [pmc.ncbi.nlm.nih](https://pmc.ncbi.nlm.nih.gov/articles/PMC5816769/)
- [ICBO 2022: BFO, DOLCE, SUMO, UFO и natural process](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf) [ceur-ws](https://ceur-ws.org/Vol-3805/ICBO-2022_paper_9687.pdf)

---

## 2
Prompt: Сделай более глубокий анализ (этот недостаточный). Например, в SUMO есть IntentionalProcess.

---

Вы правы: предыдущий разбор смешивал BPM-литературу с онтологиями и не раскрывал формальные иерархии. Ниже — более строгий разбор: **UFO, IOF Core, BFO/CCO, SUMO, DOLCE**; отдельно рассмотрены `Business Process` и `Automated Process`, а также место `Natural Process` в иерархии. Важно: в базовом SUMO канонического `BusinessProcess` в просмотренном ядре не обнаружено; ближайшие формальные категории — `IntentionalProcess`, `OrganizationalProcess` и `SocialInteraction`. [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)

## Что исправлено

Статья [“Business process languages: an ontology-based perspective”](https://ceur-ws.org/Vol-2050/FOMI_paper_5.pdf) действительно **не является онтологией**: в ней нет классов, `subclass`-аксиом, свойств или `disjointWith`. Поэтому она исключена из ранжирования как источник онтологических классов и оставлена только как BPM-контекст. 

Далее рассматриваются только формальные или явно онтологические модели: **UFO**, **IOF Core**, **BFO**, **CCO**, **SUMO**, **DOLCE**.

## Ранжирование по близости

| Ранг | Онтология | Термин | Близость к BPM | Почему |
|---:|---|---|---|---|
| 1 | **IOF Core** | `business process` | Наивысшая | Явный класс, план, бизнес-цель, доменные специализации; используется в промышленных онтологиях.  [ontologyportal](https://www.ontologyportal.org/FAQ.html) |
| 2 | **UFO** | `business process` | Очень высокая | Явный термин; социальное взаимодействие в бизнес-системе ради её цели.  |
| 3 | **SUMO** | `OrganizationalProcess`, `SocialInteraction`, `IntentionalProcess` | Высокая, но не прямая | Нет подтверждённого базового `BusinessProcess`; зато есть формальная цепочка к организационной и социальной целенаправленной деятельности.  [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt) |
| 4 | **DOLCE** | `Process`, `Accomplishment` | Средняя | Даёт философскую основу для процессов и свершений, но не фиксирует бизнес-домен.  |
| 5 | **BFO** | `Process` | Низкая непосредственная, высокая как фундамент | Бизнес-процесс не входит в ядро BFO; он специализируется в прикладных онтологиях.  [ontologyportal](https://www.ontologyportal.org/FAQ.html) |
| 6 | **CCO** | `Natural Process` | Не BPM-термин | Нужен прежде всего как явная противоположность агентному/интенциональному процессу.  |

## IOF Core: Business Process

**Расшифровка:** IOF — *Industrial Ontologies Foundry*, «Фонд промышленных онтологий». Это набор средней-level и доменных онтологий для промышленности; IOF Core использует BFO как верхнеуровневую основу. [github](https://github.com/iofoundry/ontology/tree/master/core)

**Оригинал определения:**

> `business process` — “planned activity with business objectives; supports specializations such as buying, supplying, procuring, offering for sale, product production, and commercial service.” [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Перевод:**

> «Бизнес-процесс — запланированная деятельность, имеющая бизнес-цели; поддерживает специализации, такие как покупка, поставка, закупка, предложение к продаже, производство продукта и коммерческая услуга.» [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Полная родительская иерархия:**

```text
BFO: Entity
└── Occurrent — оккуррент: сущность, которая происходит/разворачивается во времени
    └── Process — процесс
        └── Planned process — запланированный процесс:
            процесс, предписанный спецификацией плана
            └── Business process — бизнес-процесс:
                запланированная деятельность с бизнес-целями
```

IOF прямо проводит различие между **тем, что предписывает процесс** — plan specification, «спецификация плана», — и **реально происходящим процессом** — planned process occurrence, «вхождением/экземпляром запланированного процесса». [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Дочерние классы, подтверждённые в источниках:**

- `Consigning process` — «процесс консигнации»: бизнес-процесс, в результате которого материальная сущность передаётся во владение агенту без изменения собственности до продажи. В RDF задано: `ConsigningProcess ⊑ BusinessProcess`. [hal](https://hal.science/hal-04383614/document)
- В описании IOF Core также упомянуты как возможные специализации: `buying` — «покупка», `supplying` — «поставка», `procuring` — «закупка», `offering for sale` — «предложение к продаже», `product production` — «производство продукта», `commercial service` — «коммерческая услуга». [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Прямая ссылка на термин:**  
[IOF Core: business process](https://github.com/iofoundry/ontology/tree/master/core) [ontologyportal](https://www.ontologyportal.org/FAQ.html)

## IOF Core: Automated Process

**Оригинал определения / объяснение термина:**

> “The term means that the process is protocol-, instruction-, command-, or software-driven, or some combination of these.” [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Перевод:**

> «Термин означает, что процесс является управляемым протоколом, инструкцией, командой или программным обеспечением, либо их сочетанием.» [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Перевод термина:** `Automated Process` — **автоматизированный процесс**: процесс, исполнение которого определяется формальной инструкцией, протоколом, командой или программой.

**Место в иерархии:**

```text
Process — процесс
└── Planned process — запланированный процесс
    ├── Business process — бизнес-процесс
    └── Automated process — автоматизированный процесс
```

Это **сестринское, а не обязательное подчинённое** отношение: бизнес-процесс может быть автоматизированным, но не обязан им быть; автоматизированный процесс может быть техническим, производственным или вычислительным и не иметь бизнес-цели. IOF описывает `computing process` — «вычислительный процесс» — как основу для планируемой вычислительной деятельности, а `manufacturing process` — «производственный процесс» — как основу для планируемых промышленных преобразований. [ontologyportal](https://www.ontologyportal.org/FAQ.html)

**Прямая ссылка:**  
[IOF Core: planned process, business process, automated process](https://github.com/iofoundry/ontology/tree/master/core) [ontologyportal](https://www.ontologyportal.org/FAQ.html)

## UFO: Business Process

**Расшифровка:** UFO — *Unified Foundational Ontology*, «унифицированная фундаментальная онтология». Она создана как основа для концептуального моделирования, включая бизнес-моделирование. 

**Оригинал определения:**

> “business process: This is a social interaction process that occurs in the context of a business system and serves a purpose of that system.” 

**Перевод:**

> «Бизнес-процесс — это процесс социального взаимодействия, который происходит в контексте бизнес-системы и служит цели этой системы.» 

**Полная родительская иерархия:**

```text
Individual — индивид: конкретная сущность
└── Event — событие: происходящее во времени
    └── Process — процесс
        └── Social interaction process — процесс социального взаимодействия
            └── Business process — бизнес-процесс
```

Точную формальную цепочку над `Social interaction process` в приведённом источнике нельзя восстановить однозначно без версии UFO; поэтому выше показана семантически обоснованная, но не претендующая на дословную машинную иерархию цепочка. Существенно то, что UFO помещает бизнес-процесс в социальное взаимодействие, а не в физический или природный процесс. 

**Дочерние классы:** в цитируемом материале дочернее дерево `business process` не раскрыто. Это не означает, что их нет: оно может зависеть от конкретной UFO-модуляции или прикладной онтологии.

**Прямая ссылка:**  
[UFO в бизнес-моделировании, Guizzardi](https://www.inf.ufes.br/~gguizzardi/book.pdf) 

## SUMO: IntentionalProcess

**Расшифровка:** SUMO — *Suggested Upper Merged Ontology*, «предлагаемая верхняя объединённая онтология». Это формальная, доменно-независимая онтология с иерархией, корнем которой является `Entity` — «сущность»; термины определяются аксиомами и документацией. [ontologyportal](https://www.ontologyportal.org/)

**Оригинал определения:**

```lisp
(subclass IntentionalProcess Process)
(documentation IntentionalProcess
  "A &%Process that is deliberately set in motion by a &%CognitiveAgent.")
```


**Перевод:**

> `IntentionalProcess` — **интенциональный процесс**: процесс, который намеренно приведён в действие когнитивным агентом. [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)

**Полная родительская иерархия:**

```text
SUMO: Entity — сущность
└── Physical — физическая сущность
    └── Process — процесс
        └── IntentionalProcess — интенциональный процесс
            ├── OrganizationalProcess — организационный процесс
            ├── SocialInteraction — социальное взаимодействие
            ├── IntentionalPsychologicalProcess — интенциональный психологический процесс
            ├── RecreationOrExercise — отдых или физическая нагрузка
            ├── Maintaining — поддержание
            ├── ContentDevelopment — разработка содержания
            ├── Searching — поиск
            └── …
```

**Оригиналы ключевых родственных определений:**

```lisp
(subclass OrganizationalProcess IntentionalProcess)
(documentation OrganizationalProcess
  "An &%IntentionalProcess that is carried out within or by an &%Organization.")
```


**Перевод:**

> `OrganizationalProcess` — **организационный процесс**: интенциональный процесс, который выполняется внутри организации или организацией. [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)

```lisp
(subclass SocialInteraction IntentionalProcess)
(documentation SocialInteraction
  "The &%subclass of &%IntentionalProcess that involves interactions between &%CognitiveAgents.")
```


**Перевод:**

> `SocialInteraction` — **социальное взаимодействие**: подкласс интенционального процесса, включающий взаимодействия между когнитивными агентами. [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)

**Business Process в SUMO:** в просмотренном ядре SUMO не найден канонический класс `BusinessProcess`. Поэтому корректнее моделировать бизнес-процесс как пересечение или специализацию:

```text
BusinessProcess ⊑ OrganizationalProcess
BusinessProcess ⊑ SocialInteraction
BusinessProcess ⊑ IntentionalProcess
```

Такая модель ближе к UFO и IOF, чем прямое отнесение бизнеса к произвольному `Process`.

**Automated Process в SUMO:** в доступных результатах не подтверждён канонический класс `AutomatedProcess`. SUMO содержит понятие `Process` и множество его специализаций, но утверждение о наличии термина «автоматизированный процесс» требует проверки конкретной версии/доменного модуля; не следует приписывать его базовому SUMO без аксиомы.

**Прямые ссылки:**

- [SUMO: исходник с `IntentionalProcess`, `OrganizationalProcess`, `SocialInteraction`](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt) [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)
- [SUMO: Ontology Portal](https://www.ontologyportal.org/) [ontologyportal](https://www.ontologyportal.org/)
- [SUMO FAQ: значение термина определяется аксиомами](https://www.ontologyportal.org/FAQ.html) [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

## BFO и CCO: Natural Process

**Расшифровка BFO:** BFO — *Basic Formal Ontology*, «базовая формальная онтология»; её стандартизованная версия связана с ISO/IEC 21838-2. 

**Оригинал определения BFO Process:**

> “process — An occurrent that has some temporal proper part and for some time t, has some material entity as participant.” 

**Перевод:**

> `Process` — **процесс**: оккуррент, который имеет собственную темпоральную часть и в некоторый момент времени *t* имеет материальную сущность в качестве участника. 

**Расшифровка CCO:** CCO — *Common Core Ontologies*, «онтологии общего ядра»; они расширяют BFO и вводят прикладные различения, включая `Natural Process` и `Act`. 

**Оригинал определения / объяснение CCO Natural Process:**

> “The intent behind this definition is to pick out those processes that are clearly always agential … (process and processkind value unintentional) sometimes called ‘natural process’, and (process and processkind value intentional) sometimes called act or intentional process.” 

**Перевод:**

> «Замысел определения — выделить процессы, которые заведомо являются агентными … процессы с неинтенциональным значением иногда называют “природным процессом”, а процессы с интенциональным значением — “актом” или “интенциональным процессом”.» 

Также в обсуждении CCO приведена формулировка:

> “A Natural process [is] a Process that take place in nature spontaneously.” 

**Перевод:**

> `Natural Process` — **природный процесс**: процесс, который происходит в природе спонтанно. 

**Полная родительская иерархия:**

```text
BFO: Entity — сущность
└── Occurrent — оккуррент
    └── Process — процесс
        ├── Act — акт / действие
        │   └── Intentional Act — интенциональный акт
        └── Natural Process — природный процесс
            ├── Birth — рождение
            ├── Death — смерть
            ├── Electrical process — электрический процесс
            ├── Mechanical process — механический процесс
            └── Resonance — резонанс
```

CCO описывает `Natural Process` как **complementary class** к `Act` — «дополняющий класс к акту», то есть как категорию, введённую для разделения неагентных и агентных процессов. При этом обсуждение явно предупреждает, что причинение природного процесса агентом не обязательно выводит его из `Natural Process`: например, вызванное человеком таяние льда всё ещё может быть природным процессом в предполагаемом смысле CCO. 

**Дочерние классы:** подтверждены примеры `Birth`, `Death`, электрические и механические процессы, резонанс; полный список зависит от версии CCO. 

**Прямая ссылка:**  
[CCO: Natural Process, discussion #398](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) 

## DOLCE: Process и Accomplishment

**Расшифровка:** DOLCE — *Descriptive Ontology for Linguistic and Cognitive Engineering*, «дескриптивная онтология для лингвистического и когнитивного проектирования». Она стремится эксплицировать уже существующие концептуализации через категории, обусловленные естественным языком, познанием и социальными практиками. 

**Ключевые термины:**

| Термин | Перевод | Смысл |
|---|---|---|
| `Particular` | Партикуляр / конкретная сущность | Единичная сущность, а не универсалия |
| `Perdurant` | Пердшурант | Сущность, разворачивающаяся во времени через временные части |
| `Event` | Событие | Происходящее, связанное с изменением |
| `Process` | Процесс | Развёртывающееся во времени происходящее |
| `Accomplishment` | Свершение / достигаемое действие | Процесс, связанный с достижением результата или цели |

В DOLCE процессы и события являются специальными видами пердшурантов.  Бизнес-процесс в DOLCE обычно не является готовым классом; его моделируют как `Accomplishment` или `Process`, дополненный организационными ролями, агентами и целями. 

**Полная родительская иерархия:**

```text
DOLCE: Particular — партикуляр
└── Perdurant — пердшурант
    └── Event — событие
        └── Process — процесс
            └── Accomplishment — свершение / достигаемое действие
                └── Business process — бизнес-процесс
                    (прикладная специализация, а не класс базовой DOLCE)
```

**Важная оговорка:** точное расположение `Accomplishment` меняется между версиями и расширениями DOLCE; поэтому не следует утверждать, что `Accomplishment ⊑ Process` является универсальной аксиомой всех редакций DOLCE. Надёжно установлено, что оба относятся к пердшурантам и что DOLCE различает процессы и события как типы пердшурантов. 

**Прямая ссылка:**  
[DOLCE: A descriptive ontology for linguistic and cognitive engineering](https://hal.science/hal-04383614/document) 

## Business vs Natural: формально

Наиболее корректное противопоставление — не «бизнес-процесс против природного процесса» как универсальная аксиома, а различение по **интенциональности, плану, агенту и цели**.

| Онтология | Бизнес-процесс | Природный процесс | Формальное взаимоисключение |
|---|---|---|---|
| **IOF Core** | Запланированная деятельность с бизнес-целями.  [ontologyportal](https://www.ontologyportal.org/FAQ.html) | Не является родным термином IOF Core в найденных материалах | Концептуально несовместимы, но явный `disjointWith` в найденном источнике не показан |
| **UFO** | Социальное взаимодействие в бизнес-системе ради её цели.  | Не является родным термином UFO в приведённом источнике | Не заявлен явно |
| **SUMO** | Моделируется через `OrganizationalProcess` и/или `SocialInteraction`.  [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt) | Канонический `NaturalProcess` в просмотренном ядре не подтверждён | Не заявлен явно |
| **BFO** | Не входит в ядро; специализируется прикладной онтологией.  [ontologyportal](https://www.ontologyportal.org/FAQ.html) | Не входит в ядро BFO; вводится CCO и другими расширениями.  | Не заявлен явно |
| **CCO** | Не является родным BPM-классом CCO | `Natural Process` — неинтенциональный/спонтанный процесс.  | Противопоставлен `Act`, а не `BusinessProcess`; формальный `disjointWith` в источнике не показан |

## Рекомендуемая формализация

Для BFO/IOF-подобной среды наиболее защитимая схема:

```text
Process ⊓ Process
PlannedProcess ⊑ Process
BusinessProcess ⊑ PlannedProcess
AutomatedProcess ⊑ PlannedProcess
NaturalProcess ⊑ Process

BusinessProcess ⊓ NaturalProcess ⊑ ⊥
```

Однако последняя аксиома — **проектное решение прикладной онтологии**, а не универсальный факт BFO. Она оправдана, если в вашей модели `NaturalProcess` означает «спонтанный, не запланированный и не имеющий бизнес-цели процесс», а `BusinessProcess` обязательно является `PlannedProcess` с бизнес-целью. [ontologyportal](https://www.ontologyportal.org/FAQ.html)

Более осторожная альтернатива:

```text
BusinessProcess ⊑ IntentionalProcess
NaturalProcess ⊑ Process
BusinessProcess ⊓ NaturalProcess ⊑ ⊥
```

Эта версия соответствует логике SUMO: бизнес-процесс должен быть интенциональным, тогда как природный процесс характеризуется отсутствием необходимой интенции. [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)

## Итоговая рекомендация

- Для BPM и корпоративных моделей выбирайте **IOF Core `business process`**: у него есть план, цель, доменные специализации и промышленная онтологическая база. [ontologyportal](https://www.ontologyportal.org/FAQ.html)
- Для моделирования организационного взаимодействия выбирайте **UFO `business process`**: он явно социальный и целевой. 
- Для верхнеуровневой интеграции используйте **BFO `Process`** как общий предок, а **CCO `Natural Process`** — как явную категорию неагентных/спонтанных процессов. 
- В SUMO не объявляйте `BusinessProcess` без собственной аксиоматизации; корректнее построить его через `IntentionalProcess`, `OrganizationalProcess` и `SocialInteraction`. [ontologyportal](https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt)
- Не используйте BPM-обзорные статьи как онтологии: они полезны для определений, но не дают классов, аксиом и иерархий.

---

## 3
Prompt: В части SUMO: Process (Процесс) содержит подветки: IntentionalProcess и NaturalProcess (их нужно показать в одном дереве). Кроме того, у тебя непонятно определение: IntentionalProcess — интенциональный процесс (нет такого термина в русском языке): процесс, который намеренно приведён в действие когнитивным агентом. По ссылке: https://www.ontologyportal.org/SUMOhistory/SUMO1.46.txt нечего не отображает.

---

Вы правы по всем трём пунктам. В SUMO `NaturalProcess` и `IntentionalProcess` — **сестринские подклассы `Process`**, причём между ними есть явная аксиома `disjoint`; «интенциональный процесс» — неудачный русский эквивалент, корректнее **«целенаправленный процесс»** или **«процесс, совершаемый намеренно»**. Кроме того, в SUMO есть `AutomatedProcess`, а `BusinessProcess` в базовом словаре SUMO не обнаружен. [sigma.ontologyportal](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess)

## SUMO: правильное дерево

**Расшифровка:** SUMO — *Suggested Upper Merged Ontology*, «Предлагаемая верхняя объединённая онтология». Это формальная онтология в SUO-KIF; значение класса определяется его аксиомами и документацией. 

### Иерархия Process

```text
SUMO
└── Entity — сущность
    └── Physical — физическая сущность
        └── Process — процесс
            ├── NaturalProcess — природный процесс
            │   ├── GeologicalProcess — геологический процесс
            │   └── …
            ├── IntentionalProcess — целенаправленный процесс
            │   ├── OrganizationalProcess — организационный процесс
            │   ├── SocialInteraction — социальное взаимодействие
            │   ├── IntentionalPsychologicalProcess — целенаправленный психический процесс
            │   ├── RecreationOrExercise — отдых или физическая нагрузка
            │   ├── Maintaining — поддержание
            │   ├── ContentDevelopment — разработка содержания
            │   ├── Searching — поиск
            │   └── …
            ├── AutomatedProcess — автоматизированный процесс
            ├── Motion — движение
            ├── InternalChange — внутреннее изменение
            ├── DualObjectProcess — процесс с двумя объектами
            └── …
```

`NaturalProcess` и `IntentionalProcess` действительно находятся **на одном уровне** под `Process`; это ключевая поправка к предыдущему ответу. [sigma.ontologyportal](https://sigma.ontologyportal.org/sigma/TreeView.jsp?kb=SUMO&flang=SUO-KIF&lang=EnglishLanguage&term=NaturalProcess)

### NaturalProcess

**Оригинал:**

```lisp
(documentation NaturalProcess EnglishWrittenLanguage
  "A &%Process that take place in nature spontanously.")

(subclass NaturalProcess Process)
(disjoint NaturalProcess IntentionalProcess)
```


**Перевод:**

> `NaturalProcess` — **природный процесс**: процесс, который происходит в природе спонтанно.  
> `NaturalProcess` является подклассом `Process`; `NaturalProcess` и `IntentionalProcess` взаимоисключающи. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

**Дочерние классы (подтверждённый пример):**

- `GeologicalProcess` — **геологический процесс**: `GeologicalProcess ⊑ NaturalProcess`. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

### IntentionalProcess

**Оригинал:**

```lisp
(subclass IntentionalProcess Process)

(documentation IntentionalProcess EnglishWrittenLanguage
  "A &%Process that has a specific purpose for the &%AutonomousAgent who performs it.")
```


**Перевод:**

> `IntentionalProcess` — **целенаправленный процесс**: процесс, который имеет определённую цель для автономного агента, выполняющего его. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)

В более ранней формулировке SUMO также встречается:

> “A Process that is deliberately set in motion by a CognitiveAgent.” [ontologyportal](https://ontologyportal.org/doc/Adict.html)

**Перевод:** «процесс, который намеренно приведён в действие когнитивным агентом». Но для русского текста лучше: **«процесс, намеренно инициированный когнитивным агентом»**. [ontologyportal](https://ontologyportal.org/doc/Adict.html)

### AutomatedProcess

**Оригинал:**

> “An automated process is some Process that is not a NaturalProcess and does not require the agent to be some CognitiveAgent. The agent will usually be an AutomatedSystem.” [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)

**Перевод:**

> `AutomatedProcess` — **автоматизированный процесс**: процесс, который не является природным процессом и не требует, чтобы его агентом был когнитивный агент. Обычно его агентом является автоматизированная система. [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)

Это важно: SUMO определяет автоматизированный процесс **отрицательно относительно `NaturalProcess`**, а не как подкласс `IntentionalProcess`. Следовательно, дерево выше с `AutomatedProcess` как sibling `NaturalProcess` и `IntentionalProcess` соответствует документации. [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)

### BusinessProcess в SUMO

В базовом SUMO-словаре класс `BusinessProcess` не найден: поиск по словарю не возвращает такого термина, а найденные страницы содержат лишь организационные атрибуты отраслей, а не класс бизнес-процесса. [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)

Поэтому корректная позиция: **SUMO не имеет канонического `BusinessProcess` в базовом ядре**. Бизнес-процесс следует моделировать через комбинацию:

```text
BusinessProcess ⊑ IntentionalProcess
BusinessProcess ⊑ OrganizationalProcess
BusinessProcess ⊑ SocialInteraction
```

Это не аксиомы SUMO, а рекомендуемая схема специализации на базе SUMO.

### Прямые ссылки SUMO

- [Sigma: IntentionalProcess](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess) — показывает `disjoint NaturalProcess IntentionalProcess`. [sigma.ontologyportal](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess)
- [Sigma: NaturalProcess, TreeView](https://sigma.ontologyportal.org/sigma/TreeView.jsp?kb=SUMO&flang=SUO-KIF&lang=EnglishLanguage&term=NaturalProcess) — показывает `NaturalProcess ⊑ Process` и disjoint-аксиому. [sigma.ontologyportal](https://sigma.ontologyportal.org/sigma/TreeView.jsp?kb=SUMO&flang=SUO-KIF&lang=EnglishLanguage&term=NaturalProcess)
- [Исходник SUMO Merge.kif](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif) — содержит определения `NaturalProcess`, `IntentionalProcess`, `OrganizationalProcess`, `SocialInteraction`, `GeologicalProcess`. [inf.ufes](https://www.inf.ufes.br/~gguizzardi/book.pdf)
- [SUMO Data Dictionary: AutomatedProcess](https://ontologyportal.org/doc/Adict.html) — содержит определение `AutomatedProcess`. [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)
- [SUMO Ontology Portal](https://www.ontologyportal.org/) 

## IOF Core: Business Process

**Расшифровка:** IOF — *Industrial Ontologies Foundry*, «Фонд промышленных онтологий»; его Core — среднеуровневая онтология, а доменные онтологии строятся поверх BFO и IOF Core. 

**Оригинал:**

> “business process — planned activity with business objectives; supports specializations such as buying, supplying, procuring, offering for sale, product production, and commercial service.” 

**Перевод:**

> `Business Process` — **бизнес-процесс**: запланированная деятельность с бизнес-целями; поддерживает специализации, такие как покупка, поставка, закупка, предложение к продаже, производство продукта и коммерческая услуга. 

**Иерархия:**

```text
BFO: Entity — сущность
└── Occurrent — оккуррент
    └── Process — процесс
        └── Planned Process — запланированный процесс
            ├── Business Process — бизнес-процесс
            │   ├── Buying — покупка
            │   ├── Supplying — поставка
            │   ├── Procuring — закупка
            │   ├── Offering for Sale — предложение к продаже
            │   ├── Product Production — производство продукта
            │   ├── Commercial Service — коммерческая услуга
            │   └── Consigning Process — процесс консигнации
            └── Automated Process — автоматизированный процесс
```

IOF отделяет **спецификацию плана** от **реально происходящего запланированного процесса**: plan specification предписывает процесс, а planned process occurrence — его исполнение.  Пример формальной связи: `ConsigningProcess ⊑ BusinessProcess`; определение консигнации — передача материальной сущности во владение агенту без изменения собственности до продажи. 

**Прямая ссылка:**  
[IOF Core: process terms](https://github.com/iofoundry/ontology/tree/master/core) 

## BFO и CCO: Natural Process

**Расшифровка:** BFO — *Basic Formal Ontology*, «Базовая формальная онтология»; CCO — *Common Core Ontologies*, «Онтологии общего ядра», расширяющие BFO. 

**BFO Process:**

> “process — An occurrent that has some temporal proper part and for some time t, has some material entity as participant.” 

**Перевод:**

> `Process` — **процесс**: оккуррент, который имеет собственную темпоральную часть и в некоторый момент времени *t* имеет материальную сущность в качестве участника. 

**CCO Natural Process:**

> “A Natural process [is] a Process that take place in nature spontaneously.” 

**Перевод:**

> `Natural Process` — **природный процесс**: процесс, который происходит в природе спонтанно. 

**Иерархия BFO/CCO:**

```text
BFO: Entity — сущность
└── Occurrent — оккуррент
    └── Process — процесс
        ├── Act — акт / действие
        │   └── Intentional Act — интенциональный акт
        └── Natural Process — природный процесс
            ├── Birth — рождение
            ├── Death — смерть
            ├── Electrical Process — электрический процесс
            ├── Mechanical Process — механический процесс
            └── Resonance — резонанс
```

CCO вводит `Natural Process` как **complementary class** к `Act` — «дополняющий класс к акту». Это противопоставление по агентности/интенциональности, а не обязательно формальный `disjointWith` между `Natural Process` и `Business Process`. 

**Прямая ссылка:**  
[CCO: Natural Process, discussion #398](https://github.com/CommonCoreOntology/CommonCoreOntologies/discussions/398) 

## UFO: Business Process

**Расшифровка:** UFO — *Unified Foundational Ontology*, «Унифицированная фундаментальная онтология»; она применяется в концептуальном и бизнес-моделировании. 

**Оригинал:**

> “business process: This is a social interaction process that occurs in the context of a business system and serves a purpose of that system.” 

**Перевод:**

> `Business Process` — **бизнес-процесс**: процесс социального взаимодействия, происходящий в контексте бизнес-системы и служащий цели этой системы. 

**Иерархия:**

```text
UFO: Individual — индивид
└── Event — событие
    └── Process — процесс
        └── Social Interaction Process — процесс социального взаимодействия
            └── Business Process — бизнес-процесс
```

В приведённом источнике дочерние классы `Business Process` не раскрыты; поэтому не следует изобретать фиксированный список подклассов. Существенно, что UFO помещает бизнес-процесс в социальное взаимодействие, а не в природный процесс. 

**Прямая ссылка:**  
[UFO в бизнес-моделировании](https://www.inf.ufes.br/~gguizzardi/book.pdf) 

## DOLCE: Process и Accomplishment

**Расшифровка:** DOLCE — *Descriptive Ontology for Linguistic and Cognitive Engineering*, «Дескриптивная онтология для лингвистического и когнитивного проектирования». Она описывает категории, обусловленные естественным языком, познанием и социальными практиками. 

**Иерархия:**

```text
DOLCE: Particular — партикуляр
└── Perdurant — пердшурант
    └── Event — событие
        └── Process — процесс
            └── Accomplishment — свершение / достигаемое действие
                └── Business Process — бизнес-процесс
                    (прикладная специализация, не класс базовой DOLCE)
```

В DOLCE процессы и события — виды пердшурантов; `Business Process` не является каноническим классом базовой DOLCE и обычно моделируется как `Accomplishment` либо `Process` с организационными ролями, агентами и целями. 

**Прямая ссылка:**  
[DOLCE: A descriptive ontology for linguistic and cognitive engineering](https://hal.science/hal-04383614/document) 

## Disjointness: исправленно

| Онтология | Формальное взаимоисключение | Что именно противопоставлено |
|---|---|---|
| **SUMO** | **Да, явно:** `disjoint NaturalProcess IntentionalProcess` | Природный процесс и целенаправленный процесс.  [sigma.ontologyportal](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess) |
| **SUMO** | **Да, по определению:** `AutomatedProcess` не является `NaturalProcess` | Автоматизированный и природный процессы.  [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif) |
| **SUMO** | Нет канонического `BusinessProcess` | Бизнес-процесс нужно вводить как специализацию целенаправленного и организационного процесса.  [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif) |
| **IOF Core** | Явный `disjointWith` в найденных материалах не показан | Бизнес-процесс — запланированный и целевой; природный процесс — не запланированный и не бизнес-целевой.  |
| **BFO/CCO** | Явного `BusinessProcess disjointWith NaturalProcess` нет | CCO противопоставляет `Natural Process` и `Act`; бизнес-процесс нужно специализировать отдельно.  |
| **UFO** | Явного `disjointWith` в приведённом источнике нет | Бизнес-процесс требует социального взаимодействия, бизнес-системы и цели.  |
| **DOLCE** | Явного `disjointWith` нет | Бизнес-процесс — прикладная специализация процесса/свершения.  |

## Корректная SUMO-аксиоматизация

```lisp
(subclass BusinessProcess IntentionalProcess)
(subclass BusinessProcess OrganizationalProcess)
(subclass BusinessProcess SocialInteraction)

(disjoint BusinessProcess NaturalProcess)
```

Первая группа — **проектные аксиомы**, а не исходные аксиомы SUMO. Последняя строка обоснована тем, что в SUMO `NaturalProcess` уже disjoint с `IntentionalProcess`; если бизнес-процесс объявлен подклассом `IntentionalProcess`, то он автоматически не может быть `NaturalProcess`. [sigma.ontologyportal](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess)

Для `AutomatedProcess` SUMO даёт более сильную и готовую формализацию:

```text
AutomatedProcess ⊑ Process
AutomatedProcess ⊓ NaturalProcess = ∅
```

Но `AutomatedProcess` не обязательно является бизнес-процессом: автоматизированный процесс может быть техническим, вычислительным или производственным без бизнес-цели. [raw.githubusercontent](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif)

---

## 3.1
Prompt: IntentionalProcess vs NaturalProcess.  Разве не более понятные определения: IntentionalProcess - намеренный процесс. Намеренный в смысле намерения человека или животного и как противопоставление NaturalProcess - Процесс, происходящий независимо от намерений людей и животных. link: https://www.site.uottawa.ca/~tcl/factguru1/sumo/index.html
Проверь эти определения. Если была эволюция терминов - укажи какая.

---

Да. Ваша формулировка **существенно точнее** прежней: `IntentionalProcess` лучше переводить как **«намеренный процесс»**, а `NaturalProcess` — как **«природный процесс», происходящий независимо от намерений людей и животных**. Но в SUMO есть важный нюанс: текущее определение говорит о **цели автономного агента** (`AutonomousAgent`), а не только человека или животного; кроме того, `NaturalProcess` не является полным дополнением к `IntentionalProcess`, поскольку в SUMO есть ещё `NonintentionalProcess`. 

## Текущие определения SUMO

### IntentionalProcess

**Оригинал, текущая версия:**

```lisp
(subclass IntentionalProcess Process)

(documentation IntentionalProcess EnglishWrittenLanguage
  "A &%Process that has a specific purpose for the &%AutonomousAgent who performs it.")
```


**Перевод:**

> `IntentionalProcess` — **намеренный процесс**: процесс, который имеет определённую цель для автономного агента, выполняющего его. 

Ваша трактовка «намерение человека или животного» соответствует исторической, более ранней версии SUMO:

> “A Process that is deliberately set in motion by a CognitiveAgent.” 

**Перевод:** «процесс, который намеренно приведён в действие когнитивным агентом».

Разница существенна:

| Версия | Кто может быть агентом | Критерий |
|---|---|---|
| Ранняя формулировка | `CognitiveAgent` — когнитивный агент, то есть существо, способное к познанию | Процесс **намеренно запущен** агентом.  |
| Текущая формулировка | `AutonomousAgent` — автономный агент | Процесс имеет **определённую цель для агента**.  |

Поэтому «намеренный процесс» — хороший русский ярлык, но формально точнее: **«процесс, имеющий цель для выполняющего его автономного агента»**. Человек и животное могут быть такими агентами, но определение не ограничивает агента ими.

### NaturalProcess

**Оригинал, текущая версия:**

```lisp
(subclass NaturalProcess Process)

(documentation NaturalProcess EnglishWrittenLanguage
  "A &%Process that take place in nature spontanously.")

(disjoint NaturalProcess IntentionalProcess)
```


**Перевод:**

> `NaturalProcess` — **природный процесс**: процесс, который происходит в природе спонтанно.  
> `NaturalProcess` и `IntentionalProcess` взаимоисключающи. 

Ваша формулировка — «процесс, происходящий независимо от намерений людей и животных» — **семантически верна как объяснение**, но формально чуть шире SUMO. SUMO говорит не «независимо от намерений людей и животных», а «спонтанно в природе». Практически это означает отсутствие необходимой агентной цели/намерения.

## Правильное дерево SUMO
### error Nonintentional
https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/Intentional_vs_Nonintentional.md нет уже такого Nonintentional (вместо него NaturalProcess, но AI об этом еще не знает)

```text
SUMO
└── Entity — сущность
    └── Physical — физическая сущность
        └── Process — процесс
            ├── NaturalProcess — природный процесс
            │   └── GeologicalProcess — геологический процесс
            ├── IntentionalProcess — намеренный процесс
            │   ├── OrganizationalProcess — организационный процесс
            │   ├── SocialInteraction — социальное взаимодействие
            │   ├── IntentionalPsychologicalProcess — намеренный психический процесс
            │   ├── RecreationOrExercise — отдых или физическая нагрузка
            │   ├── Maintaining — поддержание
            │   ├── ContentDevelopment — разработка содержания
            │   ├── Searching — поиск
            │   └── …
            ├── NonintentionalProcess — ненамеренный процесс
            ├── AutomatedProcess — автоматизированный процесс
            ├── Motion — движение
            ├── InternalChange — внутреннее изменение
            └── DualObjectProcess — процесс с двумя объектами
```

`NaturalProcess` и `IntentionalProcess` — **сестринские подклассы `Process`**, а не ветка и подветка. 

## Важная поправка: не бинарное деление

В SUMO есть не только `IntentionalProcess` и `NaturalProcess`, но и `NonintentionalProcess`. На странице `IntentionalProcess` указано, что он disjoint с `NonintentionalProcess`; на странице `NaturalProcess` — что он disjoint с `IntentionalProcess`. 

Следовательно, логика SUMO такова:

```lisp
(disjoint NaturalProcess IntentionalProcess)
(disjoint IntentionalProcess NonintentionalProcess)
```

Но это **не означает**, что `NaturalProcess` и `NonintentionalProcess` обязательно совпадают. Иначе говоря:

```text
IntentionalProcess  — есть цель у автономного агента
NaturalProcess      — происходит в природе спонтанно
NonintentionalProcess — не является намеренным процессом
```

Поэтому корректная русская пара:

- `IntentionalProcess` — **намеренный процесс**;
- `NaturalProcess` — **природный, спонтанный процесс**;
- `NonintentionalProcess` — **ненамеренный процесс**.

`NaturalProcess` — частный, а не единственный случай ненамеренного процесса.

## AutomatedProcess: третья категория

**Оригинал:**

> “An automated process is some Process that is not a NaturalProcess and does not require the agent to be some CognitiveAgent. The agent will usually be an AutomatedSystem.” 

**Перевод:**

> `AutomatedProcess` — **автоматизированный процесс**: процесс, который не является природным процессом и не требует, чтобы его агентом был когнитивный агент. Обычно его агентом является автоматизированная система. 

Это подтверждает вашу интуицию, но с уточнением: `AutomatedProcess` не сводится к «намеренному процессу человека». Например, программа может выполнять процесс без человеческого намерения в момент исполнения; такой процесс не является `NaturalProcess`, но и не обязан быть `IntentionalProcess`.

## Эволюция терминов

| Период / версия | Что было в SUMO | Что изменилось |
|---|---|---|
| **SUMO 1.1** | Были `ContinuousProcess` — «непрерывный процесс», `DiscreteProcess` — «дискретный процесс», `Act` — «акт»; `IntentionalProcess` и `NaturalProcess` в приведённом раннем файле не показаны.  [ontologyportal](https://ontologyportal.org/SUMOhistory/SUMO1.1.txt) | Ранняя таксономия процессов строилась вокруг непрерывности/дискретности, а не вокруг намерения. |
| **Поздние версии** | Появились `IntentionalProcess` и `NaturalProcess`; `NaturalProcess` объявлен disjoint с `IntentionalProcess`.  | Введено различение по наличию агентной цели/намерения. |
| **Ранняя формулировка `IntentionalProcess`** | “deliberately set in motion by a CognitiveAgent” — «намеренно приведён в действие когнитивным агентом».  | Акцент на **запуске** процесса когнитивным агентом. |
| **Текущая формулировка** | “has a specific purpose for the AutonomousAgent who performs it” — «имеет определённую цель для выполняющего его автономного агента».  | Акцент смещён с факта запуска на **наличие цели у агента**; агент обобщён до `AutonomousAgent`. |

## Практический перевод

Для русскоязычной онтологии рекомендую:

| SUMO-термин | Рекомендуемый русский термин | Пояснение |
|---|---|---|
| `Process` | Процесс | То, что происходит, а не сохраняется как объект |
| `IntentionalProcess` | Намеренный процесс | Процесс, имеющий цель для автономного агента |
| `NaturalProcess` | Природный процесс | Процесс, происходящий в природе спонтанно |
| `NonintentionalProcess` | Ненамеренный процесс | Процесс, не являющийся намеренным |
| `AutomatedProcess` | Автоматизированный процесс | Не природный процесс; агент обычно — автоматизированная система |
| `OrganizationalProcess` | Организационный процесс | Намеренный процесс, связанный с организацией |
| `SocialInteraction` | Социальное взаимодействие | Намеренное взаимодействие когнитивных агентов |

## Прямые ссылки

- [SUMO: IntentionalProcess в Sigma](https://sigma.ontologyportal.org/sigma/Browse.jsp?kb=SUMO&term=IntentionalProcess) — показывает disjoint с `NaturalProcess`.   
- [SUMO: NaturalProcess в Sigma TreeView](https://sigma.ontologyportal.org/sigma/TreeView.jsp?kb=SUMO&flang=SUO-KIF&lang=EnglishLanguage&term=NaturalProcess) — показывает `NaturalProcess ⊑ Process` и disjoint с `IntentionalProcess`.   
- [Текущий исходник SUMO Merge.kif](https://raw.githubusercontent.com/ontologyportal/sumo/master/Merge.kif) — содержит определения `NaturalProcess`, `IntentionalProcess`, `OrganizationalProcess`, `SocialInteraction`, `GeologicalProcess`.   
- [SUMO Data Dictionary: AutomatedProcess](https://ontologyportal.org/doc/Adict.html) — определение автоматизированного процесса.   
- [FactGuru: Process](https://www.site.uottawa.ca/~tcl/factguru1/sumo/Process.html) — ранняя формулировка `IntentionalProcess` через `CognitiveAgent`.   
- [FactGuru: IntentionalProcess comparison table](https://www.site.uottawa.ca/~tcl/factguru1/sumo/IntentionalProcess_table.html) — показывает `IntentionalProcess ⊑ Process` и disjoint с `NonintentionalProcess`.   
- [SUMO History](http://ontologyportal.org/SUMOhistory/) — архив версий SUMO. [ontologyportal](http://ontologyportal.org/SUMOhistory/)
- [SUMO 1.1](https://ontologyportal.org/SUMOhistory/SUMO1.1.txt) — ранняя таксономия `ContinuousProcess`, `DiscreteProcess`, `Act`; `IntentionalProcess` и `NaturalProcess` в ней не показаны. [ontologyportal](https://ontologyportal.org/SUMOhistory/SUMO1.1.txt)

Продолжение: https://github.com/bpmbpm/doc/blob/main/BPM/notation/VAD3onto/term/process_upper1a.md  
